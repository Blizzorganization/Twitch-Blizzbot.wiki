# Automessages und Timer

## Automessages
Dashboard: **Chat → Automessages**. Pro Kanal gibt es ein Intervall (Minuten) und die Option „nur wenn live“.

- Nachrichten laufen standardmäßig **reihum** in einer gemeinsamen Liste.
- **Einzeln:** Mit dem Haken „Einzeln“ (oder `!automessage einzeln <Nr> an|aus`) bekommt eine Nachricht einen **eigenen Timer** und hängt nicht an der Rotation.
- Pro Kanal wird in einem 30-Sekunden-Takt höchstens **eine** Nachricht gesendet.
- Bedingungen: nur wenn live, Mindest-Zuschauerzahl, Mindest-Chatnachrichten seit der letzten Nachricht.

## Timer (Erinnerungen)
Chat: `!timer 10m Pause vorbei` → nach Ablauf „⏰ Pause vorbei (Timer von <Name>)“.
Dauer: `10m`, `1h30m`, `90s`, `1:30` oder nur Zahl (= Minuten); max. 24 Stunden, höchstens 10 pro Kanal.
`!timer list`, `!timer cancel <Nr>`, `!timer clear`.
Dashboard: **Chat → Commands → Timer** (mit Live-Countdown und Schalter für das Modul). Timer überstehen einen Neustart.
