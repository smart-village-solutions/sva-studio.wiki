> Automatisch aus [`docs/architecture/README.md`](https://github.com/smart-village-solutions/sva-studio/blob/main/docs/architecture/README.md) veröffentlicht. Änderungen bitte im Repository vornehmen.

# Architekturübersicht (arc42)

Diese Übersicht ist der verpflichtende Einstiegspunkt für Architektur- und Systemdokumentation.
Alle Architekturinformationen werden arc42-konform in den Abschnitten 1-12 gepflegt.

## Arc42-Struktur

| Abschnitt                           | Datei                                                                             | Mindestinhalte                                                  | Pflege-Trigger                                             |
| ----------------------------------- | --------------------------------------------------------------------------------- | --------------------------------------------------------------- | ---------------------------------------------------------- |
| 1. Einführung und Ziele             | [01 – Einführung und Ziele](architecture--01-introduction-and-goals)              | Systemzweck, Stakeholder, Top-3 Architekturziele                | Änderung von Produktzielen, Scope oder Zielgruppen         |
| 2. Randbedingungen                  | [02 – Randbedingungen](architecture--02-constraints)                              | Technische, organisatorische, regulatorische Constraints        | Neue Vorgaben (Security, Compliance, Plattform, Budget)    |
| 3. Kontext und Scope                | [03 – Kontext und Scope](architecture--03-context-and-scope)                      | Systemkontext, externe Schnittstellen, fachliche Grenzen        | Neue Integrationen, geänderte Verantwortungsgrenzen        |
| 4. Lösungsstrategie                 | [04 – Lösungsstrategie](architecture--04-solution-strategy)                       | Leitprinzipien, Architekturtreiber, strategische Entscheidungen | Neue Leitentscheidungen oder geänderte Zielarchitektur     |
| 5. Bausteinsicht                    | [05 – Bausteinsicht](architecture--05-building-block-view)                        | Module/Packages, Verantwortlichkeiten, Abhängigkeiten           | Neue Module, geänderte Modulgrenzen                        |
| 6. Laufzeitsicht                    | [06 – Laufzeitsicht](architecture--06-runtime-view)                               | Wichtige Szenarien/Sequenzen, Request-Flows                     | Geänderte Flows, neue kritische Laufzeitszenarien          |
| 7. Verteilungssicht                 | [07 – Verteilungssicht](architecture--07-deployment-view)                         | Deployment-Topologie, Umgebungen, Betriebsgrenzen               | Neue Laufzeitumgebungen, Infra- oder Deployment-Änderungen |
| 8. Querschnittliche Konzepte        | [08 – Querschnittliche Konzepte](architecture--08-cross-cutting-concepts)         | Security, Logging, Observability, Fehlerbehandlung, i18n, A11y  | Änderung cross-cutting Policies oder Patterns              |
| 9. Architekturentscheidungen        | [09 – Architekturentscheidungen](architecture--09-architecture-decisions)         | Relevante ADR-Liste, Status und Verweise                        | Neue/aktualisierte ADRs                                    |
| 10. Qualitätsanforderungen          | [10 – Qualitätsanforderungen](architecture--10-quality-requirements)              | Qualitätsziele, Szenarien, Metriken                             | Neue Qualitätsziele oder geänderte Priorisierung           |
| 11. Risiken und technische Schulden | [11 – Risiken und technische Schulden](architecture--11-risks-and-technical-debt) | Architektur-Risiken, Schulden, Gegenmaßnahmen                   | Neue Risiken, geänderte Risikobewertung                    |
| 12. Glossar                         | [12 – Glossar](architecture--12-glossary)                                         | Einheitliche Begriffe, Abkürzungen, Definitionen                | Neue zentrale Begriffe oder uneinheitliche Terminologie    |

Der einzige normative Bedienablauf für Studio-Rollouts nach Dev, Staging und Production ist der [kanonische Studio-Rollout](guides--studio-rollout-process). Die arc42-Abschnitte erklären Architektur und Begründung, definieren aber keinen zweiten Operatorpfad.

## Pflege-Regeln

- Architektur- oder Systemänderungen in PRs müssen die betroffenen arc42-Abschnitte aktualisieren oder eine begründete Abweichung dokumentieren.
- OpenSpec-Changes mit Architekturwirkung müssen betroffene arc42-Abschnitte in `proposal.md` und `tasks.md` referenzieren.
- Architekturentscheidungen werden als ADR unter `../adr/` dokumentiert und in Abschnitt 9 verlinkt.
- Referenzen sollen konsistent und klickbar sein (Dateipfade statt Freitext).
- Bei Änderungen am Datenmodell oder an DB-Laufzeitverträgen zusätzlich immer den kanonischen Schema-Snapshot `../development/studio-db-schema-final.sql` und die Übersicht `../development/studio-db-schema.md` prüfen und fortschreiben.
- Änderungen in IAM, Rollen-Sync, ABAC/RBAC oder Data-Subject-Rights müssen die Abschnitte 04, 05, 06 und 08 explizit prüfen und die betroffenen Dateien aktualisieren.
- Änderungen an sicherheitskritischer oder domänenkritischer Logik müssen mindestens Abschnitt 05 oder 08 fortschreiben; "keine Architekturwirkung" ist zu begründen.
- Neue oder geänderte IAM-Patterns benötigen eine ADR unter `../adr/` und einen Nachtrag in `./09-architecture-decisions.md`.

## Bestehende Architekturdokumente

- [Routing](architecture--routing-architecture)
- [SSF-Control-Plane im SVA Studio: Zielbild](architecture--ssf-studio-control-plane-zielbild)
- [Kontextbezogene Anwenderdokumentation](architecture--contextual-user-documentation)
- [Logging und Observability](architecture--logging-architecture)
- [Session-Analyse](architecture--session-management-analysis)
- [IAM-Service-Architektur](architecture--iam-service-architektur)
- [IAM-Autorisierungsmodell: Zielbild](architecture--iam-autorisierungsmodell-zielbild)
- [Keycloak-Serviceidentitäten und Berechtigungen: Zielbild](architecture--keycloak-serviceidentitaeten-und-berechtigungen)
- [IAM-Datenklassifizierung](architecture--iam-datenklassifizierung)
- [Datenbankschema-Übersicht](development--studio-db-schema)
- [Datenbankschema-Snapshot (Soll-Stand) (Quellartefakt)](https://github.com/smart-village-solutions/sva-studio/blob/main/docs/development/studio-db-schema-final.sql "Quellartefakt im Repository")
- [Package-Zielarchitektur](architecture--package-zielarchitektur)
- [Package-Gesamtübersicht](architecture--package-gesamtuebersicht)
- [Übersicht typischer Request-Flüsse](architecture--request-flow-szenarien)
- [Übersicht fachlicher Zuständigkeiten](architecture--fachliche-zustaendigkeiten)
- [ADRs](adr)
