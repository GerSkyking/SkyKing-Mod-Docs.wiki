# SIDC – C2 – API-Zugänge

> 🇩🇪 Deutsch · 🇬🇧 [English version](SIDC-C2-API)

**Worum geht's?** Alle Wege, programmatisch mit C2 zu sprechen: welche Schnittstellen es gibt, wie man sich anmeldet und was jede darf. **Für wen?** Admins und Tool-Bauer (ATAKmaps, Bots, Skripte). Token einrichten: [Admin & Installation](SIDC-C2-Admin-Install-DE) §6. Überblick: [SIDC – C2](SIDC-C2-Command-Control-DE).

## 1. Überblick – welcher Zugang wofür

| Zugang | Anmeldung | Einsatz |
|---|---|---|
| **Client-API** (`/api/client/*` + lesende Karten-Routen) | `Authorization: Bearer sidc_…` (API-Token, Scope `maps:read`) | lokale Clients, z. B. [ATAKmaps](ATAKmaps-DE), holen Karten und Kacheln |
| **Web-/REST-API** (alles, was die Browser-Oberfläche nutzt) | Cookie-Session nach Login (`/auth/login` oder OIDC) | die C2-Web-App selbst; Skripte, die sich wie ein Nutzer anmelden |
| **Live-WebSocket** (`/plans/{id}/live`) | Cookie-Session | Echtzeit-Bearbeitung eines Plans (Marker, Striche, Phasen) |
| **Öffentliche Freigabe-Links** (`/public/plans/{token}/…`) | geheimer Link-Token in der URL | Ansicht eines Plans (optional zeigen/bearbeiten) ohne Konto |
| **Öffentliches Feedback-Formular** (`/api/public/feedback/{token}`) | geheimer Link-Token | externe Tester schicken Feedback in ein Projekt |
| **Brücken-API** (`/bridge/*`) | `Authorization: Bearer <BRIDGE_TOKEN>` (Server-`.env`) | Discord-Bot (oder Matrix o. Ä.) ↔ C2-Chat |

> Nur die **Client-API** akzeptiert API-Tokens. Überall sonst wird ein Token abgelehnt – Pläne, Marker, Nutzerdaten, Admin und Token-Verwaltung sind **nur mit Cookie-Session** erreichbar.

## 2. API-Tokens (Client-API)

**Erstellen:** Zahnrad → *API-Tokens* → Name, optional Ablauf in Tagen → *Token erstellen*. Der Token (`sidc_…`) wird **einmalig** angezeigt; gespeichert wird nur der SHA‑256‑Hash. Max. 20 aktive Tokens pro Nutzer. *Widerrufen* jederzeit möglich; ein Passwort-Reset durch einen Admin widerruft alle Tokens des Nutzers.

**Scope:** derzeit nur `maps:read`. Ein Token hat die Rechte seines Nutzers, aber ausschließlich für lesende Kartendaten:

| Methode & Pfad | Liefert |
|---|---|
| `GET /api/client/ping` | Verbindungstest: Server, Version, Protokoll (aktuell `2`), Nutzername, Token-Name/Scopes |
| `GET /api/maps` | Kartenliste |
| `GET /api/maps/{id}/style.json` | MapLibre-Style |
| `GET /api/maps/{id}/tiles/{layer}/{z}/{x}/{y}.png` | Kacheln |
| `GET /api/maps/{id}/topo.geojson`, `locations.json`, `contours.geojson`, `peaks.geojson`, `{layer}.geojson` | Zusatzdaten der Karte |

**Limits:** Karten-Routen 6000 Anfragen/Min. pro Token, `ping` 60/Min.; darüber `429`. Ungültiger/abgelaufener/widerrufener Token → `401`, fehlender Scope → `403`.

```bash
curl -H "Authorization: Bearer sidc_XXXX" https://dein-c2.example/api/client/ping
```

Die Token-Verwaltung selbst (`GET/POST /api/tokens`, `DELETE /api/tokens/{id}`) geht nur mit Cookie-Session – ein Token kann nie Tokens erstellen oder verlängern.

## 3. Web-/REST-API (Cookie-Session)

Die Browser-Oberfläche ist ein normaler REST-Client; dieselben Endpunkte lassen sich aus Skripten nutzen, die sich per `POST /auth/login` anmelden und das Session-Cookie behalten. Die Hauptgruppen:

| Präfix | Was |
|---|---|
| `/auth/*` | Login, Logout, `me`, `me/export` (eigene Daten), OIDC-Login |
| `/plans`, `/folders` | Pläne, Ordner, Papierkorb, Versionen & Wiederherstellen, Klonen, Snapshot, Vorschaubild, Ebenen, Phasen, Rechte, Freigabe-Links |
| `/plans/{id}/images`, `/plans/{id}/orbats` | Bilder auf einem Plan, mit dem Plan verknüpfte ORBATs |
| `/api/orbats` | ORBAT-Bibliothek: Bäume, Knoten, Klonen, Rechte |
| `/projects`, `/project-folders` | Projekte: Dateien, Notizen, Aufgaben, Kommentare, Mitglieder, Aktivität, Zeitleiste, Suche, Meilensteine, Feedback |
| `/chat/*` | Unterhaltungen, Mitglieder, Nachrichten, Ungelesenes, Benachrichtigungen (System-Feed) |
| `/notify/*` | Benachrichtigungskanäle (Discord-DM, ntfy, Matrix, Web-Push, E‑Mail) |
| `/api/maps`, `/api/map-sources`, `/api/catalog` | Kartenverwaltung/-Import, Kartenquellen, SIDC-Katalogdateien |
| `/api/favorites` | Marker-Favoriten |
| `/api/admin/*` | Admin-Bereich (Nutzer, Gruppen, Audit …) – nur Admins |
| `/api/tokens` | eigene API-Tokens |

Die Rechte sind dieselben wie in der Oberfläche (Rollen, Plan-/Projekt-Rechte, siehe [Rollen & Sichtbarkeit](SIDC-C2-Roles-Visibility-DE)); die API gibt nie mehr her als die Oberfläche.

**Interaktive Referenz:** Das Backend ist FastAPI, die vollständige, stets aktuelle Routenliste mit Schemas liegt deshalb unter `/docs` (Swagger UI) und `/openapi.json` deiner Instanz.

## 4. Live-WebSocket

`wss://<host>/plans/{plan_id}/live` – braucht die Cookie-Session und einen passenden `Origin` (andere Origins werden mit Code `4403` geschlossen). Der Editor synchronisiert darüber Marker, Striche, Beschriftungen, Bilder und Phasen in Echtzeit; der Server prüft die Rechte laufend neu. Nicht als stabile Schnittstelle für Dritte gedacht.

## 5. Öffentliche Links (ohne Konto)

- **Plan-Freigabe-Link:** `GET /public/plans/{token}` (Plandaten), `…/images/{image_id}/raw`, `…/style.json`, `…/tiles/…`, `…/topo.geojson` und die übrigen Kartenebenen; `WS /public/plans/{token}/live` für die Live-Ansicht. Was der Besucher darf (zeigen, bearbeiten, verschieben, Builder-Phasen sehen, Phasen-Einschränkung), legt der Plan-Eigentümer pro Link fest. Kachel-Abrufe sind pro IP und Token begrenzt. Widerruf durch Löschen des Links.
- **Feedback-Formular:** `GET/POST /api/public/feedback/{token}` – der Feedback-Token eines Projekts (im Projekt erzeugen/entfernen). Jeder mit dem Link kann einsenden; mehr ist nicht erreichbar.

Beide Tokens wie Passwörter behandeln.

## 6. Brücken-API (Bot ↔ Chat)

Neutrales Protokoll für Chat-Brücken, abgesichert mit dem `BRIDGE_TOKEN` des Servers (leer = Brücke aus). Bot-Seite: `POST /bridge/channels` (Kanäle melden), `GET /bridge/links`, `POST /bridge/inbound` (Nachricht von der anderen Plattform), `GET /bridge/outbox` + `POST /bridge/outbox/ack` (auszuliefernde Nachrichten), `POST /bridge/dm-reply`, `POST /bridge/claim` (Plattform-Konto per Code verknüpfen). Nutzer-/Admin-Seite (Cookie-Session) unter `/bridge/me`, `/bridge/code`, `/bridge/identities`, `/bridge/links`, `/bridge/admin/*`. Details: [Chat & Benachrichtigungen](SIDC-C2-Chat-Notifications-DE).

## 7. Sicherheitshinweise

- Immer HTTPS; Tokens und Cookies sind Geheimnisse.
- Pro Gerät ein eigener Token mit Ablauf; verlorene Tokens in der Token-Liste widerrufen.
- Tokens sind für Kartendaten bewusst nur lesend – keine Schreibzugriffe per API-Token.
- Eine Token-basierte Schreib-API gibt es nicht; Änderungen brauchen die eingeloggte Cookie-Session.
