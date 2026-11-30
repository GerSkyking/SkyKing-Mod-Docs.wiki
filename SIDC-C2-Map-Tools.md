# SIDC – C2 — Map & tools

> 🇬🇧 English · 🇩🇪 [Deutsche Version](SIDC-C2-Map-Tools-DE)

**What is this page about?** Reference for the plan view: toolbar and keys, top bar, timeline, marker wizard, text boxes and images, the *Map* and *Layers* menus (incl. contour lines/elevation points), search and settings. **For whom?** Everyone who works on the map. Step‑by‑step guides are on [Workflows](SIDC-C2-Workflows); overview: [SIDC – C2](SIDC-C2-Command-Control).

## 1. Toolbar (left)

The drawing tools appear only with edit rights; *Map*, *Layers*, *ORBAT in plan* are always there.

| Tool | Key | What it does |
|---|---|---|
| **Pan the map** | `W` | pan/zoom/rotate; click a marker = edit; middle mouse button on a marker drags it; select lines/measure lines; right‑click = menu with the other tools at that spot (right‑drag rotates) |
| **Point** | `A` | your cursor appears for everyone (player colour, yellow ring), map is locked; right mouse button draws an arrow. Also for viewers |
| **Draw line** | `D` | straight segments; double‑click / green tick = done, right‑click / Esc = discard; clicking the green start point (from 3 points) closes it to a **named area**; colour, width, phase, *More phases*, layer in the menu |
| **Dot** | `P` | places a simple dot with every click (tool stays active): colour from the line palette or any colour via the dashed swatch, size small/medium/large, optional text next to the dot, phase, *More phases*, layer in a movable/pinnable menu like the line menu; click a dot (pan) → drag to move, gear = colour/size/text/phase/layer, trash deletes; undo/redo, eraser and search (by text) work like for lines |
| **Move marker** | `M` | drag markers with the left button (mainly touch; the button shows on mobile) |
| **Ruler** | `F` | any number of points, segment + total length (with 3D height); double‑click / green tick = done, right‑click / Esc = discard; measure lines stay, with phase/layer menu |
| **Eraser** | `S` | deletes markers, lines, dots and measure lines inside a circle (size adjustable, panel movable/pinnable) |
| **Text box** | `T` | Markdown note on the map (collapsible, fixed size or scaling with the map, resize at the edges) |
| **Place marker** | `Space` | click the position first, *then* the wizard opens; cancelling keeps the mode |
| **Mark a spot** | – | mission builders, project plans only: drops a **star**, then asks *What is here?* — see [Workflows](SIDC-C2-Workflows) |
| **Map** | – | base‑map menu (section 6) |
| **Layers** | – | layer menu (section 7) |
| **ORBAT in plan** | – | linked ORBATs, place units on the map — see [ORBAT](SIDC-C2-ORBAT) |
| **Favorites** | `R` | place saved markers (with colour) |

The middle mouse button pans the map in every other tool. Panels can be moved and pinned.

Added since version 1.1:

- **Lines and areas:** insert intermediate points, fill pattern (diagonal, vertical, horizontal, crossed, solid) and fill strength, colour from the palette or freely chosen, also when editing later.
- **Ruler:** measuring lines are saved and synchronised for everyone, with phase, additional phases and layer. Undo, eraser and vertex editing work as for drawn lines.
- **Rotate markers:** drag on the marker with the right mouse button held down.
- **Area around a marker:** a line or area with its own colour, pattern and strength; settings via the gear icon. The public view shows these areas too.
- **Marker wizard:** remembers the last settings, full-text search for modifiers.
- **Copy phase:** the button next to *+ Phase* copies a phase into another plan or another phase; the ORBAT link is kept.
- **Map labels** stay half visible under areas; the timeline uses the full width.

### Other keys

| Key | Action |
|---|---|
| `Q` / `E` | undo / redo (own actions: move, edit, lock, lines) |
| `X` / `C` / `V` | cut / copy / paste marker |
| `←` / `→` | previous / next phase |
| `Y` | phase notes |
| `N` | map to north |
| `I` | info window for the marker under the mouse (hover a marker first) |
| `M` | move marker — pressing it again switches the mode off |
| `Ctrl+F` or `/` | search the plan |
| `Esc` | cancel / close window |

All tool keys are rebindable: gear → *Keyboard shortcuts (tools)* (click a key, press the new key, `Esc` cancels). The **?** button (*Help – keys & functions*) always shows the current layout.

## 2. Top bar

| Element | Function |
|---|---|
| **3D** | tilt on/off (in 2D only rotation) |
| **Lock Rotation** / compass **↑** | lock map rotation (always north‑up) / click = face north |
| **Undo / Redo** | as `Q` / `E` |
| **Date/time** | timestamp for screenshot and briefing (empty = now) |
| **Camera** | screenshot of the map (no controls); ▾ = options *Resolution* / *Format* |
| **Briefing** | *Briefing as PDF (one page per phase)* |
| **Map label language** | language of the place names (13 languages, independent of the UI language) |
| **Magnifier** | *Search the plan* (section 9) |
| **Presentation mode** | full screen, map + phase switcher only |
| **Version history** | save / restore versions |
| **Help** | keys & functions |
| **Gear** | settings (section 10) |
| **Access / sharing** | permissions and public links (owner) |
| Cursor display (right) | world X / Y and elevation under the mouse pointer (also in 2D) |
| **UI Scale** | marker and text size just for you (collapsible box) |

On narrow screens part of the top bar moves into a *Menu* button.

## 3. Timeline (below the top bar)

- **Phases** as bars: click = select, drag = move, edges = duration, double‑click = phase notes. **+ Phases** adds a player phase. The first phase **Base** is locked. *H‑hour (operation start)* sets the time reference.
- **Two lanes:** player phases (top) and builder phases (bottom, mission builders only; extra *Sub‑phases* such as 1.1 possible).
- **View switch** *acting as*: **Player** · **Builder** · **Zeus** (see [Roles & visibility](SIDC-C2-Roles-Visibility)).
- Sliders: *Visibility of other phases* (0 % = hidden) and *Opacity player ↔ builder*.
- Zoom with the +/– buttons or `Ctrl` + mouse wheel. On phones the timeline is replaced by a phase dropdown.
- **Phase notes:** movable, resizable window, Markdown with images, one tab per phase, auto‑saved. For builder phases the release options are here (*Release to players*, *Release to Zeus*).

## 4. Marker wizard

| Part | Content |
|---|---|
| **Quick menu** | affiliation → category (marked with ↳) → symbol; **Place** button also at the top next to *← back* |
| **Catalog** | full search through `SIDC_AllMarkersCatalog.json` |
| **Marker builder** | dropdowns for category / marker / identity / echelon / modifiers, each with search, live preview + SIDC display; *SIDC number (full or partial)* → *Place best match* |
| Fields | *Unit text (amplifier)*, *AI / extra text*, *Direction*, colour, *Tactical layer* (default *Auto*), *Locked*, *Timestamp* |
| **Advanced (modifiers)** | dropdowns *Modifier 1*, *Modifier 2*, *HQ / Task Force / Dummy*, *Condition / capability* — read from `SIDC_ModifierCatalog.json` |

Only the four affiliations friend / hostile / neutral / unknown. Line symbols (and line‑building favorites) repeat until a **right‑click**. **Text‑only markers** (*Special → Clear for Text*) show only text with a free text colour. A marker colour tints the black parts of the symbol (frame colours stay).

### Label, hover, edit

- **Permanent label** under every marker: unit text (else the catalog symbol name) + the set modifiers. Toggle in gear → *Marker display* → *Show marker text*.
- **Hover:** creator, phase and layer + quick buttons **Delete** (with confirmation) · **Move** · **Edit**. *Detailed marker info on hover* (gear) adds the long description.
- **Edit window** (click outside / `Esc` closes): unit & extra text, *Icon rotation (°)*, *Icon size (everyone)*, phase + *More phases*, layer, *Locked*, modifiers, *ORBAT node* (mission builders), **Clone**, **★ Favorite**, **Delete**.

### Symbol rendering

Primary: **milsymbol.js** (`standard: "APP6"`, 30‑digit SIDC). Fallback: a pre‑rendered PNG from the catalog. Last resort: a coloured dot. **Direction arrows** are vector geometry, oriented like ATAKmaps (air = extended line + arrowhead, ground = fixed stem + rotating arrow).

| SIDC position (0‑based) | Field | Set by |
|---|---|---|
| 3 | affiliation (identity) | marker selection |
| 6 | status / condition | modifier 4 |
| 7 | HQ / task force / dummy | modifier 3 |
| 8–9 | echelon | land units only |
| 10–15 | main icon (entity/type/subtype) | catalog |
| 16–17 / 18–19 | modifier 1 / 2 | *Advanced* |

## 5. Text boxes, Markdown toolbar, images

- **Text box** (`T`): Markdown; empty boxes are discarded on save. In project plans mission builders choose *Visible to* (see [Roles & visibility](SIDC-C2-Roles-Visibility)). Link codes (`{{doc:…}}` …) render as chips; the toolbar button *Insert link* inserts them.
- **Markdown toolbar** (keyboard icon above every Markdown field): bold, italic, strikethrough, highlight, code, maths, comments, headings, lists, task lists, quote, callouts, divider, table, link.
- **Images** (side panel *Images*): *Upload image* (PNG, JPEG, GIF, WebP), caption (hover tooltip), Markdown note, phase; drag onto the map to place — several placements, move/scale, *Scale with the map*; click = lightbox. Images automatically belong to the plan's project.

## 6. Menu *Map* (base map)

Satellite, *Sat (simplified)*, Grid, Buildings, Roads & trails, Water, Power lines, Trees, Places, Contour lines, Elevation points — each with an **opacity slider** (stored per user/browser). The layers come from the map package; missing files simply do not show.

### Contour lines & elevation points

Both are derived from the game heightmap, **pre‑computed once in the ATAKmaps importer** (`pipeline/terrain_features.py`, numpy/scipy only) and shipped in the map package as `contours.geojson` / `peaks.geojson`. ATAKmaps viewer and C2 only display them; default **off**.

| Layer | How it is built |
|---|---|
| **Contour lines** | vectorised marching‑squares on a 2 m grid, one line every 10 m, every 5th line bold + labelled (white text, black outline), Douglas‑Peucker‑simplified |
| **Elevation points** | *local* prominence (Prim bottleneck search within a radius) on a 4 m grid, hard prominence cut‑off + spatial non‑maximum suppression, rough shape class (hill / ridge / plateau / dominant peak); rendered as `▲ NNN m` |

The parameters (contour interval, bold interval, min. prominence, min. distance, search radius, work‑cell size) are in the importer's *Heightmap CSV* box. The button **"Nur Höhenlinien / Höhenpunkte neu berechnen"** regenerates the two files without re‑tiling; then re‑export the map package and re‑upload it to C2. For **more** elevation points: lower *min. distance* (biggest lever, e.g. 250 → 130) and *min. prominence* (e.g. 20 → 12), optionally the *search radius* (300 → 150).

## 7. Menu *Layers*

- **Automatic** (by identity): BLUFOR · REDFOR · Civilian / GREENFOR · Unknown.
- **Custom layers** per plan (*New layer …* → *Create*; editors). Markers, lines and measure lines are assigned via *Tactical layer* (*Auto* = automatic layer). Deleting a layer keeps its elements.
- In project plans for mission builders: **Builder notes & stars**.
- Checkboxes and opacity apply **only to you**.

## 8. ViewCube & navigation

ViewCube bottom right: *Top view* / N / S / E / W / corners, drag = rotate/tilt, home = default view (north, top‑down). *Top view* also aligns the map to north. Map boundaries keep the camera on the map. Windows, dialogs and movable panels that are taller than the screen scroll only when they are actually cut off.

## 9. Search the plan

Magnifier, `Ctrl+F` or `/`. Searches markers (label, extra text, symbol name), notes and star pins (incl. linked places/titles), named lines/areas, dots (text), map images (name, file, note), map places and phases — case‑insensitive, umlaut‑tolerant, text start before word start before partial match. Result list with type icon, name and phase/layer; arrow keys / Enter / click fly there and highlight ~3 s; switches phase or shows a hidden layer if needed. Only what your current view may show. Step by step: [Workflows → search](SIDC-C2-Workflows).

## 10. Settings (gear)

| Section | Content |
|---|---|
| Colour scheme / language | dark / light / system; DE / EN |
| *Display name* | shown to others instead of the login name |
| *Keyboard shortcuts (tools)* | rebind keys, *Reset* |
| *Top bar size* | scale of the upper bar |
| *Marker display* | *Show marker text*, *Detailed marker info on hover* |
| Map | adjust sat image (brightness, contrast, saturation), road colours |
| *Notifications* | external channels — see [Chat & notifications](SIDC-C2-Chat-Notifications) |
| *API tokens* | tokens for the ATAKmaps client — see [Admin & install](SIDC-C2-Admin-Install) |
| *My data* | *Download my data (.zip)*, *Delete account* |
