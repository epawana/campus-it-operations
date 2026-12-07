# Dual-Tier Campus Network Infrastructure & Edge Hardening

[![MikroTik RouterOS](https://img.shields.io/badge/MikroTik-RouterOS_v6-orange.svg)](https://mikrotik.com)
[![Network Architecture](https://img.shields.io/badge/Architecture-Two--Tier_Hierarchical-blue.svg)]()
[![Security](https://img.shields.io/badge/Hardening-Firewall_%26_Anti--Backdoor-green.svg)]()
[![Status](https://img.shields.io/badge/Deployment-Production_Campus-brightgreen.svg)]()

A production campus network infrastructure deployment featuring a multi-router topology (Edge Gateway & Core Distribution), automated multi-WAN recursive failover, interface-based network isolation, granular bandwidth shaping, campus-wide captive portal, and post-incident security hardening.

---

## Architecture Overview

```
                      +-----------------------------+     +-----------------------------+
                      | Primary ISP (Fiber/Static)  |     | Secondary ISP (DHCP Uplink) |
                      | Static CIDR: 203.0.113.0/29 |     | Gateway: 192.168.1.1        |
                      +-----------------------------+     +-----------------------------+
                                     │                                   │
                              (ether2)▼                           (ether1)▼
                      +─────────────────────────────────────────────────────────────────+
                      |            EDGE GATEWAY ROUTER (MikroTik RB450Gx4)              |
                      |            Hostname: Edge-Gateway | ROS: 6.49.x                 |
                      |  - Dual-WAN Recursive Failover Engine (Google DNS Ping Target)  |
                      |  - Edge Hardening: Stateful Firewall, RAW Filter, Management ACL|
                      |  - Remote Engineering Ingress: OpenVPN (AES-256) & L2TP/IPsec   |
                      +─────────────────────────────────────────────────────────────────+
                                                      │
                                                      │ Inter-Router Transit Link (192.168.120.0/23)
                                                      │ (bridge1: ether3-ether5)
                                                      ▼
                      +─────────────────────────────────────────────────────────────────+
                      |         CORE DISTRIBUTION & SERVICES (MikroTik RB450Gx4)        |
                      |         Hostname: Core-Services | ROS: 6.45.x                   |
                      |  - Captive Portal / Hotspot Engine (Token/MAC Authentication)   |
                      |  - Transparent Enforced Content Filtering (OpenDNS DST-NAT)    |
                      |  - Hierarchical Chained DHCP Pools & Kid-Control Time Policies  |
                      |  - Perimeter Layer 7 Application & Bandwidth Shaping Control    |
                      +─────────────────────────────────────────────────────────────────+
                                      │                                 │
                   (eth2-Admin)       ▼                                 ▼ (eth3-Campus)
              +──────────────────────────────+            +──────────────────────────────+
              |    ADMIN / DATA CENTER ZONE  |            |   CAMPUS, RESIDENTIAL & LABS |
              |    - Subnet: 172.16.0.0/24   |            |   - Zone 1: 172.16.2.0/23    |
              |    - Hyper-V VMs & Services  |            |   - Zone 2: 172.16.4.0/23    |
              |    - Biometric Face/FP Term. |            |   - Expansion: 172.16.6.0/23 |
              +──────────────────────────────+            +──────────────────────────────+
```

---

## Key Highlights & Implemented Solutions

1. **Multi-WAN Recursive Routing & Automated Failover (~12-Second Recovery)**
   - Implemented scope-targeted recursive routing on the Edge Router using remote DNS IP probes (`8.8.8.8`) rather than physical interface link status alone, mitigating upstream black-hole states.
   - Primary ISP traffic defaults to the dedicated fiber uplink, with automated failover with approximately 12-second recovery time to the secondary ISP link upon gateway ping failure.

2. **Defense-in-Depth Edge Hardening & Incident Remediation**
   - **Remediation:** Neutralized an active cron-based backdoor vulnerability (`scheduler injection`) targeting credentials export, purged compromised artifacts, and restricted privilege sets.
   - **Open DNS Resolver Mitigation:** Implemented bidirectional RAW and Input filter policies dropping unauthorized inbound DNS probes (`UDP/TCP 53`) across all WAN interfaces.
   - **Service Boundary Isolation:** Locked critical administration daemons (WinBox, SSH) to trusted internal management subnets (`192.168.120.0/23`) and authorized VPN endpoints (`192.168.99.0/24`). Disabled unencrypted vectors (Telnet, FTP, HTTP, API).
   - **MAC Layer Protection:** Bound `mac-server` and `mac-winbox` exclusively to an internal management interface list (`LOCAL-MGMT`) to eliminate WAN brute-force risk while preventing physical console lockout.

3. **Transparent DNS Hijacking & Threat Filtering**
   - Applied destination NAT rewrite rules capturing all local DNS traffic (`UDP 53`) across campus segments, forcing redirection through **OpenDNS FamilyShield** resolving clusters (`208.67.222.123` / `208.67.220.123`).
   - Hardened outbound perimeter with Layer-7 pattern recognition and TLS SNI matchers targeting entertainment, social media, and CDN platforms during business and learning hours.

4. **Multi-Subnet Chained IPAM & DHCP Orchestration**
   - Architected contiguous sequential address pools with automated multi-tier fallback (`poolLT1 -> poolLT3 -> poolLT4`), scaling support for over 1,500 active campus endpoints.
   - Managed complete static IP assignments for surveillance NVRs, biometric terminals, Hyper-V virtualized servers, and UniFi wireless access points.
   - Enforced subnet-level network segmentation and interface-based network isolation between administrative infrastructure (`eth2-Admin`) and general campus/residential traffic (`eth3-Campus`).

---

## IP Address Management (IPAM) Architecture

### Subnet Allocation Matrix

| Segment Name | Interface / Scope | Network CIDR | Gateway IP | DHCP Pool Range | Assignment Type |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **WAN - Primary ISP** | `ether2-WAN1` | `203.0.113.0/29` | `203.0.113.1` | N/A | Static Dedicated Public (RFC 5737) |
| **WAN - Secondary ISP** | `ether1-WAN2`| `192.168.1.0/24` | `192.168.1.1` | Dynamic | Dynamic Upstream DHCP |
| **Inter-Router Transit**| `bridge1` | `192.168.120.0/23` | `192.168.120.1` | `.120.2 - .121.254` | Chained Pool (Primary) |
| **Transit Expansion 1** | `bridge1` | `192.168.122.0/23` | `192.168.122.1` | `.122.2 - .123.254` | Chained Pool (Next 1) |
| **Transit Expansion 2** | `bridge1` | `192.168.124.0/23` | `192.168.124.1` | `.124.2 - .125.254` | Chained Pool (Next 2) |
| **Remote Access VPN** | PPP Dynamic | `192.168.99.0/24` | `192.168.99.1` | `.99.10 - .99.30` | L2TP/IPsec & OpenVPN |
| **Headquarters & Admin**| `eth2-Admin` | `172.16.0.0/24` | `172.16.0.1` | `.0.20 - .0.254` | Static Lease & DHCP |
| **Academic & Dorms L1** | `eth3-Campus` | `172.16.2.0/23` | `172.16.2.1` | `.2.10 - .3.254` | Hotspot + Captive Portal |
| **Academic & Dorms L2** | `eth3-Campus` | `172.16.4.0/23` | `172.16.4.1` | `.4.10 - .5.254` | Chained Hotspot Pool |
| **Campus Expansion** | `eth3-Campus` | `172.16.6.0/23` | `172.16.6.1` | `.6.10 - .7.254` | Standby Chained Pool |

---

## Critical Infrastructure Static Mapping (Sanitized Examples)

| Static IP | Hardware MAC (Redacted) | Device Category | Functional Description / Mapping |
| :--- | :--- | :--- | :--- |
| `172.16.0.1` | `[REDACTED_MAC]` | Core Router | Default Gateway Core RB450Gx4 |
| `172.16.0.52` | `[REDACTED_MAC]` | Virtual Server | Campus Portal VM (`portal.campus.internal`) |
| `172.16.0.76` | `[REDACTED_MAC]` | Wireless AP | UniFi High-Density AP - Admin Block Floor 1 |
| `172.16.0.125`| `[REDACTED_MAC]` | Bare-Metal Server | Database & Campus ERP Server |
| `172.16.0.170`| `[REDACTED_MAC]` | Virtual Server | Campus LMS Application VM |
| `172.16.0.235`| `[REDACTED_MAC]` | Virtual Server | Digital Library Repository (`library.campus.internal`) |
| `172.16.0.45` | `[REDACTED_MAC]` | Biometric Terminal| Primary Access Gate Biometric Fingerprint (Bypassed) |
| `172.16.0.78` | `[REDACTED_MAC]` | Surveillance | Main Cafeteria High-Res IP Dome Camera |
| `172.16.0.139`| `[REDACTED_MAC]` | Biometric Terminal| Optical AI Facial Recognition Terminal 01 |
| `172.16.2.13` | `[REDACTED_MAC]` | Wireless AP | UniFi AP - Student Center & Academic Lobby |
| `172.16.2.35` | `[REDACTED_MAC]` | Network Peripheral| Department Network Multi-Function Printer (MFP) |
| `172.16.2.221`| `[REDACTED_MAC]` | Surveillance | Academic Corridor IP Camera Node (Bypassed) |
| `172.16.3.252`| `[REDACTED_MAC]` | Surveillance | Hikvision 32-Channel Central NVR Unit |

---

## Engineering Implementation Details

### 1. Dual-WAN Failover & Recursive Routing Configuration (Edge)
```routeros
# Primary default route (ISP-1) with gateway ping monitoring;
# Secondary fallback route (ISP-2) validates upstream reachability recursively via 8.8.8.8
/ip route
add check-gateway=ping distance=1 dst-address=0.0.0.0/0 gateway=203.0.113.1
add dst-address=8.8.8.8/32 gateway=192.168.1.1 scope=10
add check-gateway=ping distance=2 dst-address=0.0.0.0/0 gateway=8.8.8.8 scope=11
```

### 2. Edge Firewall Hardening & Open Resolver Drop Policy
```routeros
/ip firewall filter
# Drop non-internal DNS amplification attempts on both uplinks
add action=drop chain=input comment="Drop External DNS WAN-Primary (UDP)" dst-port=53 in-interface=ether2-WAN1 protocol=udp
add action=drop chain=input comment="Drop External DNS WAN-Primary (TCP)" dst-port=53 in-interface=ether2-WAN1 protocol=tcp
add action=drop chain=input comment="Drop External DNS WAN-Backup (UDP)" dst-port=53 in-interface=ether1-WAN2 protocol=udp
add action=drop chain=input comment="Drop External DNS WAN-Backup (TCP)" dst-port=53 in-interface=ether1-WAN2 protocol=tcp

# State-aware boundary filtering
add action=accept chain=input connection-state=established,related,untracked comment="Allow State-Aware Input"
add action=drop chain=input connection-state=invalid comment="Drop Invalid Input States"
add action=accept chain=input protocol=icmp comment="Allow Diagnostic ICMP"
add action=accept chain=input dst-port=1194 protocol=tcp comment="Allow Ingress OpenVPN"
add action=accept chain=input dst-port=500,1701,4500 protocol=udp comment="Allow Ingress L2TP/IPsec"
add action=accept chain=input in-interface=bridge1 comment="Allow Internal Subnet Management"
add action=drop chain=input comment="Drop All Other Ingress"

# Forward Chain Protection
add action=accept chain=forward connection-state=established,related,untracked comment="Allow Active Flows"
add action=drop chain=forward connection-state=invalid comment="Drop Invalid Forwarding"
```

### 3. Enforced Transparent DNS Hijacking (Core)
```routeros
/ip firewall nat
add action=dst-nat chain=dstnat comment="Redirect UDP 53 to FamilyShield Primary" \
    dst-port=53 protocol=udp src-address-list=lokal to-addresses=208.67.222.123 to-ports=53
add action=dst-nat chain=dstnat comment="Redirect UDP 53 to FamilyShield Secondary" \
    dst-port=53 protocol=udp src-address-list=lokal to-addresses=208.67.220.123 to-ports=53
```

---

## Operational Verification & Disaster Recovery Drills

### Dual-WAN Failover Drill Results

| Test Scenario / Metric | Observed Behavior / Result |
| :--- | :--- |
| **Primary ISP Normal** | Egress traffic routed via primary ISP gateway (`ether2-WAN1`). |
| **Primary ISP Disconnected** | Automatic failover to secondary ISP gateway (`ether1-WAN2`). |
| **Recovery Time** | Approximately 12 seconds (measured via continuous ICMP ping and RouterOS recursive route table inspection). |
| **Primary ISP Restored** | Automatic failback to primary ISP gateway (`ether2-WAN1`). |

> **Note:** Internal LAN-to-LAN routing across campus and administrative subnets remained uninterrupted throughout the failover and failback drill.

### Additional Operational Checks

- [x] **Redundant Uplink Black-Hole Drill:** Simulated optical signal failure on Primary Interface `ether2-WAN1`. Verified automated failover with approximately 12-second recovery time as routing tables transitioned egress traffic to the Secondary ISP while internal LAN-to-LAN core routing remained unaffected.
- [x] **External Port Scan Verification:** Executed external `nmap -sS -sU -PN` scan across the sanitized public WAN interface (`203.0.113.2`). Confirmed ports `53 (DNS)`, `80 (HTTP)`, `8291 (WinBox)`, and `22 (SSH)` returned `filtered/closed` from untrusted networks.
- [x] **Captive Portal Bypass Validation:** Verified biometric systems, surveillance cameras, and internal servers maintained persistent connection through IP bindings without captive portal redirects.
- [x] **Remote Telemetry Access:** Validated client tunnel authentication across OpenVPN using SHA1/AES-256 ciphers with successful routing to downstream assets.

---

## Author & Project Credits

* **Maintainer / Role:** IT Support Coordinator & Systems Administrator  
* **Deployment Context:** Production Campus Environment (Educational & Residential Facility)  
* **Tech Stack:** MikroTik RouterOS, L2/L3 Switching, OpenVPN, Ubiquiti UniFi Ecosystem, Layer-7 Filtering
