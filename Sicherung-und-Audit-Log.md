# Sicherung und Audit-Log

## Sicherung (Verwaltung → Sicherung)
Export und Import als JSON, pro Kanal.
- **Enthalten:** Commands, Aliase, eingebaute Commands, Counter, Blacklist, Automessages, Zitate, Alert-Texte, Kanal-Einstellungen
- **Nicht enthalten:** Twitch-Zugänge, Dashboard-Benutzer, XP/Punkte/Watchtime, Aktionen-Verlauf, Audit-Log
- Modi: *Zusammenführen* oder *Ersetzen*; die **Vorschau** zeigt vorher, was passiert

## Audit-Log (Verwaltung → Audit-Log)
Einträge werden nach 7 Tagen gelöscht (einstellbar mit `AUDIT_LOG_DAYS` in der `.env`, 1–365; Neustart nötig, kein Neubauen des Dashboards). Auch das Ein-/Ausschalten von Modulen (Blacklist, Filter, Verify-Mods, Level/XP, Punkte, Watchtime, Rewards, Begrüßungen, Timer, Automessages, Discord) und das Entfernen von Twitch-Tokens wird protokolliert.

Protokolliert, wer wann was angelegt, geändert oder gelöscht hat (Commands, Aliase, Zähler, Zitate, Aktionen, Benutzer) – egal ob über Dashboard, Twitch-Chat `(Twitch)` oder Discord `(Discord)`. Filter nach Benutzer, Ziel, Kanal, Aktion und Typ.
