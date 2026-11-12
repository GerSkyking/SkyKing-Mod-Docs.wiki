# SkyMap-X — Abläufe (Schritt für Schritt)

> 🇩🇪 Deutsch · 🇬🇧 [English version](SkyMap-X-Workflows)

Welche Tasten und Aktionen in welcher Reihenfolge zum Ziel führen. Alle Tasten sind die Standardbelegung (änderbar unter *Einstellungen → Tastenbelegung → SkyMap-X*, siehe [Keybinds](Keybinds-DE)). Die Items stehen unter [SkyMap-X → Items / Prefabs](SkyMap-X-DE#items--prefabs-1).

> **Klicken am Tablet:** Im **Big-Modus** (`Shift+E`) ist der Mauszeiger immer an. Im **Hand**- und **Mini**-Modus zuerst mit `Alt+Strg` einschalten. Dann per Linksklick Buttons, Listen, Checkboxen und Textfelder bedienen.

## 0. Grundlage: Einschalten und Ansicht wählen

Jeder andere Ablauf beginnt hier.

```mermaid
flowchart TD
    A["Tablet / K23 im Inventar oder an der Weste"] --> B{"Tablet an?"}
    B -- "nein" --> C["Strg+F1: einschalten<br/>(≈2 s Startzeit: loading → connected, Startup-Sound)"]
    B -- "ja" --> D
    C --> D{"Welche Ansicht?"}
    D -- "Hand" --> E["Strg+F5: in die Hand nehmen"]
    D -- "Big (≈85 % Bildschirm)" --> F["Shift+E<br/>Cursor automatisch an"]
    D -- "Mini (Ecke)" --> G["Shift+Q"]
    E --> H["Strg+1 GPS · Strg+2 Chat<br/>Strg+3 Settings · Strg+4 Feeds"]
    F --> H
    G --> H
```

Tipp: *Spiel-Einstellungen → SkyMap-X → Auto-Start / Auto-Modus* schaltet das Tablet bei Missionsstart ein und öffnet deinen Standardmodus.

## 1. Kanäle einrichten (einmalig)

Chat-Kontakte, Feeds und BFT-Marker zeigen nur Geräte, deren **Sendekanäle** zu deinen **Empfangskanälen** passen. Ohne passende Kanäle bleiben die Listen leer.

```mermaid
flowchart TD
    A["Tablet an (siehe 0)"] --> B["Strg+3: Settings"]
    B --> C["Cursor an<br/>(Big: automatisch · Hand/Mini: Alt+Strg)"]
    C --> D["Geräte-ID / -Info setzen<br/>(kann vom Server gesperrt oder vorgegeben sein)"]
    D --> E["Sende- / Empfangskanäle anhaken:<br/>Fraktion, CIV, Subkanal 1–4<br/>(Subkanal = Freitext, gleicher Text = gleicher Kanal)"]
    E --> F["Save klicken"]
```

## 2. GPS-Karte

```mermaid
flowchart TD
    A["Tablet an (siehe 0)"] --> B["Strg+1: GPS"]
    B --> C["Bild ab / Bild auf: rein- / rauszoomen"]
    B --> D["Rechts-Strg + Pfeiltasten: verschieben"]
    B --> E["Strg+F2 / Strg+F3: auf eigene Position zentrieren / sperren"]
    B --> F["Strg+Bild auf / ab: Helligkeit"]
    B --> G["BFT-Marker anderer Geräte<br/>erscheinen von selbst (Kanäle, siehe 1)"]
    B --> H["M: Vollbildkarte<br/>(Tablet als Papierkarte oder eigene Karte wird in die Hand genommen)"]
```

Mit den Bridge-Addons ist die Tablet-Karte die SIDC-SecondMap statt der Vanilla-Karte (SIDC-Marker und Zeichnen funktionieren am Tablet); siehe [SecondMap-Bridge](SMX-SecondMap-Bridge-DE).

## 3. Chat-Nachricht schreiben

```mermaid
flowchart TD
    A["Tablet an (siehe 0),<br/>Kanäle eingerichtet (siehe 1)"] --> B["Strg+2: Chat"]
    B --> C["Cursor an<br/>(Big: automatisch · Hand/Mini: Alt+Strg)"]
    C --> D{"Kontakt in der Liste?"}
    D -- "nein" --> E["Refresh klicken<br/>oder ≥3 Zeichen ins Suchfeld tippen"]
    E --> D
    D -- "ja" --> F["Kontakt anklicken<br/>(Verlauf öffnet sich, Ungelesen-Zähler wird zurückgesetzt)"]
    F --> G["Nachrichtenfeld anklicken, tippen"]
    G --> H["Send klicken"]
```

Ungelesene Nachrichten werden pro Kontakt in der Liste gezählt; Öffnen des Kontakts setzt den Zähler zurück. Jeder Chat läuft zwischen genau zwei Tablets; andere Mods können ihn über die [Chat-API](SMX-Chat-API-DE) auslesen.

## 4. Helmkamera ansehen

```mermaid
flowchart TD
    subgraph W["Träger"]
        A["Helmkamera tragen<br/>(SCX_Cam_Helm_* oder PONOS)"] --> B["Kamera ist automatisch aktiv,<br/>solange der Träger sie bei sich hat"]
    end
    subgraph V["Zuschauer"]
        C["Tablet an (siehe 0),<br/>Empfangskanal passt (siehe 1)"] --> D["Strg+4: Feeds"]
        D --> E["Cursor an, Gerät in der Liste anklicken<br/>(fehlt es: Refresh / Suche)"]
        E --> F["Live-Bild; Zoom: Bild ab / auf<br/>Helligkeit: Strg+Bild auf / ab"]
        F --> G{"Schwenkbare Kamera?"}
        G -- "ja" --> H["Schwenken: Rechts-Strg + Pfeiltasten<br/>oder Pfeil-Buttons · Lock-Button"]
        G -- "nein (fest)" --> I["Bild folgt dem Blick des Trägers"]
    end
    B --> E
```

Es gibt **feste** und **schwenkbare** Helmkameras (pro Item eingestellt). Eine feste zeigt immer, wohin der Träger schaut; eine schwenkbare lässt sich zusätzlich vom Tablet aus drehen.

Kameras können außerdem **Fnc1** (Ziel-Tracking) und **Fnc2** (Nachtsicht) bieten; die Buttons erscheinen nur, wenn die gewählte Kamera die Funktion hat. Details: [Kamera-Funktionen](SMX-Camera-Functions-DE).

## 5. ARC-40-Kameragranate benutzen

```mermaid
flowchart TD
    A["ARC-40-Munition dabei<br/>(M320: SCX_Cam_40mm_UGL_* · GP-25: SCX_Cam-40mm_UGL_GP_*)"] --> B["In den Unterlaufgranatwerfer laden<br/>(wie jede 40-mm-Granate)"]
    B --> C["Hoch über das Zielgebiet schießen"]
    C --> D["Nach dem Granaten-Timer (≈8 s) öffnet sich die Fallschirmkamera<br/>und sinkt (≈5 m/s) mit Winddrift, Blick senkrecht nach unten"]
    D --> E["Tablet: Strg+4 Feeds"]
    E --> F["ARC-40-Kamera in der Liste anklicken<br/>(fehlt sie: Refresh)"]
    F --> G["Schwenken: Rechts-Strg + Pfeiltasten oder Pfeil-Buttons<br/>Zoom: Bild ab / auf · Lock-Button: Blick sperren"]
```

Jeder mit passendem Empfangskanal sieht die ARC-40 in seiner Feeds-Liste — du kannst so für den ganzen Trupp aufklären.
