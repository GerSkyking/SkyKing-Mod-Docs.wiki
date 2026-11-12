# SMX Screen Mirror & fixed Tablet ID

> Source: `SkyMap-X-DEV` → `Scripts/Game/Components/SMX_ScreenMirrorComponent.c`, `Scripts/Game/Helper/SMX_ScreenState.c`, `Scripts/Game/Helper/SMX_MirrorSettings.c`; bridge `SIDC-SecondMap-SMX-Bridge(-Beta)` → `Scripts/Game/SMXBridge/SMX_SecondMapMirror.c`.
> **Status: WIP**. Branch `tablet-spiegelung-2026-11`, not compiled or tested yet, not released.

## 1. What it is

**Screen mirror.** Other players can see what is on your tablet screen, and a monitor in the world can show your tablet.

- Only a small screen state goes over the network (mode, Hand/Big, brightness, on/off, which camera). It is sent only when something changes. No picture is ever sent.
- Each viewer renders the mirror locally.

**Fixed tablet ID.** Your tablet's internal ID is derived from your Bohemia account. It stays the same after a server restart or rejoin, so your chats stay intact.

- This is **not** the "Device ID" text field in the Settings mode. That field stays a free display name.

## 2. What you see in game

### Who sees the mirror

| Where | Who sees it | When |
|---|---|---|
| **Tablet of another player** | Players of the **same faction** in range (default 10 m) | Only while the carrier holds the tablet in **Hand** or **Big** view. Mini or stowed closes the mirror after 5 s. |
| **Monitor** | Everyone in range | After the carrier coupled it (interaction, currently only in German: "Monitor mit eigenem Tablet koppeln" / "Monitor vom Tablet trennen"). Shows all views. |

Visibility works like the SecondMap displays:
- range with hysteresis (opens at r, closes at 1.25·r)
- rendering pauses when the display is out of view
- the display closes 5 s later
- when several displays compete, priority and distance decide

### What is shown

| Tablet state | Without SIDC-SecondMap | With SIDC-SecondMap + bridge |
|---|---|---|
| Off / booting | black. It stays black, even if brightness etc. changes. | black |
| GPS | a static picture (`SMX_Mirror_GPS.layout`) | the real SecondMap |
| Chat | static picture (`SMX_Mirror_Chat.layout`) | same |
| Settings | static picture (`SMX_Mirror_Settings.layout`) | same |
| Feeds | the same camera as the carrier, rendered locally | same |

**Brightness**
- The screen brightness of the carrier dims the mirror in all modes.
- In the Feeds mode, zoom, camera brightness (EV) and night vision follow the carrier as well. They come through the normal camera-viewer sync.

**Feed limits**
- At most **one** mirrored feed is shown per player.
- If you have a different camera open on your own tablet, the mirror shows **"NO FEED"**. The server tracks only one watched camera per player. If both show the same camera, the mirror still works.

The static layouts show nothing about the carrier. They only tell the viewer which mode the tablet is in.

## 3. Client settings

File: `$profile:SMX_MirrorSettings.json` (per player). A settings UI is planned. Until then, edit the file directly.

| Setting | Default | Meaning |
|---|---|---|
| `autoMode` | `true` | Mirrors open automatically in range |
| `rangeM` | `10` | Range in metres |
| `maxDisplays` | `2` | How many mirrors may render at the same time |
| `qualityPercent` | `75` | Render resolution in % |
| `onlyWhenInView` | `true` | Pause rendering when the display is out of view |
| `showFeeds` | `true` | Show mirrored camera feeds |

## 4. Fixed tablet ID and chat

- The server derives the ID from your Bohemia account ID (a hash). Only this number is sent to other clients, your account ID is not.
- The chat address is now `T<tablet ID>`, e.g. `T123456789`.
  - The contact list still shows `Device ID [Info]`, but only as a label.
  - Renaming yourself or changing group keeps the chat.
- **Old chat history** saved under `Device ID [Info]` is moved over once, the first time you open the contact. This only works if your own name and the contact's name are still the same as back then.
- **Switched-off tablets:** messages to a switched-off tablet are held by the server and delivered when it is switched on again.
- **Settings file:** your tablet settings are now saved in `$profile:SMX_settings.bin`. Older versions used `SMX_settings_{playerID}.bin`. The player ID changed each session, so settings could get lost. The old file is taken over once.

## 5. For mod makers / prefab setup

**Mod boundaries.** SkyMap-X, SIDC-Framework and SIDC-SecondMap do not depend on each other.

- **Scripts:** SkyMap-X offers two empty hooks in `SMX_ScreenMirrorComponent`, `HasExternalGpsRenderer()` and `OnServerCoupled(playerID, coupled)`. The bridge fills them via `modded class`.
- **Prefabs:** SIDC components never go into SkyMap-X prefabs. The bridge adds them through a prefab override or child prefab.

**Tablet prefab (SkyMap-X)**
- `SMX_ScreenMirrorComponent` with `m_bFollowHolder = 1`.
- An RplComponent is required, for the new RplProps on `SMX_MainComponentX`.

**Monitor prefab (SkyMap-X)**
- RplComponent
- screen material with `$rendertarget`
- `SMX_ScreenMirrorComponent` with `m_bFollowHolder = 0`
- ActionsManager with `SMX_ScreenMirrorCoupleAction`

**In the bridge (only for GPS with SIDC)**
- Override the tablet and monitor prefabs and add `SIDC_SecondMap_MonitorComponent`:
  - follow-holder on the tablet
  - not follow-holder on the monitor
- Do **not** add `SIDC_SecondMap_MonitorCoupleAction`. Coupling the SMX monitor couples the SIDC display of the same entity as well.

**Layouts** (`UI/Layouts/Mirror/`)
- `SMX_MirrorRT.layout` needs these widget names: `RTTexture0`, `Content`, `CamFeed`, `NoFeed`, `Dim`, `Off`.
- The three static layouts can be designed freely.

## 6. Known limitations / open

- Untested. A flicker when switching GPS ↔ Chat with SIDC is possible, because two displays briefly share the render target.
- Two players who are never online at the same time could, extremely rarely, get the same tablet ID.
- No settings UI yet.

---

# SMX Bildschirm-Spiegelung & feste Tablet-ID — Deutsch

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
