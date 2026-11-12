# Client Settings Guide

> 🇬🇧 English · 🇩🇪 [Deutsche Version](Client-Settings-Guide-DE)

Per‑player settings for the SkyKing mods, stored in your **player profile** and not controlled by the server.

## SkyMap-X

Two surfaces, both per‑player, both saved to `$profile:SMX_settings.bin` (binary, mission‑persistent). Full detail: [SkyMap-X §4](SkyMap-X).

**A. Tablet Settings mode** (`Ctrl+3` on the tablet, press **Save**):

| Setting | What it does |
|---------|--------------|
| Device ID | Free‑text ID of your tablet; used on the BFT marker (if the server shows it). Greyed out if the server locks it; may be reset to your group name if the server forces it. |
| Device info | Free‑text display name; default = your player name. Greyed out if the server locks it; may be reset to your player name if the server forces it. |
| Sub‑channel 1–4 (send) | Four freely named text channels for **sending**; each on/off. |
| Sub‑channel 1–4 (receive) | Same four channels for **receiving**; each on/off. Determines which other devices' BFT markers / feeds you see. |
| CIV send / receive | Civilian channel comms on/off. |
| Faction send / receive | Faction/team channel comms on/off (on by default; auto‑set to the group name when you join a group). |
| Zoom slider | Default map zoom. |
| Brightness slider | Tablet screen brightness (fixed steps). |
| "Randomly reset channel" button | **WIP** — no function yet. |

**B. Game Settings → "SkyMap-X" tab** (saved automatically on each change):

| Setting | What it does |
|---------|--------------|
| Auto start / Auto mode / Default mode | Tablet powers on / opens a mode automatically at mission start; which mode it opens in. |
| Notification‑tone duration | Length of the chat/notification sound. |
| Notification sound | Which sound plays for chat/notifications; picks from `SMX_Sound_Notification.conf` (10 sounds). Default = "Vibration (Classic)". Selecting an entry plays a preview. |
| Mini‑mode offset up / right / size scale | Mini corner display position and size. |
| Squad‑Mate‑Tracker: scale / show name / show icon / transparency | Squad‑mate marker appearance. |
| Trace line R / G / B / alpha / width | Distance/trace line color, opacity, width. |
| Tablet color (ATAK) / K23 mount color | Skin colors from `SMX_ColorTextureConfig`. |

## SpeedUI

In‑game settings submenu **"Speed UI"** (6 spinboxes + transparency). Saved immediately on every change to `$profile:SpeedUI_Settings.txt` (one value per line).

| Setting | Values |
|---------|--------|
| Show bar (on foot) | on/off |
| Show units (on foot) | on/off |
| Units (on foot) | km/h · m/s · kn · mph |
| Show bar (vehicle) | on/off |
| Show units (vehicle) | on/off |
| Units (vehicle) | km/h · m/s · kn · mph |
| HUD transparency | step value |

There is no toggle keybind — hide the HUD by disabling both "show bar" and "show units".

## SIDC-Framework

Client settings live in the player profile (`SIDC_PlayerProfile`) and the settings menu:

| Setting | What it does |
|---------|--------------|
| Communication channel | Your active channel (Side / Group / Command / Air / Artillery / Infantry / BFT). Changed via the map channel UI. Default = **Side**. |
| Physical channel (`SpinBox_PhysicalMarkerChannel`) | `Map` (default) / `ATAK` / `All`. "All" only offered if the server allows it (`allowAllPhysicalChannel`). |
| Export markers (`SpinBox_ExportMarker`) | Client‑side periodic write of your placed markers to JSON. Independent of the server export. |
| Marker sync interval (`m_iMarkerSyncIntervalMs`) | Interval for the client‑side player‑data / marker export. |
| Personal marker role | Your SIDC "Personnel" role icon (EOD, FO, JFO, MP, observer, sniper, SOF, marksman, medic, signaler, recon, infantry, close protection, riot control, SWAT, demolition, commander, 2IC, rifle, auto‑rifle, HMG, heavy GL, mortar, AT launcher). |
| Favorites | Favorite quick markers (`SIDC_FavoriteMarkerStore` / `SIDC_ListBoxFavoriteStore`). |
| Drawing color / width / opacity | Line & phase‑line style (`SIDC_PhaseLineColorConfig`, `SIDC_PhaseLineWidthConfig`). |

Undo/redo history depth and drawing point spacing are read from `SIDC_ServerDefaultValues.conf` (`m_iMaxUndoHistorySize` = 10, `m_iMaxRedoHistorySize` = 10, `m_fDrawingPointSpacingMeters` = 5) — see [Server & Admin Guide](Server-Admin-Guide).

## Throw Back Grenade

**No client settings** and no in‑game menu. See [Throw Back Grenade](Throw-Back-Grenade).
