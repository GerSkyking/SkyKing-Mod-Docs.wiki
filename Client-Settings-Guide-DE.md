# Client-Einstellungen (Deutsch)

> 🇩🇪 Deutsch · 🇬🇧 [English version](Client-Settings-Guide)

Pro-Spieler-Einstellungen der SkyKing-Mods, im **Spielerprofil** gespeichert und nicht vom Server gesteuert.

## SkyMap-X

Zwei Stellen, beide pro Spieler, beide in `$profile:SMX_settings.bin` gespeichert (binär, missionspersistent). Details: [SkyMap-X §4](SkyMap-X-DE).

**A. Tablet-Settings-Modus** (`Strg+3` am Tablet, **Save** drücken):

| Option | Funktion |
|--------|----------|
| Geräte-ID | Freitext-ID des Tabletts; auf dem BFT-Marker genutzt (falls der Server ihn zeigt). Ausgegraut, wenn der Server sie sperrt; wird ggf. auf den Gruppennamen zurückgesetzt, wenn der Server das erzwingt. |
| Geräte-Info | Freitext-Anzeigename; Standard = Spielername. Ausgegraut, wenn der Server sie sperrt; wird ggf. auf den Spielernamen zurückgesetzt, wenn der Server das erzwingt. |
| Subkanal 1–4 (Senden) | Vier frei benennbare Textkanäle zum **Senden**; je an/aus. |
| Subkanal 1–4 (Empfangen) | Dieselben vier Kanäle zum **Empfangen**; je an/aus. Bestimmt, welche BFT-Marker / Feeds anderer Geräte du siehst. |
| CIV Senden/Empfangen | Ziviler Kanal an/aus. |
| Fraktion Senden/Empfangen | Fraktions-/Team-Kanal an/aus (standardmäßig an; beim Gruppenbeitritt automatisch auf den Gruppennamen gesetzt). |
| Zoom-Slider | Standard-Kartenzoom. |
| Helligkeits-Slider | Bildschirmhelligkeit (feste Stufen). |
| „Kanal zufällig zurücksetzen"-Button | **WIP** — noch ohne Funktion. |

**B. Spiel-Einstellungen → Reiter „SkyMap-X"** (speichert automatisch bei jeder Änderung):

| Option | Funktion |
|--------|----------|
| Auto-Start / Auto-Modus / Standard-Modus | Tablet schaltet sich ein / öffnet automatisch einen Modus beim Missionsstart; in welchem Modus es öffnet. |
| Benachrichtigungston-Dauer | Länge des Chat-/Benachrichtigungstons. |
| Benachrichtigungston | Welcher Ton bei Chat/Benachrichtigungen spielt; Auswahl aus `SMX_Sound_Notification.conf` (10 Töne). Standard = „Vibration (Klassisch)". Beim Auswählen wird der Ton kurz vorgehört. |
| Mini-Modus Offset hoch / rechts / Größenskala | Position und Größe der Mini-Ecken-Anzeige. |
| Squad-Mate-Tracker: Skala / Name / Icon / Transparenz | Darstellung der Squad-Mate-Marker. |
| Trace Line R / G / B / Alpha / Breite | Farbe, Deckkraft, Breite der Distanz-/Trace-Linie. |
| Tablet-Farbe (ATAK) / K23-Halterungs-Farbe | Skin-Farben aus `SMX_ColorTextureConfig`. |

## SpeedUI

In-Game-Untermenü **„Speed UI"** (6 Spinboxen + Transparenz). Bei jeder Änderung sofort in `$profile:SpeedUI_Settings.txt` gespeichert (ein Wert pro Zeile).

| Option | Werte |
|--------|-------|
| Balken zeigen (zu Fuß) | an/aus |
| Einheiten zeigen (zu Fuß) | an/aus |
| Einheit (zu Fuß) | km/h · m/s · kn · mph |
| Balken zeigen (Fahrzeug) | an/aus |
| Einheiten zeigen (Fahrzeug) | an/aus |
| Einheit (Fahrzeug) | km/h · m/s · kn · mph |
| HUD-Transparenz | Stufenwert |

Es gibt keine Umschalt-Taste — das HUD ausblenden, indem „Balken zeigen" und „Einheiten zeigen" beide deaktiviert werden.

## SIDC-Framework

Client-Einstellungen im Spielerprofil (`SIDC_PlayerProfile`) und im Einstellungsmenü:

| Option | Funktion |
|--------|----------|
| Kommunikationskanal | Dein aktiver Kanal (Side / Group / Command / Air / Artillery / Infantry / BFT). Über die Karten-Kanal-UI geändert. Standard = **Side**. |
| Physischer Kanal (`SpinBox_PhysicalMarkerChannel`) | `Map` (Standard) / `ATAK` / `All`. „All" nur angeboten, wenn der Server es erlaubt (`allowAllPhysicalChannel`). |
| Marker exportieren (`SpinBox_ExportMarker`) | Clientseitiges periodisches Schreiben deiner platzierten Marker als JSON. Unabhängig vom Server-Export. |
| Marker-Sync-Intervall (`m_iMarkerSyncIntervalMs`) | Intervall für den clientseitigen Spielerdaten-/Marker-Export. |
| Persönliche Marker-Rolle | Dein SIDC-„Personnel"-Rollen-Icon (EOD, FO, JFO, MP, Beobachter, Scharfschütze, SOF, Schütze, Sanitäter, Funker, Aufklärer, Infanterie, Close Protection, Riot Control, SWAT, Demolition, Kommandeur, 2IC, Gewehr, Automatikgewehr, HMG, schwerer GL, Mörser, PzF). |
| Favoriten | Favorisierte Quick-Marker (`SIDC_FavoriteMarkerStore` / `SIDC_ListBoxFavoriteStore`). |
| Zeichnen-Farbe / -Breite / -Deckkraft | Linien- & Phase-Line-Stil (`SIDC_PhaseLineColorConfig`, `SIDC_PhaseLineWidthConfig`). |

Undo-/Redo-Historie-Tiefe und Zeichenpunkt-Abstand kommen aus `SIDC_ServerDefaultValues.conf` (`m_iMaxUndoHistorySize` = 10, `m_iMaxRedoHistorySize` = 10, `m_fDrawingPointSpacingMeters` = 5) — siehe [Server- & Admin-Handbuch](Server-Admin-Guide-DE).

## Throw Back Grenade

**Keine Client-Einstellungen** und kein In-Game-Menü. Siehe [Throw Back Grenade](Throw-Back-Grenade-DE).
