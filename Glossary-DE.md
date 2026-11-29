# Glossar (Deutsch)

> 🇩🇪 Deutsch · 🇬🇧 [English version](Glossary)

| Begriff | Bedeutung |
|---------|-----------|
| **SMX** | SkyMap-X — der Tablet-/Armband-Gadget-Mod. |
| **SUI** | SpeedUI — der Geschwindigkeits-HUD-Mod. |
| **SIDC** | SIDC-Framework — das Militärsymbol-Markersystem. Auch: *Symbol Identification Code*, der 20-stellige APP-6-/MIL-STD-2525D-Code, der ein Symbol identifiziert. |
| **TBG** | Throw Back Grenade — eine scharfe geworfene Granate aufheben und zurückwerfen. |
| **Dummy-Granate** | TBG: eine Inventarkopie der aufgehobenen Granate, in den Wurfslot gespawnt, damit der Spieler mit normaler Eingabe werfen kann. |
| **Flight-Proxy** | TBG: eine versteckte Entität, an die die getragene Granate während des Flugs gehängt wird, damit sie der Wurfbahn des Dummys folgt; nach der Landung als Positions-Anker behalten. |
| **P1-Snap** | TBG: das Inventarsystem schnappt ein Item zurück auf die Charakterposition (P1) — genau das verhindert der Flight-Proxy. |
| **`ETBGGrenadeState`** | TBG-Granatenzustand: IDLE / THROWN / CARRIED / ACTIVATED. |
| **ATAKmaps** | Externes Web-Karten-Tool (lokaler Server + Browser), das Live-Spielerposition und SIDC-Marker zeigt, indem es die Dateiexporte des SIDC-Framework-Mods liest. Kein Mod. |
| **LocalMapData** | Der Ordner `$profile:SIDC_Framework/LocalMapData/`, in den der SIDC-Framework-Mod seine JSON-Exporte schreibt und Request-Dateien liest — die Schnittstelle, die ATAKmaps nutzt. |
| **`ownerFaction`** | Feld in `SIDC_PlacedMarkers.json`: die echte Spiel-Fraktion des Marker-Erstellers (`SCR_FactionManager`-Key), getrennt vom SIDC-`channel`. |
| **APP-6 / MIL-STD-2525D** | NATO-/US-Standards für militärische Kartensymbolik. |
| **BFT** | Blue Force Tracking — befreundete (oder kanal-sichtbare) Geräte/Einheiten als Kartenmarker. |
| **Affiliation / Identity** | SIDC-Ziffer 3: Unbekannt / Vermutet freund / Freund / Neutral / Verdächtig / Feindlich. |
| **Echelon** | Einheitengröße (Team … Theatre), SIDC-Ziffern 8–9 bei Land-Units. |
| **Mobility** | Bewegungstyp bei Ausrüstung, SIDC-Ziffern 8–9 bei `Land_Equipment` (Werte ≥ 30). |
| **Amplifier** | Oberbegriff für das SIDC-Feld Ziffern 8–9 (Echelon oder Mobility). |
| **HQTFD** | Headquarters/Task-Force/Dummy-Indikator, SIDC-Ziffer 7. |
| **Kommunikationskanal** | SIDC: der Kanal, auf dem ein Marker veröffentlicht wird (Side, Group, Command, Air, Artillery, Infantry, BFT). |
| **Physischer Kanal** | SIDC: hartes Sichtbarkeits-Gate — Map / ATAK / All. |
| **Sichtbarkeits-Prozent** | SIDC: Chance, dass ein Marker eines Kanals einem Betrachter auf einem anderen Kanal angezeigt wird. |
| **Quick-Marker-Menü** | SIDCs verschachteltes `Strg+T`-Menü zum Wählen und Setzen eines Symbols. |
| **K23** | SMX-Armhalterung an der Weste, mit eigenem Eingabekontext. |
| **TabMode** | SMX: Anzeige-Variante — OFFtab / ONtab / HANDtab / BIGtab / MINITab / PAPERMap / GMmode. |
| **Mode** | SMX: Inhalts-Modus — OFF / ON / GPS / CHAT / SETTINGS / FEEDS. |
| **ATAK** | SMX Tablet-/K23-Prefab-Variante **ohne** eingebaute Vollbild-Papierkarte (`m_bIsTabNormalPaperMapAllowOnPrefab` = aus am Prefab). |
| **ATAK + Map** (`_MAP`-Prefab-Suffix) | SMX Tablet-/K23-Prefab-Variante, die die Vollbild-Papierkarte bereits **eingebaut** hat (`m_bIsTabNormalPaperMapAllowOnPrefab` = an). Kein zusätzliches kartenfähiges Item/Prefab dazu ausgeben — zwei kartenfähige Geräte im selben Loadout sind ein Doppelkarte-Fehler, kein additives Feature. |
| **`$profile:`** | Pfad-Präfix für das Spieler- (oder Dedicated-Server-) Profilverzeichnis. |
| **`GetInstance()`** | Das Singleton-Zugriffsmuster in allen drei Mods. |
| **`Settings.json`** | SIDC: die admin-editierbare Server-Settings-Datei in `$profile:SIDC_Framework/ServerSettings/`. |
| **`SMX_ConfigV4.Json`** | SMX: die server-geladene, an Clients replizierte Config-Datei. |
| **QWERTZ-Hinweis** | `KC_*`-Tastenkonstanten sind US-QWERTY-Scancode-Positionen; auf einer deutschen Tastatur sind Y/Z physisch vertauscht. |

## Konfigurationsdateien

Jede `.conf`-/`.json`-/`.bin`-/`.txt`-Datei, die die SkyKing-Mods lesen oder schreiben, und wofür sie da ist.

| Datei | Mod | Bearbeitet von | Zweck |
|-------|-----|-----------------|-------|
| `$profile:SMX_ConfigV4.Json` | SMX | Server-Admin | Serverweite Feature-Flags (Mini/Big/Papierkarte erlauben, BFT-Anzeige, Geräte-ID/-Info sperren/erzwingen, Autostart-Verzögerung) — siehe [Server- & Admin-Handbuch](Server-Admin-Guide-DE). |
| `$profile:SMX_settings.bin` | SMX | Spieler (im Spiel) | Pro-Spieler-Tablet- und HUD-Settings — siehe [Client-Einstellungen](Client-Settings-Guide-DE). |
| `$profile:SMX_MirrorSettings.json` | SMX | Spieler (Datei, UI geplant) | Einstellungen der Bildschirm-Spiegelung (Reichweite, max. Anzeigen, Qualität, Feeds) — siehe [Bildschirm-Spiegelung](SMX-Screen-Mirror-DE) (WIP). |
| `Configs/Faction Config/SMX_Faction_*.conf` (`SMX_FactionConfig`) | SMX | Mod-Dev (Rebuild) | Pro Item: welche echten Spiel-Fraktionen (`SCR_FactionManager`-Keys) als eigene Fraktion für den SMX-Fraktionskanal dieses Items zählen. |
| `Configs/SMX/SMX_Color_ATAK.conf` / `SMX_Color_MOUNT.conf` (`SMX_ColorTextureConfig`) | SMX | Mod-Dev (Rebuild) | Auswählbare Tablet-/K23-Halterungs-Skinfarben in der Client-Einstellung „Tablet-Farbe"/„K23-Halterungs-Farbe". |
| `$profile:SIDC_Framework/ServerSettings/Settings.json` | SIDC | Server-Admin | Die live admin-editierbaren Server-Settings — siehe [Server- & Admin-Handbuch](Server-Admin-Guide-DE). |
| `Configs/SIDC_ServerDefaultSettings.conf` / `SIDC_ServerDefaultValues.conf` | SIDC | Mod-Dev (Rebuild), pro Mission überschreibbar | Mod-mitgelieferte Default-Werte: Ersteres speist `Settings.json` beim allerersten Serverstart, Letzteres enthält reines Client-Verhalten, das nie in `Settings.json` landet (Undo/Redo-Tiefe, Zeichenpunkt-Abstand). |
| `Configs/SIDC_QuickMarkerConfig.conf` | SIDC | Mod-Dev (Rebuild), pro Mission überschreibbar | Definiert den gesamten `Strg+T`-Quick-Marker-Menübaum (Kategorien → Unterkategorien → Reihen → Buttons). |
| `Configs/SIDC_ChannelConfig.conf` | SIDC | Mod-Dev (Rebuild) | Die Sichtbarkeitsmatrix der Kommunikationskanäle (welcher Kanal sieht welchen). |
| `Configs/SIDC_PhysicalChannelConfig.conf` | SIDC | Mod-Dev (Rebuild) | Definiert die physischen Kanäle (Map / ATAK / All) und deren Default. |
| `Configs/SIDC_PhaseLineColorConfig.conf` / `SIDC_PhaseLineWidthConfig.conf` | SIDC | Mod-Dev (Rebuild) | Auswählbare Farben/Linienbreiten für das Phase-Line-Zeichnen. |
| `$profile:SIDC_Framework/LocalMapData/SIDC_PlacedMarkers.json` | SIDC | Server/Client schreibt (Export) | Marker-Export, den [ATAKmaps](ATAKmaps-DE) konsumiert; ungefiltert nach Fraktion. |
| `Configs/Editor/TBG_DebugMode.conf` (`TBG_DebugConfig`) | TBG | Mod-Dev/Mission | Nur Debug-Logging an/aus — keine Gameplay-Settings. |
| `$profile:SpeedUI_Settings.txt` | SpeedUI | Spieler (im Spiel) | Pro-Spieler-HUD-Settings (Balken/Einheiten/Transparenz) — siehe [Client-Einstellungen](Client-Settings-Guide-DE). |
| `Configs/GameplaySettings.conf` (`SUI_SpeedUISettings`-Modul) | SpeedUI | Missionsersteller (Szenario-Gameplay-Settings) | Missionsweite Defaults für den SpeedUI-Balken/Einheiten-Toggle, gleicher Mechanismus wie vanilla Szenario-Gameplay-Settings-Module. |
