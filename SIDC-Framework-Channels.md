# SIDC-Framework — Channel System

> 🇬🇧 English · 🇩🇪 [Deutsche Version](SIDC-Framework-Channels-DE)

> Source: `Configs/SIDC_ChannelConfig.conf`, `Configs/SIDC_PhysicalChannelConfig.conf`, `Scripts/Game/SIDC/MarkerConfig/SIDC_Channel*.c`.

## 1. Two independent layers

| Layer | Config | What it does |
|-------|--------|--------------|
| **Communication channel** | `SIDC_ChannelConfig.conf` | The channel a marker is *published* on. Others see it based on **visibility‑percentage** rules between the sender's channel and the viewer's channel. |
| **Physical channel** | `SIDC_PhysicalChannelConfig.conf` | A hard gate on top: `Map` (default), `ATAK`, or `All`. A player only sees markers whose physical channel matches theirs — unless they are on `All` and the server allows it (`allowAllPhysicalChannel`). |

`SIDC_ChannelVisibilityResolver.ResolvePercent()` combines both: the physical gate is applied first, then the communication‑channel visibility percentage.

## 2. Communication channels

Each `SIDC_ChannelEntry` has a name, a language key, a **scope** (`ALL`, `SIDE`, `GROUP`), an optional `m_bIsDefault`, an optional `m_sCategoryKey`, and a list of `m_aVisibilityRules`. A visibility rule = "a marker on **this** channel is visible to a viewer on `m_sTargetChannelLanguageKey` at `m_fVisibilityPercent` %".

| Channel | Scope | Default | Notes |
|---------|-------|---------|-------|
| **All** | `ALL` | | Everyone. |
| **Command** | `SIDE` | | Visible to Group 50 %, Air 50 %, Artillery 50 %. |
| **Group** | `GROUP` | | Only the player's own group. |
| **Side** | `SIDE` | ✅ default | Visible to Group 25 %, All 5 %, Command 50 %. |
| **Air** | `SIDE` (category `Air`) | | Air 100 %, Side 50 %, Artillery 10 %, Group 75 %. |
| **Artillery** | `SIDE` (category `Air`) | | Side 50 %, Air 10 %, Group 75 %. |
| **Infantry** | `SIDE` | | Artillery 25 %, Air 10 %, Group 50 %. |
| **BFT – Blue Force Tracking** | `SIDE` | | Artillery 25 %, Air 10 %, Group 50 %. |

> "Visibility percent" is a per‑marker roll — a marker on *Side* shows to a *Group*‑channel viewer 25 % of the time, giving a deliberately noisy / partial common picture between channels. 100 % = always, absent rule = never (outside the same channel).

## 3. Physical channels

| Entry | Language key | Flag |
|-------|--------------|------|
| **Map** | `#SIDC-Channel-Physical-Map` | `m_bIsDefault 1` |
| **ATAK** | `#SIDC-Channel-Physical-ATAK` | |
| **All** | `#SIDC-UI-text_All` | `m_bIsAllChannel 1` |

Server flags that govern the physical layer (replicated to clients so the spinbox can decide what to offer):

- `allowAllPhysicalChannel` — if off, the "All" entry is hidden everywhere and the physical gate is always enforced, even for a player locally stuck on "All".
- `allPhysicalChannelIsDefault` — if on (and the above is on), fresh profiles start on "All".

## 4. Changing your channel

- Communication channel: the map channel UI (`SIDC_Map_Channel_UI` / `SIDC_ChangeChannelController`).
- Physical channel: `SpinBox_PhysicalMarkerChannel` in the settings menu (`SIDC_PhysicalChannelConfig.PopulateSpinBox()`).

## 5. Tuning for admins

To change the visibility matrix, edit `Configs/SIDC_ChannelConfig.conf` in the mod and rebuild — the channel config is **not** part of `Settings.json` and is not runtime‑editable. Add / remove `SIDC_ChannelVisibilityRule` blocks under the relevant `SIDC_ChannelEntry`.
