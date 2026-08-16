<div align="center">
  <img src="https://media.giphy.com/media/qgQUggAC3Pfv687qPC/giphy.gif" width="120">

  <h1>Robert Carvalho</h1>

  <a href="https://github.com/robcarv">
    <img src="https://readme-typing-svg.demolab.com?font=Fira+Code&weight=500&size=18&pause=1000&color=1DB954&center=true&vCenter=true&width=600&lines=QA+Automation+Engineer+%40+IBM;Homelab+%7C+Infrastructure+%7C+Automation;Python+%7C+Playwright+%7C+Docker;TrueNAS+%2B+Proxmox+VE+%2B+3+VMs;30%2B+Services+Monitored+24%2F7;AI+Agent+Automation+%7C+Cron+Pipelines" alt="Typing SVG">
  </a>

  <br>
  <br>

  <a href="https://robcarv.github.io">
    <img src="https://img.shields.io/badge/Portfolio-robcarv.github.io-1DB954?style=for-the-badge&logo=githubpages&logoColor=white" alt="Portfolio">
  </a>
  <a href="https://linkedin.com/in/rac-carvalho">
    <img src="https://img.shields.io/badge/LinkedIn-rac--carvalho-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn">
  </a>
  <a href="https://instagram.com/chch_changes">
    <img src="https://img.shields.io/badge/Instagram-chch__changes-E4405F?style=for-the-badge&logo=instagram&logoColor=white" alt="Instagram">
  </a>
  <a href="https://github.com/robcarv">
    <img src="https://img.shields.io/badge/GitHub-robcarv-181717?style=for-the-badge&logo=github&logoColor=white" alt="GitHub">
  </a>
</div>

---

## 🏠 Homelab Infrastructure

**TrueNAS SCALE + Proxmox VE** — 30+ Docker containers monitored 24/7 via Netdata

| Node | Specs | Services |
|------|-------|----------|
| 🟣 **TrueNAS** | SCALE · NVMe pool | Media pipeline (qBittorrent, Radarr, Sonarr, Lidarr, Prowlarr, Bazarr, Jellyfin, Plex), SMB/NFS shares, Netdata parent |
| 🟢 **Proxmox VE** | Ryzen 7 · 27GB RAM | Hypervisor hosting 3 VMs + Netdata nativo (cgroups de todas as VMs) |
| 🟢 **VM100 services** | 4-core · 8GB | Hermes Agent, NewsBot, Gallery Downloader, Nginx Proxy Manager, Dashy, Wallos, PoliticoSaaS, CVE monitor (Grafana/Prometheus), Portainer |
| 🟢 **VM200 security** | 2-core · 2GB | Watchtower, Portainer Agent |
| 🟢 **VM400 radio** | 4-core · 4GB | AzuraCast (Dublin Calling), DuckDNS |

**Dashboards & Monitoring (Netdata):**

| Dashboard | Access |
|-----------|--------|
| [Portfolio](https://robcarv.github.io) | Live health: CPU, RAM, containers, radio — via Netdata (5 nodes) |
| [Homelab Dashboard](https://robcarv.github.io/homelab.html) | Full metrics: TrueNAS, Proxmox, VMs — gauges + architecture |
| [Grafana](https://robcarv.github.io/homelab.html) | CVE monitoring + homelab overview (local network) |
| Dashy | `VM100:8200` (local network) |

---

## 📻 Dublin Calling Radio

> Irish independent radio station — 24/7 streaming from VM400 (AzuraCast)

<p align="center">
  <a href="https://dublincalling.duckdns.org/public/dublincalling">
    <img src="https://img.shields.io/badge/Listen_Live-Dublin_Calling-1DB954?style=for-the-badge&logo=musicbrainz&logoColor=white" alt="Listen Live">
  </a>
  &nbsp;
  <a href="https://t.me/Siteschanges_bot">
    <img src="https://img.shields.io/badge/Request_Song-@Siteschanges__bot-26A5E4?style=for-the-badge&logo=telegram&logoColor=white" alt="Request Song">
  </a>
</p>

**Source code:** [azura-cast-customizations](https://github.com/robcarv/azura-cast-customizations) — Glassmorphism theme for the public page

---

## 🚀 Active Projects

| Project | Stack | Description |
|---------|-------|-------------|
| [robcarv.github.io](https://github.com/robcarv/robcarv.github.io) ![HTML](https://img.shields.io/badge/HTML-E34F26?style=flat&logo=html5&logoColor=white) | HTML · CSS · JS | Portfolio with live homelab health (Netdata), radio player, news feed with per-article audio |
| [news_colletector](https://github.com/robcarv/news_colletector) ![Python](https://img.shields.io/badge/Python-3776AB?style=flat&logo=python&logoColor=white) | Python · RSS · TTS | RSS collector — 40+ feeds, Edge-TTS PT/EN audio, Telegram delivery, portfolio sync |
| [dashy-homelab](https://github.com/robcarv/dashy-homelab) ![YAML](https://img.shields.io/badge/YAML-CB171E?style=flat&logo=yaml&logoColor=white) | YAML · Docker | Dashy dashboard config — services, dark theme |
| [azura-cast-customizations](https://github.com/robcarv/azura-cast-customizations) ![JS](https://img.shields.io/badge/JS-F7DF1E?style=flat&logo=javascript&logoColor=black) | CSS · JS | AzuraCast public page theme — glassmorphism, custom player, dark mode |
| [gallery-downloader](https://github.com/robcarv) *(private)* | Go · React · Redis | Media downloader — Go/Gin backend, React frontend, PostgreSQL+Redis queue |

---

## ⚡ Automations & Cron Jobs

> Automated pipelines running via Hermes Agent on VM100, keeping everything in sync

| Pipeline | Schedule | What it does |
|----------|----------|--------------|
| 🩺 **Health Monitor** | Every 60min | Collects CPU, RAM, load, disk, containers from 5 nodes (TrueNAS, Proxmox, 3 VMs) via Netdata API |
| 📊 **Portfolio Push** | Every 60min | Generates `health.json` + injects audio URLs, pushes to GitHub Pages |
| 📰 **News Sync** | Every 30min | Syncs latest RSS news + MP3s from NewsBot to portfolio |
| 🗞️ **NewsBot** | Every 6h | 40+ RSS feeds → dedup → Edge-TTS audio per article → Telegram + radio |
| 💾 **Backup Pipeline** | Daily | Proxmox VM backups (zstd) + git syncs |
| 🔒 **CVE Scanner** | Every 6h | Trivy vulnerability scan on containers (VM100) |

---

## 🛠️ Tech Stack

| Category | Technologies |
|----------|-------------|
| **Languages** | Python, Java, JavaScript, SQL, Bash |
| **Testing** | Playwright, Selenium, JUnit, Rest Assured, Locust, K6 |
| **CI/CD** | Jenkins, GitHub Actions, Git |
| **Infrastructure** | Docker, Docker Compose, Proxmox VE, TrueNAS Scale, Nginx |
| **Monitoring** | Netdata, Grafana, Prometheus, Uptime Kuma |
| **AI & Automation** | Hermes Agent (CLI AI), Cron Jobs, RSS Pipelines |
| **Media** | AzuraCast, Jellyfin, Plex, qBittorrent |

---

## 📚 Learning & Legacy

| Repository | Description |
|-----------|-------------|
| [Ansible-3-layers](https://github.com/robcarv/Ansible-3-layers) | Ansible automation — 3-layer architecture |
| [jenkins-todo-list](https://github.com/robcarv/jenkins-todo-list) | Django todo list with Jenkins CI/CD pipeline |
| [Data_science_alura](https://github.com/robcarv/Data_science_alura) | Data Science coursework (Alura) |
| [basicstuff](https://github.com/robcarv/basicstuff) | Basic programming exercises |
| [beginner-project](https://github.com/robcarv/beginner-project) | Beginner Python projects |
| [2021](https://github.com/robcarv/2021) | Early projects archive |

---

<div align="center">

  <img src="https://komarev.com/ghpvc/?username=robcarv&color=1DB954&style=flat-square" alt="Profile views">

  <br>
  <br>

  <a href="https://github.com/robcarv">
    <img src="https://github-readme-stats.vercel.app/api?username=robcarv&show_icons=true&theme=dracula&hide_border=true&count_private=true&hide_title=true" alt="GitHub Stats" width="48%">
  </a>
  <a href="https://github.com/robcarv">
    <img src="https://github-readme-stats.vercel.app/api/top-langs/?username=robcarv&layout=compact&theme=dracula&hide_border=true&hide_title=true" alt="Top Languages" width="42%">
  </a>

  <br>
  <br>

  <sub>Built with ☘️ in Dublin, running on TrueNAS + Proxmox</sub>

</div>
