> Automatisch aus [`docs/README.md`](https://github.com/smart-village-solutions/sva-studio/blob/main/docs/README.md) veröffentlicht. Änderungen bitte im Repository vornehmen.

# Dokumentationsübersicht

Diese Seite ist der zentrale Einstieg in die lokale Projekt- und Betriebsdokumentation des SVA Studios. Sie führt zu den aktuell maßgeblichen Quellen und grenzt diese von zeitgebundenen Nachweisen, generierten Artefakten und der separat veröffentlichten Anwenderdokumentation ab.

## Schnellstart nach Rolle

| Wenn du ...                                         | Lies zuerst                                                     | Danach meist relevant                                                                                                                    |
| --------------------------------------------------- | --------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------- |
| das System verstehen willst                         | [Architekturübersicht](architecture)                            | [ADRs](adr), [Monorepo-Struktur](reference--monorepo)                                                                                    |
| lokal entwickeln oder testen willst                 | [Bereich Entwicklung](development)                              | [Runtime-Profile](development--runtime-profile-betrieb), [Testing-Strategie](development--testing-strategy)                              |
| Dev, Staging oder Production ausrollen willst       | [Kanonischer Studio-Rollout](guides--studio-rollout-process)    | [Bereich Betrieb](operations), [Deployment-Übersicht](operations--deployment-overview)                                                   |
| Swarm-Infrastruktur oder einen Incident bearbeitest | [Bereich Betrieb](operations)                                   | [Monitoring-Stack](development--monitoring-stack), [Incident Response](operations--incident-response)                                    |
| Security oder Datenschutz prüfst                    | [Bereich Governance](governance)                                | [Security Policy](governance--security-policy), [Datenschutz-Compliance](governance--datenschutz-compliance-evidence-playbook)           |
| IAM-spezifische Abläufe oder Verträge suchst        | [Bereich Referenz](reference)                                   | [IAM-Service-API](reference--iam-service-api-dokumentation), [IAM-Service-Architektur](architecture--iam-service-architektur)            |
| Architekturentscheidungen nachvollziehen willst     | [Kanonischer ADR-Index](adr)                                    | [arc42-Abschnitt 9](architecture--09-architecture-decisions)                                                                             |
| einen PR oder Review vorbereitest                   | [Review-Agent-Governance](development--review-agent-governance) | [Merge- und Review-Gates](governance--merge-review-gates), [Evidenz- und Abnahmeprotokoll](governance--evidence-and-acceptance-protocol) |

## Aktuelle Wissensbasis

| Bereich                     | Zweck                                                             | Maßgeblicher Einstieg                                                                                                                            |
| --------------------------- | ----------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------ |
| Architektur                 | arc42-Systemdokumentation und architekturspezifische Vertiefungen | [Architekturübersicht](architecture)                                                                                                             |
| Architekturentscheidungen   | kanonische Architecture Decision Records                          | [ADR-Index](adr)                                                                                                                                 |
| Entwicklung                 | lokales Setup, Testing, Monitoring und Entwicklungsstandards      | [Bereichsindex Entwicklung](development)                                                                                                         |
| Betrieb und Runbooks        | Deployment, Diagnose, Recovery und fachliche Betriebsabläufe      | [Bereichsindex Betrieb](operations)                                                                                                              |
| Technische Referenz         | stabile Verträge, Datenmodelle und Nachschlagewerke               | [Bereichsindex Referenz](reference)                                                                                                              |
| API-Referenz                | maschinenlesbare Schnittstellenverträge                           | [IAM API v1 (Quellartefakt)](https://github.com/smart-village-solutions/sva-studio/blob/main/docs/api/iam-v1.yaml "Quellartefakt im Repository") |
| Governance                  | Delivery-, Review- und Projektregeln                              | [Bereichsindex Governance](governance)                                                                                                           |
| Monorepo und Routing        | Paketgrenzen, Workspace-Struktur und Routingkonzept               | [Monorepo-Struktur](reference--monorepo), [Routing](reference--routing)                                                                          |
| Plattform und lokales Setup | Browser-Kompatibilität und lokale Redis-Infrastruktur             | [Browser-Unterstützung](reference--browser-support), [Redis-Setup](development--redis-setup)                                                     |

Der fachlich freigegebene Integrationsentwurf für SSF ist im [Studio–SSF-Vertrag für Runtime-Konfiguration V1](api--ssf-studio-runtime-konfigurationsvertrag-v1) dokumentiert; ergänzend steht eine [englische Übersetzung](api--ssf-studio-runtime-configuration-contract-v1-en) zur Verfügung.

Das [SSF-Login-Mandantenverzeichnis V1](api--ssf-admin-login-mandanten-v1) liefert aktive Mandanten mit ID, Bezeichnung, Realm und Tenant-Studio-URL für den SSF-eigenen Login.

The [SSF recording directory V2](api--ssf-recording-directory-v2) supplies
live eligible recording permission holders and reviewer competence languages.
Its [schema (Quellartefakt)](https://github.com/smart-village-solutions/sva-studio/blob/main/docs/api/ssf-recording-directory-v2.schema.json "Quellartefakt im Repository") and
[synthetic example (Quellartefakt)](https://github.com/smart-village-solutions/sva-studio/blob/main/docs/api/ssf-recording-directory-v2.example.json "Quellartefakt im Repository") complement
the recording policy in runtime configuration. Ownership and authentication
boundaries are recorded in [ADR-071](adr--adr-071-recording-policy-and-tenant-authentication).

Das SSF-V2-Zielbild beschreibt zwei neue Endpunkte:
[Installationsinhalte vor der Mandantenauswahl (Quellartefakt)](https://github.com/smart-village-solutions/sva-studio/blob/main/docs/api/ssf-installation-content-v2.schema.json "Quellartefakt im Repository")
mit [Beispiel (Quellartefakt)](https://github.com/smart-village-solutions/sva-studio/blob/main/docs/api/ssf-installation-content-v2.example.json "Quellartefakt im Repository") und
[mandantenbezogene Runtime-Konfiguration (Quellartefakt)](https://github.com/smart-village-solutions/sva-studio/blob/main/docs/api/ssf-runtime-configuration-v2.schema.json "Quellartefakt im Repository")
mit [Beispiel (Quellartefakt)](https://github.com/smart-village-solutions/sva-studio/blob/main/docs/api/ssf-runtime-configuration-v2.example.json "Quellartefakt im Repository").
Die Umsetzung folgt separat; V1 bleibt bis zur Umstellung von SSF bestehen.

Die kontrollierte Inhaltsmigration ist im [Migrationsnachweis](governance--dokumentationsmigration) dokumentiert. Unter `docs/guides/` verbleibt ausschließlich der [kanonische Studio-Rollout](guides--studio-rollout-process) als stabiler Kompatibilitätsanker und einzige verbindliche Bedienanleitung für reguläre Rollouts nach Dev, Staging und Production.

## Nicht Teil der aktuellen Wissensbasis

Die folgenden Bereiche bleiben aus Nachweis-, Automations- oder historischen Gründen versioniert, sind aber keine aktuellen Bedien-, Entwicklungs- oder Architekturhandbücher:

- `changelog/`: generierte Delivery-Daten
- `reports/`: zeitgebundene Analysen und Verifikationen
- `pr/`: PR-bezogene Begleitunterlagen
- `staging/`: historische Zwischenstände
- `superpowers/`: historische Arbeits- und Implementierungspläne
- `architecture/decisions/`: Legacy-ADR-Serie mit überschneidenden Nummern; maßgeblich ist ausschließlich der [kanonische ADR-Index](adr)

Diese Bereiche werden nicht in die lokale Wiki-Wissensbasis übernommen. Aktuelle Dokumentation darf sie als Evidenz referenzieren, aber nicht als führende normative Quelle verwenden.

## Externe Anwenderdokumentation

`user-documentation/` enthält den Studio-seitigen Katalog-, Übergabe- und Synchronisationsvertrag für das eigenständige Repository der Anwenderdokumentation. Die dortigen Startermaterialien und der Seitenkatalog gehören nicht zur lokalen Projekt-Wissensbasis und werden über einen separaten Dokumentationsprozess gepflegt. Technische Details stehen im [Integrationsvertrag der Anwenderdokumentation im Repository](https://github.com/smart-village-solutions/sva-studio/blob/main/docs/user-documentation/README.md).

## Kanonische übergreifende Leitfäden

- [Studio-Rollout](guides--studio-rollout-process)
- [Runtime-Profile und Betriebsmodi](development--runtime-profile-betrieb)
- [Security Policy](governance--security-policy)
- [Incident Response](operations--incident-response)
- [Troubleshooting](operations--troubleshooting)
- [Testing-Strategie](development--testing-strategy)
- [Testing und Coverage](development--testing-coverage)
- [Plugin-Entwicklung](development--plugin-development)
- [Accessibility](development--accessibility)
- [Studio-Seitenstandard](development--studio-uebersichts-und-detailseiten-standard)

## Pflegehinweise

- Neue aktuelle Dokumentation wird einem der Bereichsindizes [Entwicklung](development), [Betrieb](operations), [Referenz](reference), [Governance](governance), [Architektur](architecture) oder [ADRs](adr) zugeordnet.
- `docs/guides/` enthält ausschließlich den stabilen Rolloutpfad und nimmt keine neuen allgemeinen Dokumente auf.
- Architektur- oder Systemänderungen aktualisieren die betroffenen arc42-Abschnitte unter [Architektur](architecture).
- Neue oder geänderte Architekturentscheidungen liegen ausschließlich unter `adr/` und werden im [ADR-Index](adr) sowie in [arc42 Abschnitt 9](architecture--09-architecture-decisions) referenziert.
- Der [kanonische Studio-Rollout](guides--studio-rollout-process) bleibt die einzige normative Bedienanleitung für reguläre Studio-Rollouts.
- Flüchtige Workspace-Bestandszahlen gehören nicht in diesen Einstieg. Die aktuelle Projektliste wird bei Bedarf mit `pnpm nx show projects` ermittelt.
- Historische Dokumente werden nicht stillschweigend zu aktuellen Anleitungen erklärt; weiterhin gültige Aussagen werden in die zuständige aktuelle Quelle übernommen.
