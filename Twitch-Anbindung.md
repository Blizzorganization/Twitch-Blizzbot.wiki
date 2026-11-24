# Twitch-Anbindung

## Twitch-App anlegen
1. Auf <https://dev.twitch.tv/console> eine App erstellen.
2. **OAuth-Redirect-URL:** `https://DEINE-DOMAIN/api/auth/twitch/callback`
3. Client-ID und Secret in die `.env` (`TWITCH_CLIENT_ID`, `TWITCH_CLIENT_SECRET`), außerdem `WEB_PUBLIC_URL` setzen.

## Kanal autorisieren
Im Dashboard unter **Verwaltung → Benutzer → Twitch-Autorisierung** den Button **Anwendung autorisieren** nutzen und mit dem **Broadcaster-Account selbst** einloggen. Das erzeugt Token samt benötigter Scopes (u. a. Rewards, Umfragen, Wetten, Hype Train).
Nach Updates mit neuen Scopes (z. B. Hype Train: `channel:read:hype_train`) einmal **neu autorisieren**.

## Token entfernen
Unter **Verwaltung → Benutzer → Twitch-Autorisierung** den Kanal im Dropdown wählen und **Token entfernen** klicken (z. B. wenn mit dem falschen Account autorisiert wurde). Das Token wird bei Twitch widerrufen und gelöscht; Mod-Log und EventSub starten neu. Funktionen, die das Token brauchen (Rewards, Umfragen, Titel/Game …), laufen erst nach erneuter Autorisierung wieder. Der Vorgang steht im Audit-Log. Auch auf der **Übersicht** gibt es bei „API-Token (Kanal)“ einen Button dafür. Beim Entfernen des Bot-Accounts wird dessen Token ebenfalls widerrufen.

## Bot-Account
Auch der Bot-Account wird autorisiert (z. B. für Shoutouts, Moderation). Alternativ `TWITCH_BOT_USERNAME` + `TWITCH_OAUTH_TOKEN`; optional `TWITCH_BOT_CLIENT_ID`, `TWITCH_BOT_ACCESS_TOKEN`, `TWITCH_BOT_REFRESH_TOKEN`. Mit Refresh-Token erneuert der Bot den Chat-Token selbst.

## Mehrere Kanäle
In `TWITCH_CHANNELS` mehrere Kanäle Komma-getrennt eintragen. Im Dashboard wählst du oben den Kanal; Einstellungen gelten pro Kanal.

## Token-Überwachung
45 Sekunden nach dem Start und danach alle 6 Stunden prüft der Bot die Tokens. Abgelaufene Access-Tokens werden automatisch erneuert; nur wenn das scheitert, erscheint eine Warnung in der Dashboard-Übersicht (dann neu autorisieren).
