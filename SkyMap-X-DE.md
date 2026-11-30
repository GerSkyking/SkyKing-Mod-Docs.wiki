# SkyMap-X (SMX) — Deutsch

> 🇩🇪 Deutsch · 🇬🇧 [English version](SkyMap-X)

> Quelle: `SkyMap-X-DEV` · Projekt-ID `SkyMapX` (GUID `6718FE4BBDA71C7C`) · erscheint im Workshop als **SkyMap-X**.
> Verifiziert gegen `Scripts/Game/Components/SMX_MainComponentX.c`, `Scripts/Game/UserAction/*.c`, `Configs/System/keyBindingMenu.conf`, `Configs/System/chimeraInputCommon.conf` (Stand: 2026‑08).
> Siehe auch: [Abläufe (Schritt für Schritt)](SkyMap-X-Workflows-DE) · [Kamera-Funktionen](SMX-Camera-Functions-DE) · [SecondMap-Bridge](SMX-SecondMap-Bridge-DE) · [SMX-API](SMX-API-DE) · [Chat-API](SMX-Chat-API-DE) · [Bildschirm-Spiegelung & Tablet-ID](SMX-Screen-Mirror-DE)

## 1. Kurzbeschreibung

SkyMap-X ist ein **Tablet-/Armbanduhr-Gadget** für Arma Reforger. Das Tablet hat vier Inhalts-Modi:

| Modus | Taste | Zweck |
|-------|-------|-------|
| **GPS** | `Strg+1` | Taktische Karte: eigene Position, Peilrichtung, MGRS-Gitter, Zoom/Pan, Marker anderer sichtbarer Geräte (BFT). Lock-On folgt automatisch der Spielerposition oder freies Verschieben. |
| **Chat** | `Strg+2` | Nachrichtenaustausch über konfigurierbare Kanäle (siehe [Client-Einstellungen](Client-Settings-Guide-DE)); jeder Chat läuft zwischen genau zwei Tablets und übersteht Server-Neustarts (feste Tablet-ID); Nachrichten an ein ausgeschaltetes Tablet werden beim Einschalten zugestellt. Andere Mods können ihn über die [Chat-API](SMX-Chat-API-DE) auslesen. |
| **Settings** | `Strg+3` | Geräte-ID/-Info, Kommunikationskanäle, Zoom- und Helligkeits-Voreinstellung. |
| **Feeds** | `Strg+4` | Live-Bild von Kamera-Geräten (Body-Cams, UGL-Cams, CCTV, Tracker) mit eigenem Pan/Zoom/Helligkeit/Lock. |

Zwei interne Zustände zusätzlich: **OFF** (Tablet aus) und **ON** (an, aber kein Modus gewählt — kurzer Übergang).

### Anzeige-Varianten (wie/wo das Tablet erscheint)

| Variante | Umschalten | Beschreibung |
|----------|-----------|--------------|
| **Hand (HANDtab)** | `Strg+F5` oder Herausnehmen aus dem Inventar | Tablet physisch in der Hand, mittelgroß, 3D vor dem Charakter. |
| **Big (BIGtab)** | `Shift+E` | Großer 2D-Vollbildschirm (~85 % des Bildschirms). Maus-Cursor automatisch aktiv. Serverseitig abschaltbar. |
| **Mini (MINITab)** | `Shift+Q` | Kleine Ecken-Anzeige im Arma-3-CTab-Stil. Serverseitig abschaltbar. |
| **PaperMap (PAPERMap)** | Spiel-Kartentaste `M` | Normale Vollbildkarte, sofern am Prefab und serverseitig erlaubt. Darf das Tablet **nicht** als Papierkarte dienen, nutzt `M` stattdessen die eigene physische Karte: das Tablet wird verstaut, die Karte automatisch in die Hand genommen und geöffnet. Ohne Karte im Inventar passiert nichts. |
| **GameMaster (GMmode)** | automatisch | Wird erkannt, wenn der GM-Editor offen ist; eigene GM-Darstellung. |

Der Wechsel Big ↔ Mini läuft über einen kurzen Zwischenschritt (ON-Zustand + 100 ms Verzögerung). Das ist gewollt und verhindert einen Engine-internen Kartenladefehler.

### Blue Force Tracking (BFT)

SMX ist Teil eines BFT-Systems: sichtbare Geräte anderer Spieler erscheinen als Marker auf der Karte. Sichtbarkeit ist kanalbasiert — ein fremdes Gerät wird angezeigt, wenn seine **Sendekanäle** mit den **Empfangskanälen** deines Tabletts überschneiden. Neu geprüft etwa einmal pro Sekunde.

## 2. Bedienung

1. SMX-Tablet (oder K23-Armhalterung) ins Inventar / an die Weste bringen.
2. **In die Hand nehmen:** `Strg+F5`. Wenn aus, mit `Strg+F1` **einschalten** (2 s Hochfahr-Timer). Beim Hochfahren zeigt das Tablet einen Ladebildschirm („loading" → „connected") und spielt den Startup-Sound in 3D am Tablet ab, sodass ihn Spieler in der Nähe hören (Event-Name `m_sStartupSound` am Tablet-Prefab, Standard `SMX_SOUND_TAB`; Lautstärke pro Spieler in den Einstellungen).
3. Modus mit `Strg+1..4` wählen.
4. In GPS / Feeds: Zoom mit `Bild-auf` / `Bild-ab`, verschieben mit `Rechts-Strg + Pfeiltasten` (in Feeds schwenkt das die ausgewählte Kamera), Helligkeit mit `Strg+Bild-auf` / `Strg+Bild-ab`.
5. Maus-Cursor mit `Alt+Strg` in Hand-/Mini-Modus umschalten (in Big immer an). Linksklick wirkt im Cursor-Modus.
6. Größere/kleinere Ansicht mit `Shift+E` (Big) / `Shift+Q` (Mini).
7. **Settings-Modus** (`Strg+3`) öffnen für Geräte-ID, Name und Kommunikationskanäle; **Save** drücken.

> **Auto-Start / Auto-Modus:** Schritte 2–3 lassen sich pro Spieler in den Spiel-Einstellungen → „SkyMap-X" (siehe §4B) automatisieren — „Auto-Start" schaltet das Tablet beim Missionsstart von selbst ein, „Auto-Modus" öffnet danach direkt den gewählten Standard-Modus (GPS/Chat/Settings/Feeds) statt im ON-Zustand stehen zu bleiben.

### K23-Armhalterung

Die K23 wird an der Weste getragen und hat einen eigenen Kontext, unabhängig vom Tablet-Gadget. `Shift+T` klappt die K23-Halterung ein/aus. Der Server kann Mini/Big/PaperMap **getrennt** für „K23 lose getragen" vs. „K23 an Weste montiert" erlauben/sperren.

### Items / Prefabs

Jedes Item gibt es pro Fraktion: **US, USSR, FIA, CIV**. Die Fraktionsvariante legt fest, auf welchen Fraktionskanälen das Item sendet/empfängt, dazu Farbe/Name. Die Prefabs liegen unter `Prefabs/SMX`, `Prefabs/SCX` (Kameras) und `Prefabs/STX` (Tracker).

**Tablets** (`Prefabs/SMX/Tablet/<Fraktion>/`)

| Prefab | Name im Spiel | Funktion |
|--------|---------------|----------|
| `SMX_Tablet_<F>_FullVersion` | SkyMapX ATAK + Map | Volles Tablet: alle Modi (GPS, Chat, Settings, Feeds), Hand/Mini/Big. **Dient auch als Papierkarte** (`M` öffnet die Vollbildkarte am Tablet). |
| `SMX_Tablet_<F>_NoMap` / `SMX_Tablet_Base_<F>` | SkyMapX ATAK | Dasselbe volle Tablet, aber **keine** Papierkarte: `M` nutzt die eigene physische Karte (siehe §1, PaperMap). |
| `SMX_Tablet_<F>_Light_GPS` | SkyMapX Light | Reduziertes Nur-GPS-Tablet: GPS-Karte, Mini-Anzeige und Papierkarte — kein Chat/Settings/Feeds, kein Hand/Big. Im Inventar immer eingeschaltet. |

**K23 (Smartphone mit ATAK)** (`Prefabs/SMX/K23/<Fraktion>/`)

| Prefab | Funktion |
|--------|----------|
| `K23_ATAK_<F>` | Volles K23 wie das volle Tablet, ohne Papierkarte. |
| `K23_ATAK_MAP_<F>` | Volles K23, das auch als Papierkarte dient. |
| `K23_Light_ATAK_<F>` / `K23_Light_ATAK_MAP_<F>` | Light-K23: nur GPS + Mini + Hand, mit oder ohne Papierkarte. |
| `K23_Mount_<F>` | Leeres K23-Case für die Weste (`Shift+T` klappt es). Nimmt ein K23 auf. |
| `K23_Mount_K23_ATAK[_MAP][_Light]_<F>` | K23-Case mit passendem K23 schon drin. |

**Kameras (SCX)** — erscheinen im **Feeds**-Modus anderer Geräte auf den passenden Kanälen

| Prefab | Funktion |
|--------|----------|
| `SCX_CCTV_<F>` | Feste Überwachungskamera für Missionsbauer (über Zeus / World-Editor platzieren). Meldet sich selbst an; vom Tablet aus schwenkbar (±90° links/rechts, −60°…+20° hoch/runter). |
| `SCX_Cam_Helm_<F>` | Helmkamera (HeadCam), Blick vom Kopf des Trägers. Je nach Item fest oder vom Tablet aus schwenkbar (`m_bCanCamRotate`). |
| `Ponos_<F>` (Override des Vanilla-PONOS-Zubehörs) | Macht das Vanilla-PONOS zur Kopfkamera („HCS"), je nach Variante fest oder schwenkbar. |
| `SCX_Cam_40mm_UGL_<F>` (M320) / `SCX_Cam-40mm_UGL_GP_<F>` (GP-25) | **SkyEye ARC-40**: 40-mm-Kameragranate für den Unterlaufgranatwerfer. Setzt nach dem Abschuss die Fallschirmkamera aus. |
| `SCX_Cam_Parachute_<F>` | Die Kamera am Fallschirm (wird von der ARC-40 erzeugt, nicht direkt nutzen). Blickt senkrecht nach unten, schwenkbar. |

**ARC-40-Flug (Component `SMX_ParachuteMoveComponent`):** Nach dem Granaten-Timer (`TIMER` 8 s im Granaten-Prefab) sinkt die Kamera mit eigener Bewegung statt Vanilla-Physik: konstante Sinkrate plus Winddrift, die Kamera bleibt aufrecht. Einstellbar am Fallschirm-Prefab (Kategorie *SMX - Parachute*):

| Attribut | Default | Wirkung |
|----------|---------|---------|
| `m_fSinkSpeed` | 5 m/s | Sinkrate. Niedriger = längere Flugzeit / mehr Höhe. |
| `m_fWindInfluence` | 0.8 | 0 = keine Drift, 1 = driftet mit voller Windgeschwindigkeit (mehr Gleitstrecke). |
| `m_fVelocityResponse` | 2 | Wie schnell die Geschwindigkeit dem Zielwert folgt. Höher = direkter. |
| `m_fMaxTilt` | 10° | Max. Pendelwinkel, darüber wird die Kamera aufrecht gezogen. |
| `m_fCollisionDelay` | 0,5 s | Direkt nach dem Spawn keine Kollision (verhindert Sofort-Zerstörung). |
| `m_fLandHeight` / `m_fStoppedSpeed` | 0,5 m / 0,1 m/s | Gilt als gelandet unter dieser Höhe oder Geschwindigkeit (z. B. im Baum hängen geblieben). |
| `m_fDeleteDelay` | 3 s | Sekunden nach der Landung, bis das Prefab gelöscht wird. |

**Tracker (STX)** — erscheinen als BFT-Marker auf der Karte

| Prefab | Name im Spiel | Funktion |
|--------|---------------|----------|
| `SMX_STX_SMT-<F>` | Squad Mate Tracker | Trackt **den eigenen Trupp**: setzt Subkanal 1 automatisch auf die eigene Gruppe, aktiv solange im Inventar getragen. Keine Fraktionskanäle. |
| `SMX_STX_UTD-<F>` | UTD Faction Bind | **Utility Tracking Device**: platzierbar (auch an Fahrzeugen/Objekten), stapelbar. Sendet auf den Fraktionskanälen **nur solange platziert**, nicht im Inventar. |

**Intern (nicht direkt verwenden):** `SMX_BFT_MapMarker` (BFT-Kartenmarker), `SCR_PIPCameraSCX` (Kamera für Feeds), die Overrides unter `Prefabs/Override/` (Player-Controller, GameMode, Editor), `Prefabs/SMX/Tablet/Base/NurOptic/` (nur Inventar-Vorschaumodelle) und `Prefabs/Test_DEV/`.

## 3. Tastenbelegung

Vollständige Tabelle auf der Seite [Tastenbelegung](Keybinds-DE) (Kategorie **SkyMap-X** unter *Einstellungen → Tastenbelegung*).

## 4. Client-Einstellungen

Es gibt **zwei** Stellen zum Konfigurieren von SkyMap-X — beide pro Spieler, beide in `$profile:SMX_settings.bin` gespeichert:

- **A. Der Settings-Modus des Tabletts** (`Strg+3` am Tablet) — Kommunikationskanäle, Geräte-ID/-Info, Zoom, Helligkeit. Speichern über den **Save**-Button.
- **B. Das normale Spiel-Einstellungsmenü → Reiter „SkyMap-X"** (`SMX_UISettingsSubMenu`) — Verhaltens- und Darstellungsoptionen. Speichert automatisch bei jeder Änderung.

### A. Tablet-Settings-Modus (`Strg+3`)

| Option | Wirkung |
|--------|---------|
| Geräte-ID | Freitext-ID des eigenen Tabletts; für den BFT-Marker genutzt. Der Server kann sie sperren oder den Standard (Gruppenname) erzwingen. |
| Geräte-Info | Freitext-Anzeigename; Standard = eigener Spielername. Der Server kann sie sperren oder den Standard erzwingen. |
| Subkanal 1–4 (Senden) | Vier frei benennbare Textkanäle zum Senden; je Kanal an/aus. |
| Subkanal 1–4 (Empfangen) | Dieselben vier Kanäle zum Empfangen; je Kanal an/aus. |
| CIV Senden/Empfangen | Kommunikation auf dem zivilen Kanal an/aus. |
| Fraktion Senden/Empfangen | Kommunikation auf dem Fraktions-/Team-Kanal (standardmäßig an; beim Gruppenbeitritt automatisch mit dem Gruppennamen befüllt). |
| Zoom (Slider) | Aktueller/Standard-Kartenzoom. |
| Helligkeit (Slider) | Bildschirmhelligkeit in festen Stufen. |
| „Kanal zufällig zurücksetzen"-Button | **WIP** — Platzhalter, aktuell ohne Funktion. |

### B. Spiel-Einstellungen → Reiter „SkyMap-X"

| Option | Wirkung |
|--------|---------|
| Auto-Start | Tablet schaltet sich beim Missionsstart automatisch ein. |
| Auto-Modus | Tablet öffnet automatisch einen Modus statt im ON-Zustand zu bleiben. |
| Standard-Modus | In welchem Inhalts-Modus das Tablet öffnet (GPS / Chat / Settings / Feeds). |
| Benachrichtigungston-Dauer | Länge des Chat-/Benachrichtigungstons. |
| Mini-Modus Offset hoch / rechts / Größenskala | Position und Größe der Mini-Ecken-Anzeige. |
| Squad-Mate-Tracker: Skala / Name zeigen / Icon zeigen / Transparenz | Darstellung der Squad-Mate-Marker auf der Karte. |
| Trace Line: R / G / B / Alpha / Breite | Farbe, Deckkraft und Breite der Distanz-/Trace-Linie auf der Karte. |
| Tablet-Farbe (ATAK) | Tablet-Skin-Farbe aus `SMX_ColorTextureConfig` („Default" + konfigurierte Einträge). |
| K23-Halterungs-Farbe | Skin-Farbe der getragenen K23-Halterung, gleiche Farbliste. |

## 5. Server-Einstellungen

Serverseitig verwaltet (`$profile:SMX_ConfigV4.Json`, nur vom Server einmalig beim Start geladen und an alle Clients repliziert; eine alte `SMX_ConfigV3.Json` / `SMX_ConfigV2.Json` / `SMX_ConfigV1.Json` wird automatisch übernommen). Siehe [Server- & Admin-Handbuch](Server-Admin-Guide-DE).

| Flag | Wirkung |
|------|---------|
| Mini-Modus erlauben | Schaltet `Shift+Q` / Mini global frei/gesperrt. |
| Big-Modus erlauben | Schaltet `Shift+E` / Big global frei/gesperrt. |
| Papierkarte erlauben | Schaltet die `M`-Vollbildkarte über das Tablet frei/gesperrt. |
| K23-Varianten der drei obigen Flags | Getrennt für „K23 lose getragen" vs. „K23 in Weste montiert". |
| BFT: Geräte-ID anzeigen | Ob der BFT-Marker die Geräte-ID zeigt (Standard: an). |
| BFT: Geräte-Info anzeigen | Ob der BFT-Marker die Geräte-Info zeigt (Standard: aus). |
| BFT: Spielername anzeigen | Ob der BFT-Marker den echten Spielernamen zeigt (Standard: aus). |
| `bftShowAllSquadLeaderMarkers` | Vanilla Squad-Leader-Marker für Tablet-Nutzer sichtbar lassen, statt sie auszublenden, wenn die Gruppe schon einen SMX-Tracker-Marker hat (Standard: aus). |
| `bftShowMarkersOnMap` | SMX-BFT-Tracker-Marker auf der normalen Karte (Papier-/Vollbildkarte) anzeigen. `false` blendet sie dort aus; die SMX-Karte am Tablet bleibt unberührt (Standard: an). |
| Geräte-ID / -Info sperren | Spieler können Geräte-ID / -Info nicht bearbeiten (Standard: aus). |
| AutoReinit Geräte-ID / -Info | Server erzwingt den Standardnamen: ID = Gruppenname (bzw. Spielername), Info = Spielername (Standard: aus). Mit Sperren kombinieren für einen festen Namen. |

## 6. Bekannte Baustellen / Einschränkungen

- **Quick-Marker** (`Strg+F4`): nur Code-Stub, setzt aktuell keinen Marker (blendet nur die UI aus).
- **Center / Lock-On** (`Strg+F2` / `Strg+F3`): im Keybind-Menü als „WIP" eingestuft; die Funktionen arbeiten (Zentrieren + Sperren auf Spielerposition) und verhalten sich aktuell identisch. Sie sind bewusst getrennte Aktionen, damit sie später unterschiedlich arbeiten können.
- **Gedrückt-halten-Wiederholung für die On-Screen-Feed-Buttons** (Pan/Zoom/Helligkeit per Maus-Klick-und-Halten im Feed-Modus) gibt es nicht — nur Einzelklicks (der alte, unverdrahtete Halten-Code wurde im Sept-2026-Cleanup entfernt). Tastatur: `Rechts-Strg + Pfeiltasten` wiederholen beim Halten (Feeds-Pan, 100-ms-Intervall); Zoom und Helligkeit sind ein Schritt pro Tastendruck.
- **BFT-Tracker ignoriert Power-Status** (offenes TODO): lose oder ausgeschaltete Tablets bekommen ab Missionsstart einen BFT-Marker; normaler Off ruft kein Unregister.
- **Fahrzeug-Zusammenlegen der Marker unvollständig** (offen, noch nicht gelöst): Ein Fahrzeug mit `SMX_TrackedEntityComponent` blendet die Geräte-Marker (Tablet/SMT/UTD) seiner Insassen aus und zeigt stattdessen „Fahrer [+N]“ (Prüfung alle 2 s). Lücken: (1) Vanilla-Squad-Leader-Marker werden vom Fahrzeug nie ausgeblendet — sie werden nur unterdrückt, wenn ein Mitglied der Gruppe einen aktiven SMX-Tracker hat (und der Betrachter ein aktives Tablet hat und `bftShowAllSquadLeaderMarkers` aus ist); sitzen Insassen aus mehreren Gruppen im Fahrzeug, bleiben deshalb einzelne Marker stehen; (2) Insassen ohne aktiven Tracker werden weder ausgeblendet noch in `[+N]` mitgezählt; (3) Fahrzeuge ohne die Komponente legen nie zusammen; (4) bis zu 2 s Einzelmarker nach dem Einschalten eines Trackers oder beim Fahrzeugwechsel. Die Gruppenzugehörigkeit selbst entscheidet das Zusammenlegen nicht. Die SIDC-Bridge-Marker folgen den SMX-Markern (SIDC-Framework hat keine eigene Fahrzeug-Logik). Geplanter Fix: Squad-Leader-Marker aller Insassen ebenfalls ausblenden und alle Insassen zählen.

## 7. Architektur (kurz)

`SCR_GadgetComponent` → `SMX_MainComponentX` (Haupt-Hub: Widget-State, Modus-/Tab-Zustandsautomat `ESMX_Modes` / `ESMX_TabModes`, Settings) mit Singleton-Managern: `SMX_DeviceManager`, `SMX_ReplicationManager`, `SMX_MenuManager`, `SMX_TabletMarkerManager`. Hand/Mini/Big rendern als reine Workspace-Widgets (kein `ChimeraMenuBase`) und teilen den Modus-Wechsel-Pfad; Big-Modus routet Klicks über ein eigenes Hit-Test-System. Details: die `CLAUDE.md` im Repo.

Die Tablet-Karte ist über einen Map-Provider austauschbar (`SMX_MapProviderFactory`); mit den Bridge-Addons zeigt sie die SIDC-SecondMap — siehe [SMX × SecondMap Bridge](SMX-SecondMap-Bridge-DE).
