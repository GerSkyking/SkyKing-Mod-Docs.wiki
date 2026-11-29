# Glossary

> 🇬🇧 English · 🇩🇪 [Deutsche Version](Glossary-DE)

| Term | Meaning |
|------|---------|
| **SMX** | SkyMap-X — the tablet / wrist‑gadget mod. |
| **SUI** | SpeedUI — the speed HUD mod. |
| **SIDC** | SIDC-Framework — the military‑symbol marker system. Also: *Symbol Identification Code*, the APP‑6 / MIL‑STD‑2525D 20‑digit code identifying a symbol. |
| **TBG** | Throw Back Grenade — pick up a live thrown grenade and rethrow it. |
| **Dummy grenade** | TBG: an inventory copy of the picked‑up grenade, spawned into the throwable slot so the player can throw with normal input. |
| **Flight proxy** | TBG: a hidden entity the carried grenade is parented to during flight so it follows the dummy's arc; kept after landing as a position anchor. |
| **P1 snap** | TBG: the inventory system snapping an item back to the character's position (P1) — what the flight proxy prevents. |
| **`ETBGGrenadeState`** | TBG grenade state: IDLE / THROWN / CARRIED / ACTIVATED. |
| **ATAKmaps** | External web-map tool (local server + browser) that shows live player position and SIDC markers by reading the SIDC-Framework mod's file exports. Not a mod. |
| **LocalMapData** | The folder `$profile:SIDC_Framework/LocalMapData/` where the SIDC-Framework mod writes its JSON exports and reads request files — the interface ATAKmaps uses. |
| **`ownerFaction`** | Field in `SIDC_PlacedMarkers.json`: the marker author's real game faction (`SCR_FactionManager` key), separate from the SIDC `channel`. |
| **APP‑6 / MIL‑STD‑2525D** | NATO / US standards for military map symbology. |
| **BFT** | Blue Force Tracking — showing friendly (or channel‑visible) devices/units as map markers. |
| **Affiliation / Identity** | SIDC digit 3: Unknown / Assumed friend / Friend / Neutral / Suspect / Hostile. |
| **Echelon** | Unit size (team … theatre), SIDC digits 8–9 for land units. |
| **Mobility** | Movement type for equipment, SIDC digits 8–9 for `Land_Equipment` (values ≥ 30). |
| **Amplifier** | Umbrella term for the SIDC digit 8–9 field (echelon or mobility). |
| **HQTFD** | Headquarters / Task Force / Dummy indicator, SIDC digit 7. |
| **Communication channel** | SIDC: the channel a marker is published on (Side, Group, Command, Air, Artillery, Infantry, BFT). |
| **Physical channel** | SIDC: hard visibility gate — Map / ATAK / All. |
| **Visibility percent** | SIDC: chance a marker on one channel is shown to a viewer on another channel. |
| **Quick‑Marker menu** | SIDC's nested `Ctrl+T` menu for picking and placing a symbol. |
| **K23** | SMX wrist mount worn on the vest, with its own input context. |
| **TabMode** | SMX: display variant — OFFtab / ONtab / HANDtab / BIGtab / MINITab / PAPERMap / GMmode. |
| **Mode** | SMX: content mode — OFF / ON / GPS / CHAT / SETTINGS / FEEDS. |
| **ATAK** | SMX tablet/K23 prefab variant **without** the built‑in full‑screen paper map (`m_bIsTabNormalPaperMapAllowOnPrefab` = off on the prefab). |
| **ATAK + Map** (`_MAP` prefab suffix) | SMX tablet/K23 prefab variant that already **includes** the full‑screen paper map (`m_bIsTabNormalPaperMapAllowOnPrefab` = on). Don't add a separate map‑capable item/prefab alongside it — two paper‑map‑enabled devices on the same loadout is a duplicate‑map error, not additive. |
| **`$profile:`** | Path prefix for the player (or dedicated‑server) profile directory. |
| **`GetInstance()`** | The singleton access pattern used throughout all three mods. |
| **`Settings.json`** | SIDC: the admin‑editable server settings file in `$profile:SIDC_Framework/ServerSettings/`. |
| **`SMX_ConfigV4.Json`** | SMX: the server‑loaded, client‑replicated config file. |
| **QWERTZ note** | `KC_*` key constants are US‑QWERTY scancode positions; on a German keyboard Y/Z are physically swapped. |

## Config files

Every `.conf`/`.json`/`.bin`/`.txt` file the SkyKing mods read or write, and what it's for.

| File | Mod | Edited by | Purpose |
|------|-----|-----------|---------|
| `$profile:SMX_ConfigV4.Json` | SMX | Server admin | Server‑wide feature‑flag toggles (Mini/Big/paper‑map allow, BFT display, lock/force Device ID & info, autostart delay) — see [Server & Admin Guide](Server-Admin-Guide). |
| `$profile:SMX_settings.bin` | SMX | Player (in‑game) | Per‑player tablet + HUD settings — see [Client Settings Guide](Client-Settings-Guide). |
| `$profile:SMX_MirrorSettings.json` | SMX | Player (file, UI planned) | Screen‑mirror settings (range, max displays, quality, feeds) — see [Screen Mirror](SMX-Screen-Mirror) (WIP). |
| `Configs/Faction Config/SMX_Faction_*.conf` (`SMX_FactionConfig`) | SMX | Mod dev (rebuild) | Per‑item: which real game factions (`SCR_FactionManager` keys) count as that item's own faction for the SMX faction channel. |
| `Configs/SMX/SMX_Color_ATAK.conf` / `SMX_Color_MOUNT.conf` (`SMX_ColorTextureConfig`) | SMX | Mod dev (rebuild) | Selectable tablet / K23‑mount skin colors offered in the client "Tablet color" / "K23 mount color" setting. |
| `$profile:SIDC_Framework/ServerSettings/Settings.json` | SIDC | Server admin | The live, admin‑editable server settings — see [Server & Admin Guide](Server-Admin-Guide). |
| `Configs/SIDC_ServerDefaultSettings.conf` / `SIDC_ServerDefaultValues.conf` | SIDC | Mod dev (rebuild), overridable per‑mission | Mod‑shipped default values: the former seeds `Settings.json` on first server start, the latter holds client‑only behaviour never written to `Settings.json` (undo/redo depth, drawing‑point spacing). |
| `Configs/SIDC_QuickMarkerConfig.conf` | SIDC | Mod dev (rebuild), overridable per‑mission | Defines the whole `Ctrl+T` Quick‑Marker menu tree (categories → sub‑categories → rows → buttons). |
| `Configs/SIDC_ChannelConfig.conf` | SIDC | Mod dev (rebuild) | The communication‑channel visibility matrix (which channels can see which). |
| `Configs/SIDC_PhysicalChannelConfig.conf` | SIDC | Mod dev (rebuild) | Defines the physical channels (Map / ATAK / All) and their default. |
| `Configs/SIDC_PhaseLineColorConfig.conf` / `SIDC_PhaseLineWidthConfig.conf` | SIDC | Mod dev (rebuild) | Selectable colors / line widths offered for phase‑line drawing. |
| `$profile:SIDC_Framework/LocalMapData/SIDC_PlacedMarkers.json` | SIDC | Written by server/client (export) | Marker export consumed by [ATAKmaps](ATAKmaps); unfiltered by faction. |
| `Configs/Editor/TBG_DebugMode.conf` (`TBG_DebugConfig`) | TBG | Mod dev / mission | Debug logging on/off only — no gameplay settings. |
| `$profile:SpeedUI_Settings.txt` | SpeedUI | Player (in‑game) | Per‑player HUD settings (bar/units/transparency) — see [Client Settings Guide](Client-Settings-Guide). |
| `Configs/GameplaySettings.conf` (`SUI_SpeedUISettings` module) | SpeedUI | Mission author (scenario Gameplay Settings) | Mission‑level defaults for the SpeedUI bar/units toggle, same mechanism as vanilla scenario Gameplay Settings modules. |
