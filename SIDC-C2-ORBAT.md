# SIDC – C2 — ORBAT

> 🇬🇧 English · 🇩🇪 [Deutsche Version](SIDC-C2-ORBAT-DE)

**What is this page about?** The **ORBAT library**: order‑of‑battle trees with planned and current strength, status sync with markers on the map, and how much of an (enemy) force players get to see. **For whom?** Mission builders who prepare forces; players see the released view in plans. Overview: [SIDC – C2](SIDC-C2-Command-Control).

## 1. Idea in short

- An **ORBAT** is a global unit tree (e.g. company → platoons → squads) with one affiliation. It is **timeless**: losses are tracked through status and strength, not through versions.
- The same ORBAT can be active in **several plans** — strength and status are shared.
- Units can be placed on the map as markers; marker and unit stay linked (status, losses).
- Per unit you decide what players may see (existence, type, strength) — ideal for reconnaissance pictures of the enemy.

```mermaid
flowchart TD
    A["Libraries: ORBAT library"] --> B["Create ORBAT,<br/>build the unit tree"]
    B --> C["Per unit: planned strength,<br/>release to players"]
    C --> D["In the plan: ORBAT in plan,<br/>Add ORBAT"]
    D --> E["Place units on the map<br/>(builder phase)"]
    E --> F["Status and losses<br/>sync marker and unit"]
    E --> G["Players see the released view"]
    F --> H["Briefing PDF: page Force overview"]
```

## 2. ORBAT library

Sidebar **Libraries → ORBAT library** (mission builders only).

| Action | How |
|---|---|
| New ORBAT | name + affiliation: *Friend (BLUFOR)*, *Hostile (OPFOR)*, *Neutral (GREENFOR/INDFOR/civilian)*, *Unknown* |
| Units | *＋ Root unit*, *Sub‑unit*, *Clone unit (with sub‑units)*, *Edit unit*, delete (with sub‑units) |
| Tree | org chart top‑down; *Expand/collapse one level* or the whole sub‑tree; drag & drop to re‑attach |
| Symbol | *Choose symbol …* (marker builder) or *SIDC code …* |
| Export / import | **Export** saves the ORBAT with its tree as a JSON file (anyone who can view it; no shares or database IDs). **Import ORBAT** creates a *new* ORBAT from such a file (mission builders; up to 5000 units; file from a newer version is rejected) — e.g. to move forces to another server |
| Sharing | *ORBAT sharing*: users/groups with *Read* or *Edit*; checkboxes *place* / *move* for the map link |

The affiliation sets the identity digit of **all** unit SIDCs and linked markers. Deleting an ORBAT: creator or admin.

## 3. Strength and status

| Field | Meaning |
|---|---|
| *Planned strength* (maximum strength) | target strength, free value |
| *Current strength* | actual strength, freely editable (+/−) |
| *Strength of this marker* | units represented by one linked marker |
| *Status* | *operational* / *damaged* / *destroyed* = SIDC status digit 6 |
| *Total strength* | sum over the leaf units (shown in library and plan) |

- **Status sync in both directions:** change a marker's status → the linked unit takes the worst status; change a unit's status → all linked markers get the SIDC status digit.
- **Losses:** if a linked marker becomes *destroyed*, the unit's current strength drops by the marker's strength; *revived* raises it again.
- Destroyed units/markers stay visible (semi‑transparent / greyed), they do not disappear. Display e.g. "10 / 14".

## 4. ORBAT in a plan

1. In the plan: toolbar button **ORBAT in plan** → pick an ORBAT → **Add ORBAT** (mission builder with access).
2. From then on **all players of the plan** see the ORBAT (read‑only): an **own‑side** ORBAT (affiliation *Friend*, e.g. BLUFOR) **completely**, an enemy / neutral / unknown ORBAT only in its **released** view (see 5). Mission builders see everything.
3. Expand the tree and use **Place on map** on a unit → a marker with the unit's SIDC is placed and linked. Alternatively link an existing marker in the marker editor via **ORBAT node** (mission builders).
4. A unit can have several markers (e.g. three platoons under one node).
5. Who may place or move ORBAT markers is set **per ORBAT** (*place* / *move*), not by the plan ACL. Players may not move or place enemy markers.

## 5. Releasing to players

The release settings only matter for **enemy, neutral and unknown** ORBATs — players always see their own side (*Friend*) in full.

Per unit, freely combinable:

| *visible to players* | *show type/symbol* | *released strength* | Players see |
|---|---|---|---|
| off | – | – | nothing |
| on | off | strength hidden | "enemy forces of unknown type/strength" (existence only) |
| on | on | strength hidden | symbol type, strength unknown |
| on | on | e.g. 50 % (default) | symbol type + about 50 % of the planned strength |
| on | on | 100 % | full view |

Markers of released units in a builder phase appear for players on the paired player phase: if the type is hidden reduced to a generic hostile symbol, without texts, locked and semi‑transparent. This also applies to public links. Known limit: live movement of such a marker reaches players only at the next load.

## 6. Briefing

The **Briefing PDF** gets an extra page **Force overview** as a rendered tree — only units that have a marker on the map. Builder briefing: full state; player briefing: released view.
