# Throw Back Grenade (TBG) — Deutsch

> 🇩🇪 Deutsch · 🇬🇧 [English version](Throw-Back-Grenade)

> Quelle: `…/ArmaReforgerWorkbench/addons/Throw Back Grenade` · Präfix `TBG_` · Enfusion / Enforce Script. Verifiziert gegen `Scripts/Game/TBG_*.c`, `Configs/System/*.conf`, `Prefabs/Weapons/Grenades/*.et`.

## 1. Kurzbeschreibung

Throw Back Grenade erlaubt es einem Spieler, eine **scharfe, bereits geworfene Granate aufzuheben und sofort zurückzuwerfen** (oder woanders hin), bevor sie hochgeht. Funktioniert für Splitter- und Rauchgranaten.

- Eine Welt-Aktion „**Pick Up and Throw Grenade**" erscheint an einer scharfen Granate, die am Boden liegt.
- Beim Aufheben kommt die Granate in die Hand des Charakters, eine **Dummy-Inventarkopie** wird in den Wurfslot gespawnt und automatisch ausgerüstet, und der Spieler wirft sie mit der normalen Wurftaste.
- Die getragene Granate **folgt der Wurfbahn des Dummys** über einen versteckten „Flight-Proxy", damit die echte (weiter tickende) Granate dort landet, wo gezielt wurde, und dann nach ihrem eigenen Timer detoniert / raucht.
- Läuft die Granate ab, während sie noch in der Hand ist (Rauch endet, Explosion), wird der Dummy automatisch aus dem Inventar entfernt.

### Unterstützte Granaten (mitgelieferte Prefabs)

| Prefab | Typ |
|--------|-----|
| `Grenade_M67.et` | Splitter (US) |
| `Grenade_RGD5.et` | Splitter (UdSSR) |
| `Smoke_ANM8HC.et` | Rauch (HC weiß) |
| `Smoke_RDG2.et` | Rauch (UdSSR) |
| `Smoke_M18_Base.et` | Rauch (M18, farbig) |

Jedes Granaten-Prefab wird durch Hinzufügen von zwei Komponenten unterstützt (siehe §5).

## 2. Bedienung (Spieler)

1. Eine feindliche (oder befreundete) Granate landet neben dir und ist noch scharf.
2. Draufschauen — die Aktion **„Pick Up and Throw Grenade"** erscheint (nur wenn *keine* normale „Pick Up"-Aktion für das Item verfügbar ist und die Granate nicht bereits an einem Charakter hängt).
3. Aktion ausführen. Die Granate kommt in die Hand und wird im Wurfslot automatisch ausgewählt.
4. Mit der normalen Wurftaste **werfen**, oder mit **`Strg+X`** (`TBG_Throw`, Standard). Vorher zielen — die scharfe Granate folgt dem Wurf.
5. Wechselst du stattdessen zu einer anderen Quickslot-Waffe, während du sie hältst, wird die Granate **fallengelassen** (sie verschwindet nicht).

⚠️ Die Granate zählt die ganze Zeit weiter herunter. Eine aufzuheben ist ein Glücksspiel.

## 3. Tastenbelegung

Kategorie **TBG** unter *Einstellungen → Tastenbelegung*.

| Aktion | Standard | Kontext | Anmerkung |
|--------|----------|---------|-----------|
| `TBG_Throw` („Throw Granade") | `Strg + X` (`KC_LCONTROL` + `KC_X`) | `TBG_Action` (Priorität 100) | Wirft die aktuell getragene Granate. Die normale Granaten-Wurftaste funktioniert ebenfalls. |

Das Aufheben selbst ist eine **Welt-Aktion** („Pick Up and Throw Grenade"), keine Taste — normale Interaktionstaste nutzen.

## 4. Einstellungen

### Client-Einstellungen

Keine. Es gibt kein In-Game-Einstellungsmenü für TBG.

### Server-Einstellungen

Keine eigene Config-Datei. `Configs/Editor/TBG_DebugMode.conf` (`TBG_DebugConfig`) steuert nur das Debug-Logging (`TBG_DebugConfig.Log(...)`). Einstellbare Konstanten stehen in den Scripts:

| Konstante | Datei | Standard | Bedeutung |
|-----------|-------|----------|-----------|
| `DETACH_MAX_RETRIES` | `TBG_CarryingComponent.c` | `3` | Versuche, das getragene Granaten-Child auf Remote-Clients zu finden, bevor aufgegeben wird |
| `DETACH_RETRY_DELAY_MS` | `TBG_CarryingComponent.c` | `200` | Verzögerung zwischen diesen Versuchen |
| `RETRY_MAX` / `RETRY_DELAY_MS` | `TBG_PickUpGrenadeAction.c` | `10` / `50 ms` | Warten, bis die Dummy-Granate nach dem Spawn repliziert ist |
| `TBG_EQUIP_MAX_RETRIES` / `TBG_EQUIP_RETRY_DELAY_MS` | `TBG_PlayerController.c` | `10` / `100 ms` | Warten, bis die Granate repliziert ist, vor Equip/Wurf auf dem Owner-Client |
| Landungs-Delta-Check | `TBG_CarryingComponent.c` | `500 ms` nach Wurf, Delta `< 0.05` | Erkennt, dass die geworfene Granate zur Ruhe gekommen ist |

Serverseitig ist nur nötig, dass die Granaten-Prefabs die TBG-Komponenten tragen (siehe §5) und `TBG_CarryingComponent` am Charakter-Prefab ist (`Prefabs/Characters/Core/Character_Base.et` in diesem Repo).

## 5. Modding — TBG an eine Granate hängen

Am Granaten-Prefab:

1. **`TBG_ThrowBackComponent`** hinzufügen (enthält den `ETBGGrenadeState`-Zustandsautomaten).
2. An dessen **`ActionsManagerComponent → Additional Actions`** die Aktion **`TBG_PickUpGrenadeAction`** mit `ParentContextList = { "default" }` hinzufügen. UIInfo-Namen setzen, damit die Aktion erscheint.

Am Charakter-Prefab: **`TBG_CarryingComponent`** hinzufügen.

Die modded `SCR_PlayerController` (`TBG_PlayerController.c`) und `SCR_WeaponSwitchingBaseUI` (`TBG_WeaponSwitchingUI.c`) werden automatisch vom Mod angewandt.

## 6. Architektur (kurz)

```
Charakter-Entität
└── TBG_CarryingComponent    — getragene Granate, Dummy-Follow-Schleife, alle RPCs

Granaten-Entität (Prefab)
├── TBG_ThrowBackComponent   — ETBGGrenadeState: IDLE, THROWN, CARRIED, ACTIVATED
└── TBG_PickUpGrenadeAction  — Aufheben-Aktion + Dummy-Spawn-Callback

SCR_PlayerController (modded) — TBG_EquipAndThrow auf dem Owner-Client
SCR_WeaponSwitchingBaseUI (modded) — erkennt Slot-Wechsel → Fallenlassen
```

### Netzwerkmodell

```
Owner-Client → RpcServer_TBG_* → Server → RpcBroadcast_TBG_* → Remote-Clients
```

Der **Server ist ein reiner Relay** — er setzt nie Member-Variablen, sondern leitet nur RPCs weiter. Die gesamte Gameplay-Logik läuft auf dem **Owner-Client** (`_Client`-Methoden). Remote-Clients spiegeln den Zustand aus Broadcast-RPCs. `PerformAction` läuft auf jeder Maschine (damit Remote-Clients den `CARRIED`-Zustand + die Granate in der Charakter-Hierarchie fürs Tracking haben); Inventar-Operationen (Slot leeren, Dummy spawnen) sind server-only.

### Dummy-Follow-Mechanik (5 Phasen, Owner-Client)

1. Warten, bis die Dummy-Granate die Charakter-Hierarchie verlässt (= geworfen).
2. Erster Frame nach dem Wurf → **Flight-Proxy** erstellen, getragene Granate daran hängen.
3. Jeder Tick: Proxy-Position = Dummy-Position (folgt der Wurfbahn).
4. 500 ms nach Wurf-Erkennung → Delta-Check scharfschalten.
5. Delta `< 0.05` → Granate gelandet → an Landeposition pinnen, Dummy löschen. **Der Flight-Proxy bleibt** als Lande-Anker (`RemoveChild(false)` erhält die Weltposition nicht, und das Inventarsystem würde die Granate sonst zum Charakter zurückschnappen).

### Wichtige Invarianten

- Der Flight-Proxy muss nach der Landung am Leben bleiben — nie löschen oder `RemoveChild`.
- `ConfirmLandingPos` feuert 500 ms nach dem Swap auf Remote-Clients, um die Position neu zu pinnen (etwas überschreibt sie nach dem ersten Setzen).
- `SetDummyGrenade` läuft auf dem Server (aus `TBG_PickupSpawnCallback.OnComplete`), damit der Inventar-Parent-Wechsel serverseitig sichtbar ist.
- `TBG_EquipAndThrow` läuft per RPC zum Owner-Client — `SelectWeapon` / `SetThrow` müssen auf dem Owner laufen, nicht auf dem Server.

### Wichtige Dateien

| Datei | Zweck |
|-------|-------|
| `Scripts/Game/TBG_ThrowBackComponent.c` | State-Enum + State-Komponente an der Granate |
| `Scripts/Game/TBG_CarryingComponent.c` | Hauptlogik: Tragen, Dummy-Follow, RPCs (~32 KB) |
| `Scripts/Game/TBG_PickUpGrenadeAction.c` | Aufheben-Aktion + Spawn-Callback |
| `Scripts/Game/TBG_PlayerController.c` | Modded PlayerController: Equip & Wurf, Slot-Wechsel-Drop |
| `Scripts/Game/TBG_WeaponSwitchingUI.c` | Modded Switching-UI: Slot-Wechsel-Erkennung |
| `Scripts/Game/TBG_DebugConfig.c` | Debug-Logging-Gate |

### Namenskonventionen

`TBG_` Klassen/Dateien · `ETBG_` Enums · Member: `m_p` Pointer/Entität, `m_b` Bool, `m_v` Vektor, `m_i` Int · `_Client` = Owner-Client-Logik · `_Server` = Server-Relay · `RpcServer_TBG_` = Owner→Server · `RpcBroadcast_TBG_` = Server→Alle.

## 7. Bekanntes Verhalten / Einschränkungen

- Aufheben ist blockiert, solange eine normale Engine-„Pick Up"-Aktion für das Item verfügbar ist, und solange die Granate bereits an einem Charakter hängt.
- Ein Quickslot-Wechsel während des Tragens lässt die Granate immer fallen (Absicht — eine scharfe Granate kann nicht verstaut werden).
- Multiplayer-Randfälle werden mit Retry-Schleifen (Replikations-Latenz) behandelt, nicht mit harten Garantien; siehe die Retry-Konstanten in §4.
