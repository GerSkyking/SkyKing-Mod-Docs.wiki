# ATAKmaps (Begleit-Tool) — Deutsch

> 🇩🇪 Deutsch · 🇬🇧 [English version](ATAKmaps)

> Quelle: `D:\Mods\ATAKmaps` (Dev-Repo) · vorgebauter Client `D:\Mods\ATAKmapsClient\{Win,Linux,Server}`. Verifiziert gegen `README.md`, `Doku/SIDC-Data-Interface.md`, `start.py`, `build_client.py`, `server/app.py`.

## 1. Kurzbeschreibung

ATAKmaps ist **kein Reforger-Mod** — es ist eine externe **Web-Karte** (lokaler Webserver + Browser-Frontend) für Arma Reforger. Sie zeigt die **Live-Spielerposition** und die im Spiel gesetzten **SIDC-Marker**, indem sie die dateibasierten Daten liest, die der **[SIDC-Framework](SIDC-Framework-DE)**-Mod auf die Platte schreibt. Sie kann außerdem Marker-/Kanal-Requests *zurück* an den Mod schicken.

- Lokaler Server (FastAPI / Python, `http://localhost:8765`), liefert Satelliten-/Höhen-/Grid-Kartenkacheln (MapLibre-GL-Frontend).
- Liest 4 JSON-Dateien aus `$profile:SIDC_Framework/LocalMapData/`, schreibt Request-Dateien nach `LocalMapData/Request/`.
- Rein dateibasiert — **kein Netzwerkprotokoll auf Mod-Seite**. Das Tool braucht nur Lese-/Schreibzugriff auf den `$profile:`-Ordner der Maschine, auf der der Mod läuft (Client, Listen-Server oder dedizierter Server).
- Karten-/DLC-Daten (mbtiles, mehrere GB) werden als `.zip`-Pakete über **GitHub-Releases** verteilt und über die Setup-GUI importiert — nicht im Repo.

### Varianten

| Variante | Für wen | Enthält |
|----------|---------|---------|
| **Repo (dev)** — `D:\Mods\ATAKmaps` | Kartenerstellung / Entwicklung | Server, Web-Frontend, Import-Pipeline (Sat / Heightmap / Grid), Export-GUI |
| **Client** — `D:\Mods\ATAKmapsClient\Win` (auch `Linux`, `Server`) | Spieler | Server + Setup-GUI als EXE — **kein Python nötig** |

## 2. Voraussetzungen

- Der **SIDC-Framework**-Mod in Reforger installiert und aktiv — er schreibt die JSON-Dateien nach `$profile:SIDC_Framework/LocalMapData/`.
- Für Marker: entweder ein Client mit dem manuellen *Export*-Toggle im SIDC-Einstellungsmenü, **oder** ein Server mit aktivem `serverExportMarkers` (siehe [Server- & Admin-Handbuch](Server-Admin-Guide-DE)).
- Mindestens ein Kartenpaket importiert.

## 3. Vorgebauter Windows-Client

Download: [SIDC - Local - C2 Client](https://github.com/GerSkyking/SIDC---Local---C2-Client/releases/latest) auf GitHub (kein Python nötig, nur entpacken).

Ordner `D:\Mods\ATAKmapsClient\Win`:

| Schritt | Launcher | Zweck |
|---------|----------|-------|
| Erststart | `3 - Setup starten.bat` (`ATAKmaps-Setup.exe`) | Reiter **„SIDC-Profile"**: den `SIDC_Framework`-Ordner der Reforger-Installation wählen (enthält `LocalMapData`). Reiter **„Karten & DLC"**: mindestens ein Kartenpaket `.zip` importieren (aus GitHub-Releases). |
| jede Session | `1 - Web Server starten.bat` (`ATAKmaps-Server.exe`) | Server starten — Fenster offen lassen. |
| jede Session | `2 - Browser starten.bat` | Öffnet `http://localhost:8765`. |

Der Client-Modus wird über den EXE-Namen gewählt (`start_client._mode()`); dieselbe PyInstaller-Spec (`client/atakmaps_client.spec`) baut die Linux-Variante.

### Kartenserver (optional — Karten von SIDC – C2 laden)

Statt Kartenpakete selbst zu importieren, kann der Client Karten von einem **[SIDC – C2 – Command & Control](SIDC-C2-Command-Control-DE)**-Server laden. Setup-GUI → Reiter **„Kartenserver"**: „Kartenserver nutzen" anhaken, Name, Adresse (`https://…`) und **API-Token** (in C2 unter *Einstellungen → API-Tokens* erstellt) eintragen, dann *Speichern & verbinden*.

- Der Token gibt **nur Lesezugriff auf Kartendaten**. Pläne aus C2 sind nicht erreichbar, und ATAKmaps sendet ausschließlich `GET`-Anfragen — SIDC-Marker, Live-Position und Kalibrierung bleiben lokal.
- Karten, die es nur auf dem Server gibt, zeigen in der Kartenauswahl ein **☁**.
- **Lokal hat Vorrang.** Ist eine Karte lokal installiert *und* auf dem Server, füllt der Server nur auf, was lokal fehlt — z. B. Server = Basiskarte (bis Zoom 18), lokale DLC-Pakete = Zoom 19+. Mit ausgeschaltetem Kartenserver läuft alles rein lokal.
- Kacheln und Zusatzdaten (topo, locations, contours, peaks) werden bei Bedarf geladen und in `data/remote/` gecacht; Gecachtes funktioniert offline weiter. Ein Re-Import auf dem Server verwirft den Cache dieser Karte. Die Kalibrierung des Servers gilt nur, solange man keine eigene hat.
- Der Token liegt im Windows-Anmeldeinformationsspeicher (Fallback: `data/remote.json`). Unverschlüsseltes `http://` wird nur für lokale Adressen akzeptiert.

## 4. Dev-Setup (Repo)

```
python -m venv .venv && .venv\Scripts\activate
pip install -r requirements.txt
cd web && npm install && npm run build && cd ..

python start.py            # Server  -> http://localhost:8765
python start.py setup      # Setup-GUI (SIDC-Profil / Karten & DLC)
python start.py gui        # Import-GUI (Sat / Heightmap / Grid + Export-Reiter)
python start.py sat "<Bilder-Ordner>"   # Sat-Import (CLI)
python start.py hm  "<CSV-Pfad>"        # Heightmap-Import (CLI)
```

Daten-Verzeichnis: `<repo>/data` bzw. Umgebungsvariable `ATAKMAPS_DATA`.

### Kartenpakete

- **Basiskarte**: Import-GUI → Reiter *Export (DEV)* → *Kartenpaket exportieren* → `data/packages/<id>_mappack_v<n>.zip`
- **DLC** (hochauflösende Zoomstufen z19+): gleicher Reiter, je Stufe ein `<id>_<layer>_z<N>.zip`. Der Server nutzt DLC-Zoomstufen nur **lückenlos** ab z19 — die GUI warnt bei Lücken.
- Import / Löschen: Setup-GUI → Reiter *Karten & DLC*.
- Paketformat: `pipeline/map_packages.py`.

### Client bauen

```
pip install -r requirements.txt          # enthält pyinstaller
cd web && npm run build && cd ..
python build_client.py                   # -> D:\Mods\ATAKmapsClient\Win\
```

## 5. Server-API (localhost:8765)

| Route | Zweck |
|-------|-------|
| `GET /tiles/{map_id}/sat|terrain|grid/{z}/{x}/{y}` | Kartenkacheln |
| `GET /api/maps` · `POST /api/maps` · `POST /api/maps/active` | Karten auflisten / hinzufügen / aktive wechseln (Liste enthält `source`: `local` \| `remote` \| `both`) |
| `GET /api/remote` · `POST /api/remote/settings` · `/sync` · `/disconnect` · `/clear-cache` | Kartenserver (SIDC – C2): Einstellungen / Abgleich / Zurücksetzen — siehe *Kartenserver* |
| `GET /api/meta` · `POST /api/config` | Karten-Metadaten / Config |
| `GET /api/sidc/profile` | Aktives SIDC-Profil (Ordner) |
| `GET /api/sidc/catalog` | Marker-Katalog (`SIDC_AllMarkersCatalog.json`) |
| `GET /api/sidc/stream` | SSE-Live-Stream (Marker + Spielerposition) |
| `POST /api/sidc/marker/create` · `/move` · `/delete` | Schreibt `CreateMarker-*.json` / `MoveMarker-*.json` / `DelMarker-*.json` |
| `POST /api/sidc/channel` | Schreibt `SetChannel-*.json` (`{channel?, physicalChannel?}`, mind. eines) |
| `POST /api/sidc/marker/modify` | Schreibt `ModifyMarker-*.json` — **mod-seitig nicht implementiert**, wird still ignoriert |

`server/sidc_watcher.py` pollt `LocalMapData/` (~200 ms Default) und schickt Änderungen über den SSE-Stream. `data/sidc_profiles.json` bildet Profilnamen → Ordner ab.

## 6. Datenschnittstelle (Mod ↔ Tool)

Vollständige Spezifikation: `D:\Mods\ATAKmaps\Doku\SIDC-Data-Interface.md`. Ordner `$profile:SIDC_Framework/LocalMapData/`:

| Datei | Richtung | Geschrieben von | Update-Trigger |
|-------|----------|-----------------|----------------|
| `SIDC_PlacedMarkers.json` | Mod → Tool | Mod (client-manuell **oder** server-periodisch) | Dirty-Check-Signatur; nur bei Änderung |
| `SIDC_PlayerData.json` | Mod → Tool | Mod, **nur clientseitig** (`SIDC_FrameworkBase.TickPlayerData()`) | jeden Tick (`playerSyncIntervalMs`, Default 50 ms); auf dediziertem Server leer |
| `SIDC_ChannelSettings.json` | Mod → Tool | Mod, bei jedem `SIDC_PlayerProfile.Save()` | Kanal-/Override-Änderung |
| `SIDC_AllMarkersCatalog.json` | Mod → Tool | Mod, einmalig pro GameMode-Start | nie zur Laufzeit |
| `SIDC_Translations.json` | Mod → Tool | Mod, einmalig pro GameMode-Start | nie zur Laufzeit; Language-Keys → Text in der **aktiven Sprache des schreibenden Spielers** (+ Fraktionsnamen) |
| `Request/*.json` | Tool → Mod | dieses Tool | on-demand; der Mod löscht die Datei nach dem Lesen — kein Rückkanal |

Wichtige Fakten:

- `SIDC_PlacedMarkers.json` ist **ungefiltert** — jede Fraktion, jeder Kanal, jeder Ersteller. Es gibt **keinen serverseitigen Fraktions-/Kanal-Filter** im Mod. Fraktionsspezifische Deployments müssen auf `ownerFaction` in `sidc_watcher.py` oder im Web-Frontend filtern.
- Marker nutzen **2D** `worldX`/`worldY`; Spielerdaten nutzen **echtes 3D** (`worldY` = Höhe). Nicht verwechseln.
- `channel` (SIDC-Sichtbarkeitskategorie, z. B. „Alpha", „Air", „Command") ist **nicht** die echte Spiel-Fraktion — das ist das separate Feld `ownerFaction`.
- `channel` und `physicalChannel` in `SIDC_PlayerData.json` sind seit 2026-08-30 nie leer (Config-Default-Fallback). `physicalChannel` filtert Marker binär (sichtbar/unsichtbar); der physische Kanal `All` sieht alles.
- Requests haben kein `playerId` — der Aufrufer ist immer der lokale Spieler, dem der `$profile:`-Ordner gehört.

## 7. Verwandtes

- [SIDC-Framework](SIDC-Framework-DE) — der Mod, der die Daten erzeugt.
- Mod-seitige Exporter: `SIDC_MarkerExporter.c`, `SIDC_MarkerRequestProcessor.c`, `SIDC_PlayerDataExporter.c`, `SIDC_ChannelSettingsExporter.c`.
- TypeScript-Feldspiegel: `web/src/sidc-marker/types.ts`.
