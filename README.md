# 🧱 SMPCore

A modular core plugin for vanilla+ SMP servers on **Paper 1.21.8** (Java 21, Maven). Homes, teleports, spawn and warps, and a Velocity hub link, each module can be turned on or off from the config.

## Modules

| Module | Commands |
|---|---|
| homes | `/home [name]`, `/homes`, `/sethome [name]`, `/delhome <name>` |
| teleport | `/tpa`, `/tpahere`, `/tpaccept`, `/tpdeny`, `/tpcancel`, `/back`, `/rtp` |
| spawn | `/spawn`, `/setspawn`, `/warp [name]`, `/warps`, `/setwarp`, `/delwarp` |
| hub | `/hub` (sends the player to the lobby server through Velocity) |

Admin: `/smpcore reload | modules`

## Highlights

- **Config-first**: every module has `enabled`, every command has `enabled`, `aliases` and `permission`, every number is editable
- Messages in `messages.yml` with **MiniMessage**
- Teleport service with warmup, cooldown and `/back`
- Storage on **SQLite** (automatic) or **MySQL**, through HikariCP; libraries downloaded by Paper at startup, no shading
- **PlaceholderAPI** placeholders: `%smpcore_homes%`, `%smpcore_homes_limit%`, `%smpcore_server%`
- Optional hooks: LuckPerms, Vault

## Tech

Java 21 · Paper API · Maven · HikariCP · SQLite/MySQL · PlaceholderAPI · Velocity

## Source code

The source code is private. This page shows what the project does.
Want something like this for your server or project? I build custom ones on commission: [pattideveloping.web.app](https://pattideveloping.web.app)

---

Made by **Stefano Patti** · Commissions open: [pattideveloping.web.app](https://pattideveloping.web.app)
