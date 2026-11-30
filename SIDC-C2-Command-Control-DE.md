# SIDC – C2 – Command & Control (Begleit-Tool) — Deutsch

> 🇩🇪 Deutsch · 🇬🇧 [English version](SIDC-C2-Command-Control)

**Was ist diese Seite?** Der Einstieg in die C2-Doku: was das Tool ist, die drei Nutzergruppen in einer Minute und wo alles Weitere steht. **Für wen?** Für alle — Spieler, Missionsbau, Zeus und Server-Admins.

> Quelle: Repo `github.com/GerSkyking/SIDC---C2---Command-Control` (AGPL-3.0) · Image `ghcr.io/gerskyking/sidc---c2---command-control`. Verifiziert gegen `README.md`, `docs/HANDBUCH.md`, `docs/FUNKTIONEN.md`, `CHANGELOG.md`, `deploy/.env.example` und den Frontend-/Backend-Code (UI-Beschriftungen aus `frontend/src/i18n.ts`). **Version 1.0.0** (2026-09-07), Funktionsstand 2026-11-12.

## 1. Kurzbeschreibung

**SIDC – C2** ist ein browser­basiertes, **mehrbenutzerfähiges Einsatz-Planungstool**. Es nutzt die
Karten- und Militärsymbol-Logik von **[ATAKmaps](ATAKmaps-DE)** bzw. dem
**[SIDC-Framework](SIDC-Framework-DE)**-Mod, hat aber **keine Verbindung zu einem laufenden Spiel** —
es wird nichts aus Reforger gelesen oder geschrieben. Nutzer melden sich an, wählen eine Karte und
setzen **gemeinsam in Echtzeit** SIDC-Marker und Zeichnungen.

Kurz: die ATAKmaps-Web-Karte, umgebaut zu einem kollaborativen „Sandkasten" auf einem Server — mit
Konten, Rechten, Plänen, Ordnern, Phasen und Versionsverlauf — dazu ein Bereich **Missionsbau**
(Projekte, Dateien, Aufgaben, Whiteboard, Feedback), eine **ORBAT**-Bibliothek und ein **Chat**.

| | ATAKmaps | SIDC – C2 |
|---|---|---|
| Datenquelle | Live-Spieldateien (`$profile:.../LocalMapData/`) | eigene Datenbank, keine Spielanbindung |
| Nutzer | ein lokaler Spieler | viele, mit Konten & Rollen |
| Läuft | auf der Maschine des Spielers/Servers | als Docker-Stack auf einem Linux-Server |
| Persistenz | das Spiel | PostgreSQL (Pläne, Marker, Versionen, Projekte) |
| Echtzeit | SSE aus einem Datei-Watcher | WebSocket, autoritativer Server |
| Gemeinsam mit ATAKmaps | Kartenpakete, milsymbol-Rendering, SIDC-Kataloge, Wizard/QuickMenü, Grid | |

C2 kann außerdem als **Kartenserver** für den lokalen ATAKmaps-Client dienen (siehe [Admin & Installation → Kartenserver](SIDC-C2-Admin-Install-DE)).

## 2. Drei Gruppen in einer Minute

| Gruppe | Macht | Sieht |
|---|---|---|
| **Spieler** (Standard) | planen frei auf der Karte: Marker, Linien, Textfelder, Phasen | alles für Spieler + was der Missionsbau ihnen freigibt |
| **Missionsbau** | macht die Vorgaben, plant langfristig (Projekte, Dateien, Aufgaben, Missionsbau-Phasen), lagert Arbeit an Einzelne aus | **alles** |
| **Zeus** | leitet die Mission im Spiel | Spieler-Inhalt (nur ansehen) + für Zeus freigegebene Teile des Missionsbaus (Standard **72 h**) |

Die Gruppen setzt der Admin (Häkchen **Missionsbau** / **Zeus** an Nutzer oder Gruppe). Details, Plan-Rechte und
„wer sieht was": **[Rollen & Sichtbarkeit](SIDC-C2-Roles-Visibility-DE)**.

## 3. Begriffe

| Begriff | Bedeutung |
|---|---|
| **Plan** | eine Karte mit Markern, Linien, Textfeldern, Bildern — gemeinsam in Echtzeit bearbeitet |
| **Phase** | ein Zeitabschnitt im Zeitstrahl. Jedes Element gehört zu einer Phase. **Spieler-Phasen** (obere Spur) und **Missionsbau-Phasen** (untere Spur, nur Missionsbau) |
| **Layer** | eine Sichtbarkeits-Gruppe zum Aus-/Abblenden: automatisch nach Identität (BLUFOR/REDFOR/…), eigene Layer pro Plan und — im Projekt-Plan — **Missionsbau-Notizen & Sterne** |
| **Karte** | die Grundkarte selbst (Satellit, Gitter, Höhenlinien, Orte …) — Menü *Karte* |
| **Projekt** | die Klammer um eine Mission im Bereich *Missionsbau*: Dateien, Pläne, Aufgaben, Whiteboard, Feedback |
| **Stern** | ein markierter Ort im Plan, der auf etwas im Projekt zeigt (Aufgabe, Haftnotiz, Datei …). **Gelb** = für alle, **pink** = nur Missionsbau |

## 4. Seiten

| Seite | Was dort steht |
|---|---|
| [Erste Schritte](SIDC-C2-Getting-Started-DE) | Einstieg für Spieler, Missionsbau und Admins |
| [Rollen & Sichtbarkeit](SIDC-C2-Roles-Visibility-DE) | Gruppen, Plan- & Projektrechte, wer sieht was, Freigaben, öffentliche Links |
| [Abläufe (Schritt für Schritt)](SIDC-C2-Workflows-DE) | Plan anlegen & teilen, Linien und benannte Flächen, Phasen → Briefing/Präsentation, Mission mit Sternen bauen, an Zeus freigeben, Arbeit an Einzelne auslagern, Suche, Versionen |
| [Karte & Werkzeuge](SIDC-C2-Map-Tools-DE) | Werkzeugleiste, Tasten, Topbar, Zeitstrahl, Marker-Wizard, Layer, Höhenlinien, Suche, Einstellungen |
| [Projekte (Missionsbau)](SIDC-C2-Projects-DE) | Verzeichnis, Dateien & Vorlagen, Zeitleiste, Aufgaben, Meilensteine, Feedback, Whiteboard, Verknüpfungs-Codes |
| [ORBAT](SIDC-C2-ORBAT-DE) | Kräfte-Bibliothek, Stärke & Verluste, Feindkräfte für Spieler freigeben, Briefing-Seite |
| [Chat & Benachrichtigungen](SIDC-C2-Chat-Notifications-DE) | Chat, System-Feed, Discord-DM / ntfy / Matrix / Web-Push / E-Mail, Discord-Brücke |
| [Admin & Installation](SIDC-C2-Admin-Install-DE) | Docker-Deploy, `.env`, Kartenpakete, Katalogdateien, Kartenserver / API-Tokens, Admin-Bereich, Architektur |
| [API-Zugänge](SIDC-C2-API-DE) | Client-API & Tokens, REST/WebSocket, öffentliche Links, Brücke, Sicherheit |

**Stand: Version 1.5.1.** Neu in 1.5.1: gleitende Sitzung (läuft erst nach Inaktivität ab), ORBAT-Export/-Import als JSON, Taste `I` = Info-Fenster zum Marker unter der Maus, zu hohe Fenster scrollen nur, wenn sie abgeschnitten sind. Neu seit 1.1: Rechtemodell mit Techniker und *Karten verwalten* (Admin ist reine Verwaltung), Rechte und Zugang aus OIDC-Gruppen, Installation über fertige Images mit Versions-Tag, Füllmuster und Zwischenpunkte, gespeicherte Messlinien, Marker drehen, Bereiche um Marker, Phase kopieren. Details auf den Seiten oben.

## 5. Verwandtes

- [ATAKmaps](ATAKmaps-DE) — das spielverbundene Begleit-Tool, von dem C2 abgeleitet ist; erzeugt die
  Kartenpakete und Kataloge.
- [SIDC-Framework](SIDC-Framework-DE) — der Mod, der die SIDC-Symbole, Kataloge und das QuickMenü
  definiert.
- [SIDC-Framework-Channels](SIDC-Framework-Channels-DE) — das Kanalmodell im Spiel (C2 selbst hat die Marker-Channels 2026-10 durch Layer ersetzt).
- Vollständiges Handbuch im Repo: `docs/HANDBUCH.md` (deutsch). Änderungen: `CHANGELOG.md`.
