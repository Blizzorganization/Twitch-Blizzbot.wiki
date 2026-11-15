# Custom Commands

## Anlegen
Im Chat (Mod): `!add !hallo Hallo {user}!`
Flags: `-p=<Stufe>` (Rechte), `-cd=<Sekunden>` (Cooldown).
Im Dashboard: **Chat → Commands → Command**. Zeile aufklappen zum Bearbeiten: Name (Umbenennen), Benutzerstufe, Antwort (max. 500 Zeichen), Cooldown, Aliase (hinzufügen/entfernen).

Ein deaktivierter Command reagiert nicht mehr, behält aber Text, Aliase und Zähler.

## Platzhalter
| Platzhalter | Ergebnis |
|---|---|
| `{user}` | Name des Aufrufers |
| `{touser}` | erstes Argument (ohne @), sonst der Aufrufer |
| `{args}` | alle Argumente |
| `{channel}`, `{count}` | Kanalname, Anzahl der Aufrufe |
| `{counter:name}` | erhöht den Zähler und setzt den Wert ein |
| `{random:1-100}` | Zufallszahl |
| `{pick:Ja\|Nein\|Vielleicht}` | zufällige Auswahl |
| `{game}`, `{title}` | Kategorie / Titel |
| `{viewers}`, `{uptime}` | Zuschauer / Live-Dauer |
| `{time}`, `{date}` | Uhrzeit / Datum (deutsche Zeit) |

Die Twitch-API wird nur abgefragt, wenn der Text einen API-Platzhalter enthält.

## Zähler
`!addcounter tode 1 0` legt einen Zähler an; in Commands mit `{counter:tode}` nutzen.
