# SIDC – C2 — Abläufe (Schritt für Schritt)

> 🇩🇪 Deutsch · 🇬🇧 [English version](SIDC-C2-Workflows)

**Worum geht's?** Die typischen Aufgaben in C2 als kurze Schrittlisten mit Ablaufdiagrammen — von „Plan anlegen" bis „an Zeus freigeben". **Für wen?** Spieler (Abschnitte 1–5, 9–10), Missionsbau (6–8) und Zeus (11). Tasten sind die Standardbelegung (im Zahnrad änderbar, siehe [Karte & Werkzeuge](SIDC-C2-Map-Tools-DE)); wer was darf, steht unter [Rollen & Sichtbarkeit](SIDC-C2-Roles-Visibility-DE).

## 1. Einen Plan anlegen und teilen

1. Sidebar **Pläne** → Karte **Neuen Plan erstellen**: *1. Name des Plans* → *2. Karte* (später nicht änderbar) → *3. Ablageort (Ordner)*.
2. **Plan erstellen** öffnet ihn sofort; **Erstellen + Zugriff festlegen** fragt vorher, wer Zugriff bekommt.
3. Im Plan oben rechts **Zugriff / Freigaben** (Owner): Nutzer oder Gruppen als **Lesen**, **Bearbeiten** (mit den vier Rechten *setzen · bewegen · löschen · malen*) oder **Voll (owner)** eintragen.
4. Optional: **Öffentlicher Link (nur ansehen)** — ohne Login, mit Bezeichnung, Ablauf in Tagen, Eingrenzung (Phasen oder Zeitfenster), widerrufbar.

- **Ordner:** Pläne und Ordner per Drag & Drop aufeinanderziehen oder **Verschieben nach…** nutzen. Ein gelöschter Ordner schiebt seinen Inhalt eine Ebene nach oben.
- **Klonen:** kopiert den Plan samt Phasen, Layern, Markern und Linien in einen Zielordner, optional mit Freigaben (*Freigaben mitkopieren*). Textfelder/Sterne werden nicht mitkopiert; Missionsbau-Inhalte nicht für Nicht-Missionsbauer.
- **Papierkorb:** gelöschte Pläne landen im **Papierkorb** — *Wiederherstellen* oder *Endgültig löschen*.

## 2. Marker setzen und bearbeiten

1. `Leertaste` (**Marker setzen**) → Position klicken → die Marker-Auswahl öffnet sich.
2. Auswahl über **QuickMenü** (Zugehörigkeit → Kategorie → Symbol), **Katalog** (Suche) oder **Marker-Baukasten** (Dropdowns, Live-Vorschau, SIDC-Nummer-Eingabe).
3. Optional: Einheitstext, Zusatztext, Richtung, Farbe, **Taktischer Layer** (Standard *Auto*), Gesperrt, Zeitstempel, **Erweitert (Modifikatoren)**.
4. Linien-Symbole wiederholen sich mit jedem Klick bis zum **Rechtsklick**.

**Bearbeiten:** Maus über den Marker → Schnellknöpfe *Löschen · Verschieben · Bearbeiten*. Oder im Werkzeug *Karte bewegen* anklicken. Im Bearbeiten-Fenster: Texte, Drehung, Größe, Phase (auch *Weitere Phasen*), Layer, Sperren, Modifikatoren, **Klonen**, **★ Favorit**. Favoriten (`R`) setzen gespeicherte Marker per Klick. Kopieren / Ausschneiden / Einfügen: `C` / `X` / `V`.

## 3. Linien und benannte Flächen zeichnen

**Linie:** `D` → Punkte klicken → **Doppelklick** oder **grüner Haken** beendet; **Rechtsklick / Esc verwirft** die laufende Linie. Farbe, Stärke, Phase, *Weitere Phasen* und Layer stehen im Linien-Menü.

**Benannte Fläche:**

```mermaid
flowchart TD
    A["D: Linien-Werkzeug"] --> B["Mindestens 3 Punkte klicken"]
    B --> C["Zurück an den Startpunkt:<br/>er wird grün"]
    C --> D["Klick: die Linie schließt sich zur Fläche"]
    D --> E["Fenster Fläche benennen"]
    E --> F["Name (optional)<br/>Symbol wählen … oder SIDC direkt eingeben"]
    F --> G["Schraffiert füllen an / aus"]
    G --> H{"Übernehmen oder Ohne Namen / Esc"}
    H --> I["Karte: Symbol über dem Namen,<br/>darunter Größe (m², ha, km²)"]
    I --> J["Später: Zahnrad der Linie oder Stützpunkte ziehen"]
```

- Einheiten- und Punktsymbole stehen über dem Namen; Symbole, die sich nicht als Punktsymbol zeichnen lassen, entfallen (dann nur der Name).
- Nachträglich: Fläche anklicken → Zahnrad (*Name*, *Symbol*, *Schraffiert füllen*, *Geschlossene Fläche* an/aus) oder Stützpunkte ziehen. Rückgängig/Wiederholen gilt auch für Linien.
- Benannte Flächen sieht jeder, der Phase/Layer der Linie sieht, auch über öffentliche Links.

## 4. Phasen, Phasen-Notizen, Briefing und Präsentation

```mermaid
flowchart TD
    A["Plan öffnen"] --> B["Zeitstrahl: + Phasen<br/>(erste Phase Base ist gesperrt)"]
    B --> C["Phase wählen:<br/>neue Elemente landen dort"]
    C --> D["Phasen-Notizen (Y oder Doppelklick):<br/>Markdown und Bilder"]
    D --> E{"Ausgabe"}
    E -- "Briefing als PDF" --> F["Je Phase eine Seite:<br/>Kartenausschnitt, Notizen, Bilder"]
    E -- "Präsentationsmodus" --> G["Vollbild, nur Karte:<br/>‹ › oder Pfeiltasten, Esc beendet"]
    E -- "Screenshot" --> H["Nur Karteninhalt,<br/>Auflösung und Format, DTG"]
```

1. **Phasen:** im Zeitstrahl Klick = wählen, Ziehen = verschieben, an den Kanten ziehen = Dauer. *+ Phasen* legt eine an. `←` / `→` wechseln.
2. **Elemente** gehören zur aktiven Phase; im Bearbeiten-Fenster Phase ändern oder *Weitere Phasen* ergänzen. Der Regler *Sichtbarkeit fremder Phasen* bestimmt, wie stark andere Phasen durchscheinen.
3. **Phasen-Notizen:** `Y` oder Doppelklick auf einen Phasen-Balken — Markdown mit Bildern, ein Reiter je Phase.
4. **Briefing-PDF** (Topbar): je Phase eine Seite mit Kartenausschnitt, Phasen-Notizen und Bildern; Missionsbauer wählen **Spieler**- oder **Missionsbau**-Briefing. Sind ORBATs verknüpft, kommt eine Seite *Kräfteübersicht* dazu (siehe [ORBAT](SIDC-C2-ORBAT-DE)).
5. **Präsentationsmodus** (Topbar): Vollbild ohne Bedienelemente; eine kleine Leiste mit ‹ Phasenname › und *Beenden (Esc)*; Pfeiltasten oder Bild auf/ab wechseln die Phase.
6. **Screenshot** (Kamera): nur Karteninhalt, Auflösung (Aktuell, 1920×1080, 2560×1440, 3840×2160, Benutzerdefiniert) und Format (PNG, JPEG, WebP), militärischer DTG unten links. Das Datum/Zeit-Feld überschreibt „jetzt".

- Wird eine Spieler-Phase gelöscht, bleiben ihre Elemente als „global" (immer sichtbar) erhalten; Inhalte gelöschter Missionsbau-Phasen werden mitgelöscht.

## 5. Im Plan suchen

1. Lupe in der Topbar oder `Strg+F` / `/`.
2. Tippen — gesucht wird in Markern (Beschriftung, Zusatztext, Symbolname), Notizen und Sternen (auch verknüpfte Orte/Titel), benannten Linien/Flächen, Kartenbildern, Ortsnamen und Phasen. Groß/klein und Umlaute egal (`mueller` = `müller` = `muller`).
3. Pfeiltasten + `Enter` oder Klick: die Karte fliegt hin und der Treffer leuchtet ~3 s auf. Treffer in einer anderen Phase wechseln die Phase; Treffer in einem ausgeblendeten Layer blenden ihn wieder ein (beides steht vorher in der Liste).
4. `Esc` leert / schließt. Gefunden wird nur, was deine aktuelle Ansicht (Spieler / Missionsbau / Zeus) zeigen darf. Funktioniert auch mit Nur-Lese-Zugriff und am Handy.

## 6. Eine Mission bauen (Missionsbau)

1. **Projekt:** Sidebar **Missionsbau** → **Neues Projekt**. Du bist Owner. **Mitglieder**: Leute oder Gruppen holen (*Betrachter* lesen, *Bearbeiter* schreiben).
2. **Konzept:** Reiter **Missionsbau** → **Neues Dokument** → Vorlage (Missionskonzept, Befehl (5-Absatz), Briefing, Charakter, Fraktion, Ort, Szene). Überschriften mit Uhrzeit (`## 06:30 Anmarsch`, `## T+01:30 Feindkontakt`) erscheinen im Reiter **Zeitleiste**; **Verzeichnis** sortiert die Dateien nach Typ.
3. **Plan:** Reiter **Pläne** → Plan anlegen (oder *Bestehenden Plan hierher verschieben*). Pläne behalten ihre eigene *Zugriff / Freigaben*.
4. **Orte markieren:** im Plan das Werkzeug **Ort markieren** — siehe Abschnitt 7.
5. **Arbeit verteilen:** Reiter **Aufgaben** (Kanban *Offen · In Arbeit · Review · Erledigt*) mit Zuständigen, Fälligkeit, Priorität; Fragen in der *Diskussion* der Aufgabe (`@name`, `@projekt`). Siehe Abschnitt 8.
6. **Vorgaben im Plan:** Missionsbau-Phasen (untere Spur im Zeitstrahl) enthalten, was nur der Missionsbau sehen soll. Ansicht oben umschalten: **Spieler** · **Missionsbau** · **Zeus**.
7. **Freigeben:** Missionsbau-Phase → Phasen-Notizen → *Für Spieler freigeben (wirkt wie Base)* oder *Für Zeus freigeben* (Abschnitt 9).
8. **Stand verfolgen:** **Übersicht** (offene Aufgaben je Person, Fälliges, Meilensteine, Projektstatus *Entwurf → Review → Test → Freigabe*), **Aktivität**, **Feedback**.

## 7. Orte markieren (Sterne)

Nur für den Missionsbau und nur in Plänen, die zu einem Projekt gehören.

```mermaid
flowchart TD
    A["Werkzeug Ort markieren"] --> B["Auf die Karte klicken:<br/>der Stern steht sofort"]
    B --> C{"Was ist hier?"}
    C -- "Neu im Verzeichnis" --> D["Datei aus passender Vorlage<br/>(Ort vorausgewählt)"]
    C -- "Aufgabe" --> E["Aufgabe im Projekt:<br/>Zuständig, Fällig, Priorität"]
    C -- "Haftnotiz" --> F["Notiz auf dem Projekt-Whiteboard"]
    C -- "Bestehendes verknüpfen" --> G["Datei, Aufgabe, Plan,<br/>Notiz, Bild oder Ort"]
    C -- "Nur Kartennotiz" --> H["Normales Textfeld,<br/>kein Projekt-Eintrag"]
    D --> V{"Sichtbar für"}
    E --> V
    F --> V
    G --> V
    H --> V
    V -- "Alle" --> Y["Gelber Stern in der gewählten Phase"]
    V -- "Nur Missionsbau" --> P["Pinker Stern auf dem Layer<br/>Missionsbau-Notizen"]
    Y --> R["Optional: Bereich um den Stern zeichnen"]
    P --> R
```

1. **Ort markieren** (Kartennadel mit Stern) wählen und **auf die Karte klicken** — der Stern steht sofort (`Esc` bricht ab).
2. Im Fenster **Was ist hier?** wählen:
   - **Neu im Verzeichnis** — *Ort* (vorausgewählt), *Charakter*, *Fraktion*, *Szene*, *Missionskonzept*, *Befehl (5-Absatz)*, *Briefing* oder *Sonstiges*: aus Name und Beschreibung wird eine Datei aus der passenden Vorlage im Bereich *Missionsbau*, sofort im **Verzeichnis** einsortiert und mit Verweis auf den Plan.
   - **Weiteres:** **Aufgabe** (Titel, *Was soll hier passieren?*, *Zuständig*, *Fällig*, *Priorität*; mit Bezug zu diesem Plan) · **Haftnotiz** (landet auf dem Whiteboard) · **Bestehendes verknüpfen** (Datei, Aufgabe, Plan, Notiz, Bild oder Ort wählen; optional mit eigener Bezeichnung und Beschreibung) · **Nur Kartennotiz**.
3. **Sichtbar für:** *Alle (normale Notiz)* → gelber Stern in der gewählten Phase · *Nur Missionsbau* (vorausgewählt) → pinker Stern auf dem Layer *Missionsbau-Notizen*.
4. **Anlegen.** Neues anlegen braucht **Bearbeiter-Recht im Projekt**; fehlt es, sind die Knöpfe gesperrt und der Dialog sagt warum (z. B. nicht im Projekt eingetragen, Projekt archiviert).

**Bereich um den Stern:** Häkchen *Danach Bereich um den Stern zeichnen* — oder später der Bereich-Knopf am Stern (Tooltip *Bereich zeichnen*, bei vorhandenem Bereich *Bereich bearbeiten (Ecken ziehen)*). Linksklicks setzen die Ecken; ein Klick auf den (grünen) Startpunkt schließt die Fläche, sie wird schraffiert (Füllung 25 %, Rand 50 %, Farbe wie der Stern). Eine offene Linie übernimmst du mit ✓, Enter oder Rechtsklick; Esc bricht ab. Später: Bereich anklicken → Ecken ziehen, Leiste mit *Fertig*, *Bereich neu zeichnen*, *Bereich entfernen*. Der Bereich wandert mit dem Stern mit und folgt seiner Sichtbarkeit; die Größe (Fläche bzw. bei offener Linie die Länge) steht unter dem Stern.

**Auf der Karte:** Neben dem Stern stehen die verknüpften Ziele — Klick öffnet sie in einem neuen Tab; beim Überfahren erscheint die Beschreibung. Über dem Stern erscheinen *Einklappen · Zeus-Freigabe · Bearbeiten · Löschen*. Im Projekt zeigt jedes Ziel **Erwähnt in …**, und **Verzeichnis → Auf der Karte** listet alle Sterne und Notizen aller Pläne mit Sprung an die Stelle.

## 8. Ein Projekt (oder Teile davon) an Einzelne auslagern

```mermaid
flowchart TD
    A["Projekt-Owner"] --> B["Mitglieder: Person<br/>als Bearbeiter aufnehmen"]
    B --> C["Aufgaben: Aufgabe anlegen,<br/>Zuständig = Person, Fällig am"]
    C --> D["Person wird benachrichtigt:<br/>System-Feed, Discord-DM, Push …"]
    D --> E{"Muss die Person im Plan arbeiten?"}
    E -- "ja" --> F["Plan: Zugriff / Freigaben,<br/>Person mit Bearbeiten eintragen"]
    E -- "nein" --> G["Person bearbeitet die Aufgabe:<br/>In Arbeit, dann Review"]
    F --> G
    G --> H["Diskussion in der Aufgabe<br/>mit @name"]
    H --> I["Owner prüft: Review zu Erledigt"]
```

1. Reiter **Mitglieder** → Nutzer (oder Gruppe) wählen → Rolle **Bearbeiter** → *Hinzufügen* → **Speichern**. Die Person bekommt „Zu einem Projekt hinzugefügt".
2. Reiter **Aufgaben** → Aufgabe mit **Zuständig** und **Fällig am**; optional Bezug zu Plan oder Dokument. Die zuständige Person wird benachrichtigt („Zuweisung").
3. Findet die Arbeit auf der Karte statt: **Plan-Zugriff** extra vergeben (*Zugriff / Freigaben* → *Bearbeiten*) — die Projektrolle gibt keine Planrechte.
4. Dateien im Reiter *Missionsbau* sieht nur der **Missionsbau**; muss die Person Dateien schreiben, setzt der Admin bei ihr *Missionsbau*.
5. Verfolgen in **Übersicht** (offene Aufgaben je Person, Überfälliges) und **Aktivität**.

## 9. An Zeus freigeben

```mermaid
flowchart TD
    A{"Was freigeben?"} -- "eine Missionsbau-Phase" --> B["Phasen-Notizen der<br/>Missionsbau-Phase öffnen"]
    A -- "eine pinke Notiz / einen Stern" --> N["Auge anklicken<br/>(72 h)"]
    B --> C["Für Zeus freigeben ankreuzen"]
    C --> D{"Frist"}
    D -- "72 h (vorausgewählt)" --> E["Freigegeben bis Datum und Uhrzeit"]
    D -- "Unbegrenzt oder eigener Wert" --> E
    N --> E
    E --> F["Zeus schaltet die Ansicht auf Zeus"]
    F --> G{"Zurückgenommen oder abgelaufen?"}
    G -- "zurückgenommen" --> H["Für Zeus wieder verborgen"]
    G -- "Frist vorbei" --> I["Verschwindet beim nächsten Laden"]
```

- **Phasen:** Zeus sieht eine freigegebene Missionsbau-Phase in der unteren Spur und darf dort **bearbeiten**.
- **Einzelne Notizen/Sterne:** Zeus sieht sie **nur zum Ansehen**. Weitere Optionen (Frist) im Notiz-Editor.
- **Für Spieler freigeben (wirkt wie Base)** ist die Alternative: Inhalt erscheint bei Spielern wie die Base-Phase, Bearbeiten bleibt beim Missionsbau.

## 10. Versionen und Wiederherstellen

1. Topbar **Versionsverlauf** → **Aktuellen Stand als Version sichern** mit Bezeichnung (Bearbeiter oder Owner). Die Liste zeigt Bezeichnung, Datum, Autor und Anzahl Marker/Linien; beim Sichern entsteht auch das Vorschaubild des Plans.
2. **Wiederherstellen** (Owner) setzt den Plan auf diesen Stand zurück — der aktuelle Stand wird **vorher automatisch als Version gesichert**.
3. Rückgängig/Wiederholen (`Q` / `E`) gilt für deine letzten eigenen Aktionen; Dateien in Projekten haben einen eigenen Verlauf (siehe [Projekte](SIDC-C2-Projects-DE)).

## 11. Als Zeus arbeiten

1. Der Admin setzt das Häkchen **Zeus** an deinem Nutzer oder deiner Gruppe.
2. Im Plan die Ansicht im Zeitstrahl auf **Zeus** stellen. Spieler-Inhalte siehst du nur; in Spieler-Phasen setzt du nichts.
3. Für Zeus freigegebene Missionsbau-Phasen erscheinen in der unteren Spur — dort bearbeiten.
4. Einzeln freigegebene pinke Sterne/Notizen siehst du nur. Abgelaufene Freigaben verschwinden beim nächsten Laden.
