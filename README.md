# 🏠 homelab

![Status](https://img.shields.io/badge/status-active-brightgreen)
![Proxmox](https://img.shields.io/badge/hypervisor-Proxmox_VE-E57000)
![Platform](https://img.shields.io/badge/platform-x86__64-blue)
![Updated](https://img.shields.io/badge/updated-Dec_2026-lightgrey)

A self-hosted homelab built on Proxmox VE, documenting hands-on learning in Linux, Docker, networking and cybersecurity. Each project targets real-world skills in network security, GRC and system administration, and every internet-facing service gets its own isolated VM.

---

## 🗺️ Project Board

| Project | Status | Where |
|---|---|---|
| Cowrie SSH Honeypot | ✅ Complete (Aug 7–21, 2026) | VM `cowrie` · [repo](https://github.com/siudrygaj/cowrie-honeypot) |
| Trusted-Core Services | 🟢 Active | VM `trusted-core` |
| Morning Dashboard | 🟡 In progress | VM `trusted-core` |
| Self-hosted game server | ⚪ Planned | Dedicated VM |

---

## ✅ Finished

### 🍯 Cowrie SSH Honeypot
A medium-interaction SSH honeypot on an isolated VM that captured and analyzed real-world attack traffic from the public internet, mapped to MITRE ATT&CK.

- 📊 **Dashboard (closed snapshot):** [honeypot.jakobsiudryga.dev](https://honeypot.jakobsiudryga.dev)
- **Stack:** Cowrie · Docker · Flask · SQLite · Gunicorn · Cloudflare Tunnel
- **Data collected:** 46,347 sessions · 30,006 login attempts · 834 unique source IPs · 10+ countries
- **Repo:** [cowrie-honeypot](https://github.com/siudrygaj/cowrie-honeypot)

---

## 🟢 Active

### 🔒 Trusted-Core Services
An isolated VM running internal self-hosted services. Access is restricted to the private Tailscale network; nothing here is exposed to the public internet.

| Service | Purpose | Status |
|---|---|---|
| Vaultwarden | Self-hosted password manager | 🟢 Active |
| Uptime Kuma | Infrastructure monitoring | 🟢 Active |
| Portainer | Docker management UI | ⚪ Planned |

---

## 🟡 In Progress

### 🌅 Morning Dashboard
A self-hosted personal dashboard that pulls a day's essentials into one page: calendar, weather, assignments due, tasks and reminders, important email, news, markets and sports.

- **Access:** private, from any device through Tailscale; nothing is opened to the public internet
- **Security design:** all third-party API keys stay server-side and never reach the browser
- **Goal:** practice secure API integration, secrets handling and front-end design on infrastructure I run myself

---

## 🏗️ Infrastructure

| Component | Details |
|---|---|
| Hypervisor | Proxmox VE 9.2.5 |
| Guests | Gateway LXC · cowrie VM · trusted-core VM |
| Networking | SDN zones, VM-level firewall, default-deny policy |
| VM Isolation | Verified: cowrie cannot reach trusted-core |
| Private Access | Tailscale mesh; the gateway LXC acts as subnet router for remote access |
| Access Policy | Member-only Tailscale grants; tagged servers cannot initiate connections |
| Public Exposure | Cloudflare Zero Trust Tunnel only (no exposed origin IP) |
| Domain | jakobsiudryga.dev |
| Monitoring | Uptime Kuma |

---

## 🔐 Security Design

- **Isolation by exposure:** internet-facing services get a dedicated VM; internal-only services share trusted-core
- **Default-deny firewall:** inbound REJECT on all VMs, explicit allows only
- **Zero Trust networking:** public pages go through Cloudflare Tunnel; private services are Tailscale-only
- **Least privilege:** services run as non-root users; tailnet access is granted per member, not allow-all
- **Production web serving:** Gunicorn instead of the Flask dev server, no `/console` code execution
- **Clean shutdowns:** finished projects are fully decommissioned (containers, cron jobs, port forwards), not left running

---

## 🖥️ Hardware

| Component | Specs |
|---|---|
| Host | Dell OptiPlex 7050 Micro |
| CPU | Intel Core i7-7700T |
| RAM | 16 GB |
| Storage | 256 GB |
| Kernel | Linux 7.0.14 |

---

## 📚 Goals

Building practical, demonstrable skills in:

- Network segmentation and firewall architecture
- Threat detection and log analysis
- Secure self-hosted deployment and service hardening
- Secrets management and secure API integration
- Cyber risk documentation and MITRE ATT&CK mapping

---

*Jakob Siudryga · Cybersecurity Student · Sacred Heart University · Also see: [change-audit-api](https://github.com/siudrygaj/change-audit-api) (Azure ITGC change-audit API)*
