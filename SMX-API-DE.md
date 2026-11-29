# SMX-API (für andere Mods)

> 🇩🇪 Deutsch · 🇬🇧 [English version](SMX-API)

> Quelle: `SkyMap-X-DEV` → `Scripts/Game/Helper/SMX_API.c`. SkyMap-X muss als Abhängigkeit deines Addons eingetragen sein. Chat-Nachrichten: siehe [Chat-API](SMX-Chat-API-DE).

## 1. Was es ist

`SMX_API` ist die öffentliche, statische Abfrage-Schnittstelle von SkyMap-X: Wer bin ich (Tablet-ID, Chat-Adresse, Name, Gruppe), in welchem Zustand ist mein Tablet, wo bin ich, welche Geräte und Tracker kennt mein Client. Sie ist **nur lesend**, mit einer Ausnahme: `SetZeusShowAllBFT()` (Server). Alle Aufrufe sind `static`, eine Instanz ist nicht nötig.

| Wo | Was |
|---|---|
| **Client** | Alles unter *Lokales Tablet*, *Position*, *Bekannte Geräte*, *Tracker* |
| **Server** | `GetChatAddressForPlayer()`, `GetTabletIdForPlayer()`, `SetZeusShowAllBFT()` |
| **Beide** | Abfragen unter *Zeus / BFT* |

```c
SMX_TabletInfo info = SMX_API.GetLocalTabletInfo();
if (info && info.m_bPoweredOn)
	Print("Ich bin " + info.m_sChatAddress + " bei " + info.m_sGrid);
```

## 2. `SMX_TabletInfo`

Momentaufnahme des lokalen Tablets und seines Trägers (Rückgabe von `GetLocalTabletInfo()`).

| Feld | Inhalt |
|---|---|
| `m_iTabletId` | Tablet-ID, vom Server aus der BI-Identität vergeben (stabil über Neustarts), `-1` = noch nicht vergeben |
| `m_sChatAddress` | Chat-Adresse `T<ID>`, leer solange keine ID da ist |
| `m_sDeviceName` / `m_sDeviceGroup` | Gerätename und Gruppe aus den Tablet-Einstellungen (z.B. `SkyKing Cam` / `A3-2B`) |
| `m_bPoweredOn` | Tablet ist eingeschaltet (TabMode nicht OFF) |
| `m_sTabMode` | Anzeigeform: `OFFtab`, `ONtab`, `HANDtab`, `BIGtab`, `MINITab`, `PAPERMap`, `GMmode` |
| `m_sMode` | Modus: `Off`, `On`, `GPS`, `Chat`, `Settings`, `Feeds` |
| `m_sFactionKey` | Fraktionsschlüssel des Spielers (z.B. `US`), leer wenn unbekannt |
| `m_vPosition` / `m_sGrid` | Weltposition des Trägers und Kartenquadrat (6 Stellen, siehe `FormatGrid`) |
| `m_iPlayerId` | Reforger-Spieler-ID des Trägers |

## 3. Lokales Tablet (Client)

| Aufruf | Rückgabe |
|---|---|
| `bool HasLocalTablet()` | `true`, wenn auf diesem Client ein SkyMap-X-Tablet existiert (auch ausgeschaltet) |
| `bool IsLocalTabletOn()` | `true`, wenn das lokale Tablet eingeschaltet ist |
| `int GetLocalTabletId()` | Tablet-ID des lokalen Spielers, `-1` solange der Server noch keine vergeben hat |
| `string GetLocalChatAddress()` | Chat-Adresse `T<ID>`, leer solange keine ID da ist |
| `SMX_TabletInfo GetLocalTabletInfo()` | Alles Obige in einem Objekt, `null` wenn dieser Client kein Tablet hat |

## 4. Position (Client)

| Aufruf | Rückgabe |
|---|---|
| `bool GetLocalPosition(out vector worldPos)` | Weltposition des lokalen Spielers (gesteuerte Entität), `false` solange keine existiert |
| `string GetLocalGrid(int digits = 3)` | Kartenquadrat des lokalen Spielers, z.B. `123 456`; leer ohne Position. `digits` je Achse: 3 = 100-m-Quadrat, 4 = 10 m, 5 = 1 m |
| `string FormatGrid(vector worldPos, int digits = 3)` | Weltposition → Quadrat `OOO NNN` (Ost, Nord) aus den Metern der Weltkoordinate, **ohne Kartenversatz**. Entspricht nur dann dem Ingame-Gitter, wenn die Karte keinen Gitterversatz hat. `digits` 1–5 |

## 5. Bekannte Geräte (Client)

Geräte, die dieser Client kennt: eingeschaltete Tablets der Mitspieler, die er sehen darf, plus Kameras und Tracker.

| Aufruf | Rückgabe |
|---|---|
| `array<SMX_Device> GetKnownDevices()` | Alle bekannten Geräte (Kopie der Liste) |
| `SMX_Device FindDevice(int deviceId)` | Gerät mit dieser ID (`SMX_DeviceID.id`), sonst `null` |
| `array<SMX_Device> FindDevicesByType(ESMX_DeviceType type)` | Alle bekannten Geräte eines Typs (`TABLET`, `CAM`, `TRACKER`) |
| `SMX_Device FindTabletOfPlayer(int playerId)` | Eingeschaltetes Tablet eines Spielers (Reforger-Spieler-ID), sonst `null` |
| `bool GetDevicePosition(SMX_Device device, out vector worldPos)` | Tablets = Träger, Kameras/Tracker = die Geräte-Entität. `false` wenn unbekannt (z.B. Entität nicht gestreamt) |
| `int GetDeviceListRevision()` | Zähler, der bei jeder Änderung der Geräteliste steigt — billiges Erkennen von Änderungen statt die Liste zu vergleichen |

## 6. Tracker / BFT (Client)

| Aufruf | Rückgabe |
|---|---|
| `array<SMX_BFT_MapMarkerTracker> GetVisibleTrackers()` | Alle BFT-Tracker-Marker, die dieser Client sieht (Spieler-Tablets, Fahrzeuge, KI, SMT). Der Server filtert über Stream-Regeln nach Fraktion/Subchannel — hier steht nur, was der Spieler auf der Karte sehen darf |
| `array<SMX_BFT_MapMarkerTracker> FindTrackersInRadius(vector worldPos, float radiusM)` | Sichtbare Tracker im horizontalen Umkreis (Meter) |
| `SMX_BFT_MapMarkerTracker FindTrackerOfPlayer(int playerId)` | Sichtbarer Tracker eines Spielers (Spieler-ID des Trägers), sonst `null`. Nur Spieler-Tracker |

## 7. Zeus / BFT (Server + Client)

Wie ein Zeus BFT-Marker sieht, legt die Server-Config fest (`bftShowZeus`: eigene Fraktion, `bftShowAllZeus`: alle Fraktionen, siehe [Server- & Admin-Handbuch](Server-Admin-Guide-DE#was-die-bft-einstellungen-bewirken)). Zusätzlich lässt sich „sieht **alle** Marker“ **pro Zeus zur Laufzeit** schalten.

| Aufruf | Wo | Beschreibung |
|---|---|---|
| `void SetZeusShowAllBFT(int playerId, bool enabled)` | **Server** (auf Clients wirkungslos) | Schaltet die Override „alle Marker aller Fraktionen“ für einen Spieler an/aus. Wirkt sofort — der Marker-Stream des Spielers wird neu berechnet, auch bei offenem Editor. Wird an alle Clients repliziert. |
| `bool IsZeusShowAllBFTOverride(int playerId)` | Server + Client | `true`, wenn der Spieler per `SetZeusShowAllBFT` freigeschaltet wurde. |
| `bool IsZeusShowAllBFT(int playerId)` | Server + Client | `true`, wenn der Spieler als Zeus **alle** Marker sieht: Config `bftShowAllZeus` **oder** individuelle Override. |
| `bool IsZeusBFTAllowed(int playerId)` | Server + Client | `true`, wenn der Spieler als Zeus überhaupt BFT-Marker sieht (eigene Fraktion oder alle): `bftShowZeus` **oder** `IsZeusShowAllBFT`. |
| `bool IsLocalZeusSeeingBFT()` | Client | `true`, wenn der lokale Spieler den vollen Editor offen hat und BFT-Marker sehen darf. |

Regeln:
- Wirkt nur, solange der Spieler den **vollen** Zeus-Editor offen hat (eingeschränkte Editoren zählen nicht).
- Von der Config unabhängig: Bei `bftShowZeus: false` und `bftShowAllZeus: false` sieht der freigeschaltete Zeus trotzdem alles, alle anderen nicht mehr.
- **Nicht persistent:** Beim Disconnect des Spielers und nach einem Serverneustart ist sie weg. Nach dem Join des Spielers neu setzen (z.B. in `OnPlayerRegistered`).
- Reihenfolge pro Zeus: individuelle Override oder `bftShowAllZeus` → alle Marker; sonst `bftShowZeus` → nur eigene Fraktion; sonst normale Regeln.

```c
// Server: einem bestimmten Zeus das volle Lagebild geben
SMX_API.SetZeusShowAllBFT(playerId, true);
...
SMX_API.SetZeusShowAllBFT(playerId, false);   // zurück auf die Server-Config
```

## 8. Server

| Aufruf | Rückgabe |
|---|---|
| `string GetChatAddressForPlayer(int playerId)` | Chat-Adresse `T<ID>` eines Spielers; **vergibt die ID beim ersten Aufruf**. Leer, wenn nicht möglich oder nicht auf dem Server |
| `int GetTabletIdForPlayer(int playerId)` | Tablet-ID eines Spielers (wird beim ersten Aufruf vergeben), `-1` wenn nicht möglich oder nicht auf dem Server |

Die Tablet-ID wird aus dem Bohemia-Account des Spielers abgeleitet und übersteht Neustarts, Umbenennungen und Gruppenwechsel (siehe [Bildschirm-Spiegelung & Tablet-ID](SMX-Screen-Mirror-DE)).
