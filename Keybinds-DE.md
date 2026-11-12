# Tastenbelegung — alle SkyKing-Mods (Deutsch)

> 🇩🇪 Deutsch · 🇬🇧 [English version](Keybinds)

Alle Tasten sind **Standardbelegungen** und unter *Einstellungen → Tastenbelegung* in der unten genannten Kategorie frei änderbar. Namen in Klammern sind die rohen Config-Konstanten (`KC_*` = US-QWERTY-Scancode-Positionen, **nicht** layoutbewusst).

## SkyMap-X — Kategorie „SkyMap-X"

| Taste (Standard) | Aktion | Nutzbar in | Anmerkung |
|---|---|---|---|
| `Strg + F5` | Tablet in die Hand nehmen / wegstecken | ONtab ↔ HANDtab | Bei K23-Halterung nur ein Flag, kein physisches Verstauen |
| `Strg + F1` | Tablet einschalten | OFFtab | Startet den Hochfahr-Timer (`m_fStartUpTime`, Standard 2000 ms) |
| `Alt + Strg` | Maus-Cursor umschalten | HANDtab, MINITab | In BIGtab automatisch aktiv |
| `Maustaste links` | Klick im Cursor-Modus | HANDtab, MINITab, BIGtab | Feuert wiederholt bei Halten (alle 250 ms) |
| `Strg + 1` | Modus: GPS | HAND/MINI/BIG-Tab | |
| `Strg + 2` | Modus: Chat | HAND/MINI/BIG-Tab | |
| `Strg + 3` | Modus: Settings | HAND/MINI/BIG-Tab | |
| `Strg + 4` | Modus: Feeds | HAND/MINI/BIG-Tab | |
| `Shift + T` | K23-Halterung ein-/ausklappen | nur K23 (an Weste) | Eigener Kontext, unabhängig vom Tablet-Gadget |
| `Shift + Q` | Mini-Modus umschalten | ONtab, HANDtab, BIGtab | Serverseitig abschaltbar (`m_bIsTabMiniAllow`) |
| `Shift + E` | Big-Modus umschalten (85 % Bildschirm) | ONtab, HANDtab, MINITab | Serverseitig abschaltbar (`m_bIsTabBigAllow`) |
| `Bild-ab` | Karte/Feed reinzoomen | GPS-Karte oder Feeds-Kamera | |
| `Bild-auf` | Karte/Feed rauszoomen | GPS-Karte oder Feeds-Kamera | |
| `Strg + Bild-auf` | Helligkeit hoch | überall (in Feeds: Kamerabild) | |
| `Strg + Bild-ab` | Helligkeit runter | überall (in Feeds: Kamerabild) | |
| `Rechts-Strg + Pfeil hoch/rechts/runter/links` | Karte/Feed nach N/O/S/W schieben | GPS oder Feeds | Reagiert auf Halten |
| `Strg + F4` | Quick-Marker setzen | überall | **WIP** — blendet aktuell nur die UI aus, setzt keinen Marker |
| `Strg + F3` | Karte auf Spielerposition sperren (Lock-On) | überall | Als „WIP" eingestuft; funktioniert, gilt als überarbeitungsbedürftig |
| `Strg + F2` | Karte auf Spielerposition zentrieren | überall | Gleiche Einstufung wie Lock-On; verhält sich aktuell identisch, ist aber bewusst eine eigene Aktion |

**Feeds-Modus (Tastatur):**
- `Rechts-Strg + Pfeiltasten` schwenken die ausgewählte Kamera (standardmäßig 5° pro Schritt, ein Schritt alle 100 ms beim Halten). Bei gesperrter Kamera wirkungslos. Wird wie die On-Screen-Buttons an andere Spieler synchronisiert.
- `Bild-ab` / `Bild-auf` zoomen die Kamera einen Schritt pro Tastendruck (keine Wiederholung beim Halten — wie auf der Karte). Funktioniert in Hand-, Mini- und Big-Modus, auch bei aktivem Maus-Cursor.

**Nicht in der Kategorie „SkyMap-X", aber relevant:**
- `M` (Spiel-„GadgetMap"-Taste) öffnet den PAPERMap-Modus, wenn die Papierkarte erlaubt ist (`m_bIsTabNormalPaperMapAllowOnPrefab`). Sonst verstaut es das Tablet, nimmt die eigene physische Karte in die Hand und öffnet sie — nur wenn eine Karte im Inventar ist. Erneut `M` schließt sie.
- `Esc` („MenuBackKeybind") verlässt im Big-Modus den Cursor-Modus vollständig (schließt Big-Modus); sonst deaktiviert es nur den Cursor.

> **Update-Hinweis (Sept 2026):** Die internen Action-Namen der SkyMap-X-Tastenbelegung wurden umbenannt (Tippfehler `Devive` → `Device`, `Curser` → `Cursor`). Reforger speichert eigene Belegungen unter dem Action-Namen, daher werden **angepasste SkyMap-X-Tasten einmalig auf Standard zurückgesetzt** — unter *Einstellungen → Tastenbelegung → SkyMap-X* neu belegen. Die Standardtasten bleiben gleich.

## SpeedUI

SpeedUI hat **keine Tastenbelegung**. Das HUD wird über *Einstellungen → Speed UI* ein-/ausgeblendet. Siehe [SpeedUI](SpeedUI-DE).

## SIDC-Framework — Kategorie „SIDC"

Aktiv auf der **geöffneten Karte** (`MapContext`) und in den SIDC-Untermenüs.

| Taste (Standard) | Aktion | Kontext(e) |
|---|---|---|
| `Strg + T` (`KC_LCONTROL` + `KC_T`) | Quick-Marker-Menü öffnen (`SIDC_Add_Marker_UI`) | MapContext, Debug-Marker-Menü |
| `Strg + D` (`KC_LCONTROL` + `KC_D`) | Linien-Zeichnen-Modus umschalten (`SIDC_Framework_Drawing`) | MapContext, Zeichnen-Menü |
| `Linke Maustaste` (`mouse:button0`) | Linien-Punkt setzen (`SIDC_Framework_Drawing_Draw`) — 2 Punkte = Segment, mehr = Chain | Zeichnen-Menü |
| `Shift` (`KC_LSHIFT`) | Bridge / Chain-Marker (`SIDC_Bridge_Marker`) | MapContext, Zeichnen- & Debug-Menü |
| `I` (`KC_I`) | Marker unter Cursor inspizieren (`SIDC_Inspect_Marker`) | MapContext, Inspektions-Menü |
| `Strg + S` (`KC_LCONTROL` + `KC_S`) | Marker-Satz speichern (`SIDC_Framework_Save_Marker`) | MapContext, Speichern-Menü — server-gesteuert |
| `Strg + L` (`KC_LCONTROL` + `KC_L`) | Marker-Satz laden (`SIDC_Framework_Load_Marker`) | MapContext, Laden-Menü — server-gesteuert |
| `Strg + Z` — gebunden als `KC_LCONTROL` + `KC_Y` * | Rückgängig (`SIDC_Framework_Undo`) | MapContext, Zeichnen-Menü |
| `Strg + Y` — gebunden als `KC_LCONTROL` + `KC_Z` * | Wiederholen / Redo (`SIDC_Framework_Redo`) | MapContext, Zeichnen-Menü |
| `X` (`KC_X`) | Zwischenablage kopieren (`SIDC_Framework_X`) | MapContext, Debug-Menü |
| `C` (`KC_C`) | Zwischenablage einfügen (`SIDC_Framework_C`) | MapContext, Debug-Menü |
| `V` (`KC_V`) | Zwischenablage-Aktion (`SIDC_Framework_V`) | MapContext, Debug-Menü |
| `Shift + T` (`KC_LSHIFT` + `KC_T`) | Debug: Spieler-Seite wechseln (`SIDC_Debug_Change_Side_Player`) | MapContext |

\* **QWERTZ-Hinweis:** `KC_*`-Konstanten zeigen auf physische **US-QWERTY**-Positionen. Auf einer deutschen Tastatur sind Y und Z vertauscht: Scancode `KC_Y` ist die „Z"-Taste, `KC_Z` die „Y"-Taste. Undo bindet `KC_Y`, Redo bindet `KC_Z` — bewusst, damit sie auf der deutschen „Z"- und „Y"-Taste liegen (Zielgruppe des Projekts), nicht auf den US-QWERTY-Scancode-Positionen.

### SIDC-Menükontexte (Priorität 66, `MenuBack`/`MenuBackKeybind`/`MenuBackHold` = Menü verlassen)

`SIDC_FrameworkDebugMarkerMenu`, `SIDC_Framework_Inspection_Menu`, `SIDC_Framework_LoadMarker_Menu`, `SIDC_Framework_SaveMarker_Menu`, `SIDC_Framework_Drawing_Menu`.

## Throw Back Grenade — Kategorie „TBG"

| Taste (Standard) | Aktion | Kontext | Anmerkung |
|---|---|---|---|
| `Strg + X` (`KC_LCONTROL` + `KC_X`) | Getragene Granate werfen (`TBG_Throw`, „Throw Granade") | `TBG_Action` (Priorität 100) | Die normale Granaten-Wurftaste wirft sie ebenfalls |

Eine Granate aufheben ist eine **Welt-Aktion** („Pick Up and Throw Grenade"), keine Taste — normale Interaktionstaste nutzen. Siehe [Throw Back Grenade](Throw-Back-Grenade-DE).
