# Keybinds — all SkyKing mods

> 🇬🇧 English · 🇩🇪 [Deutsche Version](Keybinds-DE)

All keys are **default bindings** and are rebindable in *Settings → Keybindings* under the category named below. Names in parentheses are the raw config input constants (`KC_*` = US‑QWERTY scancode positions, **not** layout‑aware).

## SkyMap-X — category "SkyMap-X"

| Key (default) | Action | Usable in | Note |
|---|---|---|---|
| `Ctrl + F5` | Take tablet into hand / stow | ONtab ↔ HANDtab | With the K23 mount it only flips a flag, no physical stow |
| `Ctrl + F1` | Power the tablet on | OFFtab | Starts the start‑up timer (`m_fStartUpTime`, default 2000 ms) |
| `Alt + Ctrl` | Toggle mouse cursor | HANDtab, MINITab | Auto‑on in BIGtab, no manual toggle needed |
| `Left mouse` | Click in cursor mode | HANDtab, MINITab, BIGtab | Repeats while held (every 250 ms) |
| `Ctrl + 1` | Mode: GPS | HAND/MINI/BIG tab | |
| `Ctrl + 2` | Mode: Chat | HAND/MINI/BIG tab | |
| `Ctrl + 3` | Mode: Settings | HAND/MINI/BIG tab | |
| `Ctrl + 4` | Mode: Feeds | HAND/MINI/BIG tab | |
| `Shift + T` | Fold/unfold K23 mount | K23 only (on vest) | Own context, independent of the tablet gadget |
| `Shift + Q` | Toggle Mini mode | ONtab, HANDtab, BIGtab | Server‑disableable (`m_bIsTabMiniAllow`) |
| `Shift + E` | Toggle Big mode (85 % screen) | ONtab, HANDtab, MINITab | Server‑disableable (`m_bIsTabBigAllow`) |
| `Page Down` | Zoom map/feed in | GPS map or Feeds camera | |
| `Page Up` | Zoom map/feed out | GPS map or Feeds camera | |
| `Ctrl + Page Up` | Brightness up | anywhere (in Feeds: camera image) | |
| `Ctrl + Page Down` | Brightness down | anywhere (in Feeds: camera image) | |
| `Right‑Ctrl + Arrow Up/Right/Down/Left` | Pan map/feed N/E/S/W | GPS or Feeds | Repeats while held |
| `Ctrl + F4` | Set quick marker | anywhere | **WIP** — currently only hides the UI, sets no marker |
| `Ctrl + F3` | Lock map to player position (lock‑on) | anywhere | Flagged "WIP"; works but marked as needing rework |
| `Ctrl + F2` | Center map on player position | anywhere | Same status as lock‑on; currently behaves identically to it, kept as a separate action on purpose |

**Feeds mode (keyboard):**
- `Right‑Ctrl + Arrow keys` swivel the selected camera (5° per step by default, one step every 100 ms while held). Ignored while the camera is locked. Synced to other players like the on‑screen buttons.
- `Page Down` / `Page Up` zoom the camera one step per key press (no repeat while held — same as on the map). Works in Hand, Mini and Big mode, also with the mouse cursor active.

**Not in the "SkyMap-X" category but relevant:**
- `M` (game "GadgetMap" key) opens the PAPERMap tab mode if the paper map is allowed (`m_bIsTabNormalPaperMapAllowOnPrefab`). Otherwise it stows the tablet, puts your own physical map in your hand and opens it — only if you carry a map. Press `M` again to close.
- `Esc` ("MenuBackKeybind") fully exits cursor mode in Big mode (closes Big mode); otherwise it only disables the cursor.

> **Update note (Sept 2026):** the internal action names of the SkyMap-X keybinds were renamed (typo fix `Devive` → `Device`, `Curser` → `Cursor`). Reforger stores custom bindings by action name, so **customised SkyMap-X keybinds are reset to their defaults once** — re‑bind them under *Settings → Keybindings → SkyMap-X*. Default keys are unchanged.

## SpeedUI

SpeedUI has **no keybinds**. The HUD is shown/hidden through *Settings → Speed UI*. See [SpeedUI](SpeedUI).

## SIDC-Framework — category "SIDC"

Active on the **open map** (`MapContext`) and in the SIDC sub‑menus.

| Key (default) | Action | Context(s) |
|---|---|---|
| `Ctrl + T` (`KC_LCONTROL` + `KC_T`) | Open Quick‑Marker menu (`SIDC_Add_Marker_UI`) | MapContext, debug‑marker menu |
| `Ctrl + D` (`KC_LCONTROL` + `KC_D`) | Toggle line‑drawing mode (`SIDC_Framework_Drawing`) | MapContext, drawing menu |
| `Left mouse button` (`mouse:button0`) | Place a line point (`SIDC_Framework_Drawing_Draw`) — 2 points = segment, more = chain | drawing menu |
| `Shift` (`KC_LSHIFT`) | Bridge / chain marker (`SIDC_Bridge_Marker`) | MapContext, drawing & debug menu |
| `I` (`KC_I`) | Inspect marker under cursor (`SIDC_Inspect_Marker`) | MapContext, inspection menu |
| `Ctrl + S` (`KC_LCONTROL` + `KC_S`) | Save marker set (`SIDC_Framework_Save_Marker`) | MapContext, save menu — server‑gated |
| `Ctrl + L` (`KC_LCONTROL` + `KC_L`) | Load marker set (`SIDC_Framework_Load_Marker`) | MapContext, load menu — server‑gated |
| `Ctrl + Z` — bound as `KC_LCONTROL` + `KC_Y` * | Undo (`SIDC_Framework_Undo`) | MapContext, drawing menu |
| `Ctrl + Y` — bound as `KC_LCONTROL` + `KC_Z` * | Redo (`SIDC_Framework_Redo`) | MapContext, drawing menu |
| `X` (`KC_X`) | Clipboard copy (`SIDC_Framework_X`) | MapContext, debug menu |
| `C` (`KC_C`) | Clipboard paste (`SIDC_Framework_C`) | MapContext, debug menu |
| `V` (`KC_V`) | Clipboard action (`SIDC_Framework_V`) | MapContext, debug menu |
| `Shift + T` (`KC_LSHIFT` + `KC_T`) | Debug: change player side (`SIDC_Debug_Change_Side_Player`) | MapContext |

\* **QWERTZ note:** `KC_*` constants map to physical **US‑QWERTY** positions. On a German keyboard Y and Z are swapped, so scancode `KC_Y` is the "Z"‑labelled key and `KC_Z` is the "Y"‑labelled key. Undo binds `KC_Y` and Redo binds `KC_Z` — deliberately, so they sit on the German "Z" and "Y" keys (project's target audience), not the US‑QWERTY scancode positions.

### SIDC menu contexts (priority 66, `MenuBack`/`MenuBackKeybind`/`MenuBackHold` = leave menu)

`SIDC_FrameworkDebugMarkerMenu`, `SIDC_Framework_Inspection_Menu`, `SIDC_Framework_LoadMarker_Menu`, `SIDC_Framework_SaveMarker_Menu`, `SIDC_Framework_Drawing_Menu`.

## Throw Back Grenade — category "TBG"

| Key (default) | Action | Context | Note |
|---|---|---|---|
| `Ctrl + X` (`KC_LCONTROL` + `KC_X`) | Throw the carried grenade (`TBG_Throw`, "Throw Granade") | `TBG_Action` (priority 100) | The normal grenade‑throw input also throws it |

Picking up a grenade is a **world action** ("Pick Up and Throw Grenade"), not a keybind — use your normal interact key. See [Throw Back Grenade](Throw-Back-Grenade).
