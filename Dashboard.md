# Dashboard

## Aufbau
**Übersicht**, **Chat** (Commands, Automessages, Zitate, Alerts), **Moderation** (Blacklist, Filter, Auswertung), **Community** (Loyalty, Aktionen), **Statistiken**, **Verwaltung** (nur Admins: Benutzer, Audit-Log, Sicherung).
Chat → Commands hat die Unterreiter Command, Counter, Timer, Botcommands. Auf dem Handy erscheinen die Hauptreiter als Auswahlmenü und Listen als einklappbare Karten.

## Übersicht
Zeigt Chat-Verbindung, Live-Status, Token, Module, Discord-Status und (für Admins) letzte Warnungen. Aktualisiert alle 15 Sekunden. Eine gelbe Warnung erscheint, wenn ein Modul an ist, aber seine Liste leer ist (Verify-Mods, Blacklist, Automessages, Begrüßungen).

## Rollen
| Rolle | Rechte |
|---|---|
| Haupt-Admin | alles, verwaltet Admins |
| Admin | Verwaltung, kann Haupt-Admin/Admins nicht ändern |
| Mitglied | Standardbereiche, kein Verwaltungsbereich |

Pro Benutzer lassen sich erlaubte Kanäle festlegen. Wird ein Passwort geändert oder ein Benutzer gelöscht, verlieren alte Anmeldungen sofort ihre Gültigkeit.

## Sicherheit
- `WEB_JWT_SECRET` ist Pflicht; `WEB_ADMIN_TOKEN` nur als Notfallzugang
- Anmelde-Begrenzung (429 bei zu vielen Fehlversuchen)
- Hinter einen HTTPS-Reverse-Proxy stellen und dann `WEB_TRUST_PROXY=true` setzen
