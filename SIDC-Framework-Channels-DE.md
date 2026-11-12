# SIDC-Framework — Kanalsystem (Deutsch)

> 🇩🇪 Deutsch · 🇬🇧 [English version](SIDC-Framework-Channels)

> Quelle: `Configs/SIDC_ChannelConfig.conf`, `Configs/SIDC_PhysicalChannelConfig.conf`, `Scripts/Game/SIDC/MarkerConfig/SIDC_Channel*.c`.

## 1. Zwei unabhängige Ebenen

| Ebene | Config | Funktion |
|-------|--------|----------|
| **Kommunikationskanal** | `SIDC_ChannelConfig.conf` | Der Kanal, auf dem ein Marker *veröffentlicht* wird. Andere sehen ihn anhand von **Sichtbarkeits-Prozent**-Regeln zwischen Sender- und Betrachterkanal. |
| **Physischer Kanal** | `SIDC_PhysicalChannelConfig.conf` | Ein hartes Gate obendrauf: `Map` (Standard), `ATAK` oder `All`. Ein Spieler sieht nur Marker mit passendem physischen Kanal — außer er ist auf `All` und der Server erlaubt es (`allowAllPhysicalChannel`). |

`SIDC_ChannelVisibilityResolver.ResolvePercent()` kombiniert beides: zuerst das physische Gate, dann der Sichtbarkeits-Prozentwert des Kommunikationskanals.

## 2. Kommunikationskanäle

Jeder `SIDC_ChannelEntry` hat Name, Language-Key, **Scope** (`ALL`, `SIDE`, `GROUP`), optional `m_bIsDefault`, optional `m_sCategoryKey` und eine Liste `m_aVisibilityRules`. Eine Sichtbarkeitsregel = „ein Marker auf **diesem** Kanal ist für einen Betrachter auf `m_sTargetChannelLanguageKey` zu `m_fVisibilityPercent` % sichtbar".

| Kanal | Scope | Standard | Regeln |
|-------|-------|----------|--------|
| **All** | `ALL` | | Alle. |
| **Command** | `SIDE` | | Group 50 %, Air 50 %, Artillery 50 %. |
| **Group** | `GROUP` | | Nur die eigene Gruppe. |
| **Side** | `SIDE` | ✅ Standard | Group 25 %, All 5 %, Command 50 %. |
| **Air** | `SIDE` (Kategorie `Air`) | | Air 100 %, Side 50 %, Artillery 10 %, Group 75 %. |
| **Artillery** | `SIDE` (Kategorie `Air`) | | Side 50 %, Air 10 %, Group 75 %. |
| **Infantry** | `SIDE` | | Artillery 25 %, Air 10 %, Group 50 %. |
| **BFT – Blue Force Tracking** | `SIDE` | | Artillery 25 %, Air 10 %, Group 50 %. |

> „Sichtbarkeits-Prozent" ist ein Wurf pro Marker — ein Marker auf *Side* erscheint einem *Group*-Kanal-Betrachter zu 25 %, was ein bewusst unvollständiges gemeinsames Lagebild zwischen Kanälen ergibt. 100 % = immer, fehlende Regel = nie (außerhalb desselben Kanals).

## 3. Physische Kanäle

| Eintrag | Language-Key | Flag |
|---------|--------------|------|
| **Map** | `#SIDC-Channel-Physical-Map` | `m_bIsDefault 1` |
| **ATAK** | `#SIDC-Channel-Physical-ATAK` | |
| **All** | `#SIDC-UI-text_All` | `m_bIsAllChannel 1` |

Server-Flags für die physische Ebene (an Clients repliziert, damit die Spinbox weiß, was sie anbieten darf):

- `allowAllPhysicalChannel` — wenn aus, wird der „All"-Eintrag überall ausgeblendet und das physische Gate immer erzwungen, auch für einen Spieler, der lokal noch auf „All" steht.
- `allPhysicalChannelIsDefault` — wenn an (und obiges an), starten frische Profile auf „All".

## 4. Kanal wechseln

- Kommunikationskanal: die Karten-Kanal-UI (`SIDC_Map_Channel_UI` / `SIDC_ChangeChannelController`).
- Physischer Kanal: `SpinBox_PhysicalMarkerChannel` im Einstellungsmenü (`SIDC_PhysicalChannelConfig.PopulateSpinBox()`).

## 5. Anpassung für Admins

Um die Sichtbarkeitsmatrix zu ändern, `Configs/SIDC_ChannelConfig.conf` im Mod bearbeiten und neu bauen — die Kanal-Config ist **nicht** Teil von `Settings.json` und nicht zur Laufzeit editierbar. `SIDC_ChannelVisibilityRule`-Blöcke unter dem jeweiligen `SIDC_ChannelEntry` hinzufügen/entfernen.
