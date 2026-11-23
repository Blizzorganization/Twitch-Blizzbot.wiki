# Moderation

Dashboard: **Moderation → Blacklist / Filter / Auswertung**.

## Blacklist
`!addbl <0-10> <wort>` bzw. Dashboard. Die Zahl ist die Aktion (0–10, steigende Strenge). Die Liste lässt sich in einen Discord-Kanal schicken.

## Filter (pro Kanal)
- **Link-Filter** (mit eigenen Listen erlaubter Links und Domain-Endungen)
- `/me`-Nachrichten löschen
- **Spam-Filter** (standardmäßig aus, gilt nur für Nutzer ohne Rolle):
  - Caps (Standard 70 %, ab 10 Buchstaben)
  - Emote-Spam (Standard > 10 Emotes)
  - Wiederholungen (Standard 3× in 60 s)
  - Zeichen-Spam (Standard 15 gleiche Zeichen oder 60 % Sonderzeichen)
  - Erste-Nachricht-Filter (löscht Links in der allerersten Nachricht eines neuen Chatters)

## Link-Freigabe
`!permit <Name>` (5 Min), `!permit <Name> 30m`, `!permit <Name> stream`; `!unpermit <Name>`. Maximal 12 Stunden. Auch im Dashboard unter **Filter → Link-Freigaben**.

## Verify-Mods
Mit `TWITCH_PERMIT=true` und `configs/mods.txt` prüft der Bot Moderatoren gegen eine Liste.
