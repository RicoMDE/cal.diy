# Cal.diy – Übergabe für Claude

Stand 17. Dezember 2026. Die Übergabe basiert auf Upstream-`main` bei [`ae027bb70e`](https://github.com/calcom/cal.diy/commit/ae027bb70e) und den unten verlinkten GitHub-Issues. Der aktuelle Auftrag und die Regeln in [AGENTS.md](AGENTS.md) bestimmen, woran du arbeitest.

## Projekt und Einstiegspunkte

Cal.diy ist die MIT-lizenzierte Community-Edition von Cal.com für selbst gehostete Terminplanung. Der Kern umfasst öffentliche Buchungsseiten, Eventtypen, Verfügbarkeiten, Kalenderintegration sowie Bestätigung, Umbuchung und Stornierung von Terminen. Die Produktabgrenzung und Einrichtung stehen im [README](README.md). Bei älteren Verweisen auf Enterprise-Funktionen zuerst prüfen, ob der Pfad in Cal.diy tatsächlich ausgeliefert wird.

| Bereich | Einstiegspunkt |
| --- | --- |
| Next.js-Web-App und Buchungsoberfläche | [Routen](apps/web/app), [Web-Module](apps/web/modules), [Booker](packages/features/bookings/Booker/README.md) |
| Buchungslogik und Kalender | [Booking-Services](packages/features/bookings), [Kalender](packages/features/calendars), [Integrationen](packages/app-store) |
| API | [tRPC-Router](packages/trpc/server/routers), [API v2](apps/api/v2/README.md), [OpenAPI](docs/api-reference/v2/openapi.json) |
| Datenbank | [Prisma-Schema](packages/prisma/schema.prisma), [Migrationen](packages/prisma/migrations) |
| Oberfläche, Übersetzung und Einbettung | [UI-Komponenten](packages/ui/components), [englische Basisübersetzungen](packages/i18n/locales/en/common.json), [Embeds](packages/embeds/README.md) |
| Betrieb und Projektwissen | [Deployment](deploy/README.md), [Agenten-Dokumentation](agents/README.md), [Fachregeln](agents/knowledge-base.md) |

## Entwicklung und Prüfung

- Richte Node.js 22 wie in [CI](.github/actions/yarn-install/action.yml), Yarn 4.12.0 gemäß [package.json](package.json) und PostgreSQL ein. Installiere die Workspace-Abhängigkeiten mit `yarn install --immutable`. Lege `.env` lokal anhand von [.env.example](.env.example) an und verwende dort erzeugte Secrets.
- Nutze `yarn dx` für den lokalen Start mit Docker-Datenbank und Testdaten oder `yarn dev` für die Web-App bei eingerichteter Datenbank. Details stehen unter [Development](README.md#development).
- Prüfe TypeScript mit `yarn type-check:ci --force`, formatiere und linte mit Biome und führe passende Vitest-Tests mit `yarn test <Datei>` aus. Für Änderungen am Prisma-Schema ist `yarn prisma generate` relevant. Weitere Befehle und Freigabegrenzen stehen in [agents/commands.md](agents/commands.md) und [AGENTS.md](AGENTS.md).
- Änderungen entlang des bestehenden Buchungs- oder API-Flows umsetzen. Geschäftslogik gehört in Services, Datenzugriff in Repositories. Prisma-Abfragen verwenden gezielte `select`-Felder. API-v2-Importe aus Features oder tRPC laufen über `@calcom/platform-libraries`. Neue UI-Texte kommen in die englische Basisübersetzung.

## Erledigt und im Repository belegt

- **Stornierungsgrund pro Eventtyp.** Datenbankmigration, Einstellung im erweiterten Eventtyp-Tab, Anzeige im Stornierungsformular und serverseitige Pflichtfeldprüfung sind implementiert. Standard ist „nur für Gastgeber verpflichtend“. Der Server-Test deckt Fälle für Gastgeber und Gäste ab. [Implementierungsstand](specs/cancellation-reason-requirement/implementation.md), [Server-Tests](packages/features/bookings/lib/handleCancelBooking/test/handleCancelBooking.test.ts), [PR #26872](https://github.com/calcom/cal.diy/pull/26872)
- **Kalender-Overlay und Verfügbarkeitsdiagnose.** Beide Funktionen wurden auf Version 2 aktualisiert. Ein weiterer Fix unterdrückt Round-Robin-Slots, wenn ein fest zugeordneter Gastgeber keine freien Zeiten hat. [PR #30354](https://github.com/calcom/cal.diy/pull/30354), [PR #30328](https://github.com/calcom/cal.diy/pull/30328)
- **Buchungslogik und Benachrichtigungen.** Namen und Buchungsantworten werden in benutzerdefinierten Eventtiteln wörtlich eingesetzt. Die Gästesperrliste toleriert Leerzeichen, und Fehler bei Kalenderintegrationen verhindern den Versand von Buchungsbenachrichtigungen nicht mehr. [PR #30546](https://github.com/calcom/cal.diy/pull/30546), [PR #30461](https://github.com/calcom/cal.diy/pull/30461), [PR #30434](https://github.com/calcom/cal.diy/pull/30434)
- **Tooling und Bereinigung.** CI und Docker verwenden Node.js 22. Cal.diy veröffentlicht `@calcom/atoms` nicht mehr, und die ungenutzte Twilio-Dokumentation sowie zugehörige Konfiguration wurden entfernt. [PR #30416](https://github.com/calcom/cal.diy/pull/30416), [PR #30445](https://github.com/calcom/cal.diy/pull/30445), [PR #30442](https://github.com/calcom/cal.diy/pull/30442)

## Offen und als Nächstes prüfbar

- **Stornierungsgrund im Browser abschließend prüfen.** Die Spec markiert die Implementierung als abgeschlossen und führt die Ende-zu-Ende-Prüfung weiter als offen. Alle vier Einstellungen für Gastgeber und Gäste durchspielen. Pflichtfeld, Speichern der Eventtyp-Einstellung und den Hinweis „optional“ auch für Bestandsdaten prüfen. [Implementierungsstand](specs/cancellation-reason-requirement/implementation.md), [Design](specs/cancellation-reason-requirement/design.md)
- **Offene Fehler bei Stornierungen.** Die Stornierungsseite kann einen Bestätigungstitel zeigen. Die deutsche Stornierungsmail formatiert das Datum fehlerhaft, und die Textversion verweist noch auf Umbuchen und Stornieren. [#30767](https://github.com/calcom/cal.diy/issues/30767), [#30766](https://github.com/calcom/cal.diy/issues/30766), [#30765](https://github.com/calcom/cal.diy/issues/30765)
- **Offene Fehler auf der Buchungsseite.** Die Zeitzonensuche kann per Eingabetaste die falsche Zone wählen. Mehrere Buchungsfragetypen und der Schalter für das Kalender-Overlay haben laut Issues keinen zugänglichen Namen. [#30754](https://github.com/calcom/cal.diy/issues/30754), [#30755](https://github.com/calcom/cal.diy/issues/30755), [#30753](https://github.com/calcom/cal.diy/issues/30753)
- **Zurückgestellte Ideen.** Ein Pflichtgrund bei Umbuchungen, vordefinierte Stornierungsgründe und Auswertungen sind in der Spec vorgemerkt. [Future Work](specs/cancellation-reason-requirement/future-work.md)

Die Issues sind eine Auswahl aus dem öffentlichen Backlog. Prüfe ihren aktuellen Status und laufende PRs, bevor du eine Aufgabe übernimmst. [Offene Issues](https://github.com/calcom/cal.diy/issues?q=is%3Aissue%20is%3Aopen), [Offene PRs](https://github.com/calcom/cal.diy/pulls)

## Nächste Sitzung

Prüfe zuerst `git status --short --branch` und die letzten Commits. Lies bei Arbeiten am Stornierungsgrund zuerst die verlinkte Spec. Der [Spec-Workflow](SPEC-WORKFLOW.md) gilt bei ausdrücklichem Auftrag. Halte bei einer weiteren Übergabe den geprüften Commit, abgeschlossene Arbeiten, ausgeführte Prüfungen und verbleibende Blocker fest.
