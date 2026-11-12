# SkyMap-X — Kamera-Funktionen (Fnc1 / Fnc2, Nachtsicht)

> 🇩🇪 Deutsch · 🇬🇧 [English version](SMX-Camera-Functions)

> Quelle: `SkyMap-X-DEV` → `SMX_ItemDeviceComponent.c`, `SMX_ItemDeviceCharComponent.c`, `SMX_ModeHelper_Feed.c`, `FeedDynamic.layout`.

## 1. Kurzbeschreibung

Im **Feed**-Menü hat jede Kamera zwei Funktions-Buttons:

| Button | Funktion | Freigeschaltet durch |
|---|---|---|
| **Fnc1** | **Tracking**: nach einem Klick folgt ein Lock auf Fahrzeug oder Infanterie dem Ziel | Checkbox `m_bHasTracking` (Default: an) |
| **Fnc2** | **NV**: Nachtsicht auf dem Kamerabild | Checkbox `m_bHasNVG` (Default: aus) |

Eine Funktion wird nur angezeigt, wenn die gewählte Kamera sie hat: Der Frame (`FrameLOText1` = Fnc1, `FrameROText1` = Fnc2) wird sonst ausgeblendet. Unter jeder Beschriftung zeigt ein Status-Text `activated` / `not active`.

## 2. Kamera einrichten (Prefab)

Alle Einstellungen liegen auf der `SMX_ItemDeviceComponent` des Kamera-Prefabs.

**Kategorie „SCX - Camera"**

| Attribut | Bedeutung |
|---|---|
| `m_bHasTracking` | Kamera hat Tracking (Fnc1) |
| `m_fCamZoomMin` / `m_fCamZoomMax` | Bereich des Zoom-Sliders |
| `m_fCamBrightnessMin` / `Max` / `Default` | Bereich und Startwert des Helligkeits-Sliders (EV) |

**Kategorie „SCX - Camera NVG"**

| Attribut | Bedeutung |
|---|---|
| `m_bHasNVG` | Kamera hat Nachtsicht (Fnc2) |
| `m_rNVGHDRMaterial` | HDR-Material für NV (leer = Standard-HDR bleibt) |
| `m_rNVGGrainMaterial` | Film-Grain-Material für NV (leer = Standard-Grain bleibt) |
| `m_fNVGBrightnessMin` / `Max` | Erlaubter Helligkeitsbereich **bei aktivem NV** (Default -1 … 1) |
| `m_fNVGBrightnessDefault` | Slider-Wert beim Einschalten von NV (Default 0) |
| `m_fNVGBaseEV` | Fester EV-Offset, der bei aktivem NV zum Slider addiert wird. Der Slider-Bereich ist relativ dazu (Default 0) |

### Nachtsicht-Materialien

NV nutzt zwei Post-Process-Materialien, gesetzt auf der Kamera des Feeds (HDR-Priorität 16, Film Grain 19, wie bei den Vanilla-Nachtsicht-Visieren):

- `Common/Postprocess/NightVision/NV_HDR_Cam.emat` — Kopie des Vanilla-Grünphosphor-Looks mit **deutlich geringerer Verstärkung** (`FilmicExposureBias`, `BloomIntensity`, `Contrast` gesenkt). Das Original `NV_HDR_GreenPhosphor.emat` brennt auf einer Feed-Kamera aus.
- `Common/Postprocess/NightVision/NV_FilmGrain.emat` — Film Grain.

Die Sight-Werte der Vanilla-Nachtsicht (DOF, Vignette, Blur, Objective FOV) werden nicht benutzt: Den Look machen allein die beiden Materialien.

### Helligkeit bei aktivem NV

- Der Slider-Bereich wechselt auf den NV-Bereich. Zieht man darüber hinaus, springt der Slider zurück.
- Beim **Einschalten** wird der aktuelle EV gemerkt und der NV-Startwert gesetzt. Beim **Ausschalten** kommt der alte EV zurück.
- Der wirksame Kamera-EV ist **Slider-Wert + `m_fNVGBaseEV`**.

## 3. Helmkamera (HeadCam)

Bei Helmkameras ist das Gerät in der Feed-Liste der **Charakter** (`SMX_ItemDeviceCharComponent`), nicht das Helm-Item. Beim Tragen reicht das Item seine Einstellungen an den Charakter weiter, repliziert an alle Clients:

- **Vom Helm-Item:** Tracking-/NV-Checkboxen, NV-Materialien und -EV-Werte, schwenkbar ja/nein, PIP-Kamera-Prefab, Yaw-/Pitch-Limits, Rotations-Schritt, Zoom (Schritt/Min/Max), Basis-FOV, Helligkeit (Schritt/Min/Max/Default).
- **Bleibt am Charakter (nur Position):** Kopf-Bone, Bone-Pitch invertieren, `m_vCamStorageOffset`, Start-Yaw, Start-Pitch.

Beim Ablegen des Helms geht Fnc1 auf an und Fnc2 auf aus. Die Kamera-Werte bleiben bis zum nächsten Helm bestehen.

## 4. Sync (Multiplayer)

Der NV-Zustand läuft mit dem normalen Kamera-Zustand (Yaw, Pitch, Zoom, Helligkeit, Lock, Tracking) zu allen Zuschauern. Die NV-Materialien werden lokal auf der Feed-Kamera jedes Zuschauers gesetzt, auch nach dem Neuerzeugen der Kamera.

## 5. Bekannte Grenzen / geplant

- Qualitätsstufen für NV (mehrere Material-Paare, Fnc2 schaltet durch) sind geplant, noch nicht gebaut.
- Die Fnc1/Fnc2-Widgets gibt es nur in `FeedDynamic.layout`.
