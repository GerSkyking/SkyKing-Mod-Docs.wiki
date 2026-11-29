# SMX × SecondMap Bridge (SkyMap-X Map-Provider) — Deutsch

> 🇩🇪 Deutsch · 🇬🇧 [English version](SMX-SecondMap-Bridge)

> Quelle: `SkyMap-X-DEV` (`Scripts/Game/Map/Provider/`, Hooks in `SMX_MainComponentX`), Bridge-Addons `SIDC-SecondMap-SMX-Bridge(-Beta)` und `SIDC-SMX-Bridge(-Beta)`. **Status: Beta** — die Produktiv-Bridges haben noch den älteren Stand und brauchen ein Release-SkyMap-X mit Provider und Hooks.

## 1. Kurzbeschreibung

Die Karte im SkyMap-X-Tablet (Mini / Big / Hand) ist austauschbar. SkyMap-X bittet nur einen **Map-Provider** zu öffnen, schließen, zoomen und schwenken; die Tablet-UI bleibt gleich. Standard ist die Vanilla-Karte (`SCR_MapEntity`). Mit den Bridge-Addons zeigt das Tablet stattdessen die **SIDC-SecondMap** (eigener Renderer, Embedded-Modus).

SkyMap-X, SIDC-Framework und SIDC-SecondMap hängen **nicht** voneinander ab. Reforger kennt keine optionalen Abhängigkeiten, deshalb verbinden zwei kleine Bridge-Addons sie (per ID) und hängen sich nur per `modded class` ein:

| Addon | Braucht | Macht |
|---|---|---|
| `SIDC-SMX-Bridge` (`-Beta`) | SkyMap-X, SIDC-Framework | Setzt den physischen SIDC-Channel (ATAK) fürs Tablet |
| `SIDC-SecondMap-SMX-Bridge` (`-Beta`) | SkyMap-X, SIDC-Framework, SIDC-SecondMap | Zeigt die SecondMap im Tablet-Rahmen, zeichnet BFT-Tracker als SIDC-Marker |

Es wird **entweder das Beta- oder das Produktiv-Paar geladen, nie beide.** Das Beta-Paar braucht das SkyMap-X-Beta-Projekt (`SkyMapXbeta`); eine alte Kopie mit derselben GUID im Workbench-`addons`-Ordner muss weg, sonst laden die alten Scripts.

## 2. Was man im Spiel sieht

- Die Tablet-Karte ist die SecondMap: SIDC-Marker, Zeichnen, die SIDC-Tasten und die Kanal-Info funktionieren auf dem Tablet.
- **Physischer Channel:** Solange das Tablet an ist und bei jedem Öffnen seiner Karte bist du auf **ATAK**. Ausnahme: Der Server erlaubt „Alle" und hat es als Default gesetzt, dann bleibt es auf Alle. Beim Ausschalten kommt dein vorheriger Channel zurück.
- **Normale Karte (Papierkarte):** Öffnen bei eingeschaltetem Tablet setzt den Channel wieder auf den Default (**Map**, bzw. **Alle**, wenn der Server-Default Alle ist).
- Auf dem Tablet gesetzte Marker sind ATAK-Marker (auf dem Tablet sichtbar), auf der normalen Karte gesetzte sind Map-Marker.
- **BFT-Tracker** (Gerät, SMT, UTD) erscheinen als SIDC-Symbole, der Name im Info-Feld, ohne Richtungspfeil. Freund (eigene Fraktion) / neutral (CIV) / feindlich (andere) wird automatisch gesetzt.
- **Server-Einstellung `bftShowMarkersOnMap`:** `false` → BFT-Marker nur auf dem Tablet, nie auf einer Karte (auch nicht im Alle-Channel). `true` → zusätzlich auf der normalen Karte.
- **Big/Mini** bei offener Papierkarte schließt die Karte und öffnet danach den gewünschten Modus.
- **Nicht an Welt-Anzeigen synchronisiert:** BFT-Marker (Tracker) erscheinen auf Tablet-Zuschauen-Displays und Monitoren nicht, nur SIDC-Marker; der Server streamt Tracker nicht an Zuschauer ohne aktives SMX-Tablet. Siehe [SIDC-SecondMap §10](SIDC-SecondMap-DE).
- **Helligkeit:** Die Tablet-Helligkeit (Keybinds / Settings-Slider) wird an die SecondMap weitergegeben (`SMX_MapProvider.SetBrightness` → `SIDC_SecondMap_ViewBase.SetSyncBrightness`) und an die Welt-Anzeigen synchronisiert, die dein Tablet zeigen (Tablet-Zuschauen, Monitore); diese dimmen entsprechend. Details: [SIDC-SecondMap §10](SIDC-SecondMap-DE).

- **Bildschirm-Spiegelung (WIP):** Mit der Bridge zeigt der GPS-Modus eines gespiegelten Tablets / gekoppelten Monitors die echte SecondMap statt des statischen Bildes, und das Koppeln eines SMX-Monitors koppelt dessen SIDC-Anzeige mit. Siehe [Bildschirm-Spiegelung & Tablet-ID](SMX-Screen-Mirror-DE).

## 3. Tracker-Symbole (Admin / Mod-Autor)

`SIDC-SecondMap-SMX-Bridge` → `Configs/SMX_SIDC_TrackerMarkers.conf`: ein Eintrag pro Fraktion und Tracker-Art (`DEVICE`, `SMT`, `UTD`).

- `m_FactionConfig`: z.B. `SMX_Faction_FIA.conf` per Drag und Drop — der erste Faction-Key darin (z.B. `FIA`) ist der Key des Trackers. Oder `m_sFactionKey` als Text. Beides leer = Standard für alle Fraktionen.
- `m_sSidc`: 30-stellige SIDC-Nummer aus der SIDC-AllMarkers-Liste. Bei Gerät / SMT / UTD wird die Affiliation-Ziffer (4.) **nicht** geändert: in die Nummer schreiben (1 Unknown, 3 Friend, 4 Neutral, 6 Hostile). Nur Fahrzeuge / KI bekommen sie aus der Fraktion gesetzt.
- **Pro Tracker-Item:** `SMX_ItemDeviceComponent` hat das Feld `m_sTrackerSidc` (Kategorie "STX - BFT Marker"). Eine dort gesetzte 30-stellige SIDC gilt genau für diesen Tracker (z. B. je SMT-Prefab und Fraktion) und schlägt die Config-Einträge **und** `SMX_SIDC_PlayerIconComponent`. Leer = Config-Standard. Ohne Faction Config (SMT-Prefabs haben keine) passen die Config-Einträge je Fraktion nicht und das Symbol fällt auf den Standard mit Affiliation Unknown zurück, daher das Feld bei SMT-Prefabs setzen.
- Die Nummer **einzeilig** schreiben (`m_sSidc "100327000011010100000000000000"`).

## 4. Für Mod-Autoren: die Karte ersetzen

Eine statische Funktion überschreiben und einen eigenen Provider zurückgeben (Unterklasse von `SMX_MapProvider`):

```
modded class SMX_MapProviderFactory
{
	override static SMX_MapProvider Create()
	{
		return new MyMapProvider();
	}
}
```

Hooks in `SMX_MainComponentX` (überschreiben, `super` aufrufen): `OnTabletPoweredOn()`, `OnTabletPoweredOff()`, `OnTabletMapOpening()`. Schlägt das Öffnen des Providers fehl, fällt SkyMap-X auf die Vanilla-Karte zurück.

## 5. Bekannte Einschränkungen / offen

- Die Kartenansicht wird bei jedem Tablet-Moduswechsel neu aufgebaut; sie über Mini/Big/Hand am Leben zu halten ist geplant, nicht umgesetzt.
- Tablet-Zoom ist auf 4 px/m begrenzt (die SecondMap ist ein großes Bild, mehr Zoom macht sie schwarz).
- Produktiv-Bridges noch nicht nachgezogen.

## 5b. Fahrzeuge, KI und Träger-Icons

- `SMX_TrackedEntityComponent` (SkyMap-X): auf Fahrzeug oder KI-Character legen, dann bekommt die Entity einen BFT-Marker. Felder: Faction Config, SIDC, Info, Icon. Unit = Gruppe des Fahrers bzw. der KI-Gruppe; Info nur, wenn im Editor gesetzt. Sichtbarkeit nur per Fraktion (Beobachter braucht aktives Tablet).
- `SMX_SIDC_PlayerIconComponent` (diese Bridge): auf Spieler-/Charakter-Prefab legen, überschreibt das Standard-SIDC-Icon von Tablet/SMT dieses Spielers (z.B. GR vs. TL). Ändert nur das Icon, nie die Sichtbarkeit. Leer = Config-Standard.
- Fraktion: aus der Faction Config, sonst von der Entity (`FactionAffiliationComponent`, inkl. Fahrzeug-/Charakter-Variante; alle 2 s neu gelesen, ein Fahrzeug folgt also seiner Besatzung). Symbolfarbe je Fraktion = Einträge der Art `VEHICLE` / `AI` in `Configs/SMX_SIDC_TrackerMarkers.conf` (4. SIDC-Ziffer = Zugehörigkeit).
- Leeres Fahrzeug: Einheit (T) bleibt leer, bis ein Fahrer mit Gruppe einsteigt; der Info-Text steht nur in H.
- **Fahrzeugname durch den Spieler (Tankdeckel):** Die Aktion *Fahrzeugname (BFT) ändern* (`SMX_UserAction_EditCarName`) liegt im Kontext `fuel_cap` des Fahrzeug-Prefabs (`Vehicle_Base.et`), nur an Fahrzeugen mit der Component. Sie öffnet einen Dialog (`SMX_UI_Driver_Edit-BFT.layout`: `eb_CarName`, `btn_apply`, `btn_cancel`). Der Server akzeptiert es nur im Umkreis von 12 m ums Fahrzeug; max. 32 Zeichen. Unit-Text = `Gruppe - Fahrzeugname` (z. B. für Konvois); ohne Namen nur die Gruppe. Vorgabewert im Editor: `m_sCarName`.
- **Insassen:** Die Geräte-Marker (Tablet / SMT / UTD) der Insassen werden ausgeblendet, solange sie in einem getrackten Fahrzeug sitzen, damit sie sich nicht stapeln. Der Info-Text zeigt `Fahrername [+N]` (N = weitere Insassen mit aktivem Tracker).
- **Status:** KI / Fahrzeuge zeigen einsatzbereit / beschädigt / zerstört aus Schaden und Bewusstsein; der Zeus kann ihn fest vorgeben.

### Zeus

- **Sieht die eigene Fraktion (oder alles):** Ein Spieler mit vollem Zeus-Editor sieht die BFT-Marker seiner eigenen Fraktion (kein Tablet-/Subchannel-Check), auch auf der vanilla Karte. Server-Option `bftShowZeus` in `SMX_ConfigV4.Json` (Default `true`). Mit `bftShowAllZeus` (Default `false`) oder der Per-Zeus-API `SMX_API.SetZeusShowAllBFT(playerId, true)` sieht der Zeus alle Marker aller Fraktionen. Details: [Server- & Admin-Handbuch → Zeus-BFT-API](Server-Admin-Guide-DE#zeus-bft-api).
- **Zeus-Karte:** Die Editor-Karte hat weder `SCR_MapMarkersUI` noch einen `MapFrame`, vanilla Marker-Widgets werden dort nicht gezeichnet. `SMX_ZeusTrackerRenderer` (SkyMap-X) zeichnet die Tracker selbst (SMX-Icon + Text); mit der Bridge zeichnet `SMX_SIDC_ZeusTrackerView` stattdessen SIDC-Symbole. `SIDC_MarkerRenderer.FindMapFrame` im Framework hat einen Fallback (Parent des Karten-Widgets), damit auch normale SIDC-Marker auf der Zeus-Karte erscheinen.
- **Edit BFT:** Rechtsklick-Aktion `SMX_ContextAction_EditBft` (basiert auf `SCR_SelectedEntitiesContextAction`) auf einer Entity mit der Komponente öffnet einen Dialog (`SMX_UI_Zeus_Edit-BFT.layout`: `eb_info`, `eb_sidc`, `cb_status`, `btn_apply`, `btn_cancel`). Der Server prüft, dass der Absender einen offenen vollen Editor hat. Die Aktion muss in die Context-Action-Liste des Editors (Override der vanilla Config).
- **Status (nur Zeus):** einsatzbereit / beschädigt / zerstört. Automatisch aus dem Schaden (KI: bewusstlos oder tot = zerstört, Gesundheit < 99 % = beschädigt; Fahrzeug: Zustand zerstört) oder fest im Dialog / an der Komponente. Dargestellt als SIDC-Status-Ziffer (Index 6: 2 / 3 / 4), nur auf dem Zeus-Client und nie im Export (`Build(tracker, false)`). Der Zustand wird an alle Clients repliziert, aber nur beim Zeus angezeigt. Tote KI / zerstörte Fahrzeuge bleiben als „zerstört“ stehen und werden nach `m_iRemoveDestroyedSec` entfernt (Default 300 s, -1 = nie).

## 5c. Picker, Vorschau, Advanced Builder

- **Edit BFT (Zeus):** Der Dialog hat einen Marker-Picker (Builder-Picker-Modus des Advanced Builders im Framework) und eine Live-Vorschau (`SIDC_MarkerView`) neben dem SIDC-Feld.
- **Defaults:** Spieler-Charaktere bekommen keinen KI-Marker; `SMX_SIDC_PlayerIconComponent.GetSidc()` greift nur, solange der Charakter von einem Spieler gesteuert wird. Zerstörte Marker werden nach `m_iRemoveDestroyedSec` entfernt (Default -1 = nie).
- **Advanced Builder:** Felder Land und Gefechtsstärke ergänzt; Verstärkt und Vermindert schließen sich aus (Aktivieren des einen schaltet das andere aus). `MapMarkerBaseSIDCpreview.layout` braucht die Widgets `Text_Country` / `Text_CombatEffectiveness`.
- **Inspect-Menü:** Listet jedes Feld des Markers als `Erklärung - aktueller Wert`. Modifikator-Texte aus `SIDC-Modifier-<Name>_Description`, Echelon/Mobilität aus `SIDC-Inspect-Echelon_<n>` / `Mobility_<n>`. Annahme: Katalog-Code = SIDC-Ziffern 16-17 / 18-19 (sonst nur der allgemeine Modifikator-Text).
