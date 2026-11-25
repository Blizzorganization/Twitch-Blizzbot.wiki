# Konfiguration (`configs/.env`)

| Variable | Bedeutung |
|---|---|
| `TWITCH_BOT_USERNAME` | Name des Bot-Accounts |
| `TWITCH_OAUTH_TOKEN` | Chat-Token (`oauth:...`) |
| `TWITCH_CHANNELS` | Kanäle, Komma-getrennt (mehrere möglich) |
| `TWITCH_CLIENT_ID` / `TWITCH_CLIENT_SECRET` | Twitch-App |
| `PGHOST`, `PGPORT`, `PGUSER`, `PGPASSWORD`, `PGDATABASE` | Datenbank |
| `COMMAND_PREFIX` | Prefix der Commands (Standard `!`) |
| `TWITCH_DEVS` | Nutzer mit Dev-Rechten |
| `TWITCH_PERMIT` | `true` = Verify-Mods-Prüfung mit `configs/mods.txt` aktiv |
| `DEFAULT_COOLDOWN_SECONDS` | Standard-Cooldown |
| `WEB_ENABLED`, `WEB_PORT` | Dashboard an/aus, Port (3080) |
| `WEB_JWT_SECRET` | Pflicht, mind. 16 Zeichen, kein Platzhalter |
| `WEB_ADMIN_TOKEN` | Ersteinrichtung und Notfallzugang |
| `EVENTSUB_CONDUIT` | EventSub über einen Conduit (alle Kanäle über eine Verbindung, siehe Twitch-Anbindung). Standard `true`; `false` = je Kanal eine Verbindung |
| `AUDIT_LOG_DAYS` | Aufbewahrung des Audit-Logs in Tagen (Standard 7, 1–365) |
| `WEB_PUBLIC_URL` | Öffentliche Adresse (für Twitch-Rückkehr) |
| `WEB_CORS_ORIGIN`, `WEB_TRUST_PROXY` | Optional; Proxy → `WEB_TRUST_PROXY=true` |
| `DISCORD_ENABLED`, `DISCORD_TOKEN`, `DISCORD_CLIENT_ID` | Discord-Bot; alles andere pro Kanal im Dashboard, siehe [[Discord]] |
| `DIAGNOSE=true` | zusätzliche Hinweise beim Start |
| `PREFER_IPV6=true` | nur für reine IPv6-Netze |

Zufallswert für Geheimnisse:

```bash
node -e "console.log(require('crypto').randomBytes(32).toString('hex'))"
```

**Wichtig:** Die `.env` niemals veröffentlichen oder ins Repository einchecken.

## Weitere Dateien in `configs/`
- `links.txt` – erlaubte Links, `TLDs.txt` – auslösende Domain-Endungen (pro Kanal im Dashboard überschreibbar)
- `mods.txt` – Liste für Verify-Mods
- `automessages.json` – Vorlage für Automessages
