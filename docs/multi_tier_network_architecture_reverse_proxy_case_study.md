# Case Study: Multi-Tier Hybrid Network Architecture, Reverse Proxy, & SSL Termination

## 📌 Executive Summary
This case study outlines the architectural design, implementation, and systematic troubleshooting of exposing an on-premise backend REST API securely to the public internet under a custom domain (`api.campus.example`). *(Note: Public IPs follow RFC 5737 `203.0.113.0/24` documentation ranges; internal IPs, ports, hostnames, and domains have been sanitized.)*

The challenge involved routing traffic through a public cloud VPS, navigating a multi-tier MikroTik router topology with dual-ISP load balancing, overcoming asymmetric routing via source NAT (Hairpin/Masquerading), and resolving cryptographic and DNS edge issues (Let's Encrypt ACME challenges, Virtualmin wildcard intercepts, and cipher suite negotiations).

---

## 🏗 High-Level Infrastructure Topology

```
[ Public Clients / Internet ]
           │
           ▼
[ Cloud VPS: "vps-edge-01" ] (Public IP: 203.0.113.10)
  ├── Nginx Edge Reverse Proxy (Port 80/443 SSL termination)
  └── Let's Encrypt Automated Certificate Management (ACME Webroot)
           │
           ▼ (Upstream Proxy to IP: 203.0.113.20:<APP_PORT>)
[ Edge Router: MikroTik LB ] (Dual-WAN: ISP-1 + ISP-2)
  ├── Inbound DST-NAT Translation
  └── Intra-Router Source NAT (SNAT/Masquerade to Host)
           │
           ▼ (Inter-Router Link: 192.168.120.253:<APP_PORT>)
[ Core Switch / Distribution Router: MikroTik Host ]
  └── Inbound DST-NAT Translation to LAN
           │
           ▼ (LAN Link)
[ On-Premise Target Server ] (Ubuntu Server - IP: 172.16.0.50:<APP_PORT>)
  └── Target Application API Service (`/health` endpoint)
```

---

## ⚙️ Network & Component Details (Sanitized)

| Component | Identifier / Interface | IP / Subnet | Port / Service | Role |
| :--- | :--- | :--- | :--- | :--- |
| **Edge DNS** | Cloudflare DNS | *N/A* | DNS (Proxy Disabled / DNS-Only) | Authoritative DNS resolution for subdomains |
| **Cloud VPS (`vps-edge-01`)** | CentOS / Webmin / Virtualmin | `203.0.113.10` (RFC 5737) | `80` (HTTP), `443` (HTTPS) | Public ingress, SSL/TLS termination, reverse proxy |
| **Edge MikroTik (LB)** | Dual WAN (`ISP-1`, `ISP-2`) | WAN: `203.0.113.20` / LAN: `192.168.120.0/24` | `<APP_PORT>` (TCP) | Multi-WAN Load Balancer, Inbound NAT & Hairpin SNAT |
| **Core MikroTik (Host)** | Distribution Router | WAN-facing: `192.168.120.253` / LAN: `172.16.0.0/16` | `<APP_PORT>` (TCP) | LAN Gateway & Destination NAT |
| **Backend Target** | Ubuntu Linux Server | `172.16.0.50` | `<APP_PORT>` (TCP) | Production REST API Service (`api` process) |

---

## 🔍 Incident Diagnostics & Step-by-Step Resolutions

### 1. The "Ghost IP" & DNS Caching Anomaly
* **Symptom:** After pointing the A record for `api.campus.example` to `203.0.113.10`, requests from workstation browsers continuously resolved to Cloudflare CDN edge nodes.
* **Root Cause:** 
  1. Cloudflare Proxy status was initially set to **Proxied (Orange Cloud)** instead of **DNS Only (Grey Cloud)**.
  2. Local workstation OS (`ipconfig /flushdns`) and browser socket cache (`chrome://net-internals/#sockets`) retained cached Anycast DNS records across active sessions.
* **Resolution:** Toggled Cloudflare proxy mode to DNS-Only and cleared host resolver caches. Verified propagation via recursive external DNS lookups:
  ```bash
  nslookup api.campus.example 8.8.8.8
  ```

---

### 2. Upstream Port Mismatch & Socket Inspection
* **Symptom:** Traffic forwarded from the edge arrived at the on-premise network but timed out without reaching the application layer.
* **Root Cause:** Configuration documentation erroneously recorded the internal backend listening port as `<LEGACY_PORT>` (e.g., `8080`), causing MikroTik Host to translate traffic to an inactive socket.
* **Diagnostic Command:**
  ```bash
  sudo ss -tulpn | grep LISTEN
  ```
  *Result:*
  ```text
  tcp   LISTEN   0   4096   0.0.0.0:<APP_PORT>   0.0.0.0:*   users:(("api",pid=12345,fd=8))
  ```
* **Resolution:** Re-aligned all NAT translation chains across both MikroTik tiers to a consistent **1-to-1 port scheme (`<APP_PORT>` -> `<APP_PORT>` -> `<APP_PORT>`)**, ensuring delivery to the listening daemon.

---

### 3. Asymmetric Routing over Dual-WAN (Multi-Homed LB)
* **Symptom:** Public inbound requests stalled, resulting in intermittent `SYN_RECV` drops and severe latency.
* **Root Cause:** On dual-ISP load-balancing routers, return packets from the target application were routed out via the default route table (often through the alternative ISP gateway), violating stateful TCP return paths.
* **Resolution:** Enforced an intra-network Source NAT (`srcnat`) rule on the MikroTik Load Balancer. By masquerading inbound packets targeting the Host distribution router, the target server was forced to send reply packets back directly to the LB gateway:
  ```routeros
  /ip firewall nat add chain=srcnat action=masquerade dst-address=192.168.120.253 protocol=tcp dst-port=<APP_PORT> comment="MASQ: Fix Asymmetric Return Path"
  ```

---

### 4. Nginx Subdomain Hijack by Wildcard VHost
* **Symptom:** Accessing `http://api.campus.example` silently redirected or rendered content from the institution's primary apex website (`campus.example`).
* **Root Cause:** The default Virtualmin server configuration contained a catch-all wildcard server directive:
  ```nginx
  server_name campus.example 10.0.0.10 *.campus.example;
  ```
  Without a dedicated VirtualHost block for `api.campus.example` listening on the same IP-port pair, Nginx evaluated the wildcard pattern as the best match.
* **Resolution:** Implemented explicit HTTP and HTTPS server blocks for `api.campus.example` with higher specificity, terminating reverse proxy upstream requests to the internal edge gateway.

---

### 5. Let's Encrypt ACME Challenge Collision on Reverse Proxies
* **Symptom:** Executing `certbot certonly --webroot` returned:
  ```text
  Detail: 203.0.113.10: Invalid response from https://api.campus.example/.well-known/acme-challenge/...: 404
  ```
* **Root Cause:** The HTTP-to-HTTPS redirect forwarded ACME validation requests into the `location /` proxy block. The request was handed off to the backend API on-premise, which had no ACME token, returning HTTP `404`.
* **Resolution:** Isolated ACME verification requests at the Nginx edge by granting local filesystem precedence for challenge tokens:
  ```nginx
  location /.well-known/acme-challenge/ {
      root /home/<vhost_user>/public_html;
  }
  ```

---

### 6. Cipher Suite & TLS Handshake Negotiation Failure
* **Symptom:** Browser displayed `ERR_SSL_VERSION_OR_CIPHER_MISMATCH` upon accessing `https://api.campus.example`.
* **Root Cause:** Inheritance of legacy SSL ciphers from deprecated global includes (`include /etc/nginx/ssl.conf;`) conflicted with modern browser requirements under HTTP/2.
* **Resolution:** Overrode legacy ciphers in the specific virtual host block, explicitly enforcing modern TLS primitives:
  ```nginx
  ssl_protocols TLSv1.2 TLSv1.3;
  ssl_ciphers HIGH:!aNULL:!MD5;
  ssl_prefer_server_ciphers on;
  ```

---

## 🛠 Final Verified Production Configurations (Sanitized)

### A. Cloud Edge Reverse Proxy (`/etc/nginx/nginx.conf` on `vps-edge-01`)
```nginx
# HTTP Ingress - Force Canonical HTTPS Redirection
server {
    listen 10.0.0.10:80;
    server_name api.campus.example;

    location /.well-known/acme-challenge/ {
        root /home/<vhost_user>/public_html;
    }

    location / {
        return 301 https://$host$request_uri;
    }
}

# HTTPS Ingress - SSL Termination & Upstream Proxy
server {
    listen 10.0.0.10:443 ssl;
    server_name api.campus.example;

    ssl_certificate /etc/letsencrypt/live/api.campus.example/fullchain.pem;
    ssl_certificate_key /etc/letsencrypt/live/api.campus.example/privkey.pem;

    ssl_protocols TLSv1.2 TLSv1.3;
    ssl_ciphers HIGH:!aNULL:!MD5;
    ssl_prefer_server_ciphers on;

    location /.well-known/acme-challenge/ {
        root /home/<vhost_user>/public_html;
    }

    location / {
        proxy_pass http://203.0.113.20:<APP_PORT>;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
        proxy_http_version 1.1;
    }
}
```

### B. MikroTik Edge Load Balancer Configuration (RouterOS)
```routeros
# Inbound Destination NAT from VPS
/ip firewall nat add chain=dstnat action=dst-nat \
    dst-address=203.0.113.20 protocol=tcp dst-port=<APP_PORT> \
    to-addresses=192.168.120.253 to-ports=<APP_PORT> \
    comment="Forward WAN <APP_PORT> to Host Router"

# Source NAT to enforce symmetric routing back to LB
/ip firewall nat add chain=srcnat action=masquerade \
    dst-address=192.168.120.253 protocol=tcp dst-port=<APP_PORT> \
    comment="MASQ to Host: Enforce Symmetric Return"
```

### C. MikroTik Core / Host Configuration (RouterOS)
```routeros
# Destination NAT from Host interface to On-Premise Target Server
/ip firewall nat add chain=dstnat action=dst-nat \
    protocol=tcp dst-port=<APP_PORT> \
    to-addresses=172.16.0.50 to-ports=<APP_PORT> \
    comment="Forward <APP_PORT> to Local Ubuntu Backend"
```

---

## 📈 Key Engineering Takeaways
1. **Network Symmetry in Multi-Tier Routing:** In nested NAT or multi-WAN environments, ingress pathing does not guarantee egress symmetry. Source NAT at the ingress router prevents packets from being discarded by ISP reverse-path forwarding (RPF) filters.
2. **Reverse Proxy Precedence:** Catch-all configurations in shared hosting panels (e.g., Virtualmin/cPanel) require explicit subdomain blocks with matched IP/port listeners to prevent unintended domain routing.
3. **Decoupled TLS Lifecycle Management:** When fronting internal microservices with a public reverse proxy, validating ACME challenges locally on the proxy node eliminates the need to configure certificate stores on internal backend application servers.
