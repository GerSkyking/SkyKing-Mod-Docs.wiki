# SMX Bildschirm-Spiegelung & feste Tablet-ID — Deutsch

> 🇩🇪 Deutsch · 🇬🇧 [English version](SMX-Screen-Mirror)

> Quelle: `SkyMap-X-DEV` → `Scripts/Game/Components/SMX_ScreenMirrorComponent.c`, `Scripts/Game/Helper/SMX_ScreenState.c`, `Scripts/Game/Helper/SMX_MirrorSettings.c`; Bridge `SIDC-SecondMap-SMX-Bridge(-Beta)` → `Scripts/Game/SMXBridge/SMX_SecondMapMirror.c`.
> **Status: WIP**. Branch `tablet-spiegelung-2026-11`, noch nicht kompiliert und nicht getestet, nicht veröffentlicht.

## 1. Kurzbeschreibung

**Bildschirm-Spiegelung.** Andere Spieler sehen, was auf deinem Tablet läuft, und ein Monitor in der Welt kann dein Tablet anzeigen.

- Übers Netz geht nur ein kleiner Bildschirm-Zustand (Modus, Hand/Big, Helligkeit, an/aus, welche Kamera). Er wird nur bei Änderungen gesendet. Ein Bild wird nie übertragen.
- Jeder Zuschauer rendert die Spiegelung lokal.

**Feste Tablet-ID.** Die interne ID deines Tablets wird aus deinem Bohemia-Konto abgeleitet. Sie bleibt nach Server-Neustart oder Rejoin gleich, damit deine Chats erhalten bleiben.

- Das ist **nicht** das Textfeld „Geräte-ID“ im Settings-Modus. Das bleibt ein frei wählbarer Anzeigename.

## 2. Was man im Spiel sieht

### Wer die Spiegelung sieht

| Wo | Wer sieht es | Wann |
|---|---|---|
| **Tablet eines anderen Spielers** | Spieler **gleicher Fraktion** in Reichweite (Standard 10 m) | Nur solange der Träger das Tablet in der **Hand**- oder **Big**-Ansicht hat. Bei Mini oder weggesteckt schließt die Spiegelung nach 5 s. |
| **Monitor** | Alle in Reichweite | Nachdem der Träger ihn gekoppelt hat (Interaktion „Monitor mit eigenem Tablet koppeln“ / „Monitor vom Tablet trennen“). Zeigt alle Ansichten. |

Die Sichtbarkeit funktioniert wie bei den SecondMap-Anzeigen:
- Reichweite mit Hysterese (öffnet bei r, schließt bei 1,25·r)
- Rendering pausiert, wenn die Anzeige außer Sicht ist
- die Anzeige schließt 5 s später
- konkurrieren mehrere Anzeigen, entscheiden Priorität und Entfernung

### Was angezeigt wird

| Tablet-Zustand | Ohne SIDC-SecondMap | Mit SIDC-SecondMap + Bridge |
|---|---|---|
| Aus / Boot | schwarz. Bleibt schwarz, auch wenn sich Helligkeit o. Ä. ändert. | schwarz |
| GPS | statisches Bild (`SMX_Mirror_GPS.layout`) | die echte SecondMap |
| Chat | statisches Bild (`SMX_Mirror_Chat.layout`) | gleich |
| Settings | statisches Bild (`SMX_Mirror_Settings.layout`) | gleich |
| Feeds | dieselbe Kamera wie beim Träger, lokal gerendert | gleich |

**Helligkeit**
- Die Bildschirm-Helligkeit des Trägers dimmt die Spiegelung in allen Modi.
- Im Feeds-Modus folgen außerdem Zoom, Kamera-Helligkeit (EV) und Nachtsicht. Sie kommen über den normalen Kamera-Zuschauer-Abgleich.

**Grenzen beim Feed**
- Pro Spieler wird höchstens **ein** gespiegelter Feed gezeigt.
- Hast du am eigenen Tablet eine andere Kamera offen, zeigt die Spiegelung **„NO FEED“**. Der Server führt pro Spieler nur eine geschaute Kamera. Zeigen beide dieselbe Kamera, klappt die Spiegelung trotzdem.

Die statischen Layouts zeigen nichts über den Träger. Sie zeigen dem Zuschauer nur, in welchem Modus das Tablet ist.

## 3. Client-Einstellungen

Datei: `$profile:SMX_MirrorSettings.json` (pro Spieler). Eine Settings-UI ist geplant. Bis dahin die Datei direkt bearbeiten.

| Einstellung | Standard | Bedeutung |
|---|---|---|
| `autoMode` | `true` | Spiegelungen öffnen sich in Reichweite automatisch |
| `rangeM` | `10` | Reichweite in Metern |
| `maxDisplays` | `2` | Wie viele Spiegelungen gleichzeitig rendern dürfen |
| `qualityPercent` | `75` | Render-Auflösung in % |
| `onlyWhenInView` | `true` | Rendering pausiert, wenn die Anzeige außer Sicht ist |
| `showFeeds` | `true` | Gespiegelte Kamera-Feeds anzeigen |

## 4. Feste Tablet-ID und Chat

- Der Server leitet die ID aus deiner Bohemia-Konto-ID ab (Hash). An andere Clients geht nur diese Zahl, nicht deine Konto-ID.
- Die Chat-Adresse ist jetzt `T<Tablet-ID>`, z. B. `T123456789`.
  - Die Kontaktliste zeigt weiter `Geräte-ID [Info]`, aber nur als Beschriftung.
  - Umbenennen oder ein Gruppenwechsel behalten den Chat.
- **Alter Chat-Verlauf** unter `Geräte-ID [Info]` wird einmalig übernommen, sobald du den Kontakt zum ersten Mal öffnest. Das klappt nur, wenn dein eigener Name und der des Kontakts noch wie damals lauten.
- **Ausgeschaltete Tablets:** Nachrichten an ein ausgeschaltetes Tablet hält der Server zurück und stellt sie beim Einschalten zu.
- **Settings-Datei:** Deine Tablet-Einstellungen liegen jetzt in `$profile:SMX_settings.bin`. Ältere Versionen nutzten `SMX_settings_{playerID}.bin`. Die Spieler-ID wechselte pro Sitzung, dadurch konnten Einstellungen verloren gehen. Die alte Datei wird einmalig übernommen.

## 5. Für Mod-Autoren / Prefab-Aufbau

**Mod-Grenzen.** SkyMap-X, SIDC-Framework und SIDC-SecondMap hängen nicht voneinander ab.

- **Skripte:** SkyMap-X bietet in `SMX_ScreenMirrorComponent` zwei leere Hooks an, `HasExternalGpsRenderer()` und `OnServerCoupled(playerID, coupled)`. Die Bridge füllt sie per `modded class`.
- **Prefabs:** SIDC-Komponenten kommen nie in SkyMap-X-Prefabs. Die Bridge ergänzt sie per Prefab-Override oder Kind-Prefab.

**Tablet-Prefab (SkyMap-X)**
- `SMX_ScreenMirrorComponent` mit `m_bFollowHolder = 1`.
- Eine RplComponent ist Pflicht, für die neuen RplProps an `SMX_MainComponentX`.

**Monitor-Prefab (SkyMap-X)**
- RplComponent
- Bildschirm-Material mit `$rendertarget`
- `SMX_ScreenMirrorComponent` mit `m_bFollowHolder = 0`
- ActionsManager mit `SMX_ScreenMirrorCoupleAction`

**In der Bridge (nur für GPS mit SIDC)**
- Tablet- und Monitor-Prefab überschreiben und `SIDC_SecondMap_MonitorComponent` ergänzen:
  - Follow-Holder am Tablet
  - kein Follow-Holder am Monitor
- **Keine** `SIDC_SecondMap_MonitorCoupleAction` hinzufügen. Das Koppeln des SMX-Monitors koppelt die SIDC-Anzeige derselben Entity mit.

**Layouts** (`UI/Layouts/Mirror/`)
- `SMX_MirrorRT.layout` braucht diese Widget-Namen: `RTTexture0`, `Content`, `CamFeed`, `NoFeed`, `Dim`, `Off`.
- Die drei statischen Layouts sind frei gestaltbar.

## 6. Bekannte Einschränkungen / offen

- Ungetestet. Beim Wechsel GPS ↔ Chat mit SIDC ist ein kurzes Flackern möglich, weil sich zwei Anzeigen kurz das Render-Target teilen.
- Zwei Spieler, die nie gleichzeitig online sind, könnten extrem selten dieselbe Tablet-ID bekommen.
- Noch keine Settings-UI.
