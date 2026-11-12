# SIDC – C2 — Chat & Benachrichtigungen

> 🇩🇪 Deutsch · 🇬🇧 [English version](SIDC-C2-Chat-Notifications)

**Worum geht's?** Reden innerhalb von C2 (Chat, System-Feed, Aufgaben-Diskussionen) und Benachrichtigt-werden außerhalb — Discord-Direktnachricht, ntfy, Gotify, Matrix, Webhook, E-Mail, Web-Push — plus die **Discord-Brücke**, die Gruppen-Chats in Discord-Kanäle spiegelt. **Für wen?** Alle Nutzer; der Server-Teil (Bot, `.env`) ist für Admins. Überblick: [SIDC – C2](SIDC-C2-Command-Control-DE).

## 1. Chat

Sidebar **Chat** (Badge = ungelesene Nachrichten).

| Unterhaltungstyp (*Neue Unterhaltung*) | Mitglieder |
|---|---|
| **Direkt** | du und eine Person (*Person suchen …*) |
| **Neue Gruppe** | freie Gruppe mit *Gruppenname*; *Mitglied hinzufügen*, *Umbenennen*, *Gruppe verlassen* |
| **Aus Gruppe/Projekt** | Chat zu einer bestehenden Admin-Gruppe oder einem Projekt — die Mitglieder folgen automatisch der Quelle; `@projekt` spricht alle an |

- `Enter` sendet, `Umschalt+Enter` = neue Zeile. Erwähnen mit `@name` / `@gruppe` (Autovervollständigung) — die Person wird benachrichtigt.
- Nachrichten lassen sich löschen. Neue Nachrichten kommen per Polling (im offenen Chat etwa alle 3 s, Badge alle 10 s).
- Aufgaben-Diskussionen und Datei-Kommentare in Projekten funktionieren genauso (siehe [Projekte](SIDC-C2-Projects-DE)).

## 2. System-Feed

Die feste Unterhaltung **System** (*Erwähnungen & Zuweisungen*) oben im Chat sammelt alle Benachrichtigungen. Jeder Eintrag hat **Antworten** — die Antwort landet im Chat bzw. als Aufgaben-Kommentar und markiert den Eintrag als gelesen. *Alle gelesen*, *Gelesene löschen*.

## 3. Benachrichtigungen außerhalb der Seite

Zahnrad → **Benachrichtigungen** → *Kanal hinzufügen*.

```mermaid
flowchart TD
    A["Ereignis: Erwähnung, Zuweisung,<br/>Plan-Zugriff, Projekt-Mitglied"] --> B["Eintrag im System-Feed"]
    B --> C{"Kanal eingerichtet<br/>und Art angehakt?"}
    C -- "nein" --> D["Nur im System-Feed"]
    C -- "ja" --> E["Zustellung im Hintergrund"]
    E --> F["Discord-DM, ntfy, Gotify,<br/>Matrix, Webhook, E-Mail, Web-Push"]
    F --> G["Antwort auf die Discord-DM<br/>landet wieder in C2"]
```

| Kanal | Hinweise |
|---|---|
| **Discord (Direktnachricht)** | entsteht automatisch, sobald dein Discord-Konto verknüpft ist (Abschnitt 4) oder der Admin deine Discord-ID eingetragen hat; Arten wählst du selbst oder schaltest ihn ab |
| **ntfy (Push aufs Smartphone)** | ntfy-Topic/Server |
| **Gotify** | selbst gehosteter Push |
| **Matrix** | Nachricht in einen Raum |
| **Webhook (JSON)** | generischer JSON-POST, optional HMAC-signiert |
| **E-Mail** | nur wenn der Server `SMTP_HOST` gesetzt hat — sonst ausgegraut |
| **Browser / Smartphone (Web-Push)** | *Diesen Browser aktivieren*; ohne Drittanbieter. iPhone: nur nachdem die Seite zum Home-Bildschirm hinzugefügt wurde |

Je Kanal: *Name (optional)*, *Aktiv*, die zuzustellenden **Arten**, *Test senden*, „Zuletzt erfolgreich zugestellt".

| Art | Standard |
|---|---|
| Erwähnung in Aufgabe | an |
| Erwähnung im Chat | an |
| Zuweisung | an |
| Zugriff auf einen Plan erhalten | an |
| Zu einem Projekt hinzugefügt | an |
| Neues Feedback im eigenen Projekt (Owner) | optional (aus) |
| Erwähnung in einem Datei-Kommentar | optional (aus) |

- Geheimnisse (Tokens, Webhook-URLs) werden verschlüsselt gespeichert und gehen nie zurück an den Browser.
- In C2 bereits gelesene Einträge werden nicht gepusht.
- Interne/LAN-Adressen sind als Ziel gesperrt, außer der Admin setzt `NOTIFY_ALLOW_PRIVATE_HOSTS=true` (für selbst gehostetes ntfy/Gotify/Matrix). `PUBLIC_URL` sorgt dafür, dass Benachrichtigungen einen Link enthalten.

## 4. Discord-Konto verknüpfen

1. Zahnrad → **Benachrichtigungen** → **Discord-Konto verknüpfen** → ein Einmal-Code erscheint (*Kopieren*).
2. In Discord `/c2 link` tippen, den Befehl aus der Liste wählen und den Code in das Feld `code` einfügen (wenige Minuten gültig, einmalig).
3. Fertig: deine Discord-Nachrichten erscheinen in verbundenen Chats unter deinem Namen, und Benachrichtigungen kommen als **DM** vom Bot (in der Kanalliste abschaltbar). *Verknüpfung lösen* macht es rückgängig.

Alternativ trägt der Admin deine Discord-Nutzer-ID ein (*Benutzer & Gruppen* → Discord). **Auf eine DM antworten** in Discord mit *Antworten*: der Text landet als Chat-Nachricht bzw. Aufgaben-Kommentar bei der Quelle; der Bot bestätigt mit ✅ (nur für verknüpfte Nutzer und Benachrichtigungen mit Antwortmöglichkeit).

## 5. Discord-Brücke (Gruppen-Chats ⇄ Discord-Kanäle)

```mermaid
flowchart TD
    A{"Wer verbindet?"} -- "Admin" --> B["Administration, Einstellungen:<br/>Discord-Brücke"]
    B --> C["Gruppen-Chat und Kanal wählen,<br/>Verbinden"]
    A -- "Chat-Mitglied" --> D["Chat-Kopf:<br/>Mit Discord verbinden"]
    D --> E["Neuen Code erzeugen,<br/>im Kanal /c2 link + Code"]
    C --> F["Zwei-Wege-Sync"]
    E --> F
    F --> G["Verknüpfte Nutzer unter ihrem Namen,<br/>andere als Name (Discord)"]
```

- Ein **Gruppen-Chat** lässt sich mit einem oder mehreren Discord-Kanälen verbinden. Nachrichten aus C2 erscheinen in Discord; Antworten dort landen im Chat und lösen @-Benachrichtigungen aus.
- Der Bot meldet alle 2 Minuten alle Textkanäle, in denen er lesen/schreiben darf (alle Server); die Admin-Liste zeigt sie. Ohne Meldung: „Der Bot hat noch keine Kanäle gemeldet".
- Bearbeiten und Löschen werden **nicht** synchronisiert; Anhänge kommen als Link an. Achtung: der Chat-Inhalt wird in den Discord-Kanal gespiegelt.
- *Verbindung lösen* (Chat-Kopf) entfernt eine Verbindung.

**Serverseitig:** Der Bot (Red-DiscordBot mit dem Cog `c2bridge`, eigenes Repo „SIDC - C2 - Command & Control-Bot") läuft als Dienst `discord-bot` im selben Compose-Stack und braucht `BRIDGE_TOKEN` und `DISCORD_TOKEN` in der `.env` (optional `DISCORD_OWNER_ID`, `BOT_PREFIX`). Ohne `BRIDGE_TOKEN` meldet die Oberfläche „Die Brücke ist auf dem Server nicht eingerichtet". Das Brücken-Protokoll (`/bridge/*`) ist neutral — Matrix o. Ä. braucht nur einen weiteren Client. Siehe [Admin & Installation](SIDC-C2-Admin-Install-DE).
