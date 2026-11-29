# SIDC-Framework (SIDC) — Deutsch

> 🇩🇪 Deutsch · 🇬🇧 [English version](SIDC-Framework)

> Quelle: `SIDC-Framework` · `#define SIDC_FRAMEWORK`. Verifiziert gegen `Scripts/Game/SIDC/**`, `Configs/**`, `Configs/System/*.conf`.

## 1. Kurzbeschreibung

Das SIDC-Framework ist ein **Militärsymbol-Markersystem** für die Arma-Reforger-Karte auf Basis von APP-6 / MIL-STD-2525D (SIDC = *Symbol Identification Code*). Es ersetzt den einfachen Vanilla-Marker-Ablauf durch:

- Ein **Quick-Marker-Menü** (`Strg+T` auf der Karte, oder über das **Rechtsklick-Radialmenü** der Karte — kein Keybind nötig) — ein verschachtelter, durchsuchbarer Baum aus tausenden APP-6-Symbolen, geordnet nach Fraktion (Rot/OPFOR, Blau/BLUFOR, …), Kategorie und Unterkategorie, mit Auswahl für Amplifier (Echelon) und Richtung.
- **Kanäle** — Marker werden auf einem Kommunikationskanal veröffentlicht (Side, Group, Command, Air, Artillery, Infantry, BFT, …) und sind für andere anhand konfigurierbarer **Sichtbarkeits-Prozentwerte** zwischen Kanälen sichtbar. Plus eine **physische Kanal-Ebene** (Map / ATAK / All).
- **Phase Lines / Linienzeichnen** — Zeichnen-Modus mit `Strg+D`. **Kein Freihandzeichnen**: Linien werden Punkt für Punkt gesetzt — zwei Punkte = ein Segment, mehrere Punkte = eine verkettete Linie (Chain). Konfigurierbare Farbe, Breite, Deckkraft; **Undo** (`Strg+Z`) und **Redo** (`Strg+Y`) pro Spieler — Tastenbeschriftung wie auf einer deutschen Tastatur.
- **Marker-Sätze speichern/laden** — `Strg+S` / `Strg+L` (durch Server-Flags gesteuert, siehe unten).
- **Inspizieren** (`I`) — SIDC / Autor / Kanal eines Markers unter dem Cursor auslesen.
- **Bridge-Marker** (`Shift`) und **Zwischenablage** (`X` Kopieren / `C` Einfügen / `V`).
- Ein **persönlicher Marker** für den Spieler mit dem SIDC-„Personnel"-Symbolsatz (Rollen-Icons: EOD, FO/JFO, MP, Scharfschütze, Sanitäter, Funker, Aufklärer, Infanterie, Kommandeur, 2IC, …).
- **Marker-Export** — `SIDC_PlacedMarkers.json` (client- oder serverseitig, konfigurierbar), plus Spielerdaten-/Kanaleinstellungs-Exporter.

Das Framework verarbeitet nur seine **eigenen** Marker (per `SIDC_MarkerListEntry` / `SIDC_AllMarkersConfig` mit fertigen SIDC-Strings). Voller SIDC⇄Symbol-Roundtrip und Vanilla-/Fremd-Mod-Marker-Parsing wurden 2026-08 entfernt; von `SIDC_Service` bleiben die Ziffern-Helfer (Affiliation / Echelon / Mobility) für die Marker-Factory.

> **Ohne Keybinds nutzbar:** Das vanilla Rechtsklick-Radialmenü der Karte trägt ebenfalls „Create Marker", eine „SIDC"-Unterkategorie mit „SIDC Channel" (Kanal wechseln) / „Save" / „Load", sowie „Drawing" — die wichtigsten SIDC-Funktionen sind also auch ganz ohne Keybind erreichbar.

Fast das gesamte Framework — das Kanalmodell, die physischen Kanäle, der gesamte Quick-Marker-Menübaum, Phase-Line-Farben/-Breiten, die Server-Settings-Defaults — wird über `[BaseContainerProps]`-`.conf`-Ressourcen statt hartkodiertem Skript gesteuert und ist dadurch stark individualisierbar, indem man Configs bearbeitet/ersetzt (siehe [Glossar → Konfigurationsdateien](Glossary-DE) und [Server- & Admin-Handbuch](Server-Admin-Guide-DE)), ohne den Mod-Code anzufassen.

### SIDC-Ziffern-Referenz (0-basierter Index)

| Index | Feld | Hinweise |
|-------|------|----------|
| 3 | Standard Identity / Affiliation | `1`=Unbekannt, `2`=Vermutet freund, `3`=Freund/BLUFOR, `4`=Neutral/INDFOR/Zivil, `5`=Verdächtig, `6`=Feindlich/OPFOR |
| 6 | Status / Operational Condition | Voll einsatzfähig / beschädigt / zerstört / voll ausgelastet |
| 7 | HQ / Task Force / Dummy (HQTFD) | |
| 8–9 | Amplifier / Descriptor | Echelon bei Land-Units (`00`, `11`–`23`); **Mobility** bei `Land_Equipment` (Werte ≥ `30`) |
| 16–17 | Sektor-1-Modifikator | |
| 18–19 | Sektor-2-Modifikator | |

Echelon-Codes: `11` Team · `12` Squad · `13` Section · `14` Zug · `15` Kompanie · `16` Bataillon · `17` Regiment · `18` Brigade · `19` Division · `20` Korps · `21` Armee · `22` Heeresgruppe · `23` Theatre.

## 2. Bedienung (Spieler)

Alles passiert auf der **geöffneten Karte**.

1. Karte öffnen (`M` oder SMX-GPS-Modus).
2. **Marker setzen:** `Strg+T` → öffnet das Quick-Marker-Menü. Fraktions-Reihe → Kategorie → Unterkategorie navigieren. Einige Einträge brauchen einen **Amplifier** (Echelon) und/oder eine **Richtung** — wird abgefragt. Einträge mit `m_bPlaceOnClick 1` setzen sofort am Cursor; andere öffnen eine Vorschau.
3. **Suchen:** Untermenüs mit Suchfeld erlauben Tippen eines Markernamens über die konfigurierten Unterkategorien.
4. **Linie zeichnen:** `Strg+D` → Zeichnen-Modus. Linksklick setzt Punkte: zwei Punkte = ein Segment, mehr Punkte = eine verkettete Linie. `Strg+Z` = rückgängig, `Strg+Y` = wiederholen.
5. **Inspizieren:** Marker anvisieren, `I` drücken → zeigt SIDC, Autor, Kanal.
6. **Kopieren / Einfügen:** `X` kopiert den Marker unter dem Cursor, `C` / `V` fügt ein.
7. **Marker-Satz speichern/laden:** `Strg+S` / `Strg+L` (nur wenn der Server es dir erlaubt — siehe §4).
8. **Kanal wechseln:** über die Karten-Kanal-UI (`SIDC_Map_Channel_UI`) und die Physische-Kanal-Spinbox in den Einstellungen.
9. **Radialmenü-Abkürzung:** Rechtsklick auf die Karte öffnet das vanilla Radialmenü — „Create Marker", das „SIDC"-Untermenü („SIDC Channel" / „Save" / „Load") und „Drawing" sind auch dort drin, Schritte 2, 4 und 7–8 brauchen also nicht zwingend ihren Keybind.

## 3. Tastenbelegung

Kategorie **SIDC** unter *Einstellungen → Tastenbelegung*. Vollständige Tabelle auf der Seite [Tastenbelegung](Keybinds-DE). Zusammenfassung:

| Aktion | Standard | Wo |
|--------|----------|-----|
| `SIDC_Add_Marker_UI` | `Strg + T` | MapContext + Debug-Marker-Menü |
| `SIDC_Framework_Drawing` | `Strg + D` | Karte / Zeichnen-Menü |
| `SIDC_Framework_Drawing_Draw` | Linke Maustaste | Zeichnen-Menü |
| `SIDC_Bridge_Marker` | `Shift` | Karte / Zeichnen / Debug-Menü |
| `SIDC_Inspect_Marker` | `I` | Karte / Inspektions-Menü |
| `SIDC_Framework_Save_Marker` | `Strg + S` | Karte / Speichern-Menü |
| `SIDC_Framework_Load_Marker` | `Strg + L` | Karte / Laden-Menü |
| `SIDC_Framework_Undo` | `Strg + Z` * | Karte / Zeichnen-Menü |
| `SIDC_Framework_Redo` | `Strg + Y` * | Karte / Zeichnen-Menü |
| `SIDC_Framework_X` / `_C` / `_V` | `X` / `C` / `V` | Karte / Debug-Menü (Zwischenablage) |
| `SIDC_Debug_Change_Side_Player` | `Shift + T` | Karte (Debug) |

\* Undo bindet Scancode `KC_Y`, Redo bindet Scancode `KC_Z` — bewusst getauscht, damit sie auf der **mit „Z" bzw. „Y" beschrifteten Taste einer deutschen Tastatur** liegen. `KC_*`-Konstanten sind US-QWERTY-Scancode-Positionen, nicht layoutbewusst — bewusst für die deutsche Zielgruppe.

## 4. Server-Einstellungen

Startwerte liegen im Mod-PBO (`Configs/SIDC_ServerDefaultSettings.conf`, `Configs/SIDC_ServerDefaultValues.conf`). Beim **ersten** Serverstart werden sie einmalig nach `$profile:SIDC_Framework/ServerSettings/Settings.json` kopiert. Danach wird **nur noch diese JSON gelesen** — Admin-Änderungen dort haben Vorrang, auch über Mod-Updates hinweg. Vollständige Tabelle im [Server- & Admin-Handbuch](Server-Admin-Guide-DE).

| Schlüssel (`Settings.json`) | Standard | Wirkung |
|----------------------------|----------|---------|
| `settingsVersion` | `12` (conf) / selbstheilend | Schema-Version; fehlende neue Schlüssel werden mit dem Mod-Default aufgefüllt und die Datei neu geschrieben. |
| `maxMarkersPerPlayer` | `50` | Max. gleichzeitig platzierte SIDC-Marker pro Spieler. `0` = kein Limit. |
| `maxDrawingPointsPerPlayer` | `10000` | Eigenes Limit für Linien-Zeichenpunkte (jeder Punkt eines Segments / einer Chain); zählt **nicht** gegen `maxMarkersPerPlayer`. `0` = kein Limit. |
| `allowAllPhysicalChannel` | `1` (conf) / `false` (Fallback) | Erlaubt Spielern physischen Kanal „All" und dadurch Marker aus jedem physischen Kanal. An Clients repliziert. |
| `allPhysicalChannelIsDefault` | `0` / `false` | Nur wenn obiges an ist: frische Spielerprofile starten auf „All" statt Config-Default. |
| `isPublicLoadSaveAllow` | `0` / `false` | Wenn an: **jeder** Spieler darf das Speichern/Laden-Menü nutzen (`Strg+S`/`Strg+L`). |
| `isAdminZeusLoadSaveAllow` | `1` / `true` | Nur relevant solange obiges aus ist: Server-Host / deklarierter Admin / aktueller Zeus/GM dürfen speichern/laden; alle anderen nicht. Aus + aus = Feature komplett deaktiviert. |
| `serverExportMarkers` | `0` / `false` | Server schreibt periodisch `SIDC_PlacedMarkers.json` (unabhängig vom Client-Export-Toggle). |
| `allowVanillaMarkers` | `1` | Vanilla-Marker-Menüs erlaubt; aus = für alle gesperrt. An Clients repliziert. |
| `zeusSeeFactionMarkers` | `1` | Zeus (Editor offen) sieht auf der Zeus-Karte alle Marker + Zeichnungen der **eigenen Fraktion**, unabhängig von Channel / physischem Channel / Gruppe. Repliziert. |
| `zeusSeeAllMarkers` | `0` | Zeus sieht Marker + Zeichnungen **aller Fraktionen** auf der Zeus-Karte. Hat Vorrang vor dem obigen. Einzelner Zeus per [SIDC-API](SIDC-API-DE#9-zeus-kartensicht). Repliziert. |
| `serverMarkerSyncIntervalMs` | `1000` | Intervall (ms) zwischen Server-Marker-Export-Schreibversuchen. |

Client-only-Werte in `SIDC_ServerDefaultValues.conf` (**nicht** serverseitig durchgesetzt, keine Replikation — reines Client-Verhalten):

| Schlüssel | Standard | Wirkung |
|-----------|----------|---------|
| `m_fDrawingPointSpacingMeters` | `5` | Mindestabstand zwischen Linien-Zeichenpunkten. |
| `m_iMaxUndoHistorySize` | `10` | Clientseitige Undo-Historie-Tiefe. |
| `m_iMaxRedoHistorySize` | `10` | Clientseitige Redo-Historie-Tiefe. |

## 5. Kanalsystem

Das Kanalmodell (Side, Group, Command, Air, Artillery, Infantry, BFT + physisch Map/ATAK/All) und die kanalübergreifenden Sichtbarkeits-Prozentregeln sind auf der eigenen Seite [Kanalsystem](SIDC-Framework-Channels-DE) dokumentiert.

Andere Mods (Zeus-Module, GameModes, Missions-Scripts, Bridges) legen Marker über die öffentliche Script-Schnittstelle `SIDC_API` an, ändern, löschen und fragen sie ab, siehe [SIDC-API](SIDC-API-DE).

## 6. Quick-Marker-Konfiguration

`Configs/SIDC_QuickMarkerConfig.conf` definiert den gesamten Menübaum. Oberste Ebene = **Kategorie-Reihen** → **Kategorien** (Rot (OPFOR) / Blau (BLUFOR), je mit `m_bSetsIdentity 1` + `m_eIdentity`) → **Unterkategorien** → **Reihen** → **Buttons** (mit optionalen `m_aNestedRows`). Felder pro Button:

| Feld | Bedeutung |
|------|-----------|
| `m_sButtonLanguageKey` | Button-Beschriftung (literal oder `#…`-Language-Key) |
| `m_sMarkerSubCategory` | Aus welcher Marker-Unterkategorie der SIDC stammt (z. B. `Land_Unit`, `Air`, `Dismounted_Individuals`, `Lines`, `Targets`, `Area`, `Flag Markers`, `Controlmeasure`, `Tactics`) |
| `m_sMarkerDescription` | Der konkrete Markername in dieser Unterkategorie |
| `m_bNeedsAmp` | Amplifier / Echelon abfragen |
| `m_bNeedsDirection` | Blickrichtung abfragen |
| `m_bPlaceOnClick` | `1` sofort am Cursor setzen · `0` erst Vorschau öffnen |
| `m_bShowSearch` / `m_aSearchSubCategories` | Suchfeld über diese Unterkategorien zeigen |
| `m_bSetsIdentity` / `m_eIdentity` (Kategorie) | Kategorie legt die Affiliation für alles darunter fest |

Marker-Definitionen selbst: `Configs/AllMarkers/AllMarkers.conf` + `Configs/AllMarkers/Modifications/*.conf` (Air, Land_Unit, Land_Equipment, Sea_Surface, Control_Measure, Mine_Warfare, …).

## 7. Architektur (kurz)

- `Scripts/Game/SIDC/Core/` — `SIDC_Service` (Ziffern-Helfer), `SIDC_Symbol`, `SIDC_JsonUtil`, `ESIDC_PlayerRole`.
- `Scripts/Game/SIDC/FrameworkMod/` — Controller & Menüs: Marker-Menü, Kanalwechsel, Zeichnen, Inspizieren, Laden/Speichern, Undo, Zwischenablage; `SIDC_MarkerAuthorityComponent` (Server-Autorität: erzwingt `maxMarkersPerPlayer`, Load/Save-Gating, repliziert Physische-Kanal- & Load/Save-Flags), `SIDC_PlayerIdentityComponent`, `SIDC_PlayerControllerBridge`.
- `Scripts/Game/SIDC/Marker/` — `SIDC_MarkerFactory`, `SIDC_MarkerRequestProcessor`, `SIDC_MarkerExporter`, Favoriten-Store, `SIDC_SavedMarkerFile`.
- `Scripts/Game/SIDC/Map/` — Menüs (Dimensions-/Richtungsauswahl, Favoriten, Letzte-Marker-Liste, Vorschau), Rendering (`SIDC_PhaseLineRenderer`, `SIDC_MarkerVisibilityRegistry`), Session-Objekte (Linienzeichnen / Phase-Line / Marker-Build / Undo-Redo).
- `Scripts/Game/SIDC/MarkerConfig/` — alle `[BaseContainerProps]`-Config-Klassen (Kanäle, physische Kanäle, Phase-Line-Farbe/-Breite, Quick-Marker, Debug).
- `Scripts/Game/SIDC/Server/` — `SIDC_ServerSettings` (JSON in `$profile:`), `SIDC_ServerDefaultSettingsConfig`, `SIDC_ServerDefaultValues`.
- `Scripts/Game/SIDC/VanillaModded/` — `modded` `SCR_MapMarkerBase`, `SCR_MapMarkerManagerComponent`, `SCR_MapMarkersUI`, `SCR_MapMarkerSyncComponent`, `SCR_MapMarkerWidgetComponent`, plus `SIDC_MarkerHoverIconComponent`.
- Neue Menü-Presets: `modded enum ChimeraMenuPreset` → `SIDC_FrameworkDebugMarkerChimeraMenu`, `SIDC_Framework_Inspection_ChimeraMenu`, `SIDC_Framework_SaveMarker_ChimeraMenu`, `SIDC_Framework_LoadMarker_ChimeraMenu`, `SIDC_Framework_Drawing_ChimeraMenu`.

## 8. Begleit-Tool

<<<<<<< HEAD
`SkyMap-SIDC-to-Marker` (Adapter, der SIDC-Strings über `SIDC_MarkerBridge` an platzierte Marker hängt), `SkyMap_SICD-Compat-Anarchy` / `SkyMap-X-Compat-Anarchy` (Kompatibilitätsschichten), `Mil-Std-2525D-Marker Builder` (Icon-/PNG-Batch-Export-Tooling). Das Linienzeichnen orientiert sich am *Map Drawing*-Mod (`TILW_DrawingSystem`) — siehe `SIDC-Framework/Doku/Drawing.txt`.

**Begleit-Tool:** [ATAKmaps](ATAKmaps-DE) — eine externe Web-Karte, die die Dateiexporte dieses Mods liest (`$profile:SIDC_Framework/LocalMapData/`: `SIDC_PlacedMarkers.json`, `SIDC_PlayerData.json`, `SIDC_ChannelSettings.json`, `SIDC_AllMarkersCatalog.json`) und Marker-/Kanal-Requests zurückschreiben kann (`LocalMapData/Request/`). Die mod-seitigen Exporter sind `SIDC_MarkerExporter.c`, `SIDC_MarkerRequestProcessor.c`, `SIDC_PlayerDataExporter.c`, `SIDC_ChannelSettingsExporter.c`; die vollständige Spezifikation ist `ATAKmaps/Doku/SIDC-Data-Interface.md`.
=======
[ATAKmaps](ATAKmaps-DE) — eine externe Web-Karte, die die Dateiexporte dieses Mods liest (`$profile:SIDC_Framework/LocalMapData/`: `SIDC_PlacedMarkers.json`, `SIDC_PlayerData.json`, `SIDC_ChannelSettings.json`, `SIDC_AllMarkersCatalog.json`) und Marker-/Kanal-Requests zurückschreiben kann (`LocalMapData/Request/`). Die mod-seitigen Exporter sind `SIDC_MarkerExporter.c`, `SIDC_MarkerRequestProcessor.c`, `SIDC_PlayerDataExporter.c`, `SIDC_ChannelSettingsExporter.c`; die vollständige Spezifikation ist `ATAKmaps/Doku/SIDC-Data-Interface.md`.
>>>>>>> 84d08632e23b8ae361e5b19b54c258bd504df4e2
