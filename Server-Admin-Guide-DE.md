# Server- & Admin-Handbuch (Deutsch)

> 🇩🇪 Deutsch · 🇬🇧 [English version](Server-Admin-Guide)

Wie die SkyKing-Mods auf einem dedizierten Server betrieben und konfiguriert werden.

## SkyMap-X

### Config-Datei

`$profile:SMX_ConfigV3.Json` — wird **nur vom Server geladen** und dann an jeden Client repliziert (`SMX_ConfigData`). Spieler können das nicht ändern. Existiert die Datei nicht, wird sie beim ersten Start aus den Mod-Defaults erzeugt. Das `V3` im Dateinamen ist eine Schema-Version — sie wird bei breaking Format-Änderungen hochgezählt. Die Config wird **einmalig beim Serverstart** gelesen: nach dem Bearbeiten der Datei den Server neu starten.

**Migration (V2 / V1 → V3):** Gibt es keine `SMX_ConfigV3.Json`, sucht der Server zuerst `SMX_ConfigV2.Json`, dann `SMX_ConfigV1.Json`, übernimmt alle gefundenen Werte, füllt die neuen Schlüssel mit ihren Defaults (V3 brachte `bftShowMarkersOnMap`) und schreibt `SMX_ConfigV3.Json`. Die alten Dateien bleiben liegen, werden aber nicht mehr gelesen — ab dann nur noch die V3-Datei bearbeiten.

| Schlüssel | Standard | Wirkung |
|-----------|----------|---------|
| `isTabMiniAllow` | `true` | Mini-Anzeige (`Shift+Q`) am Tablet erlaubt |
| `isTabBigAllow` | `true` | Big-Anzeige (`Shift+E`) am Tablet erlaubt |
| `isTabNormalPaperMapAllow` | `true` | Vollbild-Papierkarte (`M`) am Tablet erlaubt |
| `isK23MiniAllow` | `true` | Mini-Anzeige am K23 erlaubt, ungemountet (lose getragen) |
| `isK23NormalPaperMapAllow` | `true` | Papierkarte am K23 erlaubt, ungemountet |
| `isK23MountedMiniAllow` | `true` | Mini-Anzeige am K23 erlaubt, an Weste montiert |
| `isK23MountedNormalPaperMapAllow` | `true` | Papierkarte am K23 erlaubt, an Weste montiert |
| `isK23BigAllow` | `true` | Big-Anzeige am K23 erlaubt, ungemountet |
| `isK23MountedBigAllow` | `true` | Big-Anzeige am K23 erlaubt, an Weste montiert |
| `bftShowDeviceID` | `true` | BFT-Marker zeigt die Geräte-ID |
| `bftShowDeviceInfo` | `false` | BFT-Marker zeigt die Geräte-Info |
| `bftShowPlayerName` | `false` | BFT-Marker zeigt den echten Spielernamen |
| `bftShowAllSquadLeaderMarkers` | `false` | Vanilla-Squad-Leader-Marker bleiben zusätzlich auf der SMX-Karte sichtbar, statt unterdrückt zu werden wenn ein passender SMX-Tracker-Marker existiert |
| `bftShowMarkersOnMap` | `true` | SMX-BFT-Tracker-Marker auf der normalen Karte (Papierkarte `M` / Vollbildkarte) anzeigen. `false` blendet sie dort aus; die SMX-Karte am Tablet ist nicht betroffen |
| `bftShowZeus` | `true` | Zeus (voller Editor offen) sieht alle BFT-Tracker-Marker, auf der Zeus-Karte und der normalen Karte, ohne Tablet-/Fraktions-/Subkanal-Prüfung |
| `lockDeviceID` | `false` | Spieler können ihre Geräte-ID nicht ändern (Feld im Settings-Modus des Tabletts ausgegraut) |
| `lockDeviceInfo` | `false` | Spieler können ihre Geräte-Info nicht ändern (Feld im Settings-Modus des Tabletts ausgegraut) |
| `autoReinitDeviceInfo` | `false` | Server erzwingt die Standard-Geräte-Info: den Spielernamen |
| `autoReinitDeviceID` | `false` | Server erzwingt die Standard-Geräte-ID: den Gruppennamen, ohne Gruppe den Spielernamen |

### Was die BFT-Einstellungen bewirken

BFT (Blue Force Tracking) zeigt Tracker-Geräte (Tablets, UTD, SMT) als Marker auf der Karte. Wer welchen Marker sieht, entscheidet der **Server** (Fraktion / Subkanal passt und ein aktives Tablet); die folgenden Schlüssel steuern nur, *wie* Marker dargestellt werden.

- **Marker-Name** (`bftShowDeviceID`, `bftShowDeviceInfo`, `bftShowPlayerName`): bestimmen, woraus die Beschriftung eines BFT-Markers zusammengesetzt wird. Sie sind kombinierbar; sind alle drei aus, hat der Marker keinen Namen. Der Name kommt vom Tablet des Besitzers (der Server merkt sich den zuletzt vom Client gesendeten Namen), ist also kosmetisch und nicht validiert.
- **`bftShowMarkersOnMap`** (`true` = Standard): Hauptschalter für BFT-Tracker-Marker auf der **normalen Karte** (Papierkarte `M` / Vollbildkarte). `false` blendet dort alle SMX-Tracker-Marker aus. Die SMX-Karte am Tablet (Hand / Mini / Big) ist nicht betroffen.
- **`bftShowZeus`** (`true` = Standard): Ein Zeus / Game Master mit **vollem** Editor sieht alle BFT-Tracker-Marker — auch auf der Zeus-Karte — ohne Tablet-, Fraktions- oder Subkanal-Prüfung. Bei `false` gelten für Zeus dieselben Sichtbarkeitsregeln wie für alle anderen. Eingeschränkte Editoren zählen nicht.
- **`bftShowAllSquadLeaderMarkers`** (`false` = Standard): steuert die vanilla Squad-Leader-Marker für Spieler mit aktivem Tablet. Bei `false` wird ein Squad-Leader-Marker ausgeblendet, sobald jemand aus dieser Gruppe schon einen SMX-Tracker-Marker hat — der Leader wird so nicht doppelt gezeigt (auf der SMX-Karte per Widget-Culling, zusätzlich streamt der Server den Marker nicht mehr an diesen Spieler). Bei `true` bleiben die vanilla Squad-Leader-Marker zusätzlich zu den SMX-Markern sichtbar.


**Lock vs. AutoReinit:**
- **Lock** sperrt nur das Bearbeiten — der Name, den der Spieler schon hat, bleibt.
- **AutoReinit** überschreibt den Name beim Laden der Settings und bei jedem Einschalten des Tabletts mit dem Standard (dann ist die Gruppe bekannt). Allein kann der Spieler den Namen bis zum nächsten Einschalten noch ändern.
- Für einen **festen, vom Server vorgegebenen Namen** beides einschalten, z.B. `autoReinitDeviceID` + `lockDeviceID`.
- Durchgesetzt wird das wie alle Tablet-Settings auf dem Client (der Name wird lokal gesetzt), nicht erneut vom Server geprüft.

### Prefab-/Missions-Setup

- Das SMX-Gadget (`SMX_MainComponentX`) sitzt auf den mitgelieferten Tablet-/K23-Prefabs.
- Kamera-/Tracker-Items (`SMX_ItemDeviceComponent`, Rollen Cam / Tracker / HeadCam) werden pro Item über Prefab-Attribute konfiguriert — nicht über die Server-Config-Datei. Platziert/angebracht werden kann das Item in einer Mission nur über **Zeus** oder den **World-/Mission-Editor**, wie jedes andere Item auch.
- Spieler-Settings liegen in `$profile:SMX_settings.bin` (missionspersistent) — siehe das [Client-Einstellungen-Handbuch](Client-Settings-Guide-DE).

### Bekanntes serverrelevantes Problem

BFT-Tracker-Marker werden ohne Power-/Trage-Prüfung erzeugt — lose oder ausgeschaltete Tablets bekommen ab Missionsstart einen BFT-Marker, und normales Ausschalten meldet ihn nicht ab. Fix zurückgestellt.

## SpeedUI

**Keine Server-Konfiguration.** Reines Client-HUD. Einzige Voraussetzung: die Komponente `TAG_SpeedHUD` muss am von der Mission genutzten Player-Prefab vorhanden sein (mitgeliefert an `DefaultPlayerController.et`).

## SIDC-Framework

Kanäle, physische Kanäle, der Quick-Marker-Menübaum sowie Phase-Line-Farben/-Breiten sind alle in `.conf`-Ressourcen (`[BaseContainerProps]`) definiert, nicht hartkodiert — vollständige Liste im [Glossar → Konfigurationsdateien](Glossary-DE). Dadurch ist die gesamte Marker-/Kanalstruktur durch Bearbeiten der Configs und Neubau des Mods stark individualisierbar, ohne den Mod-Code anzufassen.

### Wie Einstellungen geladen werden

1. Das Mod-PBO liefert **Startwerte** in `Configs/SIDC_ServerDefaultSettings.conf` (und `Configs/SIDC_ServerDefaultValues.conf`). Wie die [Quick-Marker-Config](SIDC-Framework-DE) (`Configs/SIDC_QuickMarkerConfig.conf`) sind beides GUID-referenzierte `.conf`-Ressourcen — eine Mission kann sie überschreiben, indem sie eine missionseigene Ressource unter demselben Pfad/derselben GUID mitliefert.
2. Beim **allerersten** Serverstart (noch keine `Settings.json`) werden diese Werte einmalig nach
   `$profile:SIDC_Framework/ServerSettings/Settings.json` geschrieben.
3. Danach wird **nur noch `Settings.json` gelesen.** Ein Bearbeiten der `.conf` danach hat keine Wirkung. Admin-Änderungen in `Settings.json` haben Vorrang, auch nach einem Mod-Update mit geändertem `.conf`-Default.
4. Ist `Settings.json` älter als die `settingsVersion` des Mods, werden fehlende neue Schlüssel mit dem Mod-Default aufgefüllt und die Datei neu geschrieben (Selbstheilung; kein hartes Migrationsschema).
5. `settingsVersion` wird als **erster** JSON-Key geschrieben, damit es beim Öffnen sofort sichtbar ist.

`Settings.json` ist serverseitig only. Reine Client-Instanzen lesen/schreiben sie nie.

### `Settings.json`-Schlüssel

| Schlüssel | `.conf`-Standard | Wirkung | An Clients repliziert? |
|-----------|------------------|---------|------------------------|
| `settingsVersion` | `9` | Schema-Version | nein |
| `maxMarkersPerPlayer` | `50` | Max. gleichzeitig platzierte SIDC-Marker pro Spieler. `0` = kein Limit. Erzwungen in `SIDC_MarkerAuthorityComponent.ProcessCreateMarker()`. | nein (server-erzwungen) |
| `maxDrawingPointsPerPlayer` | `10000` | Eigenes Limit für Linien-Zeichenpunkte (jeder Punkt eines Segments / einer Chain ein eigener Marker mit Platzhalter-SIDC). Zählt **nicht** gegen `maxMarkersPerPlayer` und umgekehrt. `0` = kein Limit. | nein (server-erzwungen + lokaler Vorab-Check) |
| `allowAllPhysicalChannel` | `1` | Spieler dürfen physischen Kanal auf „All" stellen und Marker aus jedem physischen Kanal sehen. Aus = „All"-Eintrag überall ausgeblendet + physisches Gate immer erzwungen. | **ja** (`RplProp`) |
| `allPhysicalChannelIsDefault` | `0` | Nur wenn `allowAllPhysicalChannel` an ist: frische/erstmalige Profile starten auf „All" statt Config-Default. Ignoriert solange `allowAllPhysicalChannel` aus ist. | **ja** |
| `isPublicLoadSaveAllow` | `0` | An = jeder Spieler darf das Speichern/Laden-Menü nutzen (`Strg+S`/`Strg+L`). | **ja** (clientseitig für den Menü-Keybind geprüft) |
| `isAdminZeusLoadSaveAllow` | `1` | Nur solange `isPublicLoadSaveAllow` aus ist: Server-Host / deklarierter Admin / aktueller Zeus/GM dürfen speichern/laden; sonst niemand. Beides aus = Feature komplett deaktiviert. Fallback-Default bei fehlender Config = `true` (sicherer als komplett offen oder komplett zu). | **ja** |
| `serverExportMarkers` | `0` | Server schreibt periodisch `SIDC_PlacedMarkers.json` (über `SIDC_MarkerExporter`), unabhängig vom clientseitigen Export-Toggle in `SIDC_PlayerProfile`. | nein |
| `serverMarkerSyncIntervalMs` | `1000` | Intervall (ms) zwischen Server-Marker-Export-Schreibversuchen. | nein |

### `SIDC_ServerDefaultValues.conf` (Client-Verhalten, NICHT in `Settings.json`)

Diese Werte werden **nicht** serverseitig erzwungen und **nicht** repliziert — in `Settings.json` wären sie eine funktionslose Attrappe. Zum Ändern die `.conf` bearbeiten und den Mod neu bauen.

| Schlüssel | Standard | Wirkung |
|-----------|----------|---------|
| `m_fDrawingPointSpacingMeters` | `5` | Mindestabstand zwischen Linien-Zeichenpunkten (`SIDC_DrawingSession`). |
| `m_iMaxUndoHistorySize` | `10` | Clientseitige Undo-Historie-Tiefe (`SIDC_UndoManager`). |
| `m_iMaxRedoHistorySize` | `10` | Clientseitige Redo-Historie-Tiefe (`SIDC_UndoManager`). |

### `Settings.json` von Hand bearbeiten

Server stoppen (oder vor dem ersten Start einer Session bearbeiten),
`$profile:SIDC_Framework/ServerSettings/Settings.json` öffnen, Werte ändern, speichern, starten. `settingsVersion` unverändert lassen — wird sie unter die Mod-Version gesetzt, heilt sich die Datei beim nächsten Laden ohnehin selbst.

### Kanal-Sichtbarkeitsmatrix

Nicht in `Settings.json`. `Configs/SIDC_ChannelConfig.conf` im Mod bearbeiten und neu bauen. Siehe [Kanalsystem](SIDC-Framework-Channels-DE).

### ATAKmaps-Begleit-Tool

`serverExportMarkers` = `true` lässt den Server `SIDC_PlacedMarkers.json` nach `$profile:SIDC_Framework/LocalMapData/` schreiben — für die [ATAKmaps](ATAKmaps-DE)-Web-Karte. Hinweis: Der Export ist **ungefiltert** (alle Fraktionen / Kanäle / Ersteller) — es gibt keinen serverseitigen Fraktionsfilter im Mod, fraktionsspezifische Web-Karten müssen also im Tool auf `ownerFaction` filtern.

## Throw Back Grenade

**Keine eigene Config-Datei.** `Configs/Editor/TBG_DebugMode.conf` (`TBG_DebugConfig`) steuert nur das Debug-Logging. Das Verhalten wird über Script-Konstanten eingestellt (Retry-Anzahl/-Verzögerungen, Landungs-Delta-Timing) — siehe [Throw Back Grenade §4](Throw-Back-Grenade-DE). Serverseitige Voraussetzungen:

- Die Granaten-Prefabs müssen `TBG_ThrowBackComponent` + `TBG_PickUpGrenadeAction` tragen (mitgeliefert bei M67, RGD5, ANM8HC, RDG2, M18).
- `TBG_CarryingComponent` muss am Charakter-Prefab sein (`Prefabs/Characters/Core/Character_Base.et`).
- MP-Modell: Server ist reiner RPC-Relay; die gesamte Gameplay-Logik läuft auf dem Owner-Client. Replikations-Latenz wird über begrenzte Retry-Schleifen behandelt.
