# SIDC – C2 — Rollen & Sichtbarkeit

> 🇩🇪 Deutsch · 🇬🇧 [English version](SIDC-C2-Roles-Visibility)

**Worum geht's?** Wer in C2 was darf und wer welche Inhalte sieht: die drei Gruppen (Spieler, Missionsbau, Zeus), Plan- und Projektrechte, Freigaben für Spieler und Zeus, der Layer *Missionsbau-Notizen* und öffentliche Links. **Für wen?** Missionsbauer und Admins, die Zugriffe vergeben — und alle, die wissen wollen, warum sie etwas (nicht) sehen. Überblick: [SIDC – C2](SIDC-C2-Command-Control-DE).

Alle Rechte prüft **der Server bei jeder Aktion** (REST und WebSocket); verborgene Inhalte verlassen den Server nie.

## 1. Zwei Ebenen von Rechten

| Ebene | Wo gesetzt | Was sie steuert |
|---|---|---|
| **Globale Rolle** `admin` / `user` | Admin-Bereich → *Benutzer & Gruppen* | Admin ist **reine Verwaltung**: Nutzer anlegen/deaktivieren, Log, Admin-Bereich, normale (nicht projektbezogene) Pläne. Kein automatisches Missionsbau/Zeus, kein Zugriff auf Projekte ohne Mitgliedschaft; unbekannte OIDC-Nutzer werden `user` |
| **darf Pläne erstellen** | Häkchen an Nutzer oder Gruppe | Pläne und Plan-Ordner anlegen, Pläne klonen |
| **Missionsbau** / **Zeus** | Häkchen an Nutzer oder Gruppe | die Gruppe (siehe 2). Ohne Häkchen ist man Spieler. Admin zählt **nicht** als Missionsbau |
| **Techniker** | Häkchen an Nutzer oder Gruppe | Speicher und Einstellungen (Kataloge, Rechtstexte, Neustart), Nutzer und Rechte nur lesen, Gruppen ohne Rechte anlegen. Schließt *Karten verwalten* **nicht** ein |
| **Karten verwalten** | Häkchen an Nutzer oder Gruppe | Karten und Kartenquellen importieren, aktualisieren, löschen, ohne Admin zu sein |
| **Plan-ACL** | pro Plan → *Zugriff / Freigaben* | wer einen Plan öffnen / bearbeiten darf (siehe 3) |
| **Projekt-Mitgliedschaft** | pro Projekt → *Mitglieder* | Dateien, Aufgaben, Whiteboard, Feedback eines Projekts (siehe 4) — **nicht** der Plan-Zugriff |
| **ORBAT-ACL** | pro ORBAT → *ORBAT-Freigaben* | wer einen ORBAT lesen/bearbeiten und dessen Marker setzen/verschieben darf (siehe [ORBAT](SIDC-C2-ORBAT-DE)) |

Rechte einer **Gruppe** erben alle Mitglieder. `DEFAULT_USER_GROUP` in der `.env` ordnet neue Nutzer automatisch einer Gruppe zu.

- **Systemgruppe `public`:** Jeder Nutzer gehört implizit dazu. Sie hat keine Rechte und lässt sich nicht umbenennen oder löschen; damit gibt man z. B. einen Plan für alle frei.
- **Missionsbau im Projekt:** Häkchen am Projektmitglied. Es gilt nur in diesem Projekt und seinen Plänen; vergeben kann es nur ein globaler Missionsbauer.
- **Wer Rechte vergibt:** nur ein **lokaler Admin** (Konto ohne OIDC-Identität). Gruppenrechte setzt nur, wer selbst Mitglied der Gruppe ist. Das Start-Admin-Konto ist geschützt: nicht löschbar, Rechte und Passwort nur über die Server-Konfiguration.
- **Rechte aus OIDC-Gruppen (ab 1.5.0, optional):** Mit `OIDC_ADMIN_GROUPS`, `OIDC_MISSION_BUILDER_GROUPS`, `OIDC_ZEUS_GROUPS`, `OIDC_CREATE_PLANS_GROUPS`, `OIDC_TECHNICIAN_GROUPS` und `OIDC_MANAGE_MAPS_GROUPS` kommt je ein Recht aus den Gruppen des Identity-Providers. Jeder Login setzt es genau nach den Gruppen, der Admin-Bereich zeigt es bei OIDC-Konten gesperrt. Jede Gruppe gibt nur ihr eigenes Recht. Details: [Admin & Installation](SIDC-C2-Admin-Install-DE).

## 2. Die drei Gruppen

| Gruppe | Was sie tut | Was sie sieht |
|---|---|---|
| **Spieler** (Standard) | planen selbst auf der Karte: Marker, Linien, Textfelder, Phasen | alles für Spieler – plus das, was der Missionsbau ihnen ausdrücklich freigibt |
| **Missionsbau** | macht die Vorgaben, plant langfristig (Projekte, Dateien, Aufgaben, Missionsbau-Phasen) und verteilt Arbeit an einzelne Leute | **alles** |
| **Zeus** | leitet die Mission im Spiel | alles für Spieler (nur ansehen) + die freigegebenen Teile des Missionsbaus |

### Wer sieht was im Plan

| Inhalt | Spieler | Zeus | Missionsbau |
|---|---|---|---|
| Spieler-Phasen und ihre Marker/Linien/Textfelder | ✔ | ✔ (nur ansehen) | ✔ |
| Missionsbau-Phase | – | nur wenn **für Zeus freigegeben** (Zeus darf dort bearbeiten) | ✔ |
| Missionsbau-Phase **für Spieler freigegeben** | ✔ (erscheint wie Base) | ✔ | ✔ |
| **Missionsbau-Notizen & pinke Sterne** (Layer) | – | nur einzeln **für Zeus freigegebene** (nur ansehen) | ✔ |
| Gelbe Sterne / normale Notizen | ✔ | ✔ | ✔ |
| Projekt-Bereich *Missionsbau* (Dateien, Bilder) | – | – | ✔ |

```mermaid
flowchart TD
    A["Element im Plan"] --> B{"Wo liegt es?"}
    B -- "Spieler-Phase,<br/>gelber Stern, normale Notiz" --> P["Spieler, Zeus (nur ansehen)<br/>und Missionsbau sehen es"]
    B -- "Missionsbau-Phase" --> C{"Freigegeben?"}
    C -- "für Spieler" --> P2["Spieler sehen es wie Base<br/>Zeus und Missionsbau auch"]
    C -- "für Zeus" --> Z["Zeus sieht und bearbeitet es<br/>Spieler nicht"]
    C -- "nein" --> M["nur Missionsbau"]
    B -- "Layer Missionsbau-Notizen<br/>(pinker Stern / Notiz)" --> D{"Diese Notiz<br/>für Zeus freigegeben?"}
    D -- "ja" --> Z2["Zeus sieht sie (nur ansehen)<br/>Spieler nie"]
    D -- "nein" --> M
```

### Der Ansichts-Umschalter (*wirke als*)

Im Zeitstrahl schaltet der Missionsbau die Ansicht um: **Spieler** (Vorschau wie ein Spieler — nur die eigenen Sterne/Notizen bleiben sichtbar) · **Missionsbau** · **Zeus**. Zeus-Nutzer schalten auf **Zeus**. In der Zeus-Ansicht lässt sich in Spieler-Phasen nichts setzen. Der Regler *Transparenz Spieler ↔ Missionsbau* bestimmt, wie stark die jeweils andere Seite durchscheint.

## 3. Plan-Rechte (ACL)

Plan öffnen → oben rechts **Zugriff / Freigaben**. Nutzer **oder** Gruppen mit einer Rolle eintragen:

| Rolle (UI) | API | Darf |
|---|---|---|
| **Lesen** | `viewer` | Plan öffnen, Marker/Zeichnungen sehen, Notizen & Versionen lesen, *Zeigen* |
| **Bearbeiten** | `editor` | + die vier Einzelrechte **setzen · bewegen · löschen · malen**, Plan umbenennen, Versionen sichern |
| **Voll (owner)** | `owner` | alles + Zugriff verwalten, öffentliche Links, Versionen wiederherstellen, löschen; kann Marker-Sperren übergehen |

- Mindestens ein Owner ist Pflicht. Wer einen Plan anlegt, wird Owner.
- **Klonen** braucht Lesezugriff auf den Quell-Plan **und** *darf Pläne erstellen*.
- **Marker-Sperre:** einen gesperrten Marker ändert/löscht nur der Plan-Owner; sperren und entsperren darf, wer *bewegen* darf.
- Pläne **in einem Projekt** behalten ihre eigene ACL — die Projektrolle gibt **keine** Planrechte. Plan-Ordner: anlegen = *darf Pläne erstellen*; umbenennen/verschieben/löschen = Ersteller oder Admin.
- Wer ein Recht verliert oder deaktiviert wird, verliert auch offene WebSocket-Verbindungen.

## 4. Projekt-Rechte

Projekte liegen in der Sidebar unter **Missionsbau**. Projekte anlegen dürfen nur **Admins und Missionsbauer**; der Ersteller wird Owner.

| Projektrolle | Darf |
|---|---|
| **Betrachter** | alles lesen; kommentieren, in Aufgaben-Diskussionen schreiben, Feedback abgeben |
| **Bearbeiter** | + Dateien, Aufgaben, Whiteboard, Meilensteine, Projektstatus schreiben; Pläne im Projekt anlegen |
| **Owner** | + Mitglieder verwalten, umbenennen, archivieren, löschen; externen Feedback-Link verwalten |

- Der Reiter **Missionsbau** (Dateien und Bilder) ist **nur für Missionsbauer** sichtbar — andere erfahren nicht einmal, dass es ihn gibt.
- Archivierte Projekte sind schreibgeschützt.
- Jemanden als **Bearbeiter** ins Projekt holen ist der Weg, Teile der Arbeit an Einzelne auszulagern — siehe [Abläufe → Projekt an Einzelne auslagern](SIDC-C2-Workflows-DE).

## 5. Freigaben

| Freigabe | Wo | Dauer | Wirkung |
|---|---|---|---|
| **Für Spieler freigeben (wirkt wie Base)** | Missionsbau-Phase → Phasen-Notizen | dauerhaft, bis das Häkchen weg ist | Inhalt erscheint bei Spielern wie die Base-Phase; die Phase selbst bleibt verborgen; Bearbeiten bleibt beim Missionsbau |
| **Für Zeus freigeben** (Phase) | Missionsbau-Phase → Phasen-Notizen | **72 h** vorausgewählt; Knopf *Unbegrenzt* oder eigener Wert (leer = unbegrenzt) | Zeus sieht die Phase in der unteren Spur und darf dort bearbeiten |
| **Für Zeus freigeben** (einzelne Notiz/Stern) | Auge an der pinken Notiz/am Stern (Hover: *Für Zeus freigeben (72 h)*) | 72 h; weitere Optionen im Editor | Zeus sieht diese Notiz (nur ansehen) |

Freigaben lassen sich jederzeit zurücknehmen. **Abgelaufene Freigaben verschwinden beim nächsten Laden** (kein Push beim Ablauf). Ablaufdiagramm: [Abläufe → an Zeus freigeben](SIDC-C2-Workflows-DE).

## 6. Der Layer *Missionsbau-Notizen & Sterne*

In Projekt-Plänen wählen Missionsbauer bei jedem Textfeld und Stern **Sichtbar für**: *Alle (normale Notiz)* → liegt wie jedes Element in einer Phase (gelber Stern) · *Nur Missionsbau* → liegt auf dem Layer **Missionsbau-Notizen** (pinker Stern).

- Der Layer ist **ein Layer, keine Phase**: phasenunabhängig, nicht im Zeitstrahl, im Menü **Layer** als *Missionsbau-Notizen & Sterne*, wo der Missionsbau ihn aus- oder abblenden kann.
- Spieler sehen ihn nie; Zeus nur einzeln freigegebene Notizen.
- Alle anderen setzen normale Notizen in einer Phase.

## 7. Öffentliche Links

Owner → **Zugriff / Freigaben** → **Öffentlicher Link (nur ansehen)** → *Link erzeugen*. Der Link `#/p/<token>` öffnet den Plan **ohne Login**.

| Option | Bedeutung |
|---|---|
| Bezeichnung (optional) | Name in der Liste |
| *Zeigen* (standardmäßig an) | Besucher des Links können ihren Cursor zeigen |
| *Marker verschieben* / *Bearbeiten* | optionale Zusatzrechte für den Link (verschieben bzw. Marker, Linien und Notizen bearbeiten) — standardmäßig aus |
| *Missionsbau* (nur Missionsbauer) | Missionsbau-Phasen mit freigeben (Besucher sehen sie dann auch) |
| Tage (0 = unbegrenzt) | Ablauf |
| Eingrenzung | *alle Phasen* · *nur bestimmte Phasen* · *Zeitfenster (Plan-Datum)* |

Ohne Zusatzrechte ist ein Link nur lesend: Karte, Marker, Zeichnungen, Notizen (auch Stern-Bereiche), Orte, Höhenlinien/-punkte. *Widerrufen* macht den Link sofort ungültig (offene Verbindungen werden getrennt). Live-Updates erreichen einen Link nur im Umfang seiner Freigabe und ohne interne Nutzernamen.
