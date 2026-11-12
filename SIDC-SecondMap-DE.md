# SIDC-SecondMap (SIDC-DLC) — Deutsch

> 🇩🇪 Deutsch · 🇬🇧 [English version](SIDC-SecondMap)

> Quelle: `C:\Users\Sky\Documents\GitHub\SIDC-SecondMap` · Präfix `SIDC_SecondMap_` · Enfusion / Enforce Script. Verifiziert gegen `Scripts/Game/SIDC_SecondMap/*.c`, `Configs/System/chimeraInputCommon.conf`, `Configs/Map/SIDC_SecondMap_Test.conf`, `UI/Layouts/SecondMap/*.layout`. **Status: in Arbeit / Prototyp**, noch nicht veröffentlicht. Noch kein eigenes Repo — läuft als eigenes Addon (`addon.gproj`, ID `SIDCSecondMap`) neben der SIDC-Framework-Familie.

## 1. Kurzbeschreibung

SIDC-SecondMap fügt **eine oder mehrere zusätzliche, dauerhaft offene Kartenansichten** hinzu, die gleichzeitig mit der normalen (Vanilla-)Karte angezeigt werden können — z.B. eine kleine Übersichtskarte, die nie schließt, neben der Vollbild-Karte, die man mit `M` öffnet. Es gibt zwei verschiedene Umsetzungen einer solchen Ansicht:

- **`SIDC_SecondMapNativeView`** — nutzt den nativen Kartenrenderer der Engine mit (vollem Vanilla-Look: echte Gebäude-Grundrisse, Wald, Höhenlinien aus der `.topo`). Sieht identisch zur Vanilla-Karte aus, hat dafür eine harte Einschränkung (siehe §7).
- **`SIDC_SecondMapView`** — eine eigenständige, rein auf UI-Widgets basierende Ansicht (`ImageWidget` + `CanvasWidget`), mit eigenem Renderer für Straßen, Höhenlinien, Gebäude, Bäume, Stromleitungen und Orts-/Landmarken-Beschriftungen. Komplett unabhängig vom internen Zustand der Vanilla-Karte, beliebig viele Instanzen gleichzeitig möglich.

Beide sind `GenericEntity`-Prefabs, die direkt in die Welt platziert werden (Kategorie `SIDC/SecondMap` im Entity-Browser), und beide hängen an einem gemeinsamen **Fokus-/Tasten-Hub**, `SIDC_SecondMap_ViewManager`, damit die Tastenbelegung für beide Umsetzungen gleich funktioniert.

## 2. Bedienung (Spieler)

- Die normale Karte öffnet/schließt weiterhin wie gewohnt mit **`M`**.
- **`,` / `.`** — Fokus zwischen dem Vanilla-Karten-Slot ("BASE") und jeder platzierten Zusatz-Ansicht wechseln (in Registrierungsreihenfolge).
- **`Strg+N`** — die *gerade fokussierte* Zusatz-Ansicht auf-/zuklappen, **mit Vanilla-Map-Input** (`MapContext`). Wirkt sich nicht aus, während BASE fokussiert ist (dafür `M` benutzen).
- **`Strg+B`** — dasselbe, aber **passiv**: die Ansicht öffnet ohne `MapContext` (kein Spieler-Input), z.B. als reine Anzeige.
- **Vanilla-Map-Steuerung** (fokussierte Ansicht mit Input): rechte Maustaste halten = verschieben, WASD = verschieben, Mausrad / `MapZoomIn/Out` = zoomen, Rechtsklick = Radialmenü, Linksklick/Ziehen = Marker (siehe §8). Die alten Pfeil-/Bild-auf/-ab-Aktionen sind nur noch Legacy.

"Fokus" bestimmt nur, welche Ansicht diese Tasten bekommt — hat nichts damit zu tun, welche Ansichten offen sind. Beliebig viele Zusatz-Ansichten dürfen gleichzeitig offen sein, immer nur eine (oder BASE) ist fokussiert.

## 3. Tastenbelegung

Kategorie **SIDC_SecondMap_Global** (`Configs/System/chimeraInputCommon.conf`, Priorität 62).

| Aktion | Standard | Anmerkung |
|--------|----------|-----------|
| `SIDC_SecondMap_ToggleView` | `Strg + N` | Fokussierte Zusatz-Ansicht auf-/zuklappen |
| `SIDC_SecondMap_CycleNext` | `.` | Nächste Ansicht fokussieren (BASE → Ansicht 1 → Ansicht 2 → … → BASE) |
| `SIDC_SecondMap_CyclePrevious` | `,` | Vorherige Ansicht fokussieren |
| `SIDC_SecondMap_ToggleViewPassive` | `Strg + B` | Fokussierte Ansicht ohne `MapContext` auf-/zuklappen (passiv) |
| `SIDC_SecondMap_DebugSwitchView` | `Strg + J` | Session-Debug-Menü öffnen (siehe §9) |
| `SIDC_SecondMap_ToggleCoControl` | `Strg + F5` | Fokussierte Session für weitere Controller freigeben/sperren (siehe §9). **Kein** Dev-Keybind - immer aktiv (eigener Context `SIDC_SecondMap_Core`) |
| `SIDC_SecondMap_PanUp/Down/Left/Right`, `ZoomIn/Out` | Pfeile / Bild auf / Bild ab | Legacy, nicht mehr nötig (es gelten die Vanilla-`MapContext`-Aktionen) |

**Dev-Keybinds:** alle Tasten oben außer `Strg + F5` sind *Entwicklungshilfen* (später läuft alles per Script). Sie werden gemeinsam über die Checkbox `ActivateDevKeybinds` (`m_bActivateDevKeybinds`, Kategorie „SIDC - Keybinds“) in `Configs/System/SIDC_SecondMap_DebugMode.conf` abgeschaltet - Default **aus**, fehlt die `.conf`, ist es ebenfalls aus. Änderungen wirken erst nach Neustart / Workbench-Play, nicht live. Die Maus-Interaktion der Karte selbst (Verschieben, Zoom, Kontextmenü, Marker) ist davon nicht betroffen.

Der Input-Context wird nur aktiviert, solange mindestens eine Zusatz-Ansicht in der Welt registriert ist, und durch einen wiederholenden Timer am Leben gehalten (`ActivateContext` läuft nach ~5 s selbst ab, wird alle 500 ms erneuert).

## 4. Entitäten & Attribute

| Entität | Attribute | Zweck |
|---------|-----------|-------|
| `SIDC_SecondMapNativeViewClass` | `m_sLayout` (Layout mit `MapWidget`), `m_sMapConfig` (`SCR_MapConfig`, nur genutzt falls die Vanilla-Karte noch nie offen war), `m_fInitialZoomPPU` | Ansicht im Vanilla-Look, ein nativer Renderer für die ganze Engine |
| `SIDC_SecondMapViewClass` | `m_sImageOverride` (Ersatz-Satellitenbild), `m_sLayout` (Layout mit `MapImage`/`Overlay`-Widgets), `m_fInitialZoom`, `m_sMapConfig` (`SCR_MapConfig`, z.B. `MapFullscreen.conf`), `m_iForceTreeIndividualVisibility` (Default `100`; erzwingt einzelne Baum-Punkte unabhängig vom Wert der Map-Config, `-1` = Config-Wert unverändert übernehmen) | Eigenständige, selbst gerenderte Ansicht, beliebig oft platzierbar |

`m_sDisplayName` (auf der gemeinsamen Basis `SIDC_SecondMap_ViewBase`) ist der Name, der in den Fokus-Wechsel-Log-Zeilen erscheint. Weitere Basis-Attribute: `m_bShowMarkers`, `m_bShowChannelInfo`, `m_sPhysicalChannel` (siehe §8).

## 5. Architektur (kurz)

```
SIDC_SecondMap_ViewManager (Singleton)
├── verwaltet den Fokus-Index (0 = BASE/Vanilla, 1..N = registrierte Ansichten, Registrierungsreihenfolge)
├── registriert/entfernt die 6 Input-Actions oben (Strg+N, ,/. , Pfeile, Bild-auf/-ab)
└── leitet Tasten nur an GetFocusedView() weiter

SIDC_SecondMap_ViewBase (GenericEntity)          — gemeinsame Registrierung + Anzeigename
├── SIDC_SecondMapNativeView                     — steuert den nativen SCR_MapEntity-Renderer direkt an
└── SIDC_SecondMapView                           — eigenständiger, widget-basierter Renderer
      ├── SIDC_SecondMap_TopoData  (statisch, pro Welt)  — parst die .topo-Datei der Karte (Straßen mit Typ, Gebäude-Grundrisse, Baum-Punktwolke)
      ├── SIDC_SecondMap_WorldScan (statisch, pro Welt)  — Ersatzquelle: scannt Building/PowerlineEntity aus der laufenden Welt (falls .topo-Daten fehlen). Fuer Stromleitungen gibt es nur die eigene Position jeder PowerlineEntity (keine echte Anschluss-Topologie) - das Leitungsnetz wird per gierigem globalem Matching rekonstruiert (kuerzeste Mast-Paare zuerst, hoechstens 2 Verbindungen pro Mast; Kreuzungsmaste mit 3 echten Verbindungen verlieren dadurch eine Linie - optisch guenstiger als eine falsche "Rueckweg"-Linie)
      ├── SIDC_SecondMap_Contours  (statisch, pro Welt)  — berechnet Höhenlinien aus der Geländehöhe per Marching Squares, gekachelt und über mehrere Frames verteilt
      └── SIDC_SecondMap_MapStyle  (pro Ansichts-Instanz) — liest eine Vanilla-SCR_MapConfig (Layer-Zoomgrenzen, Straßen-/Gebäude-/Baum-/Raster-Stil, Descriptor-Sichtbarkeit), damit der eigene Renderer wie die normale Karte aussieht
```

`SIDC_SecondMap_TopoData`, `_WorldScan` und `_Contours` sind alle **statisch und von jeder offenen `SIDC_SecondMapView` gemeinsam genutzt** — einmal pro Welt geparst/gescannt, nicht einmal pro Ansicht.

### Wichtige Dateien

| Datei | Zweck |
|-------|-------|
| `SIDC_SecondMap_ViewManager.c` | Fokus-Verwaltung + die 6 Input-Actions, von allen Ansichtstypen geteilt |
| `SIDC_SecondMap_ViewBase.c` | Gemeinsame Basis-Entität: Anzeigename, An-/Abmeldung beim Manager |
| `SIDC_SecondMapNativeView.c` | Vanilla-Renderer-Ansicht: Pan/Zoom gegen `SCR_MapEntity`, blendet sich aus solange die echte Karte offen ist und stellt danach ihren eigenen Stand wieder her |
| `SIDC_SecondMapView.c` | Widget-basierte Ansicht: Bild + Overlay-Zeichnung, Straßen-/Gebäude-/Baum-/Landmarken-/Label-Rendering (~1300 Zeilen) |
| `SIDC_SecondMap_TopoData.c` | Binärer `.topo`-Chunk-Parser (`ROAD`-, `AREA`-, `BULD`-Chunks) |
| `SIDC_SecondMap_WorldScan.c` | Live-Welt-Ersatzscan für Gebäude/Stromleitungen, über mehrere Frames gekachelt |
| `SIDC_SecondMap_Contours.c` | Höhenlinien-Generator (Marching Squares) aus `BaseWorld.GetSurfaceY`, über mehrere Frames gekachelt |
| `SIDC_SecondMap_MapStyle.c` | Liest eine Vanilla-`SCR_MapConfig` (Layer, Straßen-/Prop-Stil, Descriptor-Sichtbarkeit) für den eigenen Renderer |

### Namenskonventionen

`SIDC_SecondMap_`-Klassen/-Dateien (Entitäten ohne den letzten Unterstrich: `SIDC_SecondMapView`, `SIDC_SecondMapNativeView`) · Member: `m_a` Array, `m_s` String, `m_f` Float, `m_i` Int, `m_b` Bool · `protected` für internen Zustand/Hilfsfunktionen, nur der Basisklassen-Vertrag (`IsOpen`/`ToggleOpen`/`ZoomStep`/`GetDisplayName`) und die öffentliche API des Managers sind nach außen sichtbar.

## 6. Bekanntes Verhalten / Einschränkungen

- **`SIDC_SecondMapNativeView` kann nicht gleichzeitig mit der Vanilla-Karte angezeigt werden.** Der native Kartenrenderer der Engine (`SCR_MapEntity`/`MapWidget`) ist global — eine zweite Ansicht, die ihn mitbenutzt, würde mit der Vanilla-Karte um Pan/Zoom/sichtbaren Layer konkurrieren. Per Test verifiziert (2026-09-26): eine zweite `SCR_MapEntity`-Instanz verschiebt/leert die normale Karte. Die hier gebaute Lösung: die native Ansicht merkt sich ihren eigenen Pan/Zoom, blendet sich aus, sobald die Vanilla-Karte öffnet (`SCR_MapEntity.GetOnMapInit`), gibt der Vanilla-Karte beim Öffnen ihren eigenen Pan/Zoom zurück (`GetOnMapOpen`) und kommt nach deren Schließen mit ihrem eigenen Stand wieder (`GetOnMapClose`).
- **`SIDC_SecondMapView` existiert genau als Workaround für diese Einschränkung** — sie fasst den nativen Renderer nie an, daher können beliebig viele Instanzen gleichzeitig mit der Vanilla-Karte offen sein. Der Preis: ein komplett selbst gebauter Renderer, der Straßen-/Gebäude-/Baum-/Label-Zeichnung und -Stil aus der Map-Config selbst nachbilden muss.
- Die `.topo`-Datei enthält keine lesbaren Höhenlinien-Daten — Höhenlinien werden immer zur Laufzeit aus der Geländehöhe berechnet (`SIDC_SecondMap_Contours`), nie aus der Datei gelesen.
- Landmarken-Symbole decken nur eine kuratierte Positivliste von Descriptor-Typen ab (`IsLandmarkType`) — Bäume, Büsche, einzelne Felsen, Zäune usw. sind bewusst ausgenommen (die würden bewaldetes Gelände komplett zudecken).
- Kann das Satellitenbild einer Karte nicht automatisch aus den Prefab-Daten der Map-Entity gelesen werden, muss `m_sImageOverride` manuell gesetzt werden (dabei wird eine Warnung geloggt).
- Nur eine `SIDC_SecondMapNativeView` pro Level ist sinnvoll (sie steuert den einen globalen nativen Renderer); beliebig viele `SIDC_SecondMapView`-Instanzen können koexistieren.
- Stromleitungen sind eine Näherung, keine echte Topologie: die Engine liefert nur die Position jeder `PowerlineEntity`, nicht welche Maste sie tatsächlich verbindet. Ein Mast mit 3 echten Verbindungen (Kreuzung) verliert dadurch sichtbar eine Linie, da jeder Mast auf 2 begrenzt ist.
- Einzelne Baum-Punkte werden über `m_iForceTreeIndividualVisibility` (Default `100`) erzwungen, weil die Vanilla-`MapFullscreen.conf` diesen Sub-Layer auf 0 (aus) stehen hat - Vanilla zeigt Wald nur als gefüllte Fläche, nie als Einzelpunkte.
- `SIDC_SecondMapView` zeigt jetzt zusätzlich: Gitter an/aus + eine Maßstabs-Legende (beides aus `SCR_MapConfig.m_bEnableGrid`/`m_bEnableLegendScale`), sowie alle Kartenmarker rein lesend aus `SCR_MapMarkerManagerComponent`. Statische Marker nutzen dafür das echte Marker-Layout + `SCR_MapMarkerWidgetComponent.InitClientSettings` (dieselbe Logik wie die Vanilla-Karte), sehen also identisch aus und funktionieren mit jedem modeigenen Marker-Typ - nur die Bildschirmposition berechnet diese Ansicht selbst. Marker setzen/bearbeiten und Zeichnen kamen später dazu — siehe §8. Lineal, Uhr und das Werkzeug-Menü sind weiterhin nicht umgesetzt.

## 7. Test-Setup in diesem Repo

`World/2 MapEntitys Test.ent` + `Configs/Map/SIDC_SecondMap_Test.conf` — ein Test-Level mit zwei Map-Entitäten, verwendet um die oben beschriebene "nativer Renderer ist global"-Einschränkung zu verifizieren. `UI/Layouts/SecondMap/SIDC_SecondMap_TestLayout.layout` und die beiden Produktions-Layouts (`SIDC_SecondMapView.layout` für das `MapWidget` der nativen Ansicht, `SIDC_SecondMapImageView.layout` für `MapImage`/`Overlay` der eigenen Ansicht) sind die Layout-Verträge, die jeder Ansichtstyp erwartet (siehe §4).

## 8. SIDC-Framework-Anbindung (Marker, Radialmenü, API)

Beide Ansichten hängen von **SIDC-Framework** ab und zeigen dessen Marker mit einem eigenen Layer (`SIDC_SecondMap_MarkerLayer`, liest `SCR_MapMarkerManagerComponent` inkl. deaktivierter Marker, Culling am Rand, Abgleich ≤ 0,1 s beim Zeichnen / sonst 0,5 s).

- **Marker:** SIDC-Marker (Layouts, Phase Lines, Zeichnungen), statische Vanilla-Marker (Custom/Military: anzeigen, verschieben, löschen, bearbeiten, Hover zeigt Typ-Symbole) und dynamische Marker (Squad Leader/Member; jeder weitere Typ der Marker-Config bekommt sein Layout, Position jeden Frame, Text/Symbol-Updates nur für Squad Leader/Member).
- **Bedienung (Ansicht mit Input):** Rechtsklick = Radialmenü mit allen Framework-Einträgen + Kategorie „Marker" (Custom/Military-Dialoge, eigene `MenuBase`-Menüs in `SIDC_SecondMap_VanillaMarkerMenus`, Presets in `Configs/System/chimeraMenus.conf`) + „Marker löschen"; Linksklick auf Marker = bearbeiten, Linksziehen = verschieben, `MapMarkerDelete` = löschen, `I` = Inspect, Hover = Marker-Info, Shift+Klick-Kette = Zeichnen, alle Framework-Keybinds gehen in der fokussierten Ansicht.
- **Physischer Channel pro Ansicht:** Script (`SetPhysicalChannel` / `OpenWithChannel`) > Attribut `m_sPhysicalChannel` > Default-Eintrag der `SIDC_PhysicalChannelConfig`. Nur Marker dieses Channels sind sichtbar, neue Marker/Zeichnungen wählen ihn vor. Framework-Seite: `SIDC_MapHost` (`Map/SIDC_MapHost.c`, externe Cursor-/Channel-Quelle über `SIDC_MapHost.SetExternal`) und der Parameter `viewerPhysicalChannelOverride` in `SIDC_ChannelVisibilityResolver.ResolvePercent`.
- **Script-API** (nur die beiden Zusatz-Ansichten, nicht die Vanilla-Karte; kein Auto-Fokus beim Öffnen): `Open/OpenWithInput(bool)/OpenWithChannel(bool, string)/Close`, `IsReady/IsInteractive/IsMapInputEnabled`, `CenterOnWorld/GetCenterWorld/PanByPixels/ZoomTo/ZoomBy/GetZoom/ZoomStep`, `StartDrag/UpdateDrag/EndDrag`, `WorldToViewPixels/ViewPixelsToWorld/GetCursorViewPixels/GetCursorWorldPosition/GetViewSizePixels`, `GetHoveredMarkerObject/DeleteMarkerObject`, `GetPhysicalChannel/SetPhysicalChannel/IsChannelInfoEnabled`.
- **Nicht unterstützt:** Vanilla-Radialeinträge, die an der offenen Vanilla-Karte hängen (Kommandos, Transport, Recon), Hover-/Klick-Popups für dynamische Marker, Zoom-Layer-Textausblendung.
- **Status:** Vanilla-Marker-Erstellung, dynamische Marker und die neuen Menüs sind noch nicht im Spiel getestet (`chimeraMenus.conf` braucht ggf. einen Workbench-Neustart).
- Repo-README: `SIDC-SecondMap/README.md`.

## 9. Multiplayer: Sessions, Controller und Zuschauer

> Status: implementiert, noch nicht veröffentlicht. Die Component **`SIDC_SecondMap_ReplicationManager`** muss im Workbench am **GameMode** (Prefab/Entity) hinzugefügt werden - ohne sie läuft alles lokal und ohne Sync.

Mehrere Spieler können dieselbe Ansicht sehen: manche **steuern** sie (Pan/Zoom), andere **schauen passiv zu** oder **steuern mit**.

**Begriffe**

| Begriff | Bedeutung |
|---------|-----------|
| Session | Jedes Mal, wenn ein Spieler eine Ansicht *mit Map-Input* öffnet (`Strg+N`), entsteht eine **neue Session** mit eigener ID (Server-Zähler 1, 2, 3 …), unabhängig von anderen Spielern. Eine Session endet, wenn ihr letzter Controller geht. |
| Controller | Steuert die Session. Beliebig viele pro Session. Der Ersteller ist **Owner** und erster Controller. |
| Viewer | Schaut passiv zu (kein Map-Input), folgt Pan/Zoom der Controller. |
| Mit-Steuern („frei“) | Controller haben die Session für weitere Controller freigegeben (`Strg+F5`). Der erste Controller ist immer frei; weitere dürfen nur beitreten, solange freigegeben ist. |
| `isLiveView` | `true`, solange mehr als ein Teilnehmer (Controller + Viewer) da ist. Nur dann wird Pan/Zoom gesendet. |

**Overlay:** `SIDC_FullscreenInfoChannels.layout` zeigt `ViewID` (Session-ID dieser Ansicht, `?` bis der Server sie repliziert hat) und `ViewControler` (Name(n) der Controller, mit Komma getrennt).

**Debug-Menü** (`Strg+J`, `SIDC_SecondMap_DebugSwitchView.layout`): Liste aller laufenden Sessions als `Name | ID n | Controller | Owner [| frei]`.

| Button | Wirkung |
|--------|---------|
| `btn_checkView` | Gewählte Session passiv zuschauen (öffnet lokal die Ansicht mit demselben Schlüssel, folgt den Controllern) |
| `btn_checkViewAsController` | Als weiterer Controller beitreten - nur wenn die Session freigegeben ist (`Strg+F5`), sonst bleibt das Menü offen und der Grund steht im Log |
| `btn_back`, `btn_close`, `Esc` | Menü schließen |

**Sync-Regeln**
- Übertragen wird die Mitte der Ansicht (Welt x/z) + **sichtbare Breite in Metern** (nicht Pixel pro Meter), damit verschiedene Auflösungen denselben Ausschnitt zeigen, sowie die **Helligkeit** des Host-Geräts (siehe §10).
- Nur bei `isLiveView`, nur bei Änderung, etwa 10-mal pro Sekunde. Controller → Server → alle anderen Teilnehmer.
- Gleichzeitiges Verschieben: der Server sperrt die Session 400 ms lang für den Controller, der gerade etwas ändert, und verwirft in der Zeit Stände anderer Controller (der blockierte Controller wird vom Stand des Sperrhalters überschrieben).
- Ein Empfänger schickt den übernommenen Stand nie zurück (kein Echo). Ein neuer Mit-Controller bekommt den aktuellen Stand der anderen, statt seinen eigenen zu senden.
- Disconnect: der Spieler verlässt alle Sessions; eine Session ohne Controller wird entfernt.

**Manuelle Schritte im Workbench:** Component am GameMode hinzufügen; Button `btn_checkViewAsController` in `SIDC_SecondMap_DebugSwitchView.layout` anlegen; Strings `SIDC-UI-btn_back`, `SIDC-UI-btn_close`, `SIDC-UI-btn_checkViewAsController` in die String-Tabelle eintragen.

**Dateien:** `SIDC_SecondMap_ReplicationManager.c` (GameMode-Component + modded `SCR_PlayerController` für alle Client→Server-RPCs), `SIDC_SecondMap_ViewManager.c` (lokaler Sync-Takt, Beitritts-/Zuschau-API), `SIDC_SecondMap_ViewBase.c` (Session-ID, Rolle, Sync-Zustand), `SIDC_SecondMap_DebugSwitchViewMenu.c` (Debug-Menü).

## 10. Welt-Anzeigen: Tablet-Zuschauen und Monitore

> Status: implementiert, mit zwei Clients im Multiplayer getestet. Die Component **`SIDC_SecondMap_MonitorComponent`** (`SIDC_SecondMap_Monitor.c`) zeigt die SecondMap auf jeder Entity, deren Material `$rendertarget` nutzt.

Zwei Betriebsarten (Attribut `m_bFollowHolder`):

| Modus | Wo | Verhalten |
|-------|----|-----------|
| Tablet-Zuschauen (`m_bFollowHolder = 1`) | Am SkyMap-X-Tablet-Prefab (`SMX_Tablet_Base.et`) | Der Bildschirm eines Tablets, das ein **anderer** Spieler trägt, zeigt dessen Karte, solange du im Radius und in derselben Fraktion bist und der Träger eine aktive Karte hat. Das eigene Tablet des Trägers bleibt unberührt. Rein lokal, die Component repliziert nichts. |
| Monitor (`m_bFollowHolder = 0`) | Welt-Prop, z. B. `OBS_TV_01.et` | Ein Spieler mit Tablet koppelt/trennt den Monitor per Interaktion `SIDC_SecondMap_MonitorCoupleAction`. Der Server speichert die Session-ID (repliziert), jeder Client in Reichweite rendert lokal. Keine Fraktionsgrenze. |

Weitere Attribute: `m_iPriority` (1-5; sind mehr Anzeigen als erlaubt in Reichweite, gewinnt die höhere Priorität, bei Gleichstand die nähere - z. B. großer Präsentations-Monitor 5, Tablet 1), `m_iRenderWidth`/`m_iRenderHeight` (Render-Target-Größe bei 100 % Qualität, zum Seitenverhältnis des Bildschirms passend), `m_sLayout`, `m_sViewPrefab`.

**Client-Einstellungen** (Framework-Einstellungsmenü, lokal in `$profile:SIDC_Framework/Player/Settings/secondmap.json`, nie repliziert):

| Einstellung | Standard | Bedeutung |
|-------------|----------|-----------|
| Automatik-Modus | an | Nur Anzeigen mit Priorität 1-3 folgen dem Automatik-Modus; höhere (Präsentations-Monitore) laufen immer |
| Max. Anzeigen | 5 (1-25) | Höchstzahl gleichzeitig gerenderter Anzeigen |
| Reichweite | 10 m (5/10/15/20/25) | Weiter entfernte Anzeigen werden nicht gerendert |
| Render-Qualität | 75 % (5-100) | Skaliert die Render-Target-Größe |
| Update-Rate | 15 Hz (5-60) | Unter 60 Hz wird das Render-Target pro Update nur für einen Frame sichtbar geschaltet |
| Nur im Blickfeld | an | Anzeigen hinter dir werden nicht gerendert |
| Marker anzeigen | an | Kartenmarker auf den Anzeigen zeichnen |

### Helligkeit folgt dem Tablet

Die Helligkeit, die du am SkyMap-X-Tablet einstellst (Keybinds, Settings-Slider), wird an alle Anzeigen übertragen, die deine Karte zeigen. Der Bildschirm leuchtet dadurch nachts nicht mehr.

Datenweg:

1. `SMX_MainComponentX.SetBrightnessAndOpacity` rechnet die Overlay-Deckkraft des Tablets in eine Helligkeit um (`1 - Deckkraft`, 1 = volle Helligkeit) und ruft `SMX_MapProvider.SetBrightness` auf (auch nach jedem erfolgreichen `Open()`).
2. Die Bridge (`SMX_SecondMapProvider.SetBrightness`) gibt sie über `SIDC_SecondMap_ViewBase.SetSyncBrightness` an alle ihre Ansichten weiter.
3. Sie läuft im bestehenden View-State-Sync als **vierter Wert** neben Mitte x/z und sichtbarer Breite (`GetSyncState` / `ApplySyncState`, `RpcAsk_SIDC_ViewState` / `RpcDo_ViewState`). Neu gesendet wird nur bei einer Änderung über 0,005.
4. `SIDC_SecondMap_MonitorComponent.ApplyBrightness` setzt die Opacity im Render-Target-Layout: `Content.SetOpacity(brightness)` und `Dim0.SetOpacity(1 - brightness)`.

Anforderungen ans Layout (`SIDC_SecondMap_MonitorRT.layout`, innerhalb von `RTTexture0`): ein Frame **`Content`** (darin entsteht die Karte) und darüber (höhere Z-Order) ein schwarzes, vollflächiges Image **`Dim0`** mit Start-Opacity 0. Beide Namen sucht das Script. Ohne sie funktioniert die Anzeige weiter, nur ohne Dimmung. Das übrig gebliebene Widget `Dim` im Layout nutzt das Script nicht.

Erkenntnisse aus dem Test:
- Ein halbtransparentes schwarzes Overlay allein dunkelte das Render-Target nicht ab; die Kombination „Karte blendet aus, Schwarz blendet ein" funktioniert.
- Straßen, Gewässer, Gebäude und Bäume sind Draw-Commands des `Overlay`-Canvas innerhalb von `Content` und werden von der `Content`-Opacity mit gedimmt.
- Die Helligkeit wird nur gesendet, solange die Session live ist (jemand schaut zu). Neue Zuschauer bekommen den letzten Stand vom Server.
- **Marker auf den Anzeigen:** Auf Tablet-Zuschauen-Displays und Monitoren werden nur **SIDC-Marker** gezeigt. **BFT-Marker** (SMX-Tracker: Gerät, SMT, UTD) werden dort **nicht** gezeigt. Der Server streamt BFT-Tracker nur an Spieler mit registriertem, aktivem SMX-Tablet (`BFT_ShouldShow`, „observer-has-no-registered-tablet“); ein Zuschauer ohne Tablet bekommt sie nie, und die SecondMap kann sie nicht zeichnen. Bekannte Einschränkung; eine mögliche Lösung (Zuschauer wird für die BFT-Sichtbarkeit wie der Träger behandelt) ist noch nicht umgesetzt. Das Attribut `m_sPhysicalChannel` der Component legt den physischen Channel fest, mit dem SIDC-Marker gefiltert werden (leer = Channel des Zuschauers).

**Debug:** Der Helligkeits-Pfad schreibt `[BRIGHT] ...`-Zeilen (Tablet, Bridge, Senden, Server, Empfang, Monitor) per `Print`.

**Dateien:** `SIDC_SecondMap_Monitor.c`, `SIDC_SecondMap_Settings.c`, `SIDC_SecondMap_SettingsMenu.c`, `UI/Layouts/SecondMap/SIDC_SecondMap_MonitorRT.layout`, `Prefabs/Props/Military/Camps/OBS_TV_01.et`, `Prefabs/SMX/Tablet/Base/SMX_Tablet_Base.et`.
