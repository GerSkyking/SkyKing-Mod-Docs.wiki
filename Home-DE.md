# SkyKing Mod Docs

> 🇩🇪 Deutsch · 🇬🇧 [English version](Home)

Zentrale Dokumentation der **SkyKing**-Mods für Arma Reforger.

| Mod | Kürzel | Repo | Funktion |
|-----|--------|------|----------|
| **SkyMap-X** | SMX | `SkyMap-X` | Tablet-/Armband-Gadget: taktische GPS-Karte, Chat, Kamera-/Tracker-Feeds, Blue-Force-Tracking |
| **SpeedUI** | SUI | `SpeedUI` | Leichtes HUD für Spieler-/Fahrzeuggeschwindigkeit mit Fortschrittsbalken |
| **SIDC-Framework** | SIDC | `SIDC-Framework` | APP-6-/MIL-STD-2525D-Markersystem für die Karte: Quick-Marker-Menü, Kanäle, Phase Lines / Linienzeichnen, Speichern/Laden |
| [**SIDC-SecondMap**](SIDC-SecondMap-DE) *(DLC, in Arbeit)* | SIDC | `SIDC-SecondMap` | Zusätzliche dauerhafte Kartenansicht(en) neben der Vanilla-Karte — Vanilla-Look oder eigenständiger Renderer |
| **Throw Back Grenade** | TBG | `Throw Back Grenade` (Workbench-addons) | Eine scharfe geworfene Granate aufheben und zurückwerfen, bevor sie hochgeht |

### Begleit-Tools (keine Mods)

| Tool | Wo | Funktion |
|------|-----|----------|
| **ATAKmaps** | `D:\Mods\ATAKmaps` (Dev) / `D:\Mods\ATAKmapsClient` (Client) | Externe Web-Karte mit Live-Spielerposition + SIDC-Markern; liest die Dateidaten, die der SIDC-Framework-Mod schreibt |
| **SIDC – C2 – Command & Control** | `SIDC---C2---Command-Control` (Docker-Stack) | Browserbasiertes Mehrbenutzer-Planungstool: die ATAKmaps-Karte + SIDC-Marker als kollaborativer Sandkasten mit Konten, Plänen, Phasen, Versionen — **keine Spielanbindung** |

## Einstieg

- **Spieler** → [SkyMap-X](SkyMap-X-DE) · [SpeedUI](SpeedUI-DE) · [SIDC-Framework](SIDC-Framework-DE) · [Throw Back Grenade](Throw-Back-Grenade-DE) · [ATAKmaps](ATAKmaps-DE) · [Tastenbelegung](Keybinds-DE)
- **SkyMap-X im Detail** → [Abläufe](SkyMap-X-Workflows-DE) · [Kamera-Funktionen](SMX-Camera-Functions-DE) · [SecondMap-Bridge](SMX-SecondMap-Bridge-DE) · [SMX-API (für Mods)](SMX-API-DE) · [Chat-API (für Mods)](SMX-Chat-API-DE) · [Glossar](Glossary-DE)
- **Planung / Stabsarbeit** → [SIDC – C2 – Command & Control](SIDC-C2-Command-Control-DE)
- **Server-Admins** → [Server- & Admin-Handbuch](Server-Admin-Guide-DE)
- **Client-Einstellungen** → [Client-Einstellungen](Client-Settings-Guide-DE)

## Konventionen in diesem Wiki

- Jede Seite gibt es in **zwei Sprachen**: die englische Seite und eine deutsche Zwillingsseite mit der Endung `-DE` (z. B. `SpeedUI` → `SpeedUI-DE`). Direkt unter dem Titel steht ein Sprachumschalter; die Seitenleiste zeigt zuerst Englisch, darunter **Deutsch**.
- Tastennamen entsprechen der **Standard-Belegung**. Alle Tasten sind unter *Einstellungen → Tastenbelegung* frei änderbar.
- „Server-Flag" = vom Admin verwaltet, an Clients repliziert. „Client-Einstellung" = pro Spieler, im Spielerprofil gespeichert.
