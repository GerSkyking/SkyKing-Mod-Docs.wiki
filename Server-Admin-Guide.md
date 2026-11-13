# Server & Admin Guide

> 🇬🇧 English · 🇩🇪 [Deutsche Version](Server-Admin-Guide-DE)

How to run and configure the SkyKing mods on a dedicated server.

## SkyMap-X

### Config file

`$profile:SMX_ConfigV3.Json` — **loaded only by the server**, then replicated to every client (`SMX_ConfigData`). Players cannot change these. If the file does not exist it is created from the mod defaults on first start. The `V3` in the filename is a schema version — it is bumped on breaking format changes. The config is read **once at server start**: after editing the file, restart the server.

**Migration (V2 / V1 → V3):** if no `SMX_ConfigV3.Json` exists, the server looks for `SMX_ConfigV2.Json` and then for `SMX_ConfigV1.Json`, takes over all values it finds, fills the new keys with their defaults (V3 added `bftShowMarkersOnMap`) and writes `SMX_ConfigV3.Json`. The old files are left in place but no longer read — edit only the V3 file from then on.

| Key | Default | Effect |
|-----|---------|--------|
| `isTabMiniAllow` | `true` | Mini display (`Shift+Q`) allowed on the tablet |
| `isTabBigAllow` | `true` | Big display (`Shift+E`) allowed on the tablet |
| `isTabNormalPaperMapAllow` | `true` | Full‑screen paper map (`M`) allowed on the tablet |
| `isK23MiniAllow` | `true` | Mini display allowed on the K23, unmounted (loosely carried) |
| `isK23NormalPaperMapAllow` | `true` | Paper map allowed on the K23, unmounted |
| `isK23MountedMiniAllow` | `true` | Mini display allowed on the K23, mounted on a vest |
| `isK23MountedNormalPaperMapAllow` | `true` | Paper map allowed on the K23, mounted on a vest |
| `isK23BigAllow` | `true` | Big display allowed on the K23, unmounted |
| `isK23MountedBigAllow` | `true` | Big display allowed on the K23, mounted on a vest |
| `bftShowDeviceID` | `true` | BFT marker shows the device ID |
| `bftShowDeviceInfo` | `false` | BFT marker shows the device info |
| `bftShowPlayerName` | `false` | BFT marker shows the real player name |
| `bftShowAllSquadLeaderMarkers` | `false` | Keep the vanilla squad‑leader map markers visible on the SMX map too, instead of suppressing them when a matching SMX tracker marker exists |
| `bftShowMarkersOnMap` | `true` | Show SMX BFT tracker markers on the normal map (paper map `M` / full‑screen map). `false` hides them there; the SMX map on the tablet is unaffected |
| `bftShowZeus` | `true` | Zeus (full editor open) sees all BFT tracker markers, on the Zeus map and the normal map, without needing a tablet / faction / sub-channel match |
| `lockDeviceID` | `false` | Players cannot change their Device ID (field greyed out in the tablet's Settings mode) |
| `lockDeviceInfo` | `false` | Players cannot change their Device info (field greyed out in the tablet's Settings mode) |
| `autoReinitDeviceInfo` | `false` | Server forces the default Device info: the player name |
| `autoReinitDeviceID` | `false` | Server forces the default Device ID: the group name, or the player name if the player has no group |

### What the BFT settings do

BFT (Blue Force Tracking) shows tracker devices (tablets, UTD, SMT) as markers on the map. Who sees which marker is decided by the **server** (faction / sub-channel match and an active tablet); the keys below only control *how* markers are displayed.

- **Marker name** (`bftShowDeviceID`, `bftShowDeviceInfo`, `bftShowPlayerName`): decide what the label of a BFT marker is built from. They can be combined; with all three off the marker has no name. The name is supplied by the owner's tablet (the server remembers the last name pushed by the client), so it is cosmetic and not validated.
- **`bftShowMarkersOnMap`** (`true` = default): master switch for BFT tracker markers on the **normal map** (paper map `M` / full-screen map). `false` hides all SMX tracker markers there. The SMX map on the tablet (Hand / Mini / Big) is not affected, and vanilla squad-leader markers stay visible on the normal map either way.
- **`bftShowZeus`** (`true` = default): a Zeus / Game Master with the **full** editor open sees all BFT tracker markers — including on the Zeus map — with no tablet, faction or sub-channel check. `false` makes Zeus subject to the same visibility rules as everyone else. Limited editors do not count.
- **`bftShowAllSquadLeaderMarkers`** (`false` = default): controls the vanilla squad-leader markers for players who have an active tablet. With `false`, a squad-leader marker is hidden as soon as someone in that group already has an SMX tracker marker, so the leader is not shown twice (on the SMX map by widget culling, and the server also stops streaming the marker to that player). With `true`, the vanilla squad-leader markers stay visible in addition to the SMX markers.


**Lock vs. AutoReinit:**
- **Lock** only stops editing — whatever name the player already has stays.
- **AutoReinit** overwrites the name with the default when the settings are loaded and every time the tablet is powered on (the group is known then). On its own, the player can still edit the name until the next power‑on.
- For a **fixed, server‑given name** turn on both, e.g. `autoReinitDeviceID` + `lockDeviceID`.
- Enforced on the client like all tablet settings (the name is set locally), not re‑checked by the server.

### Prefab / mission setup

- The SMX gadget (`SMX_MainComponentX`) is on the tablet / K23 prefabs shipped with the mod.
- Camera / tracker items (`SMX_ItemDeviceComponent`, roles Cam / Tracker / HeadCam) are configured per‑item via prefab attributes — not through the server config file. The item itself can only be placed/attached in a mission via **Zeus** or the **World/Mission Editor**, same as any other item.
- Per‑player settings live in `$profile:SMX_settings.bin` (mission‑persistent) — see the [Client Settings Guide](Client-Settings-Guide).

### Known server‑relevant issue

BFT tracker markers are spawned without a power/carry check — loose or powered‑off tablets get a BFT marker from mission start, and a normal power‑off does not unregister it. Deferred fix.

## SpeedUI

**No server configuration.** Purely client‑side HUD. The only requirement: the `TAG_SpeedHUD` component must be present on the player prefab your mission uses (shipped on `DefaultPlayerController.et`).

## SIDC-Framework

Channels, physical channels, the Quick‑Marker menu tree and phase‑line colors/widths are all defined in `.conf` resources (`[BaseContainerProps]`), not hard‑coded — see the full list in the [Glossary → Config files](Glossary). That makes the whole marker/channel structure heavily customizable by editing configs and rebuilding, without touching the mod's script.

### How settings load

1. Mod PBO ships **start values** in `Configs/SIDC_ServerDefaultSettings.conf` (and `Configs/SIDC_ServerDefaultValues.conf`). Like the [Quick Marker Config](SIDC-Framework) (`Configs/SIDC_QuickMarkerConfig.conf`), both are GUID‑referenced `.conf` resources — a mission can override any of them by shipping a mission‑local resource at the same path/GUID.
2. On the **very first** server start (no `Settings.json` yet), those values are written once to
   `$profile:SIDC_Framework/ServerSettings/Settings.json`.
3. From then on **only `Settings.json` is read.** Editing the `.conf` after that has no effect. Admin edits in `Settings.json` win, even after a mod update that changed the `.conf` default.
4. If `Settings.json` is older than the mod's `settingsVersion`, missing new keys are auto‑filled with the mod default and the file is rewritten (self‑healing; not a hard migration).
5. `settingsVersion` is written as the **first** JSON key so it's visible when you open the file.

`Settings.json` is server‑side only. Pure client instances never read/write it.

### `Settings.json` keys

| Key | `.conf` default | Effect | Replicated to clients? |
|-----|-----------------|--------|------------------------|
| `settingsVersion` | `9` | Schema version | no |
| `maxMarkersPerPlayer` | `50` | Max simultaneously placed SIDC markers per player. `0` = unlimited. Enforced in `SIDC_MarkerAuthorityComponent.ProcessCreateMarker()`. | no (server‑enforced) |
| `maxDrawingPointsPerPlayer` | `10000` | Separate limit for line‑drawing points (each point of a segment / chain is its own marker with a placeholder SIDC). Does **not** count against `maxMarkersPerPlayer` and vice‑versa. `0` = unlimited. | no (server‑enforced + local pre‑check) |
| `allowAllPhysicalChannel` | `1` | Players may set physical channel to "All" and see markers from every physical channel. Off = "All" entry hidden everywhere + physical gate always enforced. | **yes** (`RplProp`) |
| `allPhysicalChannelIsDefault` | `0` | Only if `allowAllPhysicalChannel` is on: fresh/first‑time profiles start on "All" instead of the config default. Ignored while `allowAllPhysicalChannel` is off. | **yes** |
| `isPublicLoadSaveAllow` | `0` | On = every player may use the Save/Load menu (`Ctrl+S`/`Ctrl+L`). | **yes** (checked client‑side for the menu keybind) |
| `isAdminZeusLoadSaveAllow` | `1` | Only while `isPublicLoadSaveAllow` is off: server host / declared admin / current Zeus/GM may save/load; nobody else. Both off = feature fully disabled. Fallback default if config missing = `true` (safer than fully open or fully closed). | **yes** |
| `serverExportMarkers` | `0` | Server periodically writes `SIDC_PlacedMarkers.json` (via `SIDC_MarkerExporter`), independent of the client‑side export toggle in `SIDC_PlayerProfile`. | no |
| `serverMarkerSyncIntervalMs` | `1000` | Interval (ms) between server marker‑export write attempts. | no |

### `SIDC_ServerDefaultValues.conf` (client behaviour, NOT in `Settings.json`)

These are **not** enforced server‑side and **not** replicated — putting them in `Settings.json` would be a non‑functional dummy. Edit the `.conf` and rebuild the mod to change them.

| Key | Default | Effect |
|-----|---------|--------|
| `m_fDrawingPointSpacingMeters` | `5` | Minimum spacing between line‑drawing points (`SIDC_DrawingSession`). |
| `m_iMaxUndoHistorySize` | `10` | Client‑side undo history depth (`SIDC_UndoManager`). |
| `m_iMaxRedoHistorySize` | `10` | Client‑side redo history depth (`SIDC_UndoManager`). |

### Editing `Settings.json` by hand

Stop the server (or edit before first start of a session), open
`$profile:SIDC_Framework/ServerSettings/Settings.json`, change the values, save, start. Keep `settingsVersion` as‑is — if you bump it below the mod's version the file self‑heals on next load anyway.

### Channel visibility matrix

Not in `Settings.json`. Edit `Configs/SIDC_ChannelConfig.conf` in the mod and rebuild. See [Channel System](SIDC-Framework-Channels).

### ATAKmaps companion tool

`serverExportMarkers` = `true` makes the server write `SIDC_PlacedMarkers.json` into `$profile:SIDC_Framework/LocalMapData/` for the [ATAKmaps](ATAKmaps) web map. Note: the export is **unfiltered** (all factions / channels / authors) — there is no server‑side faction filter in the mod, so faction‑specific web maps must filter on `ownerFaction` in the tool.

## Throw Back Grenade

**No dedicated config file.** `Configs/Editor/TBG_DebugMode.conf` (`TBG_DebugConfig`) only gates debug logging. Behaviour is tuned via script constants (retry counts / delays, landing‑delta timing) — see [Throw Back Grenade §4](Throw-Back-Grenade). Server‑side requirements:

- The grenade prefabs must carry `TBG_ThrowBackComponent` + `TBG_PickUpGrenadeAction` (shipped on M67, RGD5, ANM8HC, RDG2, M18).
- `TBG_CarryingComponent` must be on the character prefab (`Prefabs/Characters/Core/Character_Base.et`).
- MP model: server is a pure RPC relay; all gameplay logic runs on the owning client. Replication lag is handled with bounded retry loops.
