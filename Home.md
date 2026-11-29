# SkyKing Mod Docs

> 🇬🇧 English · 🇩🇪 [Deutsche Version](Home-DE)

Central documentation for the **SkyKing** Arma Reforger mods.

| Mod | Short | Repo | What it does |
|-----|-------|------|--------------|
| **SkyMap-X** | SMX | `SkyMap-X` | Tablet / wrist‑gadget: tactical GPS map, chat, camera/tracker feeds, Blue‑Force‑Tracking |
| **SpeedUI** | SUI | `SpeedUI` | Lightweight HUD showing player / vehicle speed with a progress bar |
| **SIDC‑Framework** | SIDC | `SIDC-Framework` | APP‑6/MIL‑STD‑2525D military‑symbol marker system for the map: quick‑marker menu, channels, phase lines / line drawing, save/load |
| [**SIDC-SecondMap**](SIDC-SecondMap) *(DLC, WIP)* | SIDC | `SIDC-SecondMap` | Extra persistent map view(s) alongside the vanilla map — vanilla-look or independent custom renderer |
| **Throw Back Grenade** | TBG | `Throw Back Grenade` (Workbench addons) | Pick up a live thrown grenade and throw it back before it goes off |

### Companion tools (not mods)

| Tool | Where | What it does |
|------|-------|--------------|
| **ATAKmaps** | `D:\Mods\ATAKmaps` (dev) / `D:\Mods\ATAKmapsClient` (client) | External web map showing live player position + SIDC markers, reading the file data written by the SIDC-Framework mod |
| **SIDC – C2 – Command & Control** | `SIDC---C2---Command-Control` (Docker stack) | Browser‑based multi‑user planning tool: the ATAKmaps map + SIDC markers as a collaborative sand table with accounts, plans, phases, versions — **no game link** |

## Where to start

- **Players** → [SkyMap-X](SkyMap-X) · [SpeedUI](SpeedUI) · [SIDC-Framework](SIDC-Framework) · [Throw Back Grenade](Throw-Back-Grenade) · [ATAKmaps](ATAKmaps) · [Keybinds](Keybinds)
- **SkyMap-X in depth** → [Workflows](SkyMap-X-Workflows) · [Camera functions](SMX-Camera-Functions) · [SecondMap Bridge](SMX-SecondMap-Bridge) · [SMX API (for mods)](SMX-API) · [Chat API (for mods)](SMX-Chat-API) · [Glossary](Glossary)
- **Planning / staff work** → [SIDC – C2 – Command & Control](SIDC-C2-Command-Control)
- **Server admins** → [Server & Admin Guide](Server-Admin-Guide)
- **Client settings** → [Client Settings Guide](Client-Settings-Guide)

## Conventions used in this wiki

- Every page exists in **two languages**: the English page (this one) and a German twin with the suffix `-DE` (e.g. `SpeedUI` → `SpeedUI-DE`). Each page has a language switch right below its title; the sidebar lists English first, then **Deutsch**.
- Key names use the **in‑game default binding**. All keys are rebindable under *Settings → Keybindings*.
- "Server flag" = admin‑controlled, replicated to clients. "Client setting" = per‑player, stored in the player profile.
