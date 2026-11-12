# SIDC – C2 — Getting started

> 🇬🇧 English · 🇩🇪 [Deutsche Version](SIDC-C2-Getting-Started-DE)

**What is this page about?** Your first ten minutes in C2 — one path for **players**, one for **mission builders**, one for **admins**. **For whom?** New users. Each step links to the page with the details. Overview: [SIDC – C2](SIDC-C2-Command-Control).

## 1. For everyone: log in and find your way

1. Open the C2 address in the browser and log in (local account or *Sign in with OIDC*, if your server offers it).
2. The **sidebar** on the left: **Plans** · **Mission building** (projects) · **Chat** · **Trash**; mission builders also see **Libraries → ORBAT library**, admins **Administration**.
3. Top right: theme (dark / light / system) and language (DE / EN). The **gear** (Settings) holds keyboard shortcuts, marker display, notifications and API tokens.

## 2. Players: your first plan

```mermaid
flowchart TD
    A["Sidebar: Plans"] --> B{"Plan already shared with you?"}
    B -- "yes" --> C["Click the plan in the list"]
    B -- "no" --> D["Create new plan:<br/>1. name · 2. map · 3. folder"]
    D --> C
    C --> E["Pick the phase on the timeline"]
    E --> F["Space: place marker<br/>D: line · T: text box"]
    F --> G["Others see every change live"]
```

1. **Open a plan:** sidebar **Plans** → click a plan. Plans shared with you appear there; plans of projects appear under **Projects → project name → plan**.
2. **Create one** (needs *may create plans*): **Create new plan** → *1. Plan name* → *2. Map* (cannot be changed later) → *3. Location (folder)* → **Create plan** (or **Create + set access**).
3. **Pick a phase** on the timeline at the top. New elements land in the **active phase**.
4. **Plan on the map** with the toolbar on the left (only with edit rights):

   | Key | Tool |
   |---|---|
   | `W` | Pan the map (click a marker = edit) |
   | `Space` | Place marker: click the position, then choose the symbol |
   | `D` | Draw line (click points, double‑click / green tick = done) |
   | `T` | Text box (Markdown) |
   | `A` | Point — your cursor appears for everyone |
   | `Q` / `E` | Undo / redo |

5. **Find something:** magnifier or `Ctrl+F` / `/`.
6. **Help:** the **?** button shows all keys (they are rebindable in the gear).

More: [Map & tools](SIDC-C2-Map-Tools) · [Workflows](SIDC-C2-Workflows).

## 3. Mission builders: your first mission

```mermaid
flowchart TD
    A["Mission building:<br/>New project"] --> B["Members:<br/>add people or groups"]
    B --> C["Tab Mission building:<br/>new file from a template"]
    C --> D["Tab Plans: create a plan"]
    D --> E["In the plan: Mark a spot<br/>stars, tasks, notes"]
    E --> F["Builder phases:<br/>guidelines only you see"]
    F --> G["Release to players<br/>or to Zeus (72 h)"]
```

1. Sidebar **Mission building** → **New project** → name and description → **Create project**. You are the owner.
2. **Members** tab: add users or groups as *Viewer* or *Editor*.
3. **Mission building** tab: **New document** (dialog *New file*) with a template (mission concept, 5‑paragraph order, briefing, character, faction, place, scene).
4. **Plans** tab: create a plan (it keeps its own *Access / sharing*).
5. In the plan use **Mark a spot** (map pin with star) to tie places to tasks, sticky notes or directory entries.
6. Put guidelines into **builder phases** (lower timeline lane) and release them when ready.

Step by step: [Workflows → build a mission](SIDC-C2-Workflows) · project tabs: [Projects](SIDC-C2-Projects) · who sees what: [Roles & visibility](SIDC-C2-Roles-Visibility).

## 4. Zeus: during the mission

1. The admin ticks **Zeus** on your user or group.
2. In the plan switch the timeline view to **Zeus**. Player content is read‑only for you.
3. Builder phases released to Zeus appear in the lower lane — you may edit there. Individually released pink notes/stars are view‑only.

Details: [Workflows → work as Zeus](SIDC-C2-Workflows).

## 5. Admins: set up the server

1. Deploy the Docker stack and log in with `BOOTSTRAP_ADMIN_USER` / `BOOTSTRAP_ADMIN_PASSWORD`.
2. **Administration → Settings:** upload the SIDC catalogs and import at least one **map package**.
3. **Users & groups:** create users/groups, tick *may create plans*, *Mission builder*, *Zeus*.

Details: [Admin & install](SIDC-C2-Admin-Install).
