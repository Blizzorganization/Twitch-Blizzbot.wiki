# Discord-Bot

## Einrichtung
Es gibt **einen** Discord-Bot. Nur diese Werte stehen in der `.env`:
```
DISCORD_ENABLED=true
DISCORD_TOKEN=...
DISCORD_CLIENT_ID=...
```
- Bot mit den Scopes `bot` **und** `applications.commands` einladen
- Für die „say“-Funktion den **Message Content Intent** im Developer Portal aktivieren
- Neue Slash-Commands brauchen manchmal einige Minuten, bis sie erscheinen

## Pro Twitch-Kanal einrichten (Dashboard → Verwaltung → Discord)
Alles Weitere stellst du pro Twitch-Kanal im Dashboard ein (Kanal oben wählen). Es steht in der Datenbank, Änderungen wirken sofort ohne Neustart:

| Einstellung | Bedeutung |
|---|---|
| Aktiv | Discord für diesen Kanal an/aus |
| Server (Verwaltung) | Server-ID(s), Komma-getrennt: dort laufen `/add`, `/edit`, `/del` … |
| Server (Nutzer-Commands) | optional, für `/watchtime`, `/profil` … **Leer = alles läuft über die Server der Verwaltung** |
| Admin-Rolle | darf die Verwaltungs-Commands nutzen (zusätzlich zu „Server verwalten“) |
| Blacklist-Kanal | Ziel von `!blacklist`; ohne Eintrag antwortet der Bot im Chat |
| Say-Kanal | Nachrichten dort gehen 1:1 in den Twitch-Chat dieses Kanals |
| Embed-Farbe | Hex-Wert, z. B. `#edbc5d` |

Ein Server darf nur zu **einem** Twitch-Kanal gehören; so weiß der Bot, auf welchen Kanal sich ein Command bezieht.
**Übergang:** Die bisherigen `.env`-Werte (`DISCORD_GUILD_ID`, `DISCORD_PUBLIC_GUILD_ID`, `DISCORD_ADMIN_ROLE_ID` …) werden beim ersten Start einmalig übernommen, solange noch nichts im Dashboard eingerichtet ist.

## Verwaltung (Server verwalten bzw. Admin-Rolle)
| Command | Funktion |
|---|---|
| `/add command` `/add alias` `/add blacklist` | Anlegen |
| `/edit command` `/edit blacklist` | Bearbeiten |
| `/del command` `/del alias` `/del blacklist` | Löschen |
| `/view`, `/commands`, `/aliase`, `/blacklist` | Anzeigen |
| `/addmod`, `/delmod`, `/mods` | Mod-Liste |

Beispiele: `/add alias command:!hallo alias:!hi`, `/add blacklist wort:xyz aktion:3`.
Die Antworten sind im Kanal sichtbar, damit andere Mods mitlesen.

## Für alle
`/watchtime`, `/profil`, `/top10`, `/link`, `/unlink`, `/info`, `/zitat`

## Say-Funktion
Nachrichten im Say-Kanal eines Twitch-Kanals postet der Bot 1:1 in den Chat dieses Kanals.

## Meldungen
Verbindungsabbrüche und Wiederverbindungen (Discord, Datenbank, Websocket, Netzwerk) erscheinen im Log.
