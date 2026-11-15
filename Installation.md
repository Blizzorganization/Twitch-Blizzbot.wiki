# Installation

## Voraussetzungen
- Node.js (aktuelle LTS-Version); npm reicht, pnpm ist optional
- PostgreSQL (z. B. per `docker compose up -d` aus dem Projekt)
- Ein Twitch-Account für den Bot und eine Twitch-App (Client-ID/Secret)

## Schritte

```bash
cp configs/example.env configs/.env   # danach .env ausfüllen
docker compose up -d                  # Datenbank starten (falls Docker genutzt wird)
npm install     # oder: pnpm install
npm start       # oder: pnpm start
```

Das Dashboard ist danach unter `http://localhost:3080` erreichbar.
**Der erste angelegte Benutzer wird Haupt-Admin.** Bei der Ersteinrichtung wird zusätzlich der `WEB_ADMIN_TOKEN` aus der `.env` verlangt.

## Dashboard neu bauen
Nach Updates am Frontend:

```bash
npm run web:build   # oder: pnpm run web:build
```
Danach den Bot neu starten.

## Beenden
Den Prozess mit `Strg+C` beenden. Läuft noch eine alte Instanz, meldet der Bot beim Start `EADDRINUSE` (Port 3080 belegt) – dann die alte Instanz beenden.

## Altes Schema
Commands und Aliase liegen aus Kompatibilitätsgründen **mit führendem `!`** in der Datenbank (`!discord`). Fehlende Tabellen/Spalten legt der Bot beim Start selbst an.
