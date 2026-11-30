# SIDC – C2 — Karte & Werkzeuge

> 🇩🇪 Deutsch · 🇬🇧 [English version](SIDC-C2-Map-Tools)

**Worum geht's?** Nachschlagen für die Plan-Ansicht: Werkzeugleiste und Tasten, Topbar, Zeitstrahl, Marker-Wizard, Textfelder und Bilder, die Menüs *Karte* und *Layer* (inkl. Höhenlinien/Höhenpunkte), Suche und Einstellungen. **Für wen?** Alle, die auf der Karte arbeiten. Schritt-für-Schritt-Anleitungen stehen unter [Abläufe](SIDC-C2-Workflows-DE); Überblick: [SIDC – C2](SIDC-C2-Command-Control-DE).

## 1. Werkzeugleiste (links)

Die Zeichenwerkzeuge erscheinen nur mit Bearbeitungsrecht; *Karte*, *Layer*, *ORBAT im Plan* sind immer da.

| Werkzeug | Taste | Was es tut |
|---|---|---|
| **Karte bewegen** | `W` | schieben/zoomen/drehen; Marker anklicken = bearbeiten; mittlere Maustaste auf einem Marker zieht ihn; Linien/Messlinien auswählen; Rechtsklick = Menü mit den anderen Werkzeugen an dieser Stelle (Rechts-Ziehen dreht) |
| **Zeigen** | `A` | dein Cursor erscheint bei allen (Spielerfarbe, gelber Ring), Karte fixiert; rechte Maustaste zieht einen Pfeil. Auch für Betrachter |
| **Linie zeichnen** | `D` | gerade Segmente; Doppelklick / grüner Haken = fertig, Rechtsklick / Esc = verwerfen; Klick auf den grünen Startpunkt (ab 3 Punkten) schließt zur **benannten Fläche**; Farbe, Stärke, Phase, *Weitere Phasen*, Layer im Menü |
| **Punkt** | `P` | setzt mit jedem Klick einen einfachen Punkt (Werkzeug bleibt aktiv): Farbe aus der Linien-Palette oder beliebig über das gestrichelte Farbfeld, Größe klein/mittel/groß, optionaler Text neben dem Punkt, Phase, *Weitere Phasen*, Layer in einem beweg-/anheftbaren Menü wie bei der Linie; Punkt anklicken (Karte bewegen) → ziehen verschiebt, Zahnrad = Farbe/Größe/Text/Phase/Layer, Papierkorb löscht; Rückgängig/Wiederholen, Radierer und Suche (über den Text) wie bei Linien |
| **Marker verschieben** | `M` | Marker mit der linken Taste ziehen (v. a. Touch; Knopf erscheint am Handy) |
| **Lineal** | `F` | beliebig viele Punkte, Teil- und Gesamtstrecke (mit 3D-Höhe); Doppelklick / grüner Haken = fertig, Rechtsklick / Esc = verwerfen; Messlinien bleiben stehen, mit Phase/Layer-Menü |
| **Radierer** | `S` | löscht Marker, Linien, Punkte und Messlinien im Kreis (Größe einstellbar, Panel verschieb-/fixierbar) |
| **Textfeld** | `T` | Markdown-Notiz auf der Karte (einklappbar, feste Größe oder mit der Karte skalierend, an den Rändern größenverstellbar) |
| **Marker setzen** | `Leertaste` | erst Position klicken, *dann* öffnet der Wizard; Abbrechen lässt den Modus aktiv |
| **Ort markieren** | – | Missionsbau, nur Projekt-Pläne: setzt einen **Stern**, dann *Was ist hier?* — siehe [Abläufe](SIDC-C2-Workflows-DE) |
| **Karte** | – | Menü Grundkarte (Abschnitt 6) |
| **Layer** | – | Layer-Menü (Abschnitt 7) |
| **ORBAT im Plan** | – | verknüpfte ORBATs, Einheiten auf die Karte setzen — siehe [ORBAT](SIDC-C2-ORBAT-DE) |
| **Favoriten** | `R` | gespeicherte Marker (mit Farbe) setzen |

Die mittlere Maustaste schiebt in allen anderen Werkzeugen die Karte. Panels lassen sich verschieben und anheften.

Seit Version 1.1 dazugekommen:

- **Linien und Flächen:** Zwischenpunkte einfügen, Füllmuster (schräg, senkrecht, waagerecht, gekreuzt, voll) und Füllstärke, Farbe aus der Palette oder frei wählbar, auch beim nachträglichen Bearbeiten.
- **Lineal:** Messlinien werden gespeichert und für alle synchronisiert, mit Phase, weiteren Phasen und Layer. Undo, Radierer und Stützpunkte funktionieren wie bei Zeichenlinien.
- **Marker drehen:** mit gedrückter rechter Maustaste am Marker ziehen.
- **Bereich um einen Marker:** Linie oder Fläche mit eigener Farbe, eigenem Muster und eigener Stärke; Einstellungen über das Zahnrad. Die öffentliche Ansicht zeigt diese Bereiche mit.
- **Marker-Wizard:** merkt sich die letzten Einstellungen, Volltextsuche für Modifikatoren.
- **Phase kopieren:** Knopf neben *+ Phase* kopiert eine Phase in einen anderen Plan oder eine andere Phase; die ORBAT-Verknüpfung bleibt erhalten.
- **Karten-Beschriftungen** bleiben unter Flächen halb sichtbar; der Zeitstrahl nutzt die volle Breite.

### Weitere Tasten

| Taste | Aktion |
|---|---|
| `Q` / `E` | Rückgängig / Wiederholen (eigene Aktionen: verschieben, bearbeiten, sperren, Linien) |
| `X` / `C` / `V` | Marker ausschneiden / kopieren / einfügen |
| `←` / `→` | Phase zurück / vor |
| `Y` | Phasen-Notizen |
| `N` | Karte nach Norden |
| `I` | Info-Fenster zum Marker unter der Maus (Zeiger vorher auf den Marker halten) |
| `M` | Marker verschieben — nochmaliges Drücken schaltet den Modus aus |
| `Strg+F` oder `/` | im Plan suchen |
| `Esc` | abbrechen / Fenster schließen |

Alle Werkzeug-Tasten sind umbelegbar: Zahnrad → *Tastenkürzel (Werkzeuge)* (Taste anklicken, neue Taste drücken, `Esc` bricht ab). Der Knopf **?** (*Hilfe – Tasten & Funktionen*) zeigt immer die aktuelle Belegung.

## 2. Topbar

| Element | Funktion |
|---|---|
| **3D** | Kippen an/aus (in 2D nur drehen) |
| **Lock Rotation** / Kompass **↑** | Kartendrehung sperren (immer genordet) / Klick = nach Norden ausrichten |
| **Rückgängig / Wiederholen** | wie `Q` / `E` |
| **Datum/Zeit** | Zeitstempel für Screenshot und Briefing (leer = jetzt) |
| **Kamera** | Screenshot der Karte (ohne Bedienelemente); ▾ = Optionen *Auflösung* / *Format* |
| **Briefing** | *Briefing als PDF (je Phase eine Seite)* |
| **Sprache der Kartenbeschriftung** | Sprache der Ortsnamen (13 Sprachen, unabhängig von der UI-Sprache) |
| **Lupe** | *Im Plan suchen* (Abschnitt 9) |
| **Präsentationsmodus** | Vollbild, nur Karte + Phasen-Umschalter |
| **Versionsverlauf** | Versionen sichern / wiederherstellen |
| **Hilfe** | Tasten & Funktionen |
| **Zahnrad** | Einstellungen (Abschnitt 10) |
| **Zugriff / Freigaben** | Rechte und öffentliche Links (Owner) |
| Cursor-Anzeige (rechts) | Welt-X / Y und Höhe unter dem Mauszeiger (auch in 2D) |
| **Anzeigegröße** | Marker- und Textgröße nur für dich (einklappbare Box) |

Auf schmalen Bildschirmen wandert ein Teil der Topbar in einen Knopf *Menü*.

## 3. Zeitstrahl (unter der Topbar)

- **Phasen** als Balken: Klick = wählen, Ziehen = verschieben, Kanten = Dauer, Doppelklick = Phasen-Notizen. **+ Phasen** legt eine Spieler-Phase an. Die erste Phase **Base** ist gesperrt. *H-Stunde (Operationsbeginn)* setzt den Zeitbezug.
- **Zwei Spuren:** Spieler-Phasen (oben) und Missionsbau-Phasen (unten, nur Missionsbau; zusätzliche *Zwischenphasen* wie 1.1 möglich).
- **Ansichts-Umschalter** *wirke als*: **Spieler** · **Missionsbau** · **Zeus** (siehe [Rollen & Sichtbarkeit](SIDC-C2-Roles-Visibility-DE)).
- Regler: *Sichtbarkeit fremder Phasen* (0 % = ausgeblendet) und *Transparenz Spieler ↔ Missionsbau*.
- Zoom mit den +/–-Knöpfen oder `Strg` + Mausrad. Am Handy ersetzt eine Phasen-Auswahl den Zeitstrahl.
- **Phasen-Notizen:** verschiebbares, größenverstellbares Fenster, Markdown mit Bildern, ein Reiter je Phase, automatisch gespeichert. Bei Missionsbau-Phasen stehen hier die Freigaben (*Für Spieler freigeben*, *Für Zeus freigeben*).

## 4. Marker-Wizard

| Teil | Inhalt |
|---|---|
| **QuickMenü** | Zugehörigkeit → Kategorie (mit ↳ markiert) → Symbol; Knopf **Platzieren** auch oben neben *← zurück* |
| **Katalog** | volle Suche in `SIDC_AllMarkersCatalog.json` |
| **Marker-Baukasten** | Dropdowns für Kategorie / Marker / Identität / Echelon / Modifikatoren, je mit Suche, Live-Vorschau + SIDC-Anzeige; *SIDC-Nummer (ganz oder teilweise)* → *Passenden Marker setzen* |
| Felder | *Einheitstext (Amplifier)*, *KI-/Zusatztext*, *Richtung*, Farbe, *Taktischer Layer* (Standard *Auto*), *Gesperrt*, *Zeitstempel* |
| **Erweitert (Modifikatoren)** | Dropdowns *Modifikator 1*, *Modifikator 2*, *HQ / Task Force / Dummy*, *Zustand / Einsatzbereitschaft* — gelesen aus `SIDC_ModifierCatalog.json` |

Nur die vier Zugehörigkeiten Freund / Feind / Neutral / Unbekannt. Linien-Symbole (und linienbildende Favoriten) wiederholen bis zum **Rechtsklick**. **Nur-Text-Marker** (*Spezial → Clear for Text*) zeigen nur Text mit frei wählbarer Textfarbe. Eine Markerfarbe färbt die schwarzen Symbolanteile (Rahmenfarben bleiben).

### Beschriftung, Hover, Bearbeiten

- **Dauerhafte Beschriftung** unter jedem Marker: Einheitstext (sonst der Symbolname aus dem Katalog) + die gesetzten Modifikatoren. Schalter: Zahnrad → *Marker-Anzeige* → *Marker-Texte anzeigen*.
- **Hover:** Ersteller, Phase und Layer + Schnellknöpfe **Löschen** (mit Bestätigung) · **Verschieben** · **Bearbeiten**. *Ausführliche Marker-Info beim Überfahren* (Zahnrad) blendet die lange Beschreibung ein.
- **Bearbeiten-Fenster** (Klick außerhalb / `Esc` schließt): Einheits- & Zusatztext, *Icon-Drehung (°)*, *Icon-Größe (für alle)*, Phase + *Weitere Phasen*, Layer, *Gesperrt*, Modifikatoren, *ORBAT-Knoten* (Missionsbau), **Klonen**, **★ Favorit**, **Löschen**.

### Symbol-Rendering

Primär: **milsymbol.js** (`standard: "APP6"`, 30-stelliges SIDC). Fallback: ein vorgerendertes PNG aus dem Katalog. Letzte Stufe: ein farbiger Punkt. **Richtungspfeile** als Vektor-Geometrie, orientiert wie ATAKmaps (Luft = verlängerte Linie + Pfeilspitze, Boden = fester Steg + drehender Pfeil).

| SIDC-Stelle (0-basiert) | Feld | gesetzt durch |
|---|---|---|
| 3 | Zugehörigkeit (Identität) | Marker-Auswahl |
| 6 | Status / Zustand | Modifikator 4 |
| 7 | HQ / Task Force / Dummy | Modifikator 3 |
| 8–9 | Echelon | nur Land-Einheiten |
| 10–15 | Haupticon (Entity/Typ/Subtyp) | Katalog |
| 16–17 / 18–19 | Modifikator 1 / 2 | *Erweitert* |

## 5. Textfelder, Markdown-Leiste, Bilder

- **Textfeld** (`T`): Markdown; leere Felder werden beim Speichern verworfen. In Projekt-Plänen wählen Missionsbauer *Sichtbar für* (siehe [Rollen & Sichtbarkeit](SIDC-C2-Roles-Visibility-DE)). Verknüpfungs-Codes (`{{doc:…}}` …) erscheinen als Chips; der Leisten-Knopf *Verweis einfügen* setzt sie ein.
- **Markdown-Leiste** (Tastatur-Symbol über jedem Markdown-Feld): fett, kursiv, durchgestrichen, hervorheben, Code, Mathe, Kommentare, Überschriften, Listen, Aufgabenlisten, Zitat, Hinweise, Trennlinie, Tabelle, Link.
- **Bilder** (Seitenleiste *Bilder*): *Bild hochladen* (PNG, JPEG, GIF, WebP), Beschriftung (Hover-Tooltip), Markdown-Notiz, Phase; zum Platzieren auf die Karte ziehen — mehrere Platzierungen, verschieben/skalieren, *Mit der Karte skalieren*; Klick = Großansicht. Bilder gehören automatisch zum Projekt des Plans.

## 6. Menü *Karte* (Grundkarte)

Satellit, *Sat (vereinfacht)*, Raster, Gebäude, Straßen & Wege, Gewässer, Stromleitungen, Bäume, Orte, Höhenlinien, Höhenpunkte — je mit **Deckkraft-Regler** (pro Nutzer/Browser gespeichert). Die Ebenen kommen aus dem Kartenpaket; fehlende Dateien erscheinen einfach nicht.

### Höhenlinien & Höhenpunkte

Beide stammen aus der Spiel-Heightmap, **einmalig im ATAKmaps-Importer vorberechnet** (`pipeline/terrain_features.py`, nur numpy/scipy) und als `contours.geojson` / `peaks.geojson` im Kartenpaket. ATAKmaps-Viewer und C2 zeigen sie nur an; Standard **aus**.

| Ebene | Erzeugung |
|---|---|
| **Höhenlinien** | vektorisiertes Marching-Squares auf 2-m-Raster, alle 10 m eine Linie, jede 5. fett + beschriftet (weiße Schrift, schwarze Umrandung), Douglas-Peucker-vereinfacht |
| **Höhenpunkte** | *lokale* Prominenz (Prim-Bottleneck-Suche im Radius) auf 4-m-Raster, harter Prominenz-Cutoff + räumliches NMS, grobe Formklasse (Kuppe / Grat / Plateau / dominanter Gipfel); Anzeige `▲ NNN m` |

Die Parameter (Linienabstand, Fett-Intervall, min. Prominenz, min. Abstand, Suchradius, Arbeitsraster) stehen in der Importer-Box *Heightmap CSV*. Der Button **„Nur Höhenlinien / Höhenpunkte neu berechnen"** erzeugt die zwei Dateien ohne neues Kacheln; danach Kartenpaket neu exportieren und in C2 neu hochladen. Für **mehr** Höhenpunkte: *min. Abstand* senken (größter Hebel, z. B. 250 → 130) und *min. Prominenz* (z. B. 20 → 12), optional den *Suchradius* (300 → 150).

## 7. Menü *Layer*

- **Automatisch** (nach Identität): BLUFOR · REDFOR · Zivil / GREENFOR · Unbekannt.
- **Eigene Layer** pro Plan (*Neuer Layer …* → *Anlegen*; Bearbeiter). Marker, Linien und Messlinien ordnest du über *Taktischer Layer* zu (*Auto* = automatischer Layer). Ein gelöschter Layer lässt seine Elemente bestehen.
- In Projekt-Plänen für den Missionsbau: **Missionsbau-Notizen & Sterne**.
- Haken und Deckkraft gelten **nur für dich**.

## 8. ViewCube & Navigation

ViewCube unten rechts: *Draufsicht* / N / S / O / W / Ecken, Ziehen = drehen/neigen, Home = Standardansicht (Norden, von oben). *Draufsicht* richtet die Karte zusätzlich nach Norden aus. Kamera-Grenzen halten die Ansicht auf der Karte. Fenster, Dialoge und verschiebbare Panels, die höher als der Bildschirm sind, scrollen nur, wenn sie wirklich abgeschnitten sind.

## 9. Im Plan suchen

Lupe, `Strg+F` oder `/`. Durchsucht Marker (Beschriftung, Zusatztext, Symbolname), Notizen und Stern-Pins (inkl. verknüpfter Orte/Titel), benannte Linien/Flächen, Punkte (Text), Kartenbilder (Name, Datei, Notiz), Kartenorte und Phasen — Groß/klein egal, umlaut-tolerant, Textanfang vor Wortanfang vor Teiltreffer. Trefferliste mit Typ-Symbol, Name und Phase/Layer; Pfeiltasten / Enter / Klick fliegen hin und heben ~3 s hervor; wechselt bei Bedarf die Phase bzw. blendet einen Layer ein. Nur was deine aktuelle Ansicht zeigen darf. Schritt für Schritt: [Abläufe → Suche](SIDC-C2-Workflows-DE).

## 10. Einstellungen (Zahnrad)

| Bereich | Inhalt |
|---|---|
| Farbschema / Sprache | Dunkel / Hell / System; DE / EN |
| *Anzeigename* | wird anderen statt des Login-Namens gezeigt |
| *Tastenkürzel (Werkzeuge)* | Tasten umbelegen, *Zurücksetzen* |
| *Größe der oberen Leiste* | Skalierung der Topbar |
| *Marker-Anzeige* | *Marker-Texte anzeigen*, *Ausführliche Marker-Info beim Überfahren* |
| Karte | Sat-Bild anpassen (Helligkeit, Kontrast, Sättigung), Straßenfarben |
| *Benachrichtigungen* | externe Kanäle — siehe [Chat & Benachrichtigungen](SIDC-C2-Chat-Notifications-DE) |
| *API-Tokens* | Tokens für den ATAKmaps-Client — siehe [Admin & Installation](SIDC-C2-Admin-Install-DE) |
| *Meine Daten* | *Meine Daten herunterladen (.zip)*, *Konto löschen* |
