# Fehlersuche

| Problem | Ursache / Lösung |
|---|---|
| `EADDRINUSE` Port 3080 | Alte Bot-Instanz läuft noch → beenden oder `WEB_PORT` ändern |
| Dashboard startet nicht | `WEB_JWT_SECRET` fehlt, zu kurz oder Platzhalter |
| Twitch `429 websocket transports limit exceeded` | Max. 3 WebSockets pro Account/App; zweite Instanz oder gleicher Account für Bot und Streamer. Mit `DIAGNOSE=true` Sessions auflisten |
| `403 subscription missing proper authorization` | Token gehört nicht dem Broadcaster oder kommt von einer anderen App → über das Dashboard neu autorisieren |
| Hype Train meldet nichts | Neu autorisieren (Scope `channel:read:hype_train`) |
| Shoutout klappt nicht | Bot-Account braucht `moderator:manage:shoutouts` |
| Slash-Commands fehlen | Scope `applications.commands`, `DISCORD_CLIENT_ID`/`GUILD_ID` prüfen, ein paar Minuten warten |
| Twitch langsam / `fetch failed` | `DIAGNOSE=true` für Netzwerk-Test; IPv4 wird bevorzugt, `PREFER_IPV6=true` nur bei reinem IPv6 |
| Dashboard zeigt Alt-Stand | `npm run build` in `web-client/` und Bot neu starten |

Der Bot meldet Verbindungsverlust und -wiederherstellung (Twitch, Datenbank, Discord, Netzwerk) im Log.
