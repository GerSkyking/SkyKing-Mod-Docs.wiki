# SIDC-Framework (SIDC)

> 🇬🇧 English · 🇩🇪 [Deutsche Version](SIDC-Framework-DE)

> Source: `SIDC-Framework` · `#define SIDC_FRAMEWORK`. Verified against `Scripts/Game/SIDC/**`, `Configs/**`, `Configs/System/*.conf`.

## 1. What it is

SIDC-Framework is a **military‑symbol marker system** for the Arma Reforger map, based on APP‑6 / MIL‑STD‑2525D symbology (SIDC = *Symbol Identification Code*). It replaces the plain vanilla marker flow with:

- A **Quick‑Marker menu** (`Ctrl+T` on the map, or via the map's **right‑click radial menu** — no keybind needed) — a nested, searchable tree of thousands of APP‑6 symbols organised by faction (Red/OPFOR, Blue/BLUFOR, …), category and sub‑category, with amplifier (echelon) and direction pickers.
- **Channels** — markers are published on a communication channel (Side, Group, Command, Air, Artillery, Infantry, BFT, …) and are visible to others based on configurable **visibility percentages** between channels. Plus a **physical channel** layer (Map / ATAK / All).
- **Phase lines / line drawing** — `Ctrl+D` drawing mode. There is **no freehand drawing**: lines are placed point‑to‑point — click two points for a single segment, or chain several points for a polyline. Configurable color, width, opacity; per‑player **Undo** (`Ctrl+Z`) and **Redo** (`Ctrl+Y`) — key labels as on a German keyboard.
- **Save / Load marker sets** — `Ctrl+S` / `Ctrl+L` (gated by server flags; see below).
- **Inspect** (`I`) — read the SIDC / author / channel of a marker under the cursor.
- **Bridge marker** (`Shift`) and **clipboard** (`X` copy / `C` paste / `V`) operations.
- A **personal marker** for the player, using the SIDC "Personnel" symbol set (role icons: EOD, FO/JFO, MP, sniper, medic, signaler, recon, infantry, commander, 2IC, …).
- **Marker export** — `SIDC_PlacedMarkers.json` (client‑ or server‑side, configurable), plus player‑data / channel‑settings exporters.

The framework only handles its **own** markers (configured via `SIDC_MarkerListEntry` / `SIDC_AllMarkersConfig` with finished SIDC strings). Full SIDC⇄symbol round‑tripping and vanilla/foreign‑mod marker parsing was removed in 2026‑08; what remains of `SIDC_Service` is the digit helpers (affiliation / echelon / mobility) used by the marker factory.

> **No keybinds needed:** the map's vanilla right‑click radial menu also carries "Create Marker", a "SIDC" sub‑category with "SIDC Channel" (change channel) / "Save" / "Load", and "Drawing" — the main SIDC actions are reachable without touching a single keybind.

Almost the entire framework — the channel model, the physical channels, the whole Quick‑Marker menu tree, phase‑line colors/widths, the server settings defaults — is driven by `[BaseContainerProps]` `.conf` resources rather than hard‑coded script, so it's heavily customizable by editing/replacing configs (see [Glossary → Config files](Glossary) and [Server & Admin Guide](Server-Admin-Guide)) without touching the mod's code.

### SIDC digit reference (0‑based index)

| Index | Field | Notes |
|-------|-------|-------|
| 3 | Standard Identity / Affiliation | `1`=Unknown, `2`=Assumed friend, `3`=Friend/BLUFOR, `4`=Neutral/INDFOR/Civilian, `5`=Suspect, `6`=Hostile/OPFOR |
| 6 | Status / Operational Condition | Fully capable / damaged / destroyed / full‑to‑capacity |
| 7 | HQ / Task Force / Dummy (HQTFD) | |
| 8–9 | Amplifier / Descriptor | Echelon for land units (`00`, `11`–`23`); **Mobility** for `Land_Equipment` (values ≥ `30`) |
| 16–17 | Sector 1 modifier | |
| 18–19 | Sector 2 modifier | |

Echelon codes: `11` Team · `12` Squad · `13` Section · `14` Platoon · `15` Company · `16` Battalion · `17` Regiment · `18` Brigade · `19` Division · `20` Corps · `21` Army · `22` Army Group · `23` Theatre.

## 2. How to use it (player)

Everything happens **on the open map**.

1. Open the map (`M` or the SMX GPS mode).
2. **Place a marker:** `Ctrl+T` → opens the Quick‑Marker menu. Navigate the faction row → category → sub‑category. Some entries need an **Amplifier** (echelon) and/or a **Direction** — you'll be prompted. Entries with `m_bPlaceOnClick 1` place immediately at the cursor; others open a preview.
3. **Search:** sub‑menus with a search box let you type a marker name across the configured sub‑categories.
4. **Draw a line:** `Ctrl+D` → drawing mode. Left‑click to set points: two points = one segment, more points = a chained polyline. `Ctrl+Z` = undo, `Ctrl+Y` = redo.
5. **Inspect:** hover a marker, press `I` → shows SIDC, author, channel. The description box also explains every field the marker actually uses, as `explanation - current value` (status, HQ/TF/dummy, echelon, mobility, modifiers 1/2 with their own description, reinforced/reduced, direction, channels, text fields). Language keys `SIDC-Inspect-*` and `SIDC-Modifier-<Name>_Description` (en + de).
6. **Copy / paste:** `X` copy the marker under the cursor, `C` / `V` paste.
7. **Save / load a marker set:** `Ctrl+S` / `Ctrl+L` (only if the server allows it for you — see §4).
8. **Change your channel:** via the map channel UI (`SIDC_Map_Channel_UI`), and the physical channel spinbox in settings.
9. **Radial menu shortcut:** right‑click the map to open the vanilla radial menu — "Create Marker", the "SIDC" sub‑menu ("SIDC Channel" / "Save" / "Load"), and "Drawing" are all in there too, so steps 2, 4 and 7–8 don't strictly need their keybinds.

## 3. Keybinds

Category **SIDC** in *Settings → Keybindings*. Full table on the [Keybinds](Keybinds) page. Summary:

| Action | Default | Where |
|--------|---------|-------|
| `SIDC_Add_Marker_UI` | `Ctrl + T` | MapContext + debug‑marker menu |
| `SIDC_Framework_Drawing` | `Ctrl + D` | Map / drawing menu |
| `SIDC_Framework_Drawing_Draw` | Left mouse button | Drawing menu |
| `SIDC_Bridge_Marker` | `Shift` | Map / drawing / debug menu |
| `SIDC_Inspect_Marker` | `I` | Map / inspection menu |
| `SIDC_Framework_Save_Marker` | `Ctrl + S` | Map / save menu |
| `SIDC_Framework_Load_Marker` | `Ctrl + L` | Map / load menu |
| `SIDC_Framework_Undo` | `Ctrl + Z` * | Map / drawing menu |
| `SIDC_Framework_Redo` | `Ctrl + Y` * | Map / drawing menu |
| `SIDC_Framework_X` / `_C` / `_V` | `X` / `C` / `V` | Map / debug menu (clipboard) |
| `SIDC_Debug_Change_Side_Player` | `Shift + T` | Map (debug) |

\* Undo binds scancode `KC_Y`, Redo binds scancode `KC_Z` — deliberately swapped so they land on the **"Z"‑ and "Y"‑labelled keys of a German keyboard**. `KC_*` constants are US‑QWERTY scancode positions, not layout‑aware — intentional for the German target audience.

## 4. Server settings

Startup defaults live in the mod PBO (`Configs/SIDC_ServerDefaultSettings.conf`, `Configs/SIDC_ServerDefaultValues.conf`). On the **first** server start they are copied once into `$profile:SIDC_Framework/ServerSettings/Settings.json`. After that, **only that JSON file is read** — admin edits there win, even across mod updates. See [Server & Admin Guide](Server-Admin-Guide) for the full table.

| Key (`Settings.json`) | Default | Effect |
|-----------------------|---------|--------|
| `settingsVersion` | `12` (conf) / self‑healing | Schema version; missing new keys are auto‑filled with the mod default and the file rewritten. |
| `maxMarkersPerPlayer` | `50` | Max simultaneously placed SIDC markers per player. `0` = unlimited. |
| `maxDrawingPointsPerPlayer` | `10000` | Separate limit for line‑drawing points (each point in a segment / chain); does **not** count against `maxMarkersPerPlayer`. `0` = unlimited. |
| `allowAllPhysicalChannel` | `1` (conf) / `false` (fallback) | Lets players set physical channel to "All" and see markers from every physical channel. Replicated to clients. |
| `allPhysicalChannelIsDefault` | `0` / `false` | Only if the above is on: fresh player profiles start on "All" instead of the config default. |
| `isPublicLoadSaveAllow` | `0` / `false` | If on: **every** player may use the Save/Load menu (`Ctrl+S`/`Ctrl+L`). |
| `isAdminZeusLoadSaveAllow` | `1` / `true` | Only relevant while the above is off: server host / declared admin / current Zeus/GM may save/load; everyone else cannot. Off + off = feature fully disabled. |
| `serverExportMarkers` | `0` / `false` | Server periodically writes `SIDC_PlacedMarkers.json` (independent of the client export toggle). |
| `allowVanillaMarkers` | `1` | Vanilla marker menus allowed; off = blocked for everyone. Replicated to clients. |
| `zeusSeeFactionMarkers` | `1` | Zeus (editor open) sees all markers + drawings of their **own faction** on the Zeus map, regardless of channel / physical channel / group. Replicated. |
| `zeusSeeAllMarkers` | `0` | Zeus sees markers + drawings of **all factions** on the Zeus map. Overrides the above. Single Zeus via [SIDC API](SIDC-API#9-zeus-map-view). Replicated. |
| `serverMarkerSyncIntervalMs` | `1000` | Interval (ms) between server marker‑export writes. |

Client‑only values in `SIDC_ServerDefaultValues.conf` (**not** enforced server‑side, no replication — pure client behaviour):

| Key | Default | Effect |
|-----|---------|--------|
| `m_fDrawingPointSpacingMeters` | `5` | Minimum spacing between line‑drawing points. |
| `m_iMaxUndoHistorySize` | `10` | Client‑side undo history depth. |
| `m_iMaxRedoHistorySize` | `10` | Client‑side redo history depth. |

## 5. Channel system

The channel model (Side, Group, Command, Air, Artillery, Infantry, BFT + physical Map/ATAK/All) and the cross‑channel visibility‑percentage rules are documented on the dedicated [Channel System](SIDC-Framework-Channels) page.

Other mods (Zeus modules, game modes, mission scripts, bridges) place, change, delete and query markers through the public script interface `SIDC_API`, see [SIDC API](SIDC-API).

## 6. Quick‑Marker config

`Configs/SIDC_QuickMarkerConfig.conf` defines the whole menu tree. Top level = **category rows** → **categories** (Red (OPFOR) / Blue (BLUFOR), each with `m_bSetsIdentity 1` + `m_eIdentity`) → **sub‑categories** → **rows** → **buttons** (with optional `m_aNestedRows`). Per‑button fields:

| Field | Meaning |
|-------|---------|
| `m_sButtonLanguageKey` | Button label (literal or `#…` language key) |
| `m_sMarkerSubCategory` | Which marker sub‑category the SIDC comes from (e.g. `Land_Unit`, `Air`, `Dismounted_Individuals`, `Lines`, `Targets`, `Area`, `Flag Markers`, `Controlmeasure`, `Tactics`) |
| `m_sMarkerDescription` | The specific marker name within that sub‑category |
| `m_bNeedsAmp` | Prompt for an amplifier / echelon |
| `m_bNeedsDirection` | Prompt for a facing direction |
| `m_bPlaceOnClick` | `1` place immediately at cursor · `0` open preview first |
| `m_bShowSearch` / `m_aSearchSubCategories` | Show a search box scoped to these sub‑categories |
| `m_bSetsIdentity` / `m_eIdentity` (category) | Category sets the affiliation for everything under it |

Marker definitions themselves: `Configs/AllMarkers/AllMarkers.conf` + `Configs/AllMarkers/Modifications/*.conf` (Air, Land_Unit, Land_Equipment, Sea_Surface, Control_Measure, Mine_Warfare, …).

## 7. Architecture (short)

- `Scripts/Game/SIDC/Core/` — `SIDC_Service` (digit helpers), `SIDC_Symbol`, `SIDC_JsonUtil`, `ESIDC_PlayerRole`.
- `Scripts/Game/SIDC/FrameworkMod/` — controllers & menus: marker menu, change channel, drawing, inspect, load/save, undo, clipboard; `SIDC_MarkerAuthorityComponent` (server authority: enforces `maxMarkersPerPlayer`, load/save gating, replicates the physical‑channel & load/save flags), `SIDC_PlayerIdentityComponent`, `SIDC_PlayerControllerBridge`.
- `Scripts/Game/SIDC/Marker/` — `SIDC_MarkerFactory`, `SIDC_MarkerRequestProcessor`, `SIDC_MarkerExporter`, favorites store, `SIDC_SavedMarkerFile`.
- `Scripts/Game/SIDC/Map/` — menus (dimension/direction selection, favorites, last‑marker list, preview), rendering (`SIDC_PhaseLineRenderer`, `SIDC_MarkerVisibilityRegistry`), session objects (line drawing / phase‑line / marker‑build / undo‑redo).
- `Scripts/Game/SIDC/MarkerConfig/` — all `[BaseContainerProps]` config classes (channels, physical channels, phase‑line color/width, quick‑marker, debug).
- `Scripts/Game/SIDC/Server/` — `SIDC_ServerSettings` (JSON in `$profile:`), `SIDC_ServerDefaultSettingsConfig`, `SIDC_ServerDefaultValues`.
- `Scripts/Game/SIDC/VanillaModded/` — `modded` `SCR_MapMarkerBase`, `SCR_MapMarkerManagerComponent`, `SCR_MapMarkersUI`, `SCR_MapMarkerSyncComponent`, `SCR_MapMarkerWidgetComponent`, plus `SIDC_MarkerHoverIconComponent`.
- New menu presets: `modded enum ChimeraMenuPreset` → `SIDC_FrameworkDebugMarkerChimeraMenu`, `SIDC_Framework_Inspection_ChimeraMenu`, `SIDC_Framework_SaveMarker_ChimeraMenu`, `SIDC_Framework_LoadMarker_ChimeraMenu`, `SIDC_Framework_Drawing_ChimeraMenu`.

## 8. Companion tool

[ATAKmaps](ATAKmaps) — an external web map that reads this mod's file exports (`$profile:SIDC_Framework/LocalMapData/`: `SIDC_PlacedMarkers.json`, `SIDC_PlayerData.json`, `SIDC_ChannelSettings.json`, `SIDC_AllMarkersCatalog.json`) and can write back marker / channel requests (`LocalMapData/Request/`). The mod‑side exporters are `SIDC_MarkerExporter.c`, `SIDC_MarkerRequestProcessor.c`, `SIDC_PlayerDataExporter.c`, `SIDC_ChannelSettingsExporter.c`; the full spec is `ATAKmaps/Doku/SIDC-Data-Interface.md`.

**Companion tool:** [ATAKmaps](ATAKmaps) — an external web map that reads this mod's file exports (`$profile:SIDC_Framework/LocalMapData/`: `SIDC_PlacedMarkers.json`, `SIDC_PlayerData.json`, `SIDC_ChannelSettings.json`, `SIDC_AllMarkersCatalog.json`) and can write back marker / channel requests (`LocalMapData/Request/`). The mod‑side exporters are `SIDC_MarkerExporter.c`, `SIDC_MarkerRequestProcessor.c`, `SIDC_PlayerDataExporter.c`, `SIDC_ChannelSettingsExporter.c`; the full spec is `ATAKmaps/Doku/SIDC-Data-Interface.md`.
