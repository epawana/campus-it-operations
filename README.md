# Campus IT Infrastructure & Operations Portfolio

A comprehensive operational record and technical case studies managing campus-wide IT systems, network infrastructure, and security surveillance at Bintang Pelajar Islamic Boarding School.

---

## 📌 Overview

This repository documents production-grade implementations, troubleshooting reports, and infrastructure architecture designs executed across campus environments and cloud labs. It demonstrates hands-on competencies in network administration, cloud security, server virtualization, reverse proxy implementations, and enterprise CCTV infrastructure.

---

## 🛠️ Core Tech Stack & Scope

- **Networking & Routing:** MikroTik RouterOS, Ubiquiti UniFi, Multi-WAN Failover, VLAN segmentation.
- **Cloud & Zero-Trust Security:** Amazon Web Services (AWS VPC, EC2, Security Groups), WireGuard Split-Tunnel VPN, SSH Agent Forwarding, FinOps cost governance.
- **Systems & Virtualization:** Proxmox VE, Windows Server Hyper-V, Linux (Ubuntu/Debian), Reverse Proxy & SSL integration, GitHub Actions Self-Hosted Runner (`rsync` deployment workflows).
- **Endpoint & Remote Operations:** MeshCentral (LXC), NetSupport School, unattended remote administration, centralized lab proctoring.
- **Surveillance & IoT/Biometrics:** Dahua WizSense Ecosystem (98+ channels, SmartPSS Lite), Solution X100-C Biometric Hardware integration.
- **Infrastructure Operations:** End-to-end troubleshooting, maintenance SOPs, and service uptime continuity.

---

## 📂 Technical Case Studies

| Document | Focus Area | Key Highlights |
| :--- | :--- | :--- |
| [Enterprise Campus Network Infrastructure](https://github.com/epawana/campus-it-operations/blob/main/docs/enterprise_campus_network_infrastructure_case_study.md) | Network Engineering | WAN configuration, multi-ISP balancing/failover, and campus-wide routing. |
| [AWS Zero-Trust VPC & Split-Tunnel WireGuard VPN](https://github.com/epawana/campus-it-operations/blob/main/docs/aws_zero_trust_vpc_split_tunnel_vpn_architecture.md) | Cloud & Network Security | Public/private VPC subnet isolation, Security Group chaining, SSH Agent Forwarding (`ssh -A`), and split-tunnel WireGuard VPN (`UDP 51820`). |
| [Cross-Platform OpenVPN Legacy Cipher & Split Tunneling](https://github.com/epawana/campus-it-operations/blob/main/docs/openvpn_legacy_cipher_split_tunneling_case_study.md) | Network Security & Linux | Resolving OpenSSL 3.0 SHA1/CBC handshake resets from RouterOS v6 servers and configuring client-side split tunneling. |
| [Proxmox VE Implementation Guide](https://github.com/epawana/campus-it-operations/blob/main/docs/proxmox_ve_implementation_guide.md) | Virtualization Engineering | Hypervisor deployment, physical disk passthrough for Windows 11, and VirtIO hardware paravirtualization. |
| [Hyper-V Virtualization & Workload Consolidation](https://github.com/epawana/campus-it-operations/blob/main/docs/hyper_v_server_virtualization_guide.md) | Virtualization & Systems | Hyper-V role configuration, virtual switch (vSwitch) isolation, Generation 2 UEFI provisioning, and VHDX disk optimization. |
| [Meshcentral LXC Deployment Guide](https://github.com/epawana/campus-it-operations/blob/main/docs/meshcentral_lxc_deployment_guide.md) | Endpoint & Remote Ops | LXC deployment, node runtime automation with systemd, secure agent rollouts, and device group policies. |
| [NetSupport School Lab Management & Proctoring](https://github.com/epawana/campus-it-operations/blob/main/docs/netsupport_school_implementation_training_guide.md) | Client Systems & Proctoring | Multi-client lab orchestration, live screen monitoring, and restricted testing environment lockdown. |
| [Multi-Tier Architecture & Reverse Proxy](https://github.com/epawana/campus-it-operations/blob/main/docs/multi_tier_network_architecture_reverse_proxy_case_study.md) | Systems & Web Ops | Exposing and pointing internal VMs to public domain via secure reverse proxy. |
| [Nginx Reverse Proxy Non-Standard Port Redirect](https://github.com/epawana/campus-it-operations/blob/main/docs/nginx_reverse_proxy_non_standard_port_redirect_case_study.md) | Systems & Web Ops | Resolving HTTP 404 redirect loops on non-standard proxy ports via `$http_host` header preservation and `proxy_redirect` rules. |
| [Provisioning Chrooted FTP Access in Virtualmin/ProFTPD](https://github.com/epawana/campus-it-operations/blob/main/docs/virtualmin_chrooted_ftp_case_study.md) | Systems & Web Ops | Configuring scoped subdirectory deployment access with UID/GID preservation, `/etc/shells` validation, and ProFTPD `DefaultRoot ~` chroot isolation. |
| [Automated Web Deployment Lab (GitHub Actions & Ubuntu VM)](https://github.com/epawana/campus-it-operations/blob/main/docs/github-actions-self-hosted-runner-lab.md) | Systems & Web Ops | Outbound polling via systemd self-hosted runner on Proxmox Ubuntu VM, `rsync --delete` sync with `.env` exclusions, and resolving exit code 127 dependency errors. |
| [Dahua WizSense Troubleshooting Report](https://github.com/epawana/campus-it-operations/blob/main/docs/troubleshooting_report_dahua_wizsense_offline_smartpss.md) | Surveillance Systems | Resolving camera offline incidents, bandwidth analysis, and SmartPSS Lite integration. |
| [Solution X100-C Biometric Attendance Integration](https://github.com/epawana/campus-it-operations/blob/main/docs/solution_x100_c_integration_guide.md) | Hardware & Systems Integration | Static TCP/IP provisioning, automated log harvesting, socket troubleshooting (port 4370), and failover USB recovery. |
| [Containerized Unifi Network Controller On Legacy Hardware](https://github.com/epawana/campus-it-operations/blob/main/docs/case_study_containerized_unifi_network_controller_on_legacy_hardware.md) | Virtualization & Systems | Workload Decoupling & OS Isolation, Layer-2 Network Integration via Host Networking, Hardware-Aware Container Architecture, Database RBAC & State Persistence, Lifecycle & Handover Readiness |

---

## 👨‍💻 Maintainer
**Ega Pawana**  
*IT Support Coordinator & Systems Administrator*  
- LinkedIn: [My Profile](https://www.linkedin.com/in/ega-pawana-31908b41/)
- GitHub: [@epawana](https://github.com/epawana)
