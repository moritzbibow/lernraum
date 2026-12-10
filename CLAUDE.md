@AGENTS.md

# Lernraum – Hinweise für die Arbeit am Code

Persönliches Lerntool (Next.js 16 + SQLite). Inhalte kommen ausschließlich über Claude (MCP/REST); die UI liest, spielt/bearbeitet Quizze und verwaltet. UI-Texte sind Deutsch.

## Befehle

- `npm run dev` (Passwort lokal: `lernraum`), `npm run build`, `npm test`, `npm run test:e2e`, `npm run lint`, `npm run typecheck`
- MCP/OAuth-Integrationstest gegen laufende Instanz: `LERNRAUM_URL=… LERNRAUM_API_TOKEN=… node tests/integration/mcp-oauth.mjs`
- Schema ändern: `lib/db/schema.ts` anpassen → `npm run db:generate` → Migration in `drizzle/` committen
- Inhaltsformat ändern: `lib/content/format-guide.ts` → `npm run docs:format`

## Konventionen

- **Fachlogik nur in `lib/services/`.** UI-Aktionen (`lib/actions/`, `'use server'`, prüfen `assertSession`), REST (`app/api/`, `withApi`) und MCP (`lib/mcp/server.ts`) sind dünne Hüllen darum.
- Zeitstempel sind Epoch-Millisekunden. Löschen ist soft (`deletedAt` = Batch-ID für „Rückgängig“), `purgeDeleted` räumt nach 7 Tagen auf.
- Seiten-URLs entstehen aus Slugs (`lib/services/library.ts`); stabile Kurzlinks `/p/<id>`.
- Validierung mit zod v4 (`lib/validation/content.ts`), Fehlermeldungen deutsch und mit Pfad – sie gehen an Claude zurück.
- Design: Tokens in `app/globals.css` (`[data-theme]`), Komponenten mit CSS-Modulen. Maße stammen aus `design/` – dort gilt `box-sizing: content-box` (z. B. Sidebar 268 px + Padding = 305 px).
- Next.js 16: `proxy.ts` statt Middleware, `params`/`cookies()` sind async. Vor Änderungen an Next-APIs die Doku in `node_modules/next/dist/docs/` lesen.

## Betrieb

- Läuft produktiv auf Moritz' Hostinger-VPS unter `/opt/lernraum` als Docker-Container hinter einem vorhandenen Traefik (Host-Netzwerk; Anbindung erkennt `scripts/setup-vps.sh`). Branch `main`.
- Updates: Commit + Push auf `main`, dann führt Moritz in der Webkonsole `./scripts/deploy.sh` aus (holt Code, baut, startet, prüft Domain/Routing/Zertifikat). Claude hat keinen Shell-Zugang zum VPS.
- Inhalte liegen nur in der SQLite-Datenbank auf dem VPS (`/opt/lernraum/data`, nächtliche Backups in `data/backups`), nie im Repo. Lesen/Einspeisen über den Lernraum-MCP-Connector (`list_tree`, `get_page`, `ingest_page`, …).
- Repo ist öffentlich: keine Domain, IP, Passwörter oder Tokens committen. Geheimnisse stehen nur in `.env` auf dem VPS.

## Verhalten, das bewusst so ist

- Einspeisen (`ingestChecked` in `lib/services/ingest.ts`): Mermaid-Blöcke werden mit Mermaids Parser geprüft (`lib/content/mermaid-check.ts`) und bei Fehlern abgelehnt; MC-Antworten werden gemischt, erratbare Muster als `warnings` an Claude gemeldet (`lib/services/quiz-quality.ts`).
- Der Quiz-Player mischt MC-Antworten pro Durchlauf (Seed vom Server, `lib/shuffle.ts`) und prüft per Antwort-ID. Der Quiz-Editor mischt nicht.
- Quiz-Regeln für Claude stehen in `lib/content/format-guide.ts` (`FORMAT_GUIDE`, `SERVER_INSTRUCTIONS`).

## Fallstricke (schon einmal passiert)

- Mermaid-Quelltext nie als mdast-Text erzeugen: `trimLines` entfernt die Einrückung (Mindmaps brechen). Deshalb `data.hChildren` in `markdown.ts`.
- Die globale Klasse `.label` gilt nicht innerhalb von SVGs – Mermaid nutzt `class="label"` selbst.
- Docker: `npm ci --ignore-scripts`, sonst startet npm für better-sqlite3 `node-gyp` (im Slim-Image fehlt ein Compiler); das Paket bringt fertige Binaries mit.
- Ergebnisse von Server Actions lösen `revalidatePath` aus – Client-Zustand, der den Stand *vor* der Aktion zeigen soll, beim Start festhalten (siehe „Letztes Mal“ im QuizPlayer).
