# SIDC-API (für andere Mods)

> 🇩🇪 Deutsch · 🇬🇧 [English version](SIDC-API)

> Quelle: `SIDC-Framework` → `Scripts/Game/SIDC/API/SIDC_API.c` und `SIDC_MarkerSpec.c`. SIDC-Framework muss als Abhängigkeit deines Addons eingetragen sein.

## 1. Was es ist

`SIDC_API` ist die öffentliche, statische Script-Schnittstelle des SIDC-Frameworks für andere Mods (Zeus-Module, GameModes, Radar, Missions-Scripts, Bridges). Sie ersetzt den direkten Zugriff auf `SIDC_MarkerFactory` / `SIDC_MarkerStore` / `SIDC_MarkerSync` mit ihren Positionsparametern und statischen Zwischenzuständen. Die Signaturen sind stabil gedacht; interne Klassen dürfen sich ändern.

Alle Aufrufe sind `static`. Marker werden mit einer `SIDC_MarkerSpec` beschrieben (Abschnitt 2) und als `SIDC_MapMarker` zurückgelesen.

| Gruppe | Wo | Verhalten |
|---|---|---|
| **Server** (`…Server`) | nur Server | Sofort und autoritativ, gibt IDs zurück, **ignoriert Sperren** (`locked`), Besitzer frei wählbar (`-1` = Systemmarker ohne Spieler, bis zu 2000 Stück). Auf einem Client tut der Aufruf nichts und gibt `-1` / `false` / `0` zurück (mit Warnung im Log). |
| **Client** (`Request…`) | Client (auch Host) | Anfrage über den PlayerController wie in der UI: Der Server prüft Limits, Rate-Limit und Sperren, Besitzer ist der lokale Spieler, keine ID als Rückgabe (der Marker kommt per Sync zurück, siehe `GetOnMarkerAdded()`). |
| **Abfragen** | Server + Client | Lesen aus dem lokalen `SIDC_MarkerStore` (Server: alle Marker, Client: alle synchronisierten Marker). |

```c
// Server: Feindmarker setzen
SIDC_MarkerSpec spec = new SIDC_MarkerSpec();
spec.m_sSidc = SIDC_API.SetAffiliation("10031000141211000000", EMilitarySymbolIdentity.OPFOR);
spec.SetWorldPos(pos);
spec.m_sUnitText = "Feuerstellung";
int markerId = SIDC_API.CreateMarkerServer(spec);
```

## 2. `SIDC_MarkerSpec`

Beschreibt einen Marker (ersetzt die 16 Positionsparameter von `SIDC_MarkerFactory.PlaceMarker()`): Felder setzen, die man braucht, den Rest auf den Defaults lassen. Der Server begrenzt alle Werte beim Anlegen (Textlängen, Maßstab, Rotation, Linienbreite) — die Spec muss nichts vorprüfen.

| Feld | Standard | Bedeutung |
|---|---|---|
| `m_sSidc` | – | SIDC-String (wird auf 30 Zeichen aufgefüllt/gekürzt). **Pflichtfeld.** |
| `m_iWorldX` / `m_iWorldY` | 0 | Weltposition (X und Z der Karte, ganze Meter). Helfer: `SetWorldPos(vector)` |
| `m_iRotationDegrees` | `-1` | Richtungspfeil in Grad (0–360), `-1` = stationär (kein Pfeil) |
| `m_fIconRotation` | 0 | Drehung des Hauptsymbols allein (−360..360) |
| `m_fScalePercent` | `100` | Maßstab in Prozent (10..500) |
| `m_sUnitText` | leer | Eindeutige Bezeichnung (Feld T) |
| `m_sAdditionalInfo` | leer | Zusatzinformation (Feld H) |
| `m_sChannel` | leer | Channel-Schlüssel (`SIDC_ChannelConfig`), leer = für alle sichtbar. Channels mit Bereich SIDE / GROUP prüfen den Besitzer — Marker ohne Spieler (`m_iOwnerPlayerId < 0`) sollten leer oder einen ALL-Channel nutzen |
| `m_sPhysicalChannel` | leer | Physischer Channel-Schlüssel (`SIDC_PhysicalChannelConfig`) |
| `m_bLocked` | `false` | Nur der Besitzer kann ändern/löschen (die Server-API ignoriert die Sperre) |
| `m_bTimestampVisible` | `true` | Zeitstempel am Marker anzeigen |
| `m_sTimeOfDay` | leer | Uhrzeit `HH:MM`, leer = aktuelle Ingame-Zeit (Server) |
| `m_bReinforced` / `m_bReduced` | `false` | Verstärkt (+) / vermindert (−) |
| `m_sQuantity`, `m_sEquipmentType`, `m_sSpeed`, `m_sAltitude`, `m_sCountry`, `m_sStaffComments`, `m_sCombatEffectiveness` | leer | Zusatzfelder (Carmenta-Buchstaben): Menge C, Typ V, Geschwindigkeit Z, Höhe X, Land AS, Stabskommentar G, Kampfwert K |
| `m_iLinkedGroupId` / `m_iLinkedPointIndex` | `-1` | Linien/Phase Lines: Punkte mit gleicher Gruppen-ID bilden eine Kette (Reihenfolge = Punktindex). `-1` = kein Linienpunkt |
| `m_iLineColor` | `-1` | Gepackte ARGB-Farbe (`SIDC_API.MakeColor()`), `-1` = keine. Nur am Anker (Punktindex 0) |
| `m_fLineWidth` | `-1` | Linienbreite, `-1` = Standard. Nur am Anker |
| `m_iOwnerPlayerId` | `-1` | Besitzer. Server-API: `-1` = Systemmarker (ohne Spieler, kein Spielerlimit, nur über die Server-API änderbar wenn gesperrt); Spieler-ID = Marker zählt zum Limit dieses Spielers. **Wird bei Client-Anfragen ignoriert** — dort ist immer der lokale Spieler Besitzer |

| Methode | Beschreibung |
|---|---|
| `void SetWorldPos(vector worldPos)` | Übernimmt X und Z einer Weltposition (auf ganze Meter gerundet) |
| `SIDC_MarkerSpec Duplicate()` | Unabhängige Kopie, z.B. eine Vorlage für mehrere Marker |
| `static SIDC_MarkerSpec FromMarker(SIDC_MapMarker marker)` | Übernimmt alle Felder eines bestehenden Markers (Marker lesen, Spec ändern, aktualisieren) |
| `string BuildExtras()` / `int BuildStrengthFlags()` | Internes Transportformat (Zusatzfelder als ein String / verstärkt+vermindert als Bits 1/2) |

## 3. Erstellen / Ändern / Löschen — Server

| Aufruf | Beschreibung |
|---|---|
| `int CreateMarkerServer(SIDC_MarkerSpec spec)` | Legt einen Marker serverseitig an und verteilt ihn an alle Clients. Gibt die **ID** des Markers zurück, `-1` bei Fehler (kein Server, keine Authority-Komponente am GameMode, leere SIDC, Limit erreicht). |
| `int CreateChainServer(SIDC_MarkerSpec anchorSpec, array<vector> worldPoints, out int outGroupId)` | Legt eine Linie/Phase Line an: ein Punkt pro Eintrag in `worldPoints` (X und Z, Y wird ignoriert), Reihenfolge = Punktindex (mindestens 2 Punkte, max. 500). SIDC, Channel, Besitzer, Sperre, Farbe und Breite kommen aus `anchorSpec` (Position/Gruppe/Punktindex werden überschrieben); Farbe/Breite und die Beschriftung (`m_sUnitText`) sitzen nur am ersten Punkt. `outGroupId` = Gruppen-ID der Kette (für `DeleteGroupServer()` / `GetChain()`), `-1` bei Fehler. Rückgabe: Anzahl angelegter Punkte (kleiner als die Eingabe, wenn das Limit erreicht wird). |
| `int AllocateGroupId()` | Neue freie Gruppen-ID für Ketten ohne Spieler (beginnt bei 1 500 000 000). |
| `SIDC_MapMarker BeginEdit(int markerId)` | Bearbeiten, Schritt 1: liefert eine **Kopie** zum Ändern, `null` wenn der Marker nicht existiert oder dies kein Server ist. Mit den `SIDC_MapMarker`-Settern ändern (`SetTextUnit`, `SetSidc`, `SetScale`, …). |
| `bool CommitEdit(SIDC_MapMarker edited)` | Bearbeiten, Schritt 2: übernimmt die geänderte Kopie. ID/Besitzer/Gruppe bleiben, Werte werden begrenzt, die Uhrzeit wird neu gesetzt, alle Clients bekommen die Änderung. `false`, wenn der Marker inzwischen gelöscht wurde oder dies kein Server ist. |
| `bool MoveMarkerServer(int markerId, int worldX, int worldY)` | Verschiebt einen Marker (ignoriert die Sperre). `false`, wenn er nicht existiert. |
| `bool DeleteMarkerServer(int markerId)` | Löscht einen Marker (ignoriert die Sperre). Ist er Endpunkt einer Kette, wird die **ganze Kette** entfernt (wie ingame); ebenso die Beschriftung einer Fläche. |
| `int DeleteGroupServer(int groupId)` | Löscht alle Marker einer Kette/Fläche. Rückgabe: Anzahl gelöschter Marker. |
| `int DeleteMarkersByOwnerServer(int ownerId)` | Löscht alle Marker eines Besitzers, z.B. Systemmarker einer Mission (`SIDC_API.SYSTEM_OWNER`) oder die eines ausgeschiedenen Spielers. Rückgabe: Anzahl gelöschter Marker. |

`SIDC_API.SYSTEM_OWNER` = `-1` (Besitzer-ID für Marker ohne Spieler).

## 4. Erstellen / Ändern / Löschen — Client (Anfragen)

| Aufruf | Beschreibung |
|---|---|
| `bool RequestCreateMarker(SIDC_MarkerSpec spec)` | Fordert beim Server einen Marker für den **lokalen** Spieler an. Limits, Rate-Limit und Wertebereiche prüft der Server; `m_iOwnerPlayerId` wird ignoriert. Funktioniert auch auf dem Host. `false`, wenn kein lokaler PlayerController existiert oder die SIDC leer ist. |
| `bool RequestUpdateMarker(int markerId, SIDC_MarkerSpec spec)` | Ersetzt einen bestehenden Marker durch die Werte der Spec (wie „Bearbeiten“ in der UI): Der neue Marker bekommt eine **neue ID**, der alte wird entfernt, sofern der lokale Spieler ihn ändern darf. Für Änderungen mit gleicher ID: `CommitEdit()` auf dem Server. |
| `void RequestDeleteMarker(int markerId)` | Fordert das Löschen an. |
| `void RequestMoveMarker(int markerId, int worldX, int worldY)` | Fordert das Verschieben an. |
| `int AllocateLocalGroupId()` | Gruppen-ID für eine Kette, die der lokale Spieler per `RequestCreateMarker()` Punkt für Punkt anlegt (gleiches Schema wie ingame: Spieler-ID × 1 000 000 + Zufall). |

## 5. Abfragen — Server + Client

| Aufruf | Rückgabe |
|---|---|
| `SIDC_MapMarker FindMarker(int markerId)` | Marker oder `null` |
| `int GetMarkerCount()` | Anzahl der Marker im Store |
| `bool IsSynced()` | Client: `true`, sobald der Marker-Bestand vollständig vom Server empfangen wurde (Server: immer `true`) |
| `array<SIDC_MapMarker> GetAllMarkers()` | Alle Marker (Kopie der Liste; die Marker selbst nicht ändern — dafür `BeginEdit()`) |
| `array<SIDC_MapMarker> FindByOwner(int ownerPlayerId)` | Marker eines Besitzers |
| `array<SIDC_MapMarker> FindBySidcPrefix(string sidcPrefix)` | Marker, deren (aufgefüllte) SIDC mit dem Präfix beginnt, z.B. `"10063"` = alle feindlichen Einheiten; eine vollständige SIDC ergibt den exakten Treffer. Zeichnen-Punkte (Freihand) werden übersprungen |
| `array<SIDC_MapMarker> FindByChannel(string channelLanguageKey)` | Marker mit diesem Channel-Schlüssel (`SIDC_ChannelConfig`) |
| `array<SIDC_MapMarker> FindInRadius(vector worldPos, float radiusM)` | Marker im horizontalen Umkreis (Meter). Zeichnen-Punkte werden übersprungen |
| `SIDC_MapMarker FindNearest(vector worldPos, float maxDistanceM)` | Nächster Marker (horizontal) innerhalb von `maxDistanceM`, sonst `null`. Zeichnen-Punkte werden übersprungen |
| `array<SIDC_MapMarker> GetChain(int groupId)` | Alle Punkte einer Kette/Fläche, aufsteigend nach Punktindex |

## 6. Ereignisse — Server + Client

`ScriptInvoker` des Stores. Argument des Handlers ist jeweils der `SIDC_MapMarker`.

| Aufruf | Feuert | Handler |
|---|---|---|
| `GetOnMarkerAdded()` | Marker neu (auf dem Client auch beim ersten Sync) | `void Fn(SIDC_MapMarker marker)` |
| `GetOnMarkerChanged()` | Marker geändert, auch verschoben | `void Fn(SIDC_MapMarker marker)` |
| `GetOnMarkerRemoved()` | Marker entfernt (das Objekt ist nur noch zum Lesen gedacht) | `void Fn(SIDC_MapMarker marker)` |
| `GetOnSynced()` | Client: Marker-Bestand vollständig empfangen | `void Fn()` |

```c
SIDC_API.GetOnMarkerAdded().Insert(OnMarker);

void OnMarker(SIDC_MapMarker marker)
{
	Print("Neuer Marker " + marker.GetMarkerID() + " " + marker.GetTextUnit());
}
```

## 7. SIDC-Helfer

| Aufruf | Beschreibung |
|---|---|
| `string SetAffiliation(string sidc, EMilitarySymbolIdentity identity)` | Setzt die Zugehörigkeit (Ziffer 4). Unbekannte Identität: SIDC unverändert (aufgefüllt). |
| `EMilitarySymbolIdentity GetAffiliation(string sidc)` | Liest die Zugehörigkeit einer SIDC. |
| `string SetEchelon(string sidc, EMilitarySymbolAmplifier amplifier)` | Setzt die Echelon-Stufe (Ziffern 9–10). Nicht abbildbar: SIDC unverändert (aufgefüllt). |
| `EMilitarySymbolAmplifier GetEchelon(string sidc)` | Liest die Echelon-Stufe einer SIDC. |
| `int MakeColor(int red, int green, int blue)` | Gepackte ARGB-Farbe für `m_iLineColor` (0–255 je Kanal, Alpha 255). |
| `SIDC_MarkerListEntry FindCatalogEntry(string sidc)` | Marker aus dem Katalog (`SIDC_AllMarkersConfig`) zu einer SIDC, `null` wenn unbekannt. |
| `string MarkerToJson(SIDC_MapMarker marker)` | Ein Marker als JSON-Objekt (gleiches Format wie `SIDC_PlacedMarkers.json`, siehe [ATAKmaps](ATAKmaps-DE)). |

## 8. Channels des lokalen Spielers (Client)

| Aufruf | Beschreibung |
|---|---|
| `bool IsChannelKnown(string channelLanguageKey)` | `true`, wenn der Channel-Schlüssel in `SIDC_ChannelConfig` existiert. |
| `string GetLocalChannel()` | Aktueller Channel des lokalen Spielers. |
| `bool SetLocalChannel(string channelLanguageKey)` | Setzt den Channel des lokalen Spielers und aktualisiert die Kartenanzeige. `false` bei unbekanntem Schlüssel. |
| `string GetLocalPhysicalChannel()` | Aktueller physischer Channel des lokalen Spielers. |
| `bool SetLocalPhysicalChannel(string physicalChannelLanguageKey)` | Setzt den physischen Channel und aktualisiert die Kartenanzeige. `false` bei unbekanntem Schlüssel. |

Das Kanalmodell steht im [Kanalsystem](SIDC-Framework-Channels-DE).

## 9. Zeus-Kartensicht

Auf der Zeus-Karte (Editor offen, volle Game-Master-Rechte) kann ein Zeus mehr sehen als normale Spieler – Marker **und** Zeichnungen / Phase Lines. Zwei Server-Einstellungen steuern das für alle (`zeusSeeFactionMarkers` = eigene Fraktion, `zeusSeeAllMarkers` = alle Fraktionen, siehe [Server- & Admin-Handbuch](Server-Admin-Guide-DE#zeus-markersicht)). Die folgende API gibt **einzelnen Zeus** die „alles sehen"-Sicht, ohne diese Einstellungen zu ändern.

| Aufruf | Wo | Beschreibung |
|---|---|---|
| `bool SetZeusSeeAllMarkersServer(int playerId, bool enabled)` | Server | Erlaubt / verbietet **einem Spieler**, auf der Zeus-Karte alle Marker und Zeichnungen **aller Fraktionen** zu sehen – unabhängig von den beiden Server-Einstellungen, Channel, physischem Channel und Gruppe. Wirkt nur, solange der Spieler den Editor mit vollen Rechten offen hat. Wird dem Spieler sofort zugestellt; **nicht gespeichert** (weg nach Serverneustart oder wenn der Spieler geht). `false` auf einem Client oder ohne Authority-Komponente. |
| `bool IsZeusSeeAllMarkersServer(int playerId)` | Server | `true`, wenn der Spieler per `SetZeusSeeAllMarkersServer()` gesetzt wurde **oder** die Einstellung `zeusSeeAllMarkers` an ist. Auf einem Client immer `false`. |
| `ESIDC_ZeusMarkerMode GetLocalZeusMarkerMode()` | Client | Was der **lokale** Spieler gerade zusätzlich sieht: `NONE` (Editor zu / limitiert oder keine Zeus-Sicht aktiv), `FACTION` (eigene Fraktion) oder `ALL`. |

```c
// Ein Missions-Script gibt dem aktuellen Zeus das volle Bild
SIDC_API.SetZeusSeeAllMarkersServer(zeusPlayerId, true);

// ...und nimmt es wieder weg
SIDC_API.SetZeusSeeAllMarkersServer(zeusPlayerId, false);
```

## 10. Beispiele

```c
// Server: Phase Line mit Farbe und Breite
SIDC_MarkerSpec anchor = new SIDC_MarkerSpec();
anchor.m_sSidc = lineSidc;
anchor.m_sUnitText = "PL BRAVO";
anchor.m_iLineColor = SIDC_API.MakeColor(255, 0, 0);
anchor.m_fLineWidth = 4;

array<vector> points = { pointA, pointB, pointC };
int groupId;
int created = SIDC_API.CreateChainServer(anchor, points, groupId);
...
SIDC_API.DeleteGroupServer(groupId);

// Server: Text eines Markers ändern, ohne die ID zu verlieren
SIDC_MapMarker copy = SIDC_API.BeginEdit(markerId);
if (copy)
{
	copy.SetTextUnit("Neue Bezeichnung");
	SIDC_API.CommitEdit(copy);
}

// Server: alle Systemmarker der Mission entfernen
SIDC_API.DeleteMarkersByOwnerServer(SIDC_API.SYSTEM_OWNER);
```
