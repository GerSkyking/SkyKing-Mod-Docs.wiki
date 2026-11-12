# SpeedUI (SUI) — Deutsch

> 🇩🇪 Deutsch · 🇬🇧 [English version](SpeedUI)

> Quelle: `SpeedUI` · Enfusion / Enforce Script. Verifiziert gegen `scripts/Game/TAG_SpeedHUD.c`, `scripts/Game/SUI_SpeedUISettings.c`.

## 1. Kurzbeschreibung

Ein leichtes HUD, das die aktuelle **Spieler- oder Fahrzeuggeschwindigkeit** als Zahlenwert plus Fortschrittsbalken anzeigt (Geschwindigkeit relativ zu einer Maximalgeschwindigkeit). Funktioniert in jedem Spielmodus und für mehrere Spieler gleichzeitig.

- Zahlenanzeige, z. B. `45.3 km/h`
- Fortschrittsbalken (`SpeedPlayer` zu Fuß / `SpeedCar` im Fahrzeug)
- Einheiten: km/h, m/s, kn (Knoten), mph
- Ein-/Ausblenden läuft komplett über das **Speed-UI-Einstellungsuntermenü** (siehe §3) — es gibt keine Umschalt-Taste.

## 2. Bedienung

1. Die Komponente `TAG_SpeedHUD` muss am Player-Prefab hängen. In diesem Repo ist sie an `DefaultPlayerController.et`. Für ein anderes Player-Prefab: Prefab in der Workbench öffnen → *Inspector → Components → + Add → `TAG_SpeedHUD`* → speichern.
2. Balken und Zahlenanzeige (getrennt für zu Fuß und Fahrzeug) unter *Einstellungen → Speed UI* aktivieren/deaktivieren.
3. Beim Einsteigen in ein Fahrzeug wechselt das HUD automatisch auf Fahrzeug-Balken/-Einheiten (Fahrzeugerkennung über `SCR_CompartmentAccessComponent.GetVehicle()`).

Technisch: Geschwindigkeit zu Fuß aus `CharacterControllerComponent.GetVelocity()`, im Fahrzeug aus `vehicleEntity.GetPhysics().GetVelocity()`, Umrechnung m/s → km/h (× 3,6). Update-Schleife alle 50 ms über `CallLater` (nicht `EOnFrame`, das in einer `ScriptComponent` unzuverlässig ist).

## 3. Client-Einstellungen

In-Game-Untermenü **„Speed UI"** (`SUI_SpeedUISettings.layout`, 6 Spinboxen + Transparenz). Bei jeder Änderung sofort in `$profile:SpeedUI_Settings.txt` gespeichert (ein Wert pro Zeile, in dieser Reihenfolge):

| Zeile | Einstellung | Werte |
|-------|-------------|-------|
| 0 | `SpeedUI_Enable_Bar` | 0/1 — Fortschrittsbalken (zu Fuß) |
| 1 | `SpeedUI_Enable_Units` | 0/1 — Zahlenanzeige (zu Fuß) |
| 2 | `SpeedUI_Units` | `0`=km/h, `1`=m/s, `2`=kn, `3`=mph (zu Fuß) |
| 3 | `SpeedUI_Enable_Bar_v` | 0/1 — Fortschrittsbalken (Fahrzeug) |
| 4 | `SpeedUI_Enable_Units_v` | 0/1 — Zahlenanzeige (Fahrzeug) |
| 5 | `SpeedUI_Units_v` | Einheiten-Index (Fahrzeug) |
| 6 | `SpeedUI_HUD_Transparency` | HUD-Transparenzstufe |

### Maximalgeschwindigkeit (Balken-Skala)

In `TAG_SpeedHUD.c`: `private float m_MaxSpeed = 50.0;` — oder zur Laufzeit `speedHUD.SetMaxSpeed(100.0);`.

## 4. Server-Einstellungen

SpeedUI hat **keine serverseitige Konfiguration** — es ist ein reines Client-HUD. Serverseitig ist nur nötig, dass die Komponente `TAG_SpeedHUD` am von der Mission genutzten Player-Prefab vorhanden ist.

## 5. Fehlerbehebung

| Symptom | Prüfen |
|---------|--------|
| HUD wird nicht angezeigt | GameMode korrekt zugewiesen? `TAG_SpeedHUD` am Player-Prefab? Verweist `TAG_SpeedHUD.c` auf die richtige Layout-GUID? Balken/Einheiten unter *Einstellungen → Speed UI* aktiviert? Script-Logs prüfen. |

## 6. Ideen / mögliche Erweiterungen

Durchschnittsgeschwindigkeit, fahrzeugabhängige Max-Speed-Skalierung, Sound-Feedback, anpassbare HUD-Position/-Größe.
