# SkyMap-X (SMX)

> 🇬🇧 English · 🇩🇪 [Deutsche Version](SkyMap-X-DE)

> Source: `SkyMap-X-DEV` · Project ID `SkyMapX` (GUID `6718FE4BBDA71C7C`) · ships to the Workshop as **SkyMap-X**.
> Verified against `Scripts/Game/Components/SMX_MainComponentX.c`, `Scripts/Game/UserAction/*.c`, `Configs/System/keyBindingMenu.conf`, `Configs/System/chimeraInputCommon.conf` (state: 2026‑08).
> See also: [Workflows (step by step)](SkyMap-X-Workflows) · [Camera functions](SMX-Camera-Functions) · [SecondMap Bridge](SMX-SecondMap-Bridge) · [SMX API](SMX-API) · [Chat API](SMX-Chat-API) · [Screen Mirror & Tablet ID](SMX-Screen-Mirror)

## 1. What it is

SkyMap-X is a **tablet / wrist‑watch gadget** for Arma Reforger. The tablet has four content modes:

| Mode | Key | Purpose |
|------|-----|---------|
| **GPS** | `Ctrl+1` | Tactical map: own position, bearing, MGRS grid, zoom/pan, markers of other visible devices (BFT). Can lock‑on to follow the player or be panned freely. |
| **Chat** | `Ctrl+2` | Text messaging over configurable channels (see [Client Settings](Client-Settings-Guide)); each chat is between exactly two tablets and survives server restarts (fixed tablet ID); messages to a switched-off tablet are delivered when it is switched on. Other mods can read it via the [Chat API](SMX-Chat-API). |
| **Settings** | `Ctrl+3` | Device ID / info, communication channels, zoom & brightness presets. |
| **Feeds** | `Ctrl+4` | Live image from camera devices (body‑cams, UGL‑cams, CCTV, trackers) with its own pan/zoom/brightness/lock. |

Two internal states also exist: **OFF** (tablet powered down) and **ON** (powered, no mode picked yet — a short transition state).

### Display variants (how/where the tablet is shown)

| Variant | Toggle | Description |
|---------|--------|-------------|
| **Hand (HANDtab)** | `Ctrl+F5` or taking it out of the inventory | Tablet physically held, medium size, rendered in 3D in front of the character. |
| **Big (BIGtab)** | `Shift+E` | Large 2D screen (~85 % of the display). Mouse cursor auto‑enabled, no manual toggle. Server can disable. |
| **Mini (MINITab)** | `Shift+Q` | Small corner display, Arma‑3‑CTab style. Server can disable. |
| **PaperMap (PAPERMap)** | game map key `M` | The normal full‑screen map, if allowed on the prefab and by the server. If the tablet may **not** act as a paper map, `M` uses your own physical map instead: the tablet is stowed, your map is put in your hand automatically and opened. Without a map in your inventory nothing happens. |
| **GameMaster (GMmode)** | automatic | Detected when the GM editor is open; dedicated GM presentation. |

Switching Big ↔ Mini goes through a short intermediate step (ON state + 100 ms delay). This is intentional and prevents an engine‑internal map‑loading fault.

### Blue Force Tracking (BFT)

SMX is part of a BFT system: visible devices of other players appear as markers on the map. Visibility is channel‑based — a remote device is shown when its **sending channels** intersect your tablet's **receiver channels**. Re‑evaluated roughly once per second.

## 2. How to use it

1. Get an SMX tablet (or K23 wrist mount) into your inventory / onto your vest.
2. **Take it into your hand:** `Ctrl+F5`. If it is off, **power it on** with `Ctrl+F1` (2 s start‑up timer). While booting the tablet shows a loading screen ("loading" → "connected") and plays the start‑up sound in 3D at the tablet, so players nearby hear it too (event name `m_sStartupSound` on the tablet prefab, default `SMX_SOUND_TAB`; volume per player in the settings).
3. Pick a mode with `Ctrl+1..4`.
4. In GPS / Feeds: zoom with `PageUp` / `PageDown`, pan with `Right‑Ctrl + Arrow keys` (in Feeds this swivels the selected camera), adjust brightness with `Ctrl+PageUp` / `Ctrl+PageDown`.
5. Toggle the mouse cursor with `Alt+Ctrl` in Hand/Mini mode (Big mode has it always). Left‑click acts in cursor mode.
6. Switch to a bigger/smaller view with `Shift+E` (Big) / `Shift+Q` (Mini).
7. Open **Settings mode** (`Ctrl+3`) to set your Device ID, name, and communication channels; press **Save**.

> **Auto start / Auto mode:** Steps 2–3 can be automated per‑player in Game Settings → "SkyMap-X" (see §4B) — "Auto start" powers the tablet on by itself at mission start, and "Auto mode" then opens your chosen default mode (GPS/Chat/Settings/Feeds) instead of stopping at ON.

### K23 wrist mount

The K23 is worn on the vest and has its own context, independent of the tablet gadget. `Shift+T` folds/unfolds the K23 mount. The server can allow/deny Mini/Big/PaperMap **separately** for "K23 loosely carried" vs. "K23 mounted on vest".

### Items / Prefabs

Every item exists per faction: **US, USSR, FIA, CIV**. The faction variant sets the faction channels the item sends/receives on, plus colour/name. Prefabs live under `Prefabs/SMX`, `Prefabs/SCX` (cameras) and `Prefabs/STX` (trackers).

**Tablets** (`Prefabs/SMX/Tablet/<Faction>/`)

| Prefab | In‑game name | What it does |
|--------|--------------|--------------|
| `SMX_Tablet_<F>_FullVersion` | SkyMapX ATAK + Map | Full tablet: all modes (GPS, Chat, Settings, Feeds), Hand/Mini/Big. **Also works as a paper map** (`M` opens the full‑screen map on the tablet). |
| `SMX_Tablet_<F>_NoMap` / `SMX_Tablet_Base_<F>` | SkyMapX ATAK | Same full tablet, but **not** a paper map: `M` uses your own physical map (see §1, PaperMap). |
| `SMX_Tablet_<F>_Light_GPS` | SkyMapX Light | Reduced GPS‑only tablet: GPS map, Mini display and paper map only — no Chat/Settings/Feeds, no Hand/Big. Always on while in the inventory. |

**K23 (smartphone with ATAK)** (`Prefabs/SMX/K23/<Faction>/`)

| Prefab | What it does |
|--------|--------------|
| `K23_ATAK_<F>` | Full K23 like the full tablet, no paper map. |
| `K23_ATAK_MAP_<F>` | Full K23 that also works as a paper map. |
| `K23_Light_ATAK_<F>` / `K23_Light_ATAK_MAP_<F>` | Light K23: GPS + Mini + Hand only, with or without paper map. |
| `K23_Mount_<F>` | Empty K23 case for the vest (`Shift+T` folds it). Takes one K23. |
| `K23_Mount_K23_ATAK[_MAP][_Light]_<F>` | K23 case with the matching K23 already inside. |

**Cameras (SCX)** — show up in the **Feeds** mode of other devices on the right channels

| Prefab | What it does |
|--------|--------------|
| `SCX_CCTV_<F>` | Stationary CCTV camera for mission makers (place via Zeus / World Editor). Registers itself; can be swivelled from the tablet (±90° left/right, −60°…+20° up/down). |
| `SCX_Cam_Helm_<F>` | Helmet camera (HeadCam), view from the wearer's head. Fixed or swivellable from the tablet, depending on the item (`m_bCanCamRotate`). |
| `Ponos_<F>` (override of the vanilla PONOS accessory) | Turns the vanilla PONOS into a head camera ("HCS"), fixed or swivellable depending on the variant. |
| `SCX_Cam_40mm_UGL_<F>` (M320) / `SCX_Cam-40mm_UGL_GP_<F>` (GP‑25) | **SkyEye ARC‑40**: 40 mm camera grenade for the underbarrel launcher. After firing it deploys the parachute camera. |
| `SCX_Cam_Parachute_<F>` | The camera under the parachute (spawned by the ARC‑40, not used directly). Looks straight down, can be swivelled. |

**ARC‑40 flight (component `SMX_ParachuteMoveComponent`):** after the grenade timer (`TIMER` 8 s in the grenade prefab) the camera descends with its own movement instead of vanilla physics: constant sink rate plus wind drift, the camera stays upright. Tunable on the parachute prefab (category *SMX - Parachute*):

| Attribute | Default | Effect |
|-----------|---------|--------|
| `m_fSinkSpeed` | 5 m/s | Sink rate. Lower = longer flight time / more height. |
| `m_fWindInfluence` | 0.8 | 0 = no drift, 1 = drifts with the full wind speed (more glide distance). |
| `m_fVelocityResponse` | 2 | How fast the speed follows the target. Higher = more direct. |
| `m_fMaxTilt` | 10° | Max. swing before the camera is pulled upright. |
| `m_fCollisionDelay` | 0.5 s | No collision right after spawn (avoids instant destruction). |
| `m_fLandHeight` / `m_fStoppedSpeed` | 0.5 m / 0.1 m/s | Counts as landed below this height or speed (e.g. caught in a tree). |
| `m_fDeleteDelay` | 3 s | Seconds after landing until the prefab is deleted. |

**Trackers (STX)** — appear as BFT markers on the map

| Prefab | In‑game name | What it does |
|--------|--------------|--------------|
| `SMX_STX_SMT-<F>` | Squad Mate Tracker | Tracks **your squad**: puts sub‑channel 1 on your group automatically, active while carried in the inventory. No faction channels. |
| `SMX_STX_UTD-<F>` | UTD Faction Bind | **Utility Tracking Device**: placeable (also on vehicles/objects), stackable. Sends on the faction channels **only while placed**, not while in an inventory. |

**Internal (don't use directly):** `SMX_BFT_MapMarker` (BFT map marker), `SCR_PIPCameraSCX` (camera for Feeds), the overrides under `Prefabs/Override/` (player controller, game mode, editor), `Prefabs/SMX/Tablet/Base/NurOptic/` (inventory preview models only) and `Prefabs/Test_DEV/`.

## 3. Keybinds

See the full table on the [Keybinds](Keybinds) page (category **SkyMap-X** in *Settings → Keybindings*).

## 4. Client settings

There are **two** places to configure SkyMap-X — both per‑player, both saved to `$profile:SMX_settings.bin`:

- **A. The tablet's Settings mode** (`Ctrl+3` on the tablet) — communication channels, device ID/info, zoom, brightness. Saved with the **Save** button.
- **B. The game's Settings menu → "SkyMap-X" tab** (`SMX_UISettingsSubMenu`) — behaviour and appearance options. Saved automatically on each change.

### A. Tablet Settings mode (`Ctrl+3`)

| Setting | Effect |
|---------|--------|
| Device ID | Free‑text ID of your tablet; used for the BFT marker. The server can lock it or force the default (group name). |
| Device info | Free‑text display name; default = your player name. The server can lock it or force the default. |
| Sub‑channel 1–4 (send) | Four freely named text channels for sending; each toggled on/off. |
| Sub‑channel 1–4 (receive) | The same four channels for receiving; each toggled on/off. |
| CIV send / receive | Communication on the civilian channel on/off. |
| Faction send / receive | Communication on the faction/team channel (on by default; auto‑filled with the group name on joining a group). |
| Zoom (slider) | Current / default map zoom. |
| Brightness (slider) | Tablet screen brightness in fixed steps. |
| "Randomly reset channel" button | **WIP** — placeholder, currently no function. |

### B. Game Settings → "SkyMap-X" tab

| Setting | Effect |
|---------|--------|
| Auto start | Tablet powers on automatically at mission start. |
| Auto mode | Tablet opens a mode automatically instead of staying on ON. |
| Default mode | Which content mode the tablet opens in (GPS / Chat / Settings / Feeds). |
| Notification‑tone duration | Length of the chat/notification sound. |
| Mini‑mode offset up / right / size scale | Position and size of the Mini corner display. |
| Squad‑Mate‑Tracker: scale / show name / show icon / transparency | Appearance of squad‑mate markers on the map. |
| Trace line: R / G / B / alpha / width | Color, opacity and width of the distance/trace line on the map. |
| Tablet color (ATAK) | Tablet skin color, from `SMX_ColorTextureConfig` ("Default" + configured entries). |
| K23 mount color | Skin color of the worn K23 mount, same color list. |

## 5. Server settings

Managed server‑side (`$profile:SMX_ConfigV4.Json`, loaded only by the server once at start and replicated to all clients; an old `SMX_ConfigV3.Json` / `SMX_ConfigV2.Json` / `SMX_ConfigV1.Json` is migrated automatically). See [Server & Admin Guide](Server-Admin-Guide).

| Flag | Effect |
|------|--------|
| Allow Mini mode | Enables/disables `Shift+Q` / Mini globally. |
| Allow Big mode | Enables/disables `Shift+E` / Big globally. |
| Allow paper map | Enables/disables the `M` full‑screen map via the tablet. |
| K23 variants of the three flags above | Separate for "K23 loosely carried" vs. "K23 mounted on vest". |
| BFT: show Device ID | Whether the BFT marker shows the device ID (default: on). |
| BFT: show Device info | Whether the BFT marker shows the device info (default: off). |
| BFT: show player name | Whether the BFT marker shows the real player name (default: off). |
| `bftShowAllSquadLeaderMarkers` | Keep vanilla squad‑leader markers visible for tablet users instead of hiding them when the group already has an SMX tracker marker (default: off). |
| `bftShowMarkersOnMap` | Show SMX BFT tracker markers on the normal map (paper map / full‑screen map). `false` hides them there; the tablet's SMX map is unaffected (default: on). |
| Lock Device ID / info | Players cannot edit the Device ID / info (default: off). |
| AutoReinit Device ID / info | Server forces the default name: ID = group name (or player name), info = player name (default: off). Combine with Lock for a fixed name. |

## 6. Known WIP / limitations

- **Quick‑marker** (`Ctrl+F4`): code stub only, currently sets no marker (just hides the UI).
- **Center / Lock‑On** (`Ctrl+F2` / `Ctrl+F3`): marked "WIP" in the keybind menu; the functions work (center + lock on player position) and currently behave identically. They are separate actions on purpose so they can diverge later.
- **Hold‑to‑repeat for the on‑screen Feed buttons** (pan/zoom/brightness via mouse click‑and‑hold in Feed mode) does not exist — only single clicks work (the old, unwired hold code was removed in the Sept 2026 cleanup). Keyboard: `Right‑Ctrl + Arrows` repeat while held (Feeds pan, 100 ms interval); zoom and brightness are one step per key press.
- **BFT tracker ignores power state** (open TODO): loose or powered‑off tablets still get a BFT marker from mission start; normal power‑off does not unregister the BFT marker.
- **Vehicle marker merging is incomplete** (open, not yet fixed): a vehicle with an `SMX_TrackedEntityComponent` hides the device markers (tablet/SMT/UTD) of its occupants and shows "Driver [+N]" instead (checked every 2 s). Gaps: (1) vanilla squad‑leader markers are never hidden by the vehicle — they are only suppressed when a member of that group has an active SMX tracker (and the viewer has an active tablet and `bftShowAllSquadLeaderMarkers` is off), so with occupants from several groups some markers stay separate; (2) occupants without an active tracker are neither hidden nor counted in `[+N]`; (3) vehicles without the component never merge; (4) up to 2 s of single markers after switching a tracker on or changing vehicles. Group membership itself does not decide the merge. The SIDC bridge markers follow the SMX markers (SIDC‑Framework has no vehicle logic of its own). Planned fix: also hide the squad‑leader markers of all occupants and count every occupant.

## 7. Architecture (short)

`SCR_GadgetComponent` → `SMX_MainComponentX` (main hub: widget state, mode/tab state machine `ESMX_Modes` / `ESMX_TabModes`, settings) with singleton managers: `SMX_DeviceManager`, `SMX_ReplicationManager`, `SMX_MenuManager`, `SMX_TabletMarkerManager`. Hand/Mini/Big all render as plain workspace widgets (no `ChimeraMenuBase`) and share the mode‑switch path; Big mode routes clicks through a custom hit‑test. Full detail: the repo `CLAUDE.md`.

The tablet map is replaceable through a map provider (`SMX_MapProviderFactory`); with the bridge addons it shows the SIDC-SecondMap — see [SMX × SecondMap Bridge](SMX-SecondMap-Bridge).
