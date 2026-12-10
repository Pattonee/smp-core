<!-- pattone:header -->
<p align="center"><img src="images/preview.png" alt="SMPCore" width="100%"/></p>

<p align="center">
  <img src="https://img.shields.io/badge/version-0.1.0-f26b1d?style=flat-square" alt="version 0.1.0"/>
  <img src="https://img.shields.io/badge/Paper-1.21.8-2b2b2b?style=flat-square&logo=papermc&logoColor=white" alt="Paper 1.21.8"/>
  <img src="https://img.shields.io/badge/Java-21-2b2b2b?style=flat-square&logo=openjdk&logoColor=white" alt="Java 21"/>
  <img src="https://img.shields.io/badge/build-Maven-2b2b2b?style=flat-square&logo=apachemaven&logoColor=white" alt="build Maven"/>
  <img src="https://img.shields.io/badge/source-private-3a3e47?style=flat-square" alt="source private"/>
  <img src="https://img.shields.io/badge/proxy-Velocity-2b2b2b?style=flat-square" alt="proxy Velocity"/>
</p>
<!-- /pattone:header -->

# 🧱 SMPCore

A modular core plugin for vanilla+ SMP servers on **Paper 1.21.8** (Java 21, Maven). Homes, teleports, spawn and warps, and a Velocity hub link, each module can be turned on or off from the config.

## 🧩 Modules

| Module | Commands |
|---|---|
| homes | `/home [name]`, `/homes`, `/sethome [name]`, `/delhome <name>` |
| teleport | `/tpa`, `/tpahere`, `/tpaccept`, `/tpdeny`, `/tpcancel`, `/back`, `/rtp` |
| spawn | `/spawn`, `/setspawn`, `/warp [name]`, `/warps`, `/setwarp`, `/delwarp` |
| hub | `/hub` (sends the player to the lobby server through Velocity) |

Admin: `/smpcore reload | modules`

## ✨ Highlights

- **Config-first**: every module has `enabled`, every command has `enabled`, `aliases` and `permission`, every number is editable
- Messages in `messages.yml` with **MiniMessage**
- Teleport service with warmup, cooldown and `/back`
- Storage on **SQLite** (automatic) or **MySQL**, through HikariCP; libraries downloaded by Paper at startup, no shading
- **PlaceholderAPI** placeholders: `%smpcore_homes%`, `%smpcore_homes_limit%`, `%smpcore_server%`
- Optional hooks: LuckPerms, Vault

## 🧰 Tech

Java 21 · Paper API · Maven · HikariCP · SQLite/MySQL · PlaceholderAPI · Velocity

## 🔒 Source code

> [!NOTE]
> The source code is private: this page shows what the project does.
> Want something like this for your server or project? I build custom ones on commission: [pattideveloping.web.app](https://pattideveloping.web.app)

<!-- pattone:footer -->
---

<p align="center">
  <a href="https://pattideveloping.web.app"><img src="https://img.shields.io/badge/Commissions-open-f26b1d?style=for-the-badge" alt="Commissions open"/></a>
  <a href="https://www.fiverr.com/pattonee"><img src="https://img.shields.io/badge/Fiverr-pattonee-1dbf73?style=for-the-badge&logo=fiverr&logoColor=white" alt="Fiverr"/></a>
  <a href="https://github.com/Pattonee"><img src="https://img.shields.io/badge/More_projects-Pattonee-2b2b2b?style=for-the-badge&logo=github&logoColor=white" alt="More projects"/></a>
  <br/><sub>Made by <b>Pattone</b></sub>
</p>
