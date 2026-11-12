# SkyMap-X — Drohnen (in Entwicklung)

> 🇩🇪 Deutsch · 🇬🇧 [English version](SMX-Drones)

> **Status: in Arbeit (Beta-Branch), noch nicht veröffentlicht oder vollständig getestet.** Quelle: `SkyMap-X-DEV` → `SMX_DroneComponent.c`, `SMX_DroneChargerComponent.c`, `SMX_UserAction_ChargeDrone.c`, `SMX_ModeHelper_Feed.c`.

## 1. Was ist das?

Kleine Aufklärungsdrohnen (zuerst: **Black Hornet PD-100**, 17 g, max. 5 m/s, etwa 25 Min. Flugzeit, bei Wind deutlich weniger), die du als Inventargegenstand trägst und über das **Feed**-Menü des SMX-Tablets fliegst. Größere Drohnen mit fest verbauter Ausrüstung (Koffer, Station) sind geplant.

## 2. Eine Drohne benutzen

1. Drohne ablegen, dann den Drohnen-Eintrag in der Feed-Liste wählen (Kameras und Drohnen teilen sich die Liste).
2. **Fnc3 = Pilot**: Steuerung übernehmen (wenn frei) oder abgeben. Der Name des Piloten wird angezeigt. Alle anderen können nur zuschauen oder die Kamera bedienen. *Start* übernimmt automatisch die Steuerung, wenn niemand Pilot ist.
3. **Fnc4 = Kamerawechsel** (nur wenn die Drohne mehrere Kameras hat, Anzeige z. B. „1/3"). Die Auswahl ist lokal, zwei Spieler können also verschiedene Kameras derselben Drohne ansehen.
4. Fliege mit den Tasten (Tastenbelegung → *Drone button mapping*): vor/zurück, hoch/runter, Gieren links/rechts, seitlich (Strg + Gieren), *Slow*. Befehlstasten/-buttons: **Takeoff/Land**, **RTH** (Rückkehr nach Hause), **Hold** (Landung/Rückkehr abbrechen und schweben), **Shutdown**.
5. Flugtasten funktionieren nur, solange du Pilot der ausgewählten Drohne bist (die Bewegungstasten steuern dann die Drohne, nicht deine Spielfigur).

Das Panel zeigt Akku (ASCII-Balken), Restzeit, Leistung, Zustand, Modus, Geschwindigkeit + Kurs, Höhe über Grund und Verbindungsqualität sowie Warnungen bei niedrigem Akku und schwacher Verbindung.

## 3. Flug- und Akkumodell

- Serverseitiger Flugregler (keine Helikopter-Simulation): Geschwindigkeit und Steigrate sind begrenzt, Wind schiebt die Drohne, der Luftwiderstand wächst mit der Geschwindigkeit relativ zur Luft.
- Der Akkuverbrauch hängt von der benötigten Motorleistung ab: Schweben, Geschwindigkeit (kubisch mit der Fluggeschwindigkeit) und Gegenwind erhöhen ihn. Unter 20 % sinkt die verfügbare Leistung, Warnung bei 25 %, automatische Rückkehr bei 10 %, bei 0 % stehen die Motoren still.
- Failsafes: Niedriger Akku und verlorene Funkverbindung (5 s außer Reichweite) lösen *Return Home* aus. Eine Drohne im Inventar kann nicht fliegen.

## 4. Laden

Die PD-100 hat einen fest eingebauten Akku. Trage ein **Ladegerät** bei dir und nutze die Aktion **Charge Drone** an der gelandeten, ausgeschalteten Drohne: Jede Anwendung lädt **10 %**, die Dauer pro Anwendung hängt von der Akkukapazität ab (PD-100: etwa 12 s).

## 5. Drohnen-Prefab einrichten (Modder)

| Komponente | Hinweise |
|---|---|
| `SMX_DroneComponent` | Flug-, Akku- und Link-Attribute (Kategorie „SMX - Drone …") |
| `SMX_ItemDeviceComponent` | Kamerarolle; `m_iCamID` = 1 für die erste Kamera, 2, 3 … für weitere Kameras derselben Entity (nur Kamera 1 registriert ein Gerät); `m_bShowCamName` + `m_sCamName` optional |
| `InventoryItemComponent` | Die Drohne selbst ist der Inventargegenstand |
| `SMX_UserAction_ChargeDrone` | Im Actions-Manager; *Duration* der Aktion = Kapazität (Wh) × 0,1 × 100 s |
| `SMX_DroneChargerComponent` | Am Ladegerät-Item (`m_fChargeStep`, `m_fSecondsPerWh`) |

## 6. Geplant

Autonome Modi (Ziel/Einheit verfolgen, Route, Kreisen, Punkt anfliegen von der Karte), Wegpunkte, Licht, Nutzlast- und Waffenslots, Bodenstation, Funkrelais und Störsender für größere Drohnen.
