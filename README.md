# 🏠 homelab

![Status](https://img.shields.io/badge/status-active-brightgreen)
![Proxmox](https://img.shields.io/badge/hypervisor-Proxmox_VE-E57000)
![Platform](https://img.shields.io/badge/platform-x86__64-blue)

A self-hosted homelab built on Proxmox VE, documenting hands-on learning in Linux, Docker, networking, and cybersecurity. Each specific project targets real-world skills within realms of network security, GRC, and system administration.


---


## 🍯 FINISHED Projects:

### Cowrie SSH Honeypot:
A medium-interaction SSH honeypot that's deployed on an isolated VM. It's job is to capture and analyze real-world attack traffic from the public internet.

- 🔴 **Live Dashboard:** [honeypot.jakobsiudryga.dev](https://honeypot.jakobsiudryga.dev)
- **Stack:** Cowrie · Docker · Flask · SQLite · Gunicorn · Cloudflare Tunnel
- **Data collected:** 46,000+ login attempts · 800+ unique source IPs · 15+ countries
- **Repo:** [cowrie-honeypot](https://github.com/siudrygaj/cowrie-honeypot)

---

### 🔒 Trusted-Core Services:
An isolated VM running internal self-hosted services, access restricted only through Tailscale - never exposed on public internet.

| Service | Purpose | Status |
|---|---|---|
| Vaultwarden | Self-hosted password manager | 🟢 Active |
| Uptime Kuma | Infrastructure monitoring | 🟢 Active (4 monitors) |
| Portainer | Docker management UI | 🟡 Coming soon |

---

## 🏗️ Infrastructure:

| Component | Details |
| ----------|---------|
| Hypervisor | Proxmox VE 9.2.5 |
| Networking | SDN zones, VM-level firewall, default-deny policy |
| VM Isolation | Verified packet loss between cowrie and trusted-core VM |
| Private Access | Private Tailscale mesh network |
| Public Exposure | Cloudflare Zero Trust Tunnel (no open inbound ports) |
| Domain | jakobsiudryga.dev |
| Monitoring | Uptime Kuma - all VMs + public dashboard |

---

## 🔐 Security Design:

- **Default-deny Firewall** - Inbound REJECT on all VMs
- **Zero Trust Networking** - Cloudflare Tunnel, no exposed origin IP
- **VM Isolation** - Cowrie cannot reach trusted-core (Verified)
- **Least Privilege** - Services run as non-root users
- **Production Web Server Gateway Interface** - Gunicorn replaces Flask dev server, no `/console` code executions

---

## 🖥️ Hardware:

| Component | Specs |
|-----------|-------|
| CPU | Intel Core i7-7700T |
| RAM | 16 GB |
| Storage | 256 GB |
| Hypervisor | Proxmox VE 9.2.5 |
| Kernel | Linux 7.0.14 |

---

## 📚 Goals:

Building practical and demonstrable skills in:

- Network segmentation and firewall architecture
- Threat detection and log analysis
- Self-hosted service deployment and hardening services implemented
- Cyber risk documentation and MITRE ATT&CK mapping

---

*Jakob Siudryga · Cybersecurity Student · Sacred Heart University*
