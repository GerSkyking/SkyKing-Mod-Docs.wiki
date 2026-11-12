# SMX Chat-API (für andere Mods)

> 🇩🇪 Deutsch · 🇬🇧 [English version](SMX-Chat-API)

> Quelle: `SkyMap-X-DEV` → `Scripts/Game/Helper/SMX_ChatAPI.c`. SkyMap-X muss als Abhängigkeit deines Addons eingetragen sein.

## 1. Kurzbeschreibung

Kleine Lese-API, mit der andere Mods den Chat des SkyMap-X-Tablets auslesen können: alle Nachrichten der aktuellen Session mit Absender und Text.

Jede Nachricht ist ein `SMX_ChatData`:

| Feld | Inhalt |
|---|---|
| `sender` | Chat-Kennung des sendenden Tablets: `T<Tablet-ID>`, z.B. `T123456789` (setzt der Server) |
| `senderName` | Name, den der Absender verwendet hat (Spieler-/Gerätename) |
| `receiver` | Chat-Kennung des empfangenden Tablets |
| `message` | Nachrichtentext |
| `timestamp` | `HH:MM:SS` |

> **Chat-Kennung:** Ein Gespräch läuft immer zwischen genau zwei Tablets. Die Kennung ist `T<Tablet-ID>`. Die Tablet-ID leitet der Server aus dem Bohemia-Konto des Spielers ab; sie übersteht Neustarts, Umbenennen und Gruppenwechsel (siehe [Bildschirm-Spiegelung & Tablet-ID](SMX-Screen-Mirror-DE) §4). Ältere Versionen nutzten `Geräte-ID [Info]`; dieser Text ist jetzt nur noch die Beschriftung in der Kontaktliste. *(WIP-Branch `tablet-spiegelung-2026-11`.)*

## 2. Aufrufe

| Aufruf | Wo | Liefert |
|---|---|---|
| `SMX_ChatAPI.GetSessionMessages()` | Client | `array<ref SMX_ChatData>`: alle Nachrichten dieser Session, die dieser Client gesendet oder empfangen hat (aus Dateien geladener Verlauf ist **nicht** enthalten). |
| `SMX_ChatAPI.GetOnMessage()` | Client | `ScriptInvoker`, feuert bei jeder neuen Nachricht dieses Clients. Handler: `void Fn(SMX_ChatData data)` |
| `SMX_ChatAPI.GetOnServerMessage()` | Server / Host | `ScriptInvoker`, feuert für **alle** Chat-Nachrichten **aller** Spieler. Handler: `void Fn(SMX_ChatData data)` |

Ein Client kennt nur Gespräche, an denen er beteiligt ist. Für wirklich alle Nachrichten einer Session den Server-Hook nutzen. Er feuert, nachdem Rate-Limit und Längenkürzung (500 Zeichen) angewendet wurden. Die Aufrufe liefern `null`, solange die Manager noch nicht existieren.

## 3. Beispiel

```c
// Server-Mod: jede Chat-Nachricht loggen
SMX_ChatAPI.GetOnServerMessage().Insert(OnChat);

void OnChat(SMX_ChatData d)
{
	Print(d.timestamp + " " + d.senderName + " -> " + d.receiver + ": " + d.message);
}
```
