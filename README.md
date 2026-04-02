# Homelab Infrastructure

![Proxmox](https://img.shields.io/badge/Proxmox-VE-E57000?style=for-the-badge&logo=proxmox&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-Containerized-2496ED?style=for-the-badge&logo=docker&logoColor=white)
![Portainer](https://img.shields.io/badge/Portainer-Container%20Management-13BEF9?style=for-the-badge&logo=portainer&logoColor=white)
![Cloudflare Tunnel](https://img.shields.io/badge/Cloudflare-Tunnel-F38020?style=for-the-badge&logo=cloudflare&logoColor=white)
![OpenVPN](https://img.shields.io/badge/OpenVPN-PIA-EA7E20?style=for-the-badge&logo=openvpn&logoColor=white)
![Jellyfin](https://img.shields.io/badge/Jellyfin-Media%20Server-00A4DC?style=for-the-badge&logo=jellyfin&logoColor=white)
![Sonarr](https://img.shields.io/badge/Sonarr-TV%20Automation-35C5F4?style=for-the-badge&logo=sonarr&logoColor=white)
![Radarr](https://img.shields.io/badge/Radarr-Movie%20Automation-FFCB3D?style=for-the-badge&logo=radarr&logoColor=black)
![Lidarr](https://img.shields.io/badge/Lidarr-Music%20Automation-7AB800?style=for-the-badge&logo=lidarr&logoColor=white)
![Prowlarr](https://img.shields.io/badge/Prowlarr-Indexer%20Manager-DA3B8A?style=for-the-badge)
![qBittorrent](https://img.shields.io/badge/qBittorrent-Downloader-2F67BA?style=for-the-badge&logo=qbittorrent&logoColor=white)
![FlareSolverr](https://img.shields.io/badge/FlareSolverr-Cloudflare%20Bypass-orange?style=for-the-badge)
![Wizarr](https://img.shields.io/badge/Wizarr-User%20Invites-purple?style=for-the-badge)
![Huntarr](https://img.shields.io/badge/Huntarr-Media%20Hunter-red?style=for-the-badge)
![Cleanuparr](https://img.shields.io/badge/Cleanuparr-Media%20Cleanup-green?style=for-the-badge)
![Tracearr](https://img.shields.io/badge/Tracearr-Media%20Tracking-blue?style=for-the-badge)
![Fladder](https://img.shields.io/badge/Fladder-Jellyfin%20Frontend-00A4DC?style=for-the-badge)
![Ollama](https://img.shields.io/badge/Ollama-Local%20LLMs-black?style=for-the-badge)
![LM Studio](https://img.shields.io/badge/LM%20Studio-AI%20Inference-5C2D91?style=for-the-badge)
![MongoDB](https://img.shields.io/badge/MongoDB-Database-47A248?style=for-the-badge&logo=mongodb&logoColor=white)

My homelab is designed to simulate **enterprise-style infrastructure** for experimentation, development, and service hosting. It supports virtualization, container orchestration, media automation, AI workloads, and game hosting.

The environment includes **redundancy, UPS protection, containerized services, and multiple compute nodes**.

---

# Power & Redundancy

| Hardware                    | Description                 |
| --------------------------- | --------------------------- |
| 2x CyberPower OR1500LCDRT2U | 1500VA / 900W rackmount UPS |

These provide:

* power loss protection
* safe shutdown capability
* infrastructure stability during outages

---

# Compute Infrastructure

## HP ProLiant DL380p G8 (Primary Virtualization Node)

| Component | Specification         |
| --------- | --------------------- |
| CPU       | 2x Xeon E5-2690 v2    |
| Cores     | 20 Cores / 40 Threads |
| RAM       | 160GB DDR3            |
| Storage   | 8x 2TB 15K SAS        |

Primary **Proxmox virtualization host**.

---

### Containers (HP ProLiant DL380p G8)

| ID      | Service     | Purpose                         | CPU | RAM   | Storage |
| ------- | ----------- | ------------------------------- | --- | ----- | ------- |
| LXC 100 | Termix      | Remote SSH and file management  | 4   | 4GB   | 10GB    |
| LXC 101 | Cloudflared | Tunnel for external access      | 1   | 512MB | 2GB     |
| LXC 102 | MongoDB     | Database                        | 4   | 8GB   | 100GB   |
| LXC 103 | Docker      | Portainer & Docker-compose host | 16  | 32GB  | 132GB   |

### Virtual Machines (HP ProLiant DL380p G8)

| ID     | OS / Role  | CPU | RAM   | Storage |                    |
| ------ | ---------- | --- | ----- | ------- | ------------------ |
| VM 104 | Windows 11 | 12  | 8GB   | 128GB   | Sandbox / testing  |
| VM 900 | Pelican    | 40  | 144GB | 2TB     | Game servers       |
| VM 901 | AMP        | 40  | 125GB | 1TB     | Bots & web hosting |

### HP ProLiant DL360p G7

* Mirrored of DL380p G8 for redundancy/failover

---

# Desktop Towers

| System              | CPU           | RAM       | Storage                                  | GPU                   | Role                                                         |
| ------------------- | ------------- | --------- | ---------------------------------------- | --------------------- | ------------------------------------------------------------ |
| i7-4790 Tower       | i7-4790       | 32GB DDR3 | 8TB HDD                                  | 2x RTX 2080 Ti        | Ubuntu Server – NDI / OBS streaming                          |
| Ryzen 5 5600 Tower  | Ryzen 5 5600  | 64GB DDR4 | 2x 8TB HDD + 256GB SSD                   | 2x RTX 3090 Ti SLI    | Windows Server – LM Studio & Ollama                          |
| Ryzen 9 5900x Tower | Ryzen 9 5900x | 80GB DDR4 | 8TB HDD + 256GB SSD + 1TB SSD + 1TB NVMe | RX 9060 XT + RTX 3060 | Windows 11 Pro – Normal tasks, gaming, video editing, coding |

---

# Docker-Compose Services

The DL380p G8 LXC 103 host runs **Portainer & Docker-compose** with the following service categories:

### VPN Gateway

* **Service:** Gluetun (PIA via OpenVPN)
* **Purpose:** Routes selected services through VPN
* **Key Features:** Network isolation, port forwarding, protected outbound traffic

### TUNNELED Services

* **qBittorrent, Prowlarr, Wizarr, Fladder, Huntarr, Cleanuparr**
* All run **behind Gluetun VPN** for privacy

### Local Network Services

* **Jellyfin:** Media server with multiple library mounts
* **Sonarr, Radarr, Lidarr:** Media automation (TV/Movies/Music)
* **Tracearr:** Monitors media-related events
* **Flaresolverr:** Handles browser-based requests (CAPTCHA solving)

### Notes

* Most containers are configured with **persistent volumes** under `./data/config/`
* Containers using Gluetun share the same network stack to route traffic through the VPN
* Services like Jellyfin, Sonarr, Radarr, and Lidarr are exposed on local network ports

---

# Key Infrastructure Design Notes

* Redundant compute nodes (HP Proliants + multiple desktops)
* High-availability virtualization with **Proxmox LXC/VMs**
* GPU compute for AI and gaming workloads
* Media automation fully containerized
* VPN-protected external access
* Segregated services by purpose (game hosting, web hosting, media, VPN)

---
