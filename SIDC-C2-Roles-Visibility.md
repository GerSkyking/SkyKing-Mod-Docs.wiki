# SIDC – C2 — Roles & visibility

> 🇬🇧 English · 🇩🇪 [Deutsche Version](SIDC-C2-Roles-Visibility-DE)

**What is this page about?** Who may do what in C2 and who sees which content: the three groups (players, mission builders, Zeus), plan and project permissions, releases for players and Zeus, the *Builder notes* layer and public links. **For whom?** Mission builders and admins who hand out access — and anyone wondering why they can (not) see something. Overview: [SIDC – C2](SIDC-C2-Command-Control).

All permissions are checked **by the server on every action** (REST and WebSocket); hidden content never leaves the server.

## 1. Two levels of permissions

| Level | Where set | What it controls |
|---|---|---|
| **Global role** `admin` / `user` | admin area → *Users & groups* | admin is **administration only**: create/deactivate users, log, admin area, normal (non-project) plans. No automatic mission builder/Zeus, no access to projects without membership; unknown OIDC users become `user` |
| **may create plans** | checkbox on user or group | may create plans and plan folders, may clone plans |
| **Mission builder** / **Zeus** | checkbox on user or group | the group (see 2). Without a checkbox you are a player. Admin does **not** count as mission builder |
| **Technician** | checkbox on user or group | storage and settings (catalogs, legal texts, restart), users and rights read-only, may create groups without rights. Does **not** include *manage maps* |
| **Manage maps** | checkbox on user or group | import, update and delete maps and map sources without being admin |
| **Plan ACL** | per plan → *Access / sharing* | who may open / edit a plan (see 3) |
| **Project membership** | per project → *Members* | files, tasks, whiteboard, feedback of a project (see 4) — **not** plan access |
| **ORBAT ACL** | per ORBAT → *ORBAT sharing* | who may read/edit an ORBAT and place/move its markers (see [ORBAT](SIDC-C2-ORBAT)) |

Rights given to a **group** are inherited by all its members. `DEFAULT_USER_GROUP` in `.env` puts new users into a group automatically.

- **System group `public`:** every user is an implicit member. It carries no rights and cannot be renamed or deleted; use it to share a plan with everyone.
- **Mission builder in a project:** checkbox on the project member. It applies only to that project and its plans; only a global mission builder can grant it.
- **Who grants rights:** only a **local admin** (account without an OIDC identity). Group rights can only be set by someone who is a member of that group. The bootstrap admin account is protected: it cannot be deleted, and its rights and password are managed through the server configuration only.
- **Rights from OIDC groups (since 1.5.0, optional):** `OIDC_ADMIN_GROUPS`, `OIDC_MISSION_BUILDER_GROUPS`, `OIDC_ZEUS_GROUPS`, `OIDC_CREATE_PLANS_GROUPS`, `OIDC_TECHNICIAN_GROUPS` and `OIDC_MANAGE_MAPS_GROUPS` each bind one right to groups of the identity provider. Every login sets it exactly as the groups say, and the admin area shows it locked for OIDC accounts. Each group grants only its own right. Details: [Admin & install](SIDC-C2-Admin-Install).

## 2. The three groups

| Group | Does | Sees |
|---|---|---|
| **Players** (default) | plan on the map themselves: markers, lines, text boxes, phases | everything for players — plus what mission building explicitly releases to them |
| **Mission builder** | sets the guidelines, plans long‑term (projects, files, tasks, builder phases) and hands work to individuals | **everything** |
| **Zeus** | runs the mission in game | everything for players (read‑only) + the released parts of mission building |

### Who sees what in a plan

| Content | Players | Zeus | Mission builder |
|---|---|---|---|
| Player phases and their markers/lines/text boxes | ✔ | ✔ (read‑only) | ✔ |
| Builder phase | – | only if **released to Zeus** (Zeus may edit there) | ✔ |
| Builder phase **released to players** | ✔ (looks like Base) | ✔ | ✔ |
| **Builder notes & pink stars** (layer) | – | only individually **released to Zeus** ones (view only) | ✔ |
| Yellow stars / normal notes | ✔ | ✔ | ✔ |
| Project area *Mission building* (files, images) | – | – | ✔ |

```mermaid
flowchart TD
    A["Element in a plan"] --> B{"Where does it live?"}
    B -- "player phase,<br/>yellow star, normal note" --> P["Players, Zeus (read-only)<br/>and mission builders see it"]
    B -- "builder phase" --> C{"Released?"}
    C -- "to players" --> P2["Players see it like Base<br/>Zeus and builders too"]
    C -- "to Zeus" --> Z["Zeus sees and edits it<br/>players do not"]
    C -- "no" --> M["Mission builders only"]
    B -- "layer Builder notes<br/>(pink star / note)" --> D{"Released to Zeus<br/>for this note?"}
    D -- "yes" --> Z2["Zeus sees it (view only)<br/>players never"]
    D -- "no" --> M
```

### The view switch (*acting as*)

On the timeline mission builders switch the view: **Player** (preview like a player — only your own stars/notes stay visible) · **Builder** · **Zeus**. Zeus users switch to **Zeus**. In the Zeus view nothing can be placed in player phases. The slider *Opacity player ↔ builder* sets how strongly the other side shows through.

## 3. Plan permissions (ACL)

Open a plan → top right **Access / sharing**. Add users **or** groups with a role:

| Role (UI) | API | May |
|---|---|---|
| **Read** | `viewer` | open the plan, see markers/drawings, read notes & versions, use *Point* |
| **Edit** | `editor` | + the four individual rights **place · move · delete · draw**, rename the plan, save versions |
| **Full (owner)** | `owner` | everything + manage access, public links, restore versions, delete; can override marker locks |

- At least one owner is required. Whoever creates a plan becomes owner.
- **Clone** needs read access to the source plan **and** *may create plans*.
- **Marker lock:** a locked marker can only be changed/deleted by the plan owner; whoever may *move* may lock and unlock.
- Plans **inside a project** keep their own ACL — the project role gives **no** plan rights. Plan folders: create = *may create plans*; rename/move/delete = creator or admin.
- Removing a right or deactivating a user also cuts open WebSocket connections.

## 4. Project permissions

Projects live in the sidebar under **Mission building**. Only **admins and mission builders** create projects; the creator becomes owner.

| Project role | May |
|---|---|
| **Viewer** | read everything; comment, write in task discussions, submit feedback |
| **Editor** | + write files, tasks, whiteboard, milestones, project status; create plans in the project |
| **Owner** | + manage members, rename, archive, delete; manage the external feedback link |

- The tab **Mission building** (files and images) is visible to **mission builders only** — others do not even learn it exists.
- Archived projects are read‑only.
- Adding someone as an **editor** to a project is how you hand parts of the work to individuals — see [Workflows → hand a project to individuals](SIDC-C2-Workflows).

## 5. Releases

| Release | Where | Duration | Effect |
|---|---|---|---|
| **Release to players (acts like Base)** | builder phase → phase notes | permanent until unticked | content appears for players like the Base phase; the phase itself stays hidden; editing remains with mission building |
| **Release to Zeus** (phase) | builder phase → phase notes | **72 h** preselected; *Unlimited* button or own value (empty = unlimited) | Zeus sees the phase in the lower lane and may edit there |
| **Release to Zeus** (single note/star) | eye icon on a pink note/star (hover: *Release to Zeus (72 h)*) | 72 h; more options in the editor | Zeus sees this note (view only) |

Releases can be withdrawn at any time. **Expired releases disappear at the next load** (no push at expiry). Flowchart: [Workflows → release to Zeus](SIDC-C2-Workflows).

## 6. The layer *Builder notes & stars*

In project plans, mission builders choose **Visible to** for every text box and star: *Everyone (normal note)* → lives in a phase like any other element (yellow star) · *Mission builders only* → lies on the layer **Builder notes** (pink star).

- The layer is **a layer, not a phase**: independent of phases, not on the timeline, listed in the **Layers** menu as *Builder notes & stars*, where mission builders can hide or dim it.
- Players never see it; Zeus only individually released notes.
- Everyone else places normal notes in a phase.

## 7. Public links

Owner → **Access / sharing** → **Public link (view only)** → *Create link*. The link `#/p/<token>` opens the plan **without login**.

| Option | Meaning |
|---|---|
| Label (optional) | name in the list |
| *Point* (on by default) | link visitors can show their cursor |
| *Move marker* / *Edit* | optional extra rights for the link (moving, or editing markers, lines and notes) — off by default |
| *Builder* (mission builders only) | include builder phases (visitors then see them too) |
| Days (0 = unlimited) | expiry |
| Scope | *all phases* · *specific phases only* · *time window (plan date)* |

Without extra rights a link is read‑only: map, markers, drawings, notes (also star areas), places, contour/peak layers. *Revoke* invalidates the link immediately (open connections are closed). Live updates only reach a link within its scope and without internal user names.
