<div align="center">
  <img src="https://media.giphy.com/media/qgQUggAC3Pfv687qPC/giphy.gif" width="120">

  <h1>Robert Carvalho</h1>

  <a href="https://github.com/robcarv">
    <img src="https://readme-typing-svg.demolab.com?font=Fira+Code&weight=500&size=18&pause=1000&color=1DB954&center=true&vCenter=true&width=640&lines=QA+Automation+Engineer+%40+IBM;Homelab+%7C+Infrastructure+%7C+Automation;Python+%7C+Playwright+%7C+Jenkins+%7C+Docker;TrueNAS+%2B+Proxmox+VE+%2B+3+VMs+%2B+Edge+Node;Netdata+%2B+Grafana+%7C+30%2B+Containers;AI+Agent+Automation+%7C+Cron+Pipelines" alt="Typing SVG">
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

## 🟢 Live Homelab

> Badges below read `health.json` from my [portfolio](https://robcarv.github.io/homelab.html), refreshed hourly by the monitor running on the homelab itself.

<p align="center">
  <img src="https://img.shields.io/badge/dynamic/json?url=https%3A%2F%2Frobcarv.github.io%2Fhealth.json&query=%24.updated&label=metrics%20updated&color=1DB954&style=flat-square&logo=githubpages&logoColor=white" alt="Homelab metrics updated">
  <img src="https://img.shields.io/badge/dynamic/json?url=https%3A%2F%2Frobcarv.github.io%2Fhealth.json&query=%24.nodes.TrueNAS.status&label=TrueNAS&color=555&style=flat-square" alt="TrueNAS status">
  <img src="https://img.shields.io/badge/dynamic/json?url=https%3A%2F%2Frobcarv.github.io%2Fhealth.json&query=%24.nodes.Proxmox.status&label=Proxmox&color=555&style=flat-square" alt="Proxmox status">
  <img src="https://img.shields.io/badge/dynamic/json?url=https%3A%2F%2Frobcarv.github.io%2Fhealth.json&query=%24.nodes.VM100.status&label=VM100&color=555&style=flat-square" alt="VM100 status">
  <img src="https://img.shields.io/badge/dynamic/json?url=https%3A%2F%2Frobcarv.github.io%2Fhealth.json&query=%24.nodes.VM200.status&label=VM200&color=555&style=flat-square" alt="VM200 status">
  <img src="https://img.shields.io/badge/dynamic/json?url=https%3A%2F%2Frobcarv.github.io%2Fhealth.json&query=%24.nodes.VM400.status&label=VM400&color=555&style=flat-square" alt="VM400 status">
  <img src="https://img.shields.io/badge/dynamic/json?url=https%3A%2F%2Frobcarv.github.io%2Fhealth.json&query=%24.nodes.rasp4.status&label=rasp4&color=555&style=flat-square" alt="rasp4 status">
  <img src="https://img.shields.io/badge/dynamic/json?url=https%3A%2F%2Frobcarv.github.io%2Fhealth.json&query=%24.radio.now_playing.artist&label=Dublin%20Calling%20now%20playing&color=1DB954&style=flat-square&logo=musicbrainz&logoColor=white" alt="Dublin Calling now playing">
</p>

---

## 👋 About

- **QA Automation Engineer @ IBM** (Dublin, Ireland) — test automation with Python, Java and Playwright, Jenkins CI/CD across OpenShift environments and 500+ Red Hat VMs.
- **Self-hosting** a 6-node homelab — TrueNAS SCALE storage, Proxmox VE hypervisor, 3 VMs and a Raspberry Pi edge node running 30+ containers, deployed with Ansible and documented service by service.
- **Building automations** — Hermes Agent cron pipelines, Telegram bots, RSS → TTS news, AzuraCast internet radio and a live observability stack (Netdata + Prometheus/Grafana).

---

## 🏠 Homelab Infrastructure

**TrueNAS SCALE + Proxmox VE + Raspberry Pi edge** — 30+ containers, 24/7 monitoring via Netdata, alerting to Telegram

| Node | Specs | Role / Services |
|------|-------|-----------------|
| 🟣 **TrueNAS SCALE** | NVMe pool ~3.9 TB | Storage: media pipeline (qBittorrent, Radarr, Sonarr, Lidarr, Prowlarr, Bazarr, Jellyfin, Plex), SMB/NFS shares, Netdata parent |
| 🟢 **Proxmox VE 9** | Ryzen 7 8745HS · 27 GB | Hypervisor hosting 3 VMs, native Netdata (host + VM cgroups) |
| 🟢 **VM100 services** | 4 vCPU · 8 GB | Hermes Agent, NewsBot, Gallery Downloader (6 containers), Nginx Proxy Manager, ChangeDetection, WUD, Kavita, Subscription Bot, CVE report, Portainer, DuckDNS |
| 🟢 **VM200 security-utils** | 2 vCPU · 2 GB | Watchtower, Portainer Agent, Glances |
| 🟢 **VM400 radio** | 4 vCPU · 4 GB | AzuraCast (Dublin Calling) + DuckDNS |
| 🟢 **rasp4 edge** | Pi 4 · Debian 13 · 1 TB USB HDD | Dashy, Wallos, Uptime Kuma, Grafana + Prometheus (90d history), Netdata |

**Dashboards & Monitoring**

| Dashboard | Where | What |
|-----------|-------|------|
| [Portfolio](https://robcarv.github.io) | Public | Hero, live homelab health, radio player, news with per-article audio |
| [Homelab Dashboard](https://robcarv.github.io/homelab.html) | Public | Per-node gauges (CPU, RAM, disks, network) + architecture view |
| [Dublin Calling](https://dublincalling.duckdns.org/public/dublincalling) | Public | 24/7 internet radio stream |
| Netdata | LAN · TrueNAS `:19999` | Real-time metrics for all 6 nodes + Telegram alerts |
| Grafana / Prometheus | LAN · rasp4 `:3030` / `:9090` | 3 dashboards (overview, network latency, gallery queue), 90-day history |
| Dashy / Uptime Kuma | LAN | Service launcher and availability checks |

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

**Source code:** [azura-cast-customizations](https://github.com/robcarv/azura-cast-customizations) — glassmorphism theme + Telegram bot for the public page

---

## 🚀 Projects

| Project | Stack | Description |
|---------|-------|-------------|
| [robcarv.github.io](https://github.com/robcarv/robcarv.github.io) | HTML · CSS · JS | Static portfolio with live homelab health (Netdata), radio player and news feed with audio — zero dependencies, zero build step |
| [azura-cast-customizations](https://github.com/robcarv/azura-cast-customizations) | CSS · JS · Telegram Bot | AzuraCast public page theme — glassmorphism, custom player, dark mode, now-playing bot |
| [dashy-homelab](https://github.com/robcarv/dashy-homelab) | YAML · Docker | Dashy dashboard config — sections, widgets, dark theme |
| [Dashy](https://github.com/robcarv/Dashy) | YAML | Mirror of the Dashy `conf.yml` used in the homelab |

**Private / internal**

| Project | Stack | Description |
|---------|-------|-------------|
| NewsBot (`news_colletector`) | Python · RSS · Edge-TTS · Telegram | 40+ feeds → dedupe → audio per article → Telegram + portfolio sync |
| Gallery Downloader (`backup_raspberry`) | Go · Gin · React · PostgreSQL · Redis | Self-hosted media downloader, 6 containers, worker queue |
| `homelab-docs` | Markdown · Ansible | Central homelab documentation: architecture, runbooks, monitoring, plans |

---

## ⚡ Automations & Cron Jobs

> Pipelines running via Hermes Agent on VM100, keeping the homelab and the portfolio in sync

| Pipeline | Schedule | What it does |
|----------|----------|--------------|
| 🩺 **Health Monitor** | Hourly | Collects CPU, RAM, load, disks, containers from 6 nodes via Netdata API |
| 📊 **Portfolio Push** | Hourly | Publishes `health.json` and injects audio URLs, pushes to GitHub Pages |
| 📰 **News Sync** | Every 30 min | Syncs latest RSS news + MP3s from NewsBot to the portfolio |
| 📻 **Radio Sync** | Every 30 min | Now playing, 24h history and top artists from AzuraCast to the portfolio |
| 🗞️ **NewsBot** | 4×/day | 40+ RSS feeds → dedupe → Edge-TTS audio per article → Telegram + radio |
| 🔒 **CVE Scanner** | 4×/day | Trivy vulnerability scan on containers → HTML report |
| 💾 **Backups** | Daily 01:00 | Proxmox VM backups (zstd, keep 7) + git syncs |
| 🛡️ **Guardian** | Every 12 min | Auto-recovery check for services and containers |

---

## 🛠️ Tech Stack

| Category | Technologies |
|----------|-------------|
| **Languages** | Python, Java, JavaScript, Go, SQL, Bash |
| **Testing & QA** | Playwright, Selenium, JUnit, Rest Assured, Locust, K6 |
| **CI/CD & DevOps** | Jenkins, GitHub Actions, Git, Docker, Docker Compose, Ansible, OpenShift, Kafka |
| **Infrastructure** | Proxmox VE, TrueNAS SCALE, Nginx, Linux, Raspberry Pi |
| **Observability** | Netdata, Grafana, Prometheus, Uptime Kuma, blackbox exporter |
| **Data** | PostgreSQL, Redis, MySQL, MSSQL, DB2 |
| **AI & Automation** | Hermes Agent (CLI AI), cron pipelines, RSS/TTS, Telegram bots |
| **Media** | AzuraCast, Jellyfin, Plex, qBittorrent, Radarr/Sonarr/Lidarr/Prowlarr/Bazarr |

---

## 📚 Learning & Legacy

| Repository | Description |
|-----------|-------------|
| [Ansible-3-layers](https://github.com/robcarv/Ansible-3-layers) | Ansible automation — 3-layer architecture (Jinja) |
| [jenkins-todo-list](https://github.com/robcarv/jenkins-todo-list) | Django todo list with Jenkins CI/CD pipeline |
| [Data_science_alura](https://github.com/robcarv/Data_science_alura) | Data Science coursework (Alura) |
| [basicstuff](https://github.com/robcarv/basicstuff) | Basic programming exercises |
| [beginner-project](https://github.com/robcarv/beginner-project) | Beginner Python projects |
| [2021](https://github.com/robcarv/2021) | Early projects archive |

---

## 📈 GitHub

<div align="center">

  <img src="https://github-profile-summary-cards.vercel.app/api/cards/profile-details?username=robcarv&theme=dracula" alt="GitHub profile summary" width="98%">

  <br>

  <img src="https://github-readme-stats.vercel.app/api?username=robcarv&show_icons=true&theme=dracula&hide_border=true&count_private=true&hide_title=true" alt="GitHub Stats" width="48%">
  <img src="https://github-readme-stats.vercel.app/api/top-langs/?username=robcarv&layout=compact&theme=dracula&hide_border=true&hide_title=true" alt="Top Languages" width="42%">

  <br>
  <br>

  <img src="https://komarev.com/ghpvc/?username=robcarv&color=1DB954&style=flat-square" alt="Profile views">

  <br>
  <br>

  <sub>Built with ☘️ in Dublin, running on TrueNAS + Proxmox</sub>

</div>
