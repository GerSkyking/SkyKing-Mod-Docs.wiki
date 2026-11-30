# SIDC – C2 — ORBAT

> 🇩🇪 Deutsch · 🇬🇧 [English version](SIDC-C2-ORBAT)

**Worum geht's?** Die **ORBAT-Bibliothek**: Gliederungsbäume mit Soll- und Ist-Stärke, Status-Abgleich mit Markern auf der Karte und wie viel Spieler von einer (feindlichen) Kraft sehen. **Für wen?** Missionsbauer, die Kräfte vorbereiten; Spieler sehen in Plänen die freigegebene Sicht. Überblick: [SIDC – C2](SIDC-C2-Command-Control-DE).

## 1. Idee in Kürze

- Ein **ORBAT** ist ein globaler Einheitenbaum (z. B. Kompanie → Züge → Gruppen) mit einer Zugehörigkeit. Er ist **zeitlos**: Verluste stecken in Status und Stärke, nicht in Versionen.
- Derselbe ORBAT kann in **mehreren Plänen** aktiv sein — Stärke und Status sind geteilt.
- Einheiten lassen sich als Marker auf die Karte setzen; Marker und Einheit bleiben verknüpft (Status, Verluste).
- Pro Einheit legst du fest, was Spieler sehen dürfen (Existenz, Typ, Stärke) — ideal für Aufklärungsbilder vom Feind.

```mermaid
flowchart TD
    A["Bibliotheken: ORBAT-Bibliothek"] --> B["ORBAT anlegen,<br/>Einheitenbaum bauen"]
    B --> C["Je Einheit: Soll-Stärke,<br/>Freigabe für Spieler"]
    C --> D["Im Plan: ORBAT im Plan,<br/>ORBAT hinzufügen"]
    D --> E["Einheiten auf die Karte setzen<br/>(Missionsbau-Phase)"]
    E --> F["Status und Verluste<br/>gleichen Marker und Einheit ab"]
    E --> G["Spieler sehen die freigegebene Sicht"]
    F --> H["Briefing-PDF: Seite Kräfteübersicht"]
```

## 2. ORBAT-Bibliothek

Sidebar **Bibliotheken → ORBAT-Bibliothek** (nur Missionsbau).

| Aktion | So geht's |
|---|---|
| Neuer ORBAT | Name + Zugehörigkeit: *Freund (BLUFOR)*, *Feind (OPFOR)*, *Neutral (GREENFOR/INDFOR/Zivil)*, *Unbekannt* |
| Einheiten | *＋ Wurzel-Einheit*, *Unter-Einheit*, *Einheit klonen (mit Untereinheiten)*, *Einheit bearbeiten*, löschen (mit Unter-Einheiten) |
| Baum | Organigramm von oben nach unten; *Eine Ebene auf-/zuklappen* oder die ganze Untergliederung; Drag & Drop zum Umhängen |
| Symbol | *Symbol wählen …* (Marker-Baukasten) oder *SIDC-Code …* |
| Export / Import | **Export** speichert das ORBAT samt Baum als JSON-Datei (jeder, der es sehen darf; ohne Freigaben und Datenbank-IDs). **ORBAT importieren** legt aus so einer Datei ein *neues* ORBAT an (Missionsbau; bis zu 5000 Einheiten; Dateien aus einer neueren Version werden abgelehnt) — z. B. um Kräfte auf einen anderen Server zu übernehmen |
| Freigaben | *ORBAT-Freigaben*: Nutzer/Gruppen mit *Lesen* oder *Bearbeiten*; Häkchen *setzen* / *verschieben* für die Karten-Verknüpfung |

Die Zugehörigkeit setzt die Identitätsstelle **aller** Einheiten-SIDCs und verknüpften Marker. ORBAT löschen: Ersteller oder Admin.

## 3. Stärke und Status

| Feld | Bedeutung |
|---|---|
| *Soll-Stärke* (Maximalstärke) | Zielstärke, freier Wert |
| *Ist-Stärke* | tatsächliche Stärke, frei änderbar (+/−) |
| *Stärke dieses Markers* | Einheiten, für die ein verknüpfter Marker steht |
| *Status* | *einsatzbereit* / *beschädigt* / *zerstört* = SIDC-Statusstelle 6 |
| *Gesamtstärke* | Summe über die Blatt-Einheiten (in Bibliothek und Plan) |

- **Status-Abgleich in beide Richtungen:** Marker-Status ändern → die verknüpfte Einheit übernimmt den schlimmsten Status; Einheiten-Status ändern → alle verknüpften Marker bekommen die SIDC-Statusstelle.
- **Verluste:** wird ein verknüpfter Marker *zerstört*, sinkt die Ist-Stärke der Einheit um die Stärke des Markers; „wiederbelebt" hebt sie wieder.
- Zerstörte Einheiten/Marker bleiben sichtbar (halbtransparent / grau), sie verschwinden nicht. Anzeige z. B. „10 / 14".

## 4. ORBAT im Plan

1. Im Plan: Werkzeugleisten-Knopf **ORBAT im Plan** → ORBAT wählen → **ORBAT hinzufügen** (Missionsbauer mit Zugriff).
2. Ab dann sehen **alle Spieler des Plans** den ORBAT (nur lesen): einen ORBAT der **eigenen Seite** (Zugehörigkeit *Freund*, z. B. BLUFOR) **vollständig**, einen feindlichen / neutralen / unbekannten ORBAT nur in seiner **freigegebenen** Sicht (siehe 5). Missionsbauer sehen alles.
3. Baum aufklappen und bei einer Einheit **Auf Karte platzieren** → ein Marker mit dem SIDC der Einheit wird gesetzt und verknüpft. Alternativ einen bestehenden Marker im Marker-Editor über **ORBAT-Knoten** verknüpfen (Missionsbau).
4. Eine Einheit kann mehrere Marker haben (z. B. drei Züge unter einem Knoten).
5. Wer ORBAT-Marker setzen oder verschieben darf, regelt **jeder ORBAT** selbst (*setzen* / *verschieben*), nicht die Plan-ACL. Spieler dürfen Feind-Marker weder verschieben noch setzen.

## 5. Freigabe für Spieler

Die Freigabe-Einstellungen gelten nur für **feindliche, neutrale und unbekannte** ORBATs — die eigene Seite (*Freund*) sehen Spieler immer vollständig.

Pro Einheit frei kombinierbar:

| *für Spieler sichtbar* | *Typ/Symbol zeigen* | *freigegebene Stärke* | Spieler sehen |
|---|---|---|---|
| aus | – | – | nichts |
| an | aus | Stärke verborgen | „Feindkräfte unbekannter Art/Stärke" (nur Existenz) |
| an | an | Stärke verborgen | Symboltyp, Stärke unbekannt |
| an | an | z. B. 50 % (Standard) | Symboltyp + etwa 50 % der Soll-Stärke |
| an | an | 100 % | volle Sicht |

Marker freigegebener Einheiten in einer Missionsbau-Phase erscheinen bei Spielern auf der gepaarten Spieler-Phase: bei verborgenem Typ auf ein allgemeines Feind-Symbol reduziert, ohne Texte, gesperrt und halbtransparent. Das gilt auch für öffentliche Links. Bekannte Grenze: Live-Bewegungen eines solchen Markers sehen Spieler erst beim nächsten Laden.

## 6. Briefing

Das **Briefing-PDF** bekommt eine Zusatzseite **Kräfteübersicht** als gerenderten Baum — nur Einheiten, die einen Marker auf der Karte haben. Missionsbau-Briefing: voller Stand; Spieler-Briefing: freigegebene Sicht.
