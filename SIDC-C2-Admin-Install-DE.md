# SIDC – C2 — Admin & Installation

> 🇩🇪 Deutsch · 🇬🇧 [English version](SIDC-C2-Admin-Install)

**Worum geht's?** Betrieb von C2: Docker-Deploy, `.env`-Werte, große Karten-Uploads, Backups, der Admin-Bereich, SIDC-Katalogdateien, Kartenpakete, der Kartenserver für ATAKmaps (API-Tokens) und die technische Architektur. **Für wen?** Server-Admins. Nutzer und Rollen erklärt [Rollen & Sichtbarkeit](SIDC-C2-Roles-Visibility-DE); Überblick: [SIDC – C2](SIDC-C2-Command-Control-DE).

## 1. Architektur

| Komponente | Technik |
|------------|---------|
| Backend | FastAPI (Python 3.12), SQLAlchemy 2.0, Alembic-Migrationen |
| Datenbank | PostgreSQL 17 |
| Realtime-Backplane | Redis Pub/Sub |
| Frontend | Vanilla-TypeScript + Vite 6 + MapLibre-GL 5 + **milsymbol@3**, in das Backend-Image gebaut |
| Auth | `pwdlib`-argon2-Hashes + signierter HttpOnly-Session-Cookie (`itsdangerous`), optional OIDC (`authlib`), Login-Ratelimit |
| TLS / externer Zugriff | **externer** Reverse Proxy (z. B. Nginx Proxy Manager) — kein Proxy im Stack |

Der **Docker-Compose-Stack** hat die Dienste `db`, `backup` (rotierender `pg_dump`), `redis`, `backend` und `discord-bot` (Discord-Brücke, ohne `DISCORD_TOKEN` untätig). Der Backend-Container ist der einzige Einstiegspunkt und liefert Frontend, REST-API und WebSocket auf einem Port.

- **Schema:** Beim Start läuft `alembic upgrade head`; eine ältere, per `create_all` gebaute Datenbank wird einmalig auf die Baseline `0001_baseline` gestampt. `create_all` + automatisches `ALTER TABLE ADD COLUMN` bleiben als Sicherheitsnetz.
- **Volumes:** `pgdata` (DB), `maps` → `/data/maps` (importierte Kartenpakete), `uploads` → `/data/uploads` (SIDC-Kataloge unter `/data/uploads/catalog`, generierter `secret_key`), `backups` (Dumps), `botdata` (Bot).
- **Realtime:** WebSocket pro Plan unter `/plans/{plan_id}/live`. `backend/app/routers/live.py` prüft jede Operation gegen die effektiven Rechte des Aufrufers, den Marker-Lock und die Phasen-Sichtbarkeit (Spieler / Missionsbau / Zeus):
  - `marker.create`, `stroke.*` — Client rendert optimistisch mit temporärer ID, Server bestätigt mit der echten ID (`marker.upsert` inkl. `cid`) oder lehnt ab.
  - `marker.move` / `marker.modify` / `marker.lock` / `marker.delete` — server-autoritativ, an den Plan-Raum gebroadcastet.
  - `presence.cursor` — immer erlaubt (auch für Betrachter: das Werkzeug *Zeigen*).
  - Missionsbau-Inhalte gehen nur an Missionsbau-Sockets (und für freigegebene Teile an Zeus-Sockets). Wer ein Recht verliert, verliert offene Sockets; nach einem Reconnect synchronisiert der Client neu.

## 2. Installation & Deploy

```bash
cp deploy/.env.example .env
cp docker-compose.example.yml docker-compose.yml
# .env anpassen: Passwörter, SECRET_KEY (oder leer -> auto), FORWARDED_ALLOW_IPS, MAP_IMPORT_MAX_MB, SIDC_IMAGE_TAG
docker compose up -d
```

Seit 1.1.0 wird nichts mehr gebaut: Der Stack zieht das fertige Image `ghcr.io/gerskyking/sidc---c2---command-control` mit dem Tag aus `SIDC_IMAGE_TAG`. Die eigene `docker-compose.yml` ist eine lokale Kopie der Vorlage.

Dann im Reverse Proxy einen Proxy-Host auf `http://<docker-host>:8080` anlegen und
**WebSocket-Unterstützung aktivieren**. Erst-Login mit `BOOTSTRAP_ADMIN_USER` /
`BOOTSTRAP_ADMIN_PASSWORD` aus der `.env` (bei jedem Start idempotent angelegt; Platzhalter-Passwörter werden abgelehnt).

Bestehendes Deployment aktualisieren (Migrationen laufen beim Start):

```bash
# in der .env SIDC_IMAGE_TAG auf die neue Version setzen, z. B. 1.5.1
docker compose pull && docker compose up -d
```

`SIDC_IMAGE_TAG` kann eine feste Version (`1.5.1`, empfohlen), eine Reihe (`1.5` = nur Patch-Releases) oder `latest` sein. Vor dem Update das Backup prüfen. Rollback: alten Tag setzen und den Befehl wiederholen.

Passwort eines lokalen Kontos zurücksetzen (Konto, Daten und Rechte bleiben; Sitzungen und API-Tokens werden widerrufen):

```bash
docker compose exec backend python -m app.cli reset-password admin
```

### `.env`-Werte

| Variable | Bedeutung |
|----------|-----------|
| `SIDC_IMAGE_TAG` | Version des Backend-Images (`1.5.1`, `1.5` oder `latest`) |
| `HTTP_PORT` | Container-Port (Default `8080`) |
| `FORWARDED_ALLOW_IPS` | IP(s) des Proxys, dem `X-Forwarded-*` geglaubt wird |
| `COOKIE_SECURE` | `auto` / `true` / `false` — Secure-Flag des Session-Cookies (Produktion hinter TLS: `true`) |
| `SECRET_KEY` | Signierschlüssel; leer ⇒ beim ersten Start erzeugt |
| `POSTGRES_USER` / `_PASSWORD` / `_DB`, `DATABASE_URL` | Datenbank |
| `REDIS_URL` | WebSocket-Backplane |
| `BACKUP_KEEP` / `BACKUP_INTERVAL` | wie viele Dumps behalten (Default 14) / Sekunden zwischen Dumps (Default 86400) |
| `BOOTSTRAP_ADMIN_USER` / `_PASSWORD` | lokales Admin-Konto |
| `DEFAULT_USER_GROUP` | neue Nutzer (lokal + OIDC-Erstlogin) automatisch dieser Gruppe zuordnen; leer = aus |
| `PUBLIC_URL` | öffentliche Adresse — Benachrichtigungen enthalten einen Link |
| `NOTIFY_ALLOW_PRIVATE_HOSTS` | `true` = LAN-Ziele erlauben (selbst gehostetes ntfy/Gotify/Matrix); Standard nur öffentliche Adressen |
| `BRIDGE_TOKEN` | langer Zufallswert für die Discord/Matrix-Brücke; leer = aus |
| `DISCORD_TOKEN`, `DISCORD_OWNER_ID`, `BOT_PREFIX` | Discord-Bot im Stack; leerer Token = Bot bleibt aus |
| `SMTP_HOST` / `_PORT` / `_USER` / `_PASSWORD` / `_FROM` | E-Mail-Kanal; ohne `SMTP_HOST` ausgegraut |
| `MAP_IMPORT_MAX_MB` | hartes Limit für Kartenpaket-Uploads (Default `2048`) |
| `ROAD_COLOR_MAIN` / `_SECONDARY` / `_PATH` | Standardfarben der Straßen (Nutzer können sie pro Browser überschreiben) |
| `AUDIT_LOG_RETENTION_DAYS` | Audit-Einträge älter als N Tage werden täglich gelöscht (Default 180, 0 = aus) |
| `OIDC_ENABLED` + `OIDC_ISSUER` / `_CLIENT_ID` / `_CLIENT_SECRET` / `_REDIRECT_URL` | optionaler externer Login; lokaler Login bleibt aktiv |
| `OIDC_SYNC_DISPLAY_NAME` | `true` = Anzeigename bei jedem OIDC-Login aus dem Token übernehmen und in C2 sperren |
| `OIDC_REQUIRED_GROUPS` | Zugangsgruppen (kommagetrennt): nur wer eine davon im Token hat, kommt hinein; sonst Ablehnungsseite, kein Konto. Leer = jeder angemeldete Nutzer |
| `OIDC_ADMIN_GROUPS` / `_MISSION_BUILDER_GROUPS` / `_ZEUS_GROUPS` / `_CREATE_PLANS_GROUPS` / `_TECHNICIAN_GROUPS` / `_MANAGE_MAPS_GROUPS` | Rechtegruppen je Recht. Leer = Recht wird von Hand gepflegt. Gesetzt = jeder OIDC-Login setzt das Recht genau nach den Gruppen; jede Gruppe gibt nur ihr eigenes Recht |
| `OIDC_GROUPS_CLAIM` / `OIDC_SCOPES` | Name des Gruppen-Claims (Default `groups`) / angeforderte Scopes (Default `openid email profile`) |
| `OIDC_PROVIDER_NAME` | Name des Anmeldedienstes auf dem Anmeldeknopf (max. 40 Zeichen) |
| `LOCAL_LOGIN` | `all` (Default) oder `bootstrap-admin`: lokal nur noch der Start-Admin als Notfallzugang, Formular unter `/?local=1` |
| `SESSION_TTL_HOURS` | Sitzungsdauer in Stunden; `0` = 7 Tage. Die Sitzung ist seit 1.5.1 **gleitend**: Sie läuft erst nach dieser Zeit *ohne Aktivität* ab, aktive Nutzer bleiben angemeldet. Kürzer = entzogene Rechte wirken früher (Abgleich beim Login) |

### Große Karten-Uploads (Pakete mit mehreren GB)

Zwei Dinge müssen zusammen hoch:

1. **Reverse Proxy** (pro Proxy-Host → *Advanced*):
   ```nginx
   client_max_body_size 5120m;
   proxy_request_buffering off;
   proxy_read_timeout 3600s;
   proxy_send_timeout 3600s;
   client_body_timeout 3600s;
   send_timeout 3600s;
   ```
   `proxy_request_buffering off;` ist entscheidend — sonst puffert der Proxy den ganzen Upload,
   bevor er das Backend erreicht.
2. **Backend** `.env`: `MAP_IMPORT_MAX_MB=5120` (das Backend streamt den Body direkt auf die Platte
   und lehnt alles über dem Limit ab).

Das `maps`-Volume braucht während eines Imports ca. **2×** Paketgröße frei (ZIP + entpackte Kopie).

### Backup & Wiederherstellung

Der `backup`-Container legt `pg_dump`-Dumps im Volume `backups` ab (rotiert nur nach erfolgreichem Dump).

```bash
gunzip -c <dump>.sql.gz | docker compose exec -T db psql -U "$POSTGRES_USER" -d "$POSTGRES_DB"
# Dumps auflisten:  docker compose run --rm backup ls -lt /backups
```

## 3. Admin-Bereich

Sidebar **Administration**:

| Eintrag | Inhalt |
|---|---|
| **Benutzer & Gruppen** | lokale Nutzer anlegen, Rolle, *darf Pläne erstellen*, *Missionsbau*, *Zeus*, *Techniker*, *Karten verwalten*, aktiv/deaktiviert, **Konto mit OIDC-Anmeldung verbinden** (Einmal-Link, 24 h), Passwort-Reset (min. 12 Zeichen; widerruft die API-Tokens des Nutzers), Discord-Nutzer-ID, löschen; Gruppen mit Mitgliedern und denselben Häkchen |
| **Log** | Login-Versuche und alle wichtigen Aktionen, filterbar (nur Admin) |
| **Speicher** | Speicherverbrauch je Projekt (Bilder, Dokumente, Anzahl Pläne) und je Karte, größte zuerst (Admin + Techniker) |
| **Einstellungen** | SIDC-Katalog-Upload, **Karten** (per Link, Hochladen, Aktualisieren, DLC, Löschen), **Repo-Quellen** (Git / Gitea: `.zip` / `.json` / `.xlsx` auflisten und als Karte oder Katalog importieren), **Rechtliches** (Impressum und Datenschutz als `.md`/`.txt`), **Discord-Brücke**, **Backend neu starten** (~5 s Ausfall) |

Wer was sieht: *Benutzer & Gruppen* und *Speicher* sehen Admin und Techniker (Techniker nur lesend), das *Log* nur Admins. Unter *Einstellungen* verwaltet Karten und Repo-Quellen nur, wer Admin ist oder das Recht *Karten verwalten* hat; ein Techniker sieht die Kartenliste dort nur zum Lesen. Rechte-Häkchen setzt nur ein lokaler Admin, siehe [Rollen & Sichtbarkeit](SIDC-C2-Roles-Visibility-DE).

Die UI ist zweisprachig **DE / EN**; Karten-Ortslabel gibt es in 13 Sprachen (unabhängig von der UI-Sprache).

## 4. Katalog-Dateien

C2 nutzt **dieselben `LocalMapData`-Katalogdateien** wie der [SIDC-Framework](SIDC-Framework-DE)-Mod (Format unverändert). Der Admin lädt sie unter *Einstellungen → SIDC-Katalog* hoch (oder importiert sie aus einer Repo-Quelle); max. 8 MB je Datei, bei großen Dateien ggf. `client_max_body_size` im Proxy erhöhen.

| Datei | Wofür |
|-------|-------|
| `SIDC_AllMarkersCatalog.json` | voller Marker-Katalog; das Feld `subCategory` verweist in den Modifier-Katalog |
| `SIDC_QuickMarkerMenuCatalog.json` | Layout des QuickMenüs |
| `SIDC_PhaseLineStyleCatalog.json` | Linienfarben / -breiten |
| `SIDC_ModifierCatalog.json` | Modifikator-Optionen je Sub-Kategorie (die *Erweitert*-Dropdowns) |
| `SIDC_Translations.xlsx` (Lokalisierungs-Export des Spiels) | Symbolnamen und Hover-Beschreibungen DE/EN — wird beim Upload zu `SIDC_Translations.json` konvertiert |

Nach einer Änderung an `SIDC_AllMarkersCatalog.json` (z. B. dem Feld `subCategory`) auch die
passende `SIDC_ModifierCatalog.json` neu hochladen. Ohne Marker-Katalog meldet der Wizard „Kein Marker-Katalog hochgeladen".

## 5. Kartenpakete

C2 importiert exakt dieselben `*_mappack_v*.zip`-Pakete, die der **ATAKmaps-Importer** erzeugt
(`pipeline/map_packages.py`, Reiter *Export*):

```
mappack.json                       Manifest (optional)
calibration.json                   Ursprung + Skalierung je Achse (Spielmeter <-> Fake-WGS-84-Grad)
mbtiles/sat.mbtiles                Pflicht
mbtiles/terrain.mbtiles            optional - 3D + Höhenanzeige (Terrarium RGB)
mbtiles/grid.mbtiles               optional - Koordinatengitter-Raster
mbtiles/dlc/<layer>_z<N>.mbtiles   optional - hochauflösende Zoomstufen
topo.geojson                       optional - Straßen/Wege
locations.json                     optional - benannte Orte, nach baseType gruppiert
contours.geojson / peaks.geojson   optional - Höhenlinien / Höhenpunkte
buildings|roads|water|powerlines|trees.geojson   optional - Enfusion-TopoExport-Ebenen
```

Alle Rohdaten-Verarbeitung (`.topo` → GeoJSON, `mapLocations` → `locations.json`, Heightmap →
`contours`/`peaks`) passiert **einmalig** im ATAKmaps-Importer beim Paketbau; C2 zeigt nur an. Ältere
Packs mit roher `mapLocations_locations.json` müssen im Importer verarbeitet und neu exportiert werden. Wie
Höhenlinien/Höhenpunkte berechnet werden: [Karte & Werkzeuge](SIDC-C2-Map-Tools-DE).

Import unter *Einstellungen → Karten*: Download-Link, Direkt-Upload oder Repo-Quelle (gleiche Karten-ID ⇒ die
Karte wird ersetzt). *Aktualisieren…* lädt eine neue ZIP. In einem bestehenden Plan lässt sich die Karte nicht wechseln.

## 6. Kartenserver für ATAKmaps (API-Tokens)

C2 kann als **Kartenquelle des ATAKmaps-Clients** dienen (siehe [ATAKmaps](ATAKmaps-DE)): Spieler laden Karten aus C2, statt Pakete zu installieren. Marker, Live-Position und Kalibrierung bleiben auf dem Rechner des Spielers.

1. **Nutzer:** Zahnrad → *API-Tokens* → Name (z. B. Laptop), optional Ablauf in Tagen → *Token erstellen*. Token kopieren — er wird **einmalig** angezeigt, gespeichert wird nur der SHA‑256‑Hash. *Widerrufen* jederzeit (der Client verliert sofort den Zugriff).
2. **ATAKmaps:** Setup-GUI → Reiter *Kartenserver* → Name, Adresse (`https://…`), Token.

Regeln:
- Ein Token hat den Scope `maps:read` und funktioniert **nur auf den lesenden Karten-Routen**: `GET /api/maps`, `/api/maps/{id}/tiles/…`, `style.json`, `topo.geojson`, `locations.json`, `contours.geojson`, `peaks.geojson` (dazu `GET /api/client/ping` als Verbindungstest). Pläne, Marker, Zeichnungen, Nutzerdaten, Kartenverwaltung und Token-Verwaltung sind nur mit Cookie-Session erreichbar. Rate-Limit pro Token.
- Alle angemeldeten Nutzer dürfen alle Karten laden; es gibt keine Kartenrechte pro Nutzer.
- Der Client bekommt die Qualität, die C2 vorhält (importierte Basiskarte, optional DLC). Lokal installierte Karten/DLC haben Vorrang und können höhere Zoomstufen ergänzen.
- Ein Re-Import einer Karte ändert deren `imported_at`; Clients verwerfen dann ihren Kachel-Cache dieser Karte.

## 7. Entwicklung

```bash
# Backend
cd backend && python -m venv .venv && .venv/bin/pip install -r requirements.txt
.venv/bin/uvicorn app.main:app --reload --port 8080
# Frontend (zweites Terminal)
cd frontend && npm install && npm run dev
# Tests
cd backend && pip install -r requirements-dev.txt && pytest -q
```

Enthält der lokale Repo-Pfad ein `&` (wie „SIDC - C2 - Command & Control"), brechen npm-Scripts unter Windows — dann `node ./node_modules/vite/bin/vite.js build` statt `npm run build`. Der Docker-Build ist nicht betroffen.
