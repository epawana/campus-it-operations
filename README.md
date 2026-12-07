# Campus IT Infrastructure & Operations Portfolio

A comprehensive operational record and technical case studies managing campus-wide IT systems, network infrastructure, and security surveillance at Bintang Pelajar Islamic Boarding School.

---

## 📌 Overview

This repository documents operational implementations, incident troubleshooting reports, and infrastructure runbooks from a production campus environment alongside self-directed home lab and cloud practice. It covers hands-on administration in routing and switching, cloud networking, server virtualization, reverse proxy troubleshooting, endpoint management, and campus CCTV surveillance systems.

---

## 🛠️ Core Tech Stack & Scope

- **Production Campus Networking:** MikroTik RouterOS, Ubiquiti UniFi, Dual-ISP Automated Failover (~12-second recovery time), subnet-level network segmentation, and interface-based network isolation.
- **Systems & Virtualization:** Proxmox VE, Windows Server Hyper-V, Linux (Ubuntu/Debian), Nginx reverse proxy and TLS termination, Virtualmin/ProFTPD administration.
- **Endpoint & Remote Operations:** MeshCentral (LXC), NetSupport School, unattended remote administration, and computer lab proctoring.
- **Surveillance & Biometrics:** Dahua WizSense CCTV (98+ channels, SmartPSS Lite) and Solution X100-C biometric attendance integration.
- **Home Lab & Self-Directed Cloud Practice:** Amazon Web Services (AWS VPC, EC2, Security Groups, AWS Budgets cost monitoring and threshold alerting), WireGuard Split-Tunnel VPN, SSH Agent Forwarding, and GitHub Actions Self-Hosted Runner (`rsync` deployment workflows).
- **Infrastructure Operations:** End-to-end L2/L3 troubleshooting, maintenance SOPs, and service continuity.

---

## 📂 Technical Documentation

### 🏢 Production Infrastructure (Campus Operations at BPIBS)

| Document | Focus Area | Key Highlights |
| :--- | :--- | :--- |
| [Dual-Tier Campus Network Infrastructure](https://github.com/epawana/campus-it-operations/blob/main/docs/enterprise_campus_network_infrastructure_case_study.md) | Network Administration | Dual-WAN recursive routing with automated failover (~12-second recovery), edge firewall hardening, and campus-wide subnet segmentation. |
| [Cross-Platform OpenVPN Legacy Cipher & Split Tunneling](https://github.com/epawana/campus-it-operations/blob/main/docs/openvpn_legacy_cipher_split_tunneling_case_study.md) | Network Security & Linux | Resolving OpenSSL 3.0 SHA1/CBC handshake resets from RouterOS v6 servers and configuring client-side split tunneling. |
| [Proxmox VE Implementation Guide](https://github.com/epawana/campus-it-operations/blob/main/docs/proxmox_ve_implementation_guide.md) | Virtualization | Hypervisor deployment, physical disk passthrough for Windows 11, and VirtIO paravirtualization. |
| [Hyper-V Virtualization & Workload Consolidation](https://github.com/epawana/campus-it-operations/blob/main/docs/hyper_v_server_virtualization_guide.md) | Virtualization & Systems | Hyper-V role configuration, virtual switch (vSwitch) isolation, Generation 2 UEFI provisioning, and VHDX disk optimization. |
| [Containerized UniFi Network Controller on Legacy Hardware](https://github.com/epawana/campus-it-operations/blob/main/docs/case_study_containerized_unifi_network_controller_on_legacy_hardware.md) | Virtualization & Systems | Docker Compose migration on Westmere-EP hardware (MongoDB 4.4 non-AVX pinning), L2 host networking, MongoDB RBAC, and `.unf` state restoration. |
| [MeshCentral LXC Deployment Guide](https://github.com/epawana/campus-it-operations/blob/main/docs/meshcentral_lxc_deployment_guide.md) | Endpoint & Remote Ops | Unprivileged LXC deployment, Node.js systemd service automation, agent rollouts, and device group policies. |
| [NetSupport School Lab Management & Proctoring](https://github.com/epawana/campus-it-operations/blob/main/docs/netsupport_school_implementation_training_guide.md) | Client Systems & Proctoring | Multi-client lab orchestration, live screen monitoring, restricted testing lockdown, and staff onboarding. |
| [Multi-Tier Architecture & Reverse Proxy](https://github.com/epawana/campus-it-operations/blob/main/docs/multi_tier_network_architecture_reverse_proxy_case_study.md) | Systems & Web Ops | Exposing an internal REST API through a cloud Nginx reverse proxy, multi-tier MikroTik NAT, symmetric SNAT, and Let's Encrypt TLS termination. |
| [Nginx Reverse Proxy Non-Standard Port Redirect](https://github.com/epawana/campus-it-operations/blob/main/docs/nginx_reverse_proxy_non_standard_port_redirect_case_study.md) | Systems & Web Ops | Resolving HTTP 404 redirect loops on non-standard proxy ports via `$http_host` header preservation and `proxy_redirect` rules. |
| [Provisioning Chrooted FTP Access in Virtualmin/ProFTPD](https://github.com/epawana/campus-it-operations/blob/main/docs/virtualmin_chrooted_ftp_case_study.md) | Systems & Web Ops | Scoped subdirectory deployment access with UID/GID preservation, `/etc/shells` validation, and ProFTPD `DefaultRoot ~` chroot isolation. |
| [Dahua WizSense Troubleshooting Report](https://github.com/epawana/campus-it-operations/blob/main/docs/troubleshooting_report_dahua_wizsense_offline_smartpss.md) | Surveillance Systems | Resolving WizSense XVR P2P offline incidents caused by legacy client deprecation and migrating to SmartPSS Lite. |
| [Solution X100-C Biometric Attendance Integration](https://github.com/epawana/campus-it-operations/blob/main/docs/solution_x100_c_integration_guide.md) | Hardware & Systems Integration | Static TCP/IP provisioning, scheduled log harvesting, TCP port 4370 socket troubleshooting, and offline USB log recovery. |

### 🧪 Home Lab & Self-Directed Cloud Practice

| Document | Focus Area | Key Highlights |
| :--- | :--- | :--- |
| [AWS Segmented VPC & Split-Tunnel WireGuard VPN Lab](https://github.com/epawana/campus-it-operations/blob/main/docs/aws_zero_trust_vpc_split_tunnel_vpn_architecture.md) | Cloud & Network Security (Lab) | Public/private VPC subnet isolation, Security Group chaining, SSH Agent Forwarding (`ssh -A`), split-tunnel WireGuard VPN (`UDP 51820`), and AWS Budgets cost monitoring/threshold alerting. |
| [Automated Web Deployment Lab (GitHub Actions & Ubuntu VM)](https://github.com/epawana/campus-it-operations/blob/main/docs/github-actions-self-hosted-runner-lab.md) | Systems & Automation (Lab) | Outbound polling via systemd self-hosted runner on a Proxmox Ubuntu VM, `rsync --delete` sync with `.env` exclusions, and resolving exit code 127 dependency errors. |

---

## 👨‍💻 Maintainer
**Ega Pawana**  
*IT Support Coordinator & Systems Administrator*  
- LinkedIn: [My Profile](https://www.linkedin.com/in/ega-pawana-31908b41/)
- GitHub: [@epawana](https://github.com/epawana)
