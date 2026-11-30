# SIDC – C2 – Command & Control (companion tool)

> 🇬🇧 English · 🇩🇪 [Deutsche Version](SIDC-C2-Command-Control-DE)

**What is this page?** The entry point to the C2 documentation: what the tool is, the three user groups in one minute, and where to find everything else. **For whom?** Everyone — players, mission builders, Zeus and server admins.

> Source: repo `github.com/GerSkyking/SIDC---C2---Command-Control` (AGPL-3.0) · image `ghcr.io/gerskyking/sidc---c2---command-control`. Verified against `README.md`, `docs/HANDBUCH.md`, `docs/FUNKTIONEN.md`, `CHANGELOG.md`, `deploy/.env.example` and the frontend/backend code (UI labels from `frontend/src/i18n.ts`). **Version 1.0.0** (2026-09-07), features as of 2026-11-12.

## 1. What it is

**SIDC – C2** is a browser‑based, **multi‑user operational planning tool**. It reuses the map and
military‑symbol logic of **[ATAKmaps](ATAKmaps)** / the **[SIDC-Framework](SIDC-Framework)** mod,
but has **no connection to a running game** — nothing is read from or written to Reforger. Users
log in, pick a map, and place SIDC markers and drawings **together in real time**.

Think of it as: the ATAKmaps web map, turned into a collaborative "sand table" that runs on a
server, with accounts, permissions, plans, folders, phases and version history — plus a
**mission‑building** area (projects, files, tasks, whiteboard, feedback), an **ORBAT** library and a **chat**.

| | ATAKmaps | SIDC – C2 |
|---|---|---|
| Data source | live game files (`$profile:.../LocalMapData/`) | its own database, no game link |
| Users | one local player | many, with accounts & roles |
| Runs | on the player's / server's machine | as a Docker stack on a Linux server |
| Persistence | the game | PostgreSQL (plans, markers, versions, projects) |
| Realtime | SSE from a file watcher | WebSocket, authoritative server |
| Shared with ATAKmaps | map packages, milsymbol rendering, SIDC catalogs, wizard/quick‑menu, grid | |

C2 can also act as the **map server** for the local ATAKmaps client (see [Admin & install → map server](SIDC-C2-Admin-Install)).

## 2. Three groups in one minute

| Group | Does | Sees |
|---|---|---|
| **Players** (default) | plan freely on the map: markers, lines, text boxes, phases | everything for players + what mission building releases to them |
| **Mission builder** | sets the guidelines, plans long‑term (projects, files, tasks, builder phases), hands work to individuals | **everything** |
| **Zeus** | runs the mission in game | player content (read‑only) + the parts of mission building released to Zeus (default **72 h**) |

The admin sets the groups (checkboxes **Mission builder** / **Zeus** on a user or group). Details, plan permissions and
"who sees what": **[Roles & visibility](SIDC-C2-Roles-Visibility)**.

## 3. Key terms

| Term | Meaning |
|---|---|
| **Plan** | one map with markers, lines, text boxes, images — edited together in real time |
| **Phase** | a time slice on the timeline. Every element belongs to a phase. **Player phases** (upper lane) and **builder phases** (lower lane, mission builders only) |
| **Layer** | a visibility group you can hide/dim: automatic by identity (BLUFOR/REDFOR/…), custom layers per plan and — in project plans — **Builder notes & stars** |
| **Map** | the base map itself (satellite, grid, contour lines, places …) — menu *Map* |
| **Project** | the bracket around one mission in *Mission building*: files, plans, tasks, whiteboard, feedback |
| **Star** | a marked spot in a plan that points to something in the project (task, sticky note, file …). **Yellow** = everyone, **pink** = mission builders only |

## 4. Pages

| Page | What you find there |
|---|---|
| [Getting started](SIDC-C2-Getting-Started) | first steps for players, mission builders and admins |
| [Roles & visibility](SIDC-C2-Roles-Visibility) | groups, plan & project permissions, who sees what, releases, public links |
| [Workflows (step by step)](SIDC-C2-Workflows) | plan & share, lines and named areas, phases → briefing/presentation, build a mission with stars, release to Zeus, hand work to individuals, search, versions |
| [Map & tools](SIDC-C2-Map-Tools) | toolbar, keys, top bar, timeline, marker wizard, layers, contour lines, search, settings |
| [Projects (mission building)](SIDC-C2-Projects) | directory, files & templates, timeline, tasks, milestones, feedback, whiteboard, link codes |
| [ORBAT](SIDC-C2-ORBAT) | force library, strength & losses, releasing enemy forces to players, briefing page |
| [Chat & notifications](SIDC-C2-Chat-Notifications) | chat, System feed, Discord DM / ntfy / Matrix / Web push / e‑mail, Discord bridge |
| [Admin & install](SIDC-C2-Admin-Install) | Docker deploy, `.env`, map packages, catalog files, map server / API tokens, admin area, architecture |
| [API access](SIDC-C2-API) | client API & tokens, REST/WebSocket, public links, bridge, security |

**Current version: 1.5.1.** New in 1.5.1: sliding session (expires only after inactivity), ORBAT export/import as JSON, key `I` = info window for the marker under the mouse, tall windows scroll only when cut off. New since 1.1: rights model with technician and *manage maps* (admin is administration only), access and rights from OIDC groups, installation from published images with a version tag, fill patterns and intermediate points, saved measuring lines, marker rotation, areas around markers, copy phase. Details on the pages above.

## 5. Related

- [ATAKmaps](ATAKmaps) — the game‑connected companion tool C2 is derived from; produces the map
  packages and catalogs.
- [SIDC-Framework](SIDC-Framework) — the mod that defines the SIDC symbols, catalogs and quick menu.
- [SIDC-Framework-Channels](SIDC-Framework-Channels) — the in‑game channel model (C2 itself replaced marker channels by layers in 2026‑10).
- Full user manual in the repo: `docs/HANDBUCH.md` (German). Changelog: `CHANGELOG.md`.
