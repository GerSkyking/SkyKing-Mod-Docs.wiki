# SkyMap-X — Workflows (step by step)

> 🇬🇧 English · 🇩🇪 [Deutsche Version](SkyMap-X-Workflows-DE)

Which keys and actions, in which order, get you to your goal. All keys are the defaults (rebindable under *Settings → Keybindings → SkyMap-X*, see [Keybinds](Keybinds)). Items are listed in [SkyMap-X → Items / Prefabs](SkyMap-X#items--prefabs).

> **Clicking on the tablet:** In **Big mode** (`Shift+E`) the mouse cursor is always on. In **Hand** and **Mini** mode turn it on with `Alt+Ctrl` first. Then left‑click buttons, lists, checkboxes and text fields.

## 0. Basics: switch on and pick a view

Every other workflow starts here.

```mermaid
flowchart TD
    A["Tablet / K23 in inventory or on vest"] --> B{"Tablet on?"}
    B -- "no" --> C["Ctrl+F1: power on<br/>(≈2 s start-up: loading → connected, start-up sound)"]
    B -- "yes" --> D
    C --> D{"Which view?"}
    D -- "Hand" --> E["Ctrl+F5: take into hand"]
    D -- "Big (≈85 % screen)" --> F["Shift+E<br/>cursor is on automatically"]
    D -- "Mini (corner)" --> G["Shift+Q"]
    E --> H["Ctrl+1 GPS · Ctrl+2 Chat<br/>Ctrl+3 Settings · Ctrl+4 Feeds"]
    F --> H
    G --> H
```

Tip: *Game Settings → SkyMap-X → Auto start / Auto mode* powers the tablet on at mission start and opens your default mode.

## 1. Set up channels (once)

Chat contacts, feeds and BFT markers only show devices whose **sending channels** match your **receiving channels**. Without matching channels the lists stay empty.

```mermaid
flowchart TD
    A["Tablet on (see 0)"] --> B["Ctrl+3: Settings"]
    B --> C["Cursor on<br/>(Big: automatic · Hand/Mini: Alt+Ctrl)"]
    C --> D["Set Device ID / Info<br/>(may be locked or forced by the server)"]
    D --> E["Tick send / receive channels:<br/>Faction, CIV, sub-channel 1–4<br/>(sub-channel = free text, same text = same channel)"]
    E --> F["Click Save"]
```

## 2. GPS map

```mermaid
flowchart TD
    A["Tablet on (see 0)"] --> B["Ctrl+1: GPS"]
    B --> C["Page Down / Page Up: zoom in / out"]
    B --> D["Right-Ctrl + arrow keys: pan"]
    B --> E["Ctrl+F2 / Ctrl+F3: center / lock on own position"]
    B --> F["Ctrl+Page Up / Down: brightness"]
    B --> G["BFT markers of other devices<br/>appear by themselves (channels, see 1)"]
    B --> H["M: full-screen map<br/>(tablet as paper map, or your own map is taken into hand)"]
```

With the bridge addons the tablet map is the SIDC-SecondMap instead of the vanilla map (SIDC markers and drawing work on the tablet); see [SecondMap Bridge](SMX-SecondMap-Bridge).

## 3. Write a chat message

```mermaid
flowchart TD
    A["Tablet on (see 0),<br/>channels set (see 1)"] --> B["Ctrl+2: Chat"]
    B --> C["Cursor on<br/>(Big: automatic · Hand/Mini: Alt+Ctrl)"]
    C --> D{"Contact in the list?"}
    D -- "no" --> E["Click Refresh<br/>or type ≥3 letters into the search field"]
    E --> D
    D -- "yes" --> F["Click the contact<br/>(conversation opens, unread counter resets)"]
    F --> G["Click the message field, type"]
    G --> H["Click Send"]
```

Unread messages are counted per contact in the list; opening the contact resets the counter. Each chat is between exactly two tablets; other mods can read it via the [Chat API](SMX-Chat-API).

## 4. Watch a helmet camera

```mermaid
flowchart TD
    subgraph W["Wearer"]
        A["Wear helmet camera<br/>(SCX_Cam_Helm_* or PONOS)"] --> B["Camera is active automatically<br/>while the wearer carries it"]
    end
    subgraph V["Viewer"]
        C["Tablet on (see 0),<br/>receive channel matches (see 1)"] --> D["Ctrl+4: Feeds"]
        D --> E["Cursor on, click the device<br/>in the list (Refresh / search if missing)"]
        E --> F["Live image; zoom: Page Down / Up<br/>brightness: Ctrl+Page Up / Down"]
        F --> G{"Swivelling camera?"}
        G -- "yes" --> H["Swivel: Right-Ctrl + arrow keys<br/>or the on-screen arrows · Lock button"]
        G -- "no (fixed)" --> I["Image follows the wearer's view"]
    end
    B --> E
```

There are **fixed** and **swivelling** helmet cameras (set per item). A fixed one always shows where the wearer is looking; a swivelling one can also be turned from the tablet.

Cameras can also offer **Fnc1** (target tracking) and **Fnc2** (night vision); the buttons only show if the selected camera has the function. Details: [Camera functions](SMX-Camera-Functions).

## 5. Use the ARC‑40 camera grenade

```mermaid
flowchart TD
    A["Have ARC-40 rounds<br/>(M320: SCX_Cam_40mm_UGL_* · GP-25: SCX_Cam-40mm_UGL_GP_*)"] --> B["Load into the underbarrel launcher<br/>(like any 40 mm round)"]
    B --> C["Fire high over the target area"]
    C --> D["After the grenade timer (≈8 s) the parachute camera deploys<br/>and sinks (≈5 m/s) with wind drift, looking straight down"]
    D --> E["Tablet: Ctrl+4 Feeds"]
    E --> F["Click the ARC-40 camera in the list<br/>(Refresh if missing)"]
    F --> G["Swivel: Right-Ctrl + arrow keys or the on-screen arrows<br/>zoom: Page Down / Up · Lock button: lock the view"]
```

Everyone on a matching receive channel sees the ARC‑40 in their Feeds list — you can spot for the whole squad.
