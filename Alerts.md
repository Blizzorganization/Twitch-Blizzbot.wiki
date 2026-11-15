# Alerts

Dashboard: **Chat → Alerts**. Texte für Sub, Resub, Bits, Raid, Einzel-Gift, Community-Gift, verlängerten Gift-Sub, Prime-Upgrade und **Hype Train**.

- Platzhalter z. B. `{user}`, `{months}`, `{bits}`, `{viewers}`, `{tier}`
- **Testen** sendet den Text mit Beispielwerten in den Chat
- **Auf Standard zurücksetzen** stellt den Originaltext wieder her
- Alerts kommen standardmäßig als normale Chatnachricht

## Hype Train
Nach dem Ende postet der Bot eine Zusammenfassung mit Level, Punkten und Top-Unterstützern. Benötigt den Scope `channel:read:hype_train` (neu autorisieren).

## Raid-Schutz
Optional automatischer Schutz bei Raids ab einer Mindest-Zuschauerzahl (Einstellung im Commands-Tab), ähnlich `!raid`.
