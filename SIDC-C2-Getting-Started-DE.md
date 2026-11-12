# SIDC – C2 — Erste Schritte

> 🇩🇪 Deutsch · 🇬🇧 [English version](SIDC-C2-Getting-Started)

**Worum geht's?** Deine ersten zehn Minuten in C2 — ein Weg für **Spieler**, einer für den **Missionsbau**, einer für **Admins**. **Für wen?** Neue Nutzer. Jeder Schritt verweist auf die Seite mit den Details. Überblick: [SIDC – C2](SIDC-C2-Command-Control-DE).

## 1. Für alle: anmelden und zurechtfinden

1. C2-Adresse im Browser öffnen und anmelden (lokales Konto oder *Mit OIDC anmelden*, falls der Server das anbietet).
2. Die **Sidebar** links: **Pläne** · **Missionsbau** (Projekte) · **Chat** · **Papierkorb**; Missionsbauer sehen zusätzlich **Bibliotheken → ORBAT-Bibliothek**, Admins **Administration**.
3. Oben rechts: Farbschema (Dunkel / Hell / System) und Sprache (DE / EN). Im **Zahnrad** (Einstellungen) liegen Tastenkürzel, Marker-Anzeige, Benachrichtigungen und API-Tokens.

## 2. Spieler: dein erster Plan

```mermaid
flowchart TD
    A["Sidebar: Pläne"] --> B{"Plan schon für dich freigegeben?"}
    B -- "ja" --> C["Plan in der Liste anklicken"]
    B -- "nein" --> D["Neuen Plan erstellen:<br/>1. Name · 2. Karte · 3. Ordner"]
    D --> C
    C --> E["Phase im Zeitstrahl wählen"]
    E --> F["Leertaste: Marker setzen<br/>D: Linie · T: Textfeld"]
    F --> G["Andere sehen jede Änderung live"]
```

1. **Plan öffnen:** Sidebar **Pläne** → Plan anklicken. Für dich freigegebene Pläne stehen dort; Pläne aus Projekten unter **Projekte → Projektname → Plan**.
2. **Neu anlegen** (braucht *darf Pläne erstellen*): **Neuen Plan erstellen** → *1. Name des Plans* → *2. Karte* (später nicht änderbar) → *3. Ablageort (Ordner)* → **Plan erstellen** (oder **Erstellen + Zugriff festlegen**).
3. **Phase wählen** im Zeitstrahl oben. Neue Elemente landen in der **aktiven Phase**.
4. **Auf der Karte planen** mit der Werkzeugleiste links (nur mit Bearbeitungsrecht):

   | Taste | Werkzeug |
   |---|---|
   | `W` | Karte bewegen (Marker anklicken = bearbeiten) |
   | `Leertaste` | Marker setzen: Position klicken, dann Symbol wählen |
   | `D` | Linie zeichnen (Punkte klicken, Doppelklick / grüner Haken = fertig) |
   | `T` | Textfeld (Markdown) |
   | `A` | Zeigen — dein Cursor erscheint bei allen |
   | `Q` / `E` | Rückgängig / Wiederholen |

5. **Etwas finden:** Lupe oder `Strg+F` / `/`.
6. **Hilfe:** der Knopf **?** zeigt alle Tasten (im Zahnrad umbelegbar).

Mehr: [Karte & Werkzeuge](SIDC-C2-Map-Tools-DE) · [Abläufe](SIDC-C2-Workflows-DE).

## 3. Missionsbau: deine erste Mission

```mermaid
flowchart TD
    A["Missionsbau:<br/>Neues Projekt"] --> B["Mitglieder:<br/>Leute oder Gruppen holen"]
    B --> C["Reiter Missionsbau:<br/>Neue Datei aus Vorlage"]
    C --> D["Reiter Pläne: Plan anlegen"]
    D --> E["Im Plan: Ort markieren<br/>Sterne, Aufgaben, Notizen"]
    E --> F["Missionsbau-Phasen:<br/>Vorgaben nur für dich"]
    F --> G["Für Spieler freigeben<br/>oder für Zeus (72 h)"]
```

1. Sidebar **Missionsbau** → **Neues Projekt** → Name und Beschreibung → **Projekt anlegen**. Du bist Owner.
2. Reiter **Mitglieder**: Nutzer oder Gruppen als *Betrachter* oder *Bearbeiter* aufnehmen.
3. Reiter **Missionsbau**: **Neues Dokument** (Fenster *Neue Datei*) mit Vorlage (Missionskonzept, Befehl 5-Absatz, Briefing, Charakter, Fraktion, Ort, Szene).
4. Reiter **Pläne**: Plan anlegen (er behält seine eigene *Zugriff / Freigaben*).
5. Im Plan mit **Ort markieren** (Kartennadel mit Stern) Orte mit Aufgaben, Haftnotizen oder Verzeichnis-Einträgen verbinden.
6. Vorgaben in **Missionsbau-Phasen** (untere Spur im Zeitstrahl) legen und freigeben, wenn sie fertig sind.

Schritt für Schritt: [Abläufe → Mission bauen](SIDC-C2-Workflows-DE) · Projekt-Reiter: [Projekte](SIDC-C2-Projects-DE) · wer sieht was: [Rollen & Sichtbarkeit](SIDC-C2-Roles-Visibility-DE).

## 4. Zeus: während der Mission

1. Der Admin setzt das Häkchen **Zeus** an deinem Nutzer oder deiner Gruppe.
2. Im Plan die Ansicht im Zeitstrahl auf **Zeus** stellen. Spieler-Inhalte siehst du nur zum Ansehen.
3. Für Zeus freigegebene Missionsbau-Phasen erscheinen in der unteren Spur — dort darfst du bearbeiten. Einzeln freigegebene pinke Notizen/Sterne siehst du nur.

Details: [Abläufe → als Zeus arbeiten](SIDC-C2-Workflows-DE).

## 5. Admins: Server einrichten

1. Docker-Stack deployen und mit `BOOTSTRAP_ADMIN_USER` / `BOOTSTRAP_ADMIN_PASSWORD` anmelden.
2. **Administration → Einstellungen:** SIDC-Kataloge hochladen und mindestens ein **Kartenpaket** importieren.
3. **Benutzer & Gruppen:** Nutzer/Gruppen anlegen, *darf Pläne erstellen*, *Missionsbau*, *Zeus* ankreuzen.

Details: [Admin & Installation](SIDC-C2-Admin-Install-DE).
