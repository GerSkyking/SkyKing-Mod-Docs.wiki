# Server- & Admin-Handbuch (Deutsch)

> 🇩🇪 Deutsch · 🇬🇧 [English version](Server-Admin-Guide)

Wie die SkyKing-Mods auf einem dedizierten Server betrieben und konfiguriert werden.

## SkyMap-X

### Config-Datei

`$profile:SMX_ConfigV4.Json` — wird **nur vom Server geladen** und dann an jeden Client repliziert (`SMX_ConfigData`). Spieler können das nicht ändern. Existiert die Datei nicht, wird sie beim ersten Start aus den Mod-Defaults erzeugt. Das `V4` im Dateinamen ist eine Schema-Version — sie wird bei breaking Format-Änderungen hochgezählt. Die Config wird **einmalig beim Serverstart** gelesen: nach dem Bearbeiten der Datei den Server neu starten.

**Migration (V3 / V2 / V1 → V4):** Gibt es keine `SMX_ConfigV4.Json`, sucht der Server zuerst `SMX_ConfigV3.Json`, dann `SMX_ConfigV2.Json`, dann `SMX_ConfigV1.Json`, übernimmt alle gefundenen Werte, füllt die neuen Schlüssel mit ihren Defaults (V3 brachte `bftShowMarkersOnMap`, V4 brachte `autoStartDelay*`) und schreibt `SMX_ConfigV4.Json`. Die alten Dateien bleiben liegen, werden aber nicht mehr gelesen — ab dann nur noch die V4-Datei bearbeiten.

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
| `bftShowZeus` | `true` | Zeus (voller Editor offen) sieht die BFT-Tracker-Marker der **eigenen Fraktion**, auf der Zeus-Karte und der normalen Karte, ohne Tablet-/Subkanal-Prüfung. Gegnermarker bleiben ausgeblendet |
| `bftShowAllZeus` | `false` | Zeus (voller Editor offen) sieht **alle** BFT-Tracker-Marker, auch anderer Fraktionen, ohne Tablet-/Fraktions-/Subkanal-Prüfung. Hat Vorrang vor `bftShowZeus`. Lässt sich auch zur Laufzeit pro Zeus aktivieren, siehe [Zeus-BFT-API](#zeus-bft-api) |
| `lockDeviceID` | `false` | Spieler können ihre Geräte-ID nicht ändern (Feld im Settings-Modus des Tabletts ausgegraut) |
| `lockDeviceInfo` | `false` | Spieler können ihre Geräte-Info nicht ändern (Feld im Settings-Modus des Tabletts ausgegraut) |
| `autoReinitDeviceInfo` | `false` | Server erzwingt die Standard-Geräte-Info: den Spielernamen |
| `autoReinitDeviceID` | `false` | Server erzwingt die Standard-Geräte-ID: den Gruppennamen, ohne Gruppe den Spielernamen |
| `autoStartDelay` | `false` | **Autostart** des Tabletts verzögern: statt sofort einzuschalten wartet jedes Tablet eine zufällige Zeit zwischen `autoStartDelayMin` und `autoStartDelayMax` Sekunden |
| `autoStartDelayMin` | `1` | Kürzeste Autostart-Verzögerung in Sekunden (Werte unter 0 gelten als 0) |
| `autoStartDelayMax` | `30` | Längste Autostart-Verzögerung in Sekunden (keine Obergrenze; ist der Wert kleiner als Min, werden beide getauscht) |

### Was die BFT-Einstellungen bewirken

BFT (Blue Force Tracking) zeigt Tracker-Geräte (Tablets, UTD, SMT) als Marker auf der Karte. Wer welchen Marker sieht, entscheidet der **Server** (Fraktion / Subkanal passt und ein aktives Tablet); die folgenden Schlüssel steuern nur, *wie* Marker dargestellt werden.

- **Marker-Name** (`bftShowDeviceID`, `bftShowDeviceInfo`, `bftShowPlayerName`): bestimmen, woraus die Beschriftung eines BFT-Markers zusammengesetzt wird. Sie sind kombinierbar; sind alle drei aus, hat der Marker keinen Namen. Der Name kommt vom Tablet des Besitzers (der Server merkt sich den zuletzt vom Client gesendeten Namen), ist also kosmetisch und nicht validiert.
- **`bftShowMarkersOnMap`** (`true` = Standard): Hauptschalter für BFT-Tracker-Marker auf der **normalen Karte** (Papierkarte `M` / Vollbildkarte). `false` blendet dort alle SMX-Tracker-Marker aus. Die SMX-Karte am Tablet (Hand / Mini / Big) ist nicht betroffen.
- **`bftShowZeus`** (`true` = Standard): Ein Zeus / Game Master mit **vollem** Editor sieht die BFT-Tracker-Marker seiner **eigenen Fraktion** — auch auf der Zeus-Karte — ohne aktives Tablet und ohne Subkanal-Treffer. Ein BLUFOR-Zeus ohne Tablet sieht alle BLUFOR-Marker, aber keine Gegnermarker. Marker ohne Fraktionsschlüssel werden immer gezeigt. Bei `false` (und ohne andere Zeus-Einstellung) gelten für Zeus dieselben Sichtbarkeitsregeln wie für alle anderen. Eingeschränkte Editoren zählen nicht.
- **`bftShowAllZeus`** (`false` = Standard): Wie `bftShowZeus`, aber der Zeus sieht **alle** BFT-Tracker-Marker aller Fraktionen — ohne Tablet-, Fraktions- oder Subkanal-Prüfung. Hat Vorrang vor `bftShowZeus` (bei `true` ist der Fraktionsfilter aus). Funktioniert auch, wenn `bftShowZeus` auf `false` steht.

> **Hinweis zum Update:** Vor `bftShowAllZeus` zeigte `bftShowZeus: true` *alle* Marker. Jetzt zeigt es nur noch die eigene Fraktion. Für das alte Verhalten `bftShowAllZeus: true` setzen. Der neue Schlüssel wird beim nächsten Serverstart automatisch in eine bestehende `SMX_ConfigV4.Json` eingetragen.

### Zeus-BFT-API

Neben dem serverweiten `bftShowAllZeus` lässt sich der Modus „sieht **alle** Marker“ **pro Zeus zur Laufzeit** umschalten, z.B. aus einem Missions-Skript, einer GameMode-Komponente oder einem Admin-Tool. Nur auf dem Server.

```c
SMX_API.SetZeusShowAllBFT(playerId, true);   // dieser Zeus sieht jetzt ALLE BFT-Marker
SMX_API.SetZeusShowAllBFT(playerId, false);  // zurück auf die Server-Config
```

Vollständige Referenz der öffentlichen Mod-API: [SMX-API](SMX-API-DE). Die folgenden Aufrufe sind die darunterliegenden Methoden von `SMX_ReplicationManager`; `SMX_API` bietet dieselben Abfragen als statische Wrapper.

| Methode | Wo | Beschreibung |
|---------|----|--------------|
| `void SetZeusShowAllBFT(int playerId, bool enabled)` | nur Server (auf Clients wirkungslos) | Schaltet die Override „alle Marker“ für einen Spieler an/aus. Wirkt sofort: der Marker-Stream des Spielers wird neu berechnet, auch bei offenem Editor. Wird an alle Clients repliziert. |
| `bool IsZeusShowAllBFTOverride(int playerId)` | Server + Client | `true`, wenn der Spieler per `SetZeusShowAllBFT` freigeschaltet wurde. |
| `bool IsZeusShowAllBFT(int playerId)` | Server + Client | `true`, wenn der Spieler als Zeus alle Marker sieht: `bftShowAllZeus` **oder** individuelle Override. |
| `bool IsZeusBFTAllowed(int playerId)` | Server + Client | `true`, wenn der Spieler als Zeus überhaupt BFT-Marker sieht: `bftShowZeus` **oder** `IsZeusShowAllBFT`. |
| `bool IsConfigBFTShowZeus()` / `bool IsConfigBFTShowAllZeus()` | Server + Client | Rohwerte der beiden Config-Schlüssel. |
| `bool IsLocalZeusSeeingAllBFT()` | Client | `true`, wenn der lokale Spieler den vollen Editor offen hat und BFT-Marker sehen darf (eigene Fraktion oder alle, was gestreamt wird, entscheidet der Server). Steuert, ob Zeus-Karte / normale Karte die Tracker zeichnen. |

Regeln:
- Die Override wirkt nur, solange der Spieler den **vollen** Editor offen hat (eingeschränkte Editoren zählen nicht), wie bei den Config-Schlüsseln.
- Sie ist von der Config unabhängig: Bei `bftShowZeus: false` und `bftShowAllZeus: false` sieht der freigeschaltete Zeus trotzdem alles, alle anderen nichts zusätzlich.
- Sie ist **nicht persistent**: Beim Disconnect des Spielers und nach einem Serverneustart ist sie weg. Nach dem Join des Spielers neu setzen (z.B. in `OnPlayerRegistered`).
- Reihenfolge pro Zeus: individuelle Override oder `bftShowAllZeus` → alle Marker; sonst `bftShowZeus` → nur eigene Fraktion; sonst normale Regeln.
- **`bftShowAllSquadLeaderMarkers`** (`false` = Standard): steuert die vanilla Squad-Leader-Marker für Spieler mit aktivem Tablet. Bei `false` wird ein Squad-Leader-Marker ausgeblendet, sobald jemand aus dieser Gruppe schon einen SMX-Tracker-Marker hat — der Leader wird so nicht doppelt gezeigt (auf der SMX-Karte per Widget-Culling, zusätzlich streamt der Server den Marker nicht mehr an diesen Spieler). Bei `true` bleiben die vanilla Squad-Leader-Marker zusätzlich zu den SMX-Markern sichtbar.


### Was die Autostart-Verzögerung bewirkt

Ist die Spieleroption *Autostart* an, schaltet sich das Tablet normalerweise sofort nach der Initialisierung ein — alle Geräte starten und synchronisieren also gleichzeitig nach Missionsstart. Mit `autoStartDelay` = `true` würfelt jeder Client zuerst eine eigene zufällige Wartezeit zwischen `autoStartDelayMin` und `autoStartDelayMax` Sekunden. Das verteilt Start- und Sync-Last über die Zeit.

- Verzögert wird nur der Autostart bei der Initialisierung. Manuelles Einschalten oder das bewusste Aufklappen des K23-Mounts schaltet weiterhin sofort ein.
- Schaltet der Spieler das Tablet während der Wartezeit manuell ein, legt es ab, stirbt oder wird das Tablet zurückgesetzt, wird der geplante Autostart verworfen.
- Bei `autoStartDelay` = `false` verhält sich Autostart wie bisher (sofort).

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
| `settingsVersion` | `12` | Schema-Version | nein |
| `maxMarkersPerPlayer` | `50` | Max. gleichzeitig platzierte SIDC-Marker pro Spieler. `0` = kein Limit. Erzwungen in `SIDC_MarkerAuthorityComponent.ProcessCreateMarker()`. | nein (server-erzwungen) |
| `maxDrawingPointsPerPlayer` | `10000` | Eigenes Limit für Linien-Zeichenpunkte (jeder Punkt eines Segments / einer Chain ein eigener Marker mit Platzhalter-SIDC). Zählt **nicht** gegen `maxMarkersPerPlayer` und umgekehrt. `0` = kein Limit. | nein (server-erzwungen + lokaler Vorab-Check) |
| `allowAllPhysicalChannel` | `1` | Spieler dürfen physischen Kanal auf „All" stellen und Marker aus jedem physischen Kanal sehen. Aus = „All"-Eintrag überall ausgeblendet + physisches Gate immer erzwungen. | **ja** (`RplProp`) |
| `allPhysicalChannelIsDefault` | `0` | Nur wenn `allowAllPhysicalChannel` an ist: frische/erstmalige Profile starten auf „All" statt Config-Default. Ignoriert solange `allowAllPhysicalChannel` aus ist. | **ja** |
| `isPublicLoadSaveAllow` | `0` | An = jeder Spieler darf das Speichern/Laden-Menü nutzen (`Strg+S`/`Strg+L`). | **ja** (clientseitig für den Menü-Keybind geprüft) |
| `isAdminZeusLoadSaveAllow` | `1` | Nur solange `isPublicLoadSaveAllow` aus ist: Server-Host / deklarierter Admin / aktueller Zeus/GM dürfen speichern/laden; sonst niemand. Beides aus = Feature komplett deaktiviert. Fallback-Default bei fehlender Config = `true` (sicherer als komplett offen oder komplett zu). | **ja** |
| `serverExportMarkers` | `0` | Server schreibt periodisch `SIDC_PlacedMarkers.json` (über `SIDC_MarkerExporter`), unabhängig vom clientseitigen Export-Toggle in `SIDC_PlayerProfile`. | nein |
| `allowVanillaMarkers` | `1` | Vanilla-Marker-Menüs (Custom/Military Marker, Radialmenü-Kategorie, Quick-Marker-Taste, Edit-Dialog) erlaubt. Aus = für alle gesperrt und ausgeblendet. Bereits platzierte Vanilla-Marker bleiben. | **ja** |
| `zeusSeeFactionMarkers` | `1` | Ein Zeus (Editor offen, volle Rechte) sieht auf der Zeus-Karte **alle Marker und Zeichnungen der eigenen Fraktion**, unabhängig von Channel, physischem Channel und Gruppe. Siehe [Zeus-Markersicht](#zeus-markersicht). | **ja** |
| `zeusSeeAllMarkers` | `0` | Ein Zeus sieht auf der Zeus-Karte **alle Marker und Zeichnungen aller Fraktionen**. Hat Vorrang vor `zeusSeeFactionMarkers`. Einzelne Zeus können das per API auch ohne die Einstellung bekommen. | **ja** |
| `serverMarkerSyncIntervalMs` | `1000` | Intervall (ms) zwischen Server-Marker-Export-Schreibversuchen. | nein |

### Zeus-Markersicht

Gilt nur auf der **Zeus-Karte**: Der Spieler hat den Editor mit vollen Game-Master-Rechten offen (kein „limited" Editor). Betroffen sind SIDC-Marker **und** Zeichnungen / Phase Lines (eine Linie ist dort sichtbar, wo ihre Punkte sichtbar sind). Ohne offenen Editor gelten die normalen Regeln für Channel, physischen Channel und Gruppe.

| Einstellung | Was der Zeus auf der Zeus-Karte sieht |
|-------------|---------------------------------------|
| beide `0` | Nichts extra – normale Regeln (wie jeder Spieler). |
| `zeusSeeFactionMarkers` = `1` (Standard) | Alle Marker / Zeichnungen, deren **Besitzer dieselbe Fraktion wie der Zeus** hat, unabhängig von Channel, physischem Channel und Gruppe. Gegnermarker folgen den normalen Regeln. |
| `zeusSeeAllMarkers` = `1` | **Alles**, alle Fraktionen, inkl. Systemmarker. Hat Vorrang vor `zeusSeeFactionMarkers`. |
| einzelner Zeus per API | Wie `zeusSeeAllMarkers`, nur für diesen Spieler – siehe [SIDC-API](SIDC-API-DE#9-zeus-kartensicht). |

Hinweise:
- Die Fraktion eines Markers ist die Fraktion seines Besitzers. Systemmarker (Besitzer `-1`) und Marker bereits ausgeschiedener Spieler haben keine Fraktion: Sie werden von `zeusSeeFactionMarkers` **nicht** erfasst, nur von „alles sehen".
- Ein Zeus ohne Fraktion (nie gespawnt) sieht keine zusätzlichen Marker der eigenen Fraktion.
- Der Filter läuft auf dem Client. Alle Marker sind ohnehin auf jedem Client synchronisiert, das ist also eine Anzeige-Einstellung, keine Zugriffskontrolle. Beim Öffnen der Zeus-Karte gilt er sofort; öffnet oder schließt man den Editor bei bereits offener Karte, kann die Aktualisierung bis ca. 3 s dauern.
- **Hinweis zum Update:** `zeusSeeFactionMarkers` ist standardmäßig an, Zeus sehen jetzt also auch Marker der eigenen Fraktion in anderen Channels. In `Settings.json` auf `0` setzen für das alte Verhalten.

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

## Eingebaute Limits & Schutz (Beta-Branch `review-fixes-2026-11`)

> **Noch nicht kompiliert oder im Spiel getestet** — auf `main` bzw. in den veröffentlichten Versionen gibt es diese Limits eventuell noch nicht. Es ist kein Anti-Cheat, nur Begrenzung von Rate, Länge, Wertebereich und Anzahl.

| Mod | Limit / Verhalten |
|-----|-------------------|
| SIDC‑Framework | Pro Spieler: Erstellen / Verschieben / Löschen **60 pro Sekunde**, Burst 300 (Überschuss wird zurückgestellt, nicht verworfen); Voll-Sync höchstens **alle 5 s**. Beim Join kommen die Marker gestaffelt (4 pro 50 ms), keine Mehrfachanfragen (8 s Timeout). Text wird gekürzt, Skalierung / Breite / Rotation begrenzt. Ketten-Löschen entfernt nur Punkte, die der Spieler einzeln löschen dürfte. Bearbeiten am Marker-Limit ersetzt den Marker jetzt atomar (kein Markerverlust mehr). |
| SIDC‑SecondMap | Sitzungsname max. **64 Zeichen**, max. **4 Sitzungen pro Spieler**, NaN-/Bereichsbegrenzung, **80 ms** Rate-Limit. Der Ansichtsstatus geht nur an die Teilnehmer einer Sitzung. Eine persistente Sitzung ohne Controller kann nur der Owner wieder übernehmen. |
| SkyMap‑X | Geräte-Registry: max. **4 KB** pro Eintrag, **4 Geräte pro Spieler**, 6 Anmeldungen pro 10 s; Geräte melden sich am Server sauber ab. Kamera-Sync geht nur an Zuschauer (Ausnahme: `SMX_CCTV`). Chat an ein ausgeschaltetes Tablet wird zurückgehalten und beim nächsten Anmelden zugestellt. Marker-Namen / Chat-IDs sind längenbegrenzt, BFT-RPCs gedrosselt. |

## Throw Back Grenade

**Keine eigene Config-Datei.** `Configs/Editor/TBG_DebugMode.conf` (`TBG_DebugConfig`) steuert nur das Debug-Logging. Das Verhalten wird über Script-Konstanten eingestellt (Retry-Anzahl/-Verzögerungen, Landungs-Delta-Timing) — siehe [Throw Back Grenade §4](Throw-Back-Grenade-DE). Serverseitige Voraussetzungen:

- Die Granaten-Prefabs müssen `TBG_ThrowBackComponent` + `TBG_PickUpGrenadeAction` tragen (mitgeliefert bei M67, RGD5, ANM8HC, RDG2, M18).
- `TBG_CarryingComponent` muss am Charakter-Prefab sein (`Prefabs/Characters/Core/Character_Base.et`).
- MP-Modell: Server ist reiner RPC-Relay; die gesamte Gameplay-Logik läuft auf dem Owner-Client. Replikations-Latenz wird über begrenzte Retry-Schleifen behandelt.
