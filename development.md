> Automatisch aus [`docs/development/README.md`](https://github.com/smart-village-solutions/sva-studio/blob/main/docs/development/README.md) veröffentlicht. Änderungen bitte im Repository vornehmen.

# Entwicklung

## Bereichsvertrag

| Merkmal        | Festlegung                                                                                                                |
| -------------- | ------------------------------------------------------------------------------------------------------------------------- |
| Zweck          | Lokales Setup, Entwicklungsabläufe, Teststrategie, technische Qualitätsregeln und implementierungsnahe Verträge           |
| Zielgruppe     | Entwicklerinnen und Entwickler, technische Reviewer und Maintainer                                                        |
| Autorität      | Führend für die praktische Umsetzung; Architekturentscheidungen bleiben den arc42-Seiten und kanonischen ADRs vorbehalten |
| Ownership      | Das Team beziehungsweise Package, das den beschriebenen Entwicklungs- oder Testpfad besitzt                               |
| Pflege-Trigger | Änderungen an Toolchain, Workspace-Struktur, lokalen Laufzeitprofilen, Tests, Entwicklungs-APIs oder Qualitäts-Gates      |

Neue implementierungsnahe Dokumentation wird hier abgelegt. Betriebsanleitungen gehören nach [Betrieb](operations), stabile Verträge nach [Referenz](reference) und Prozessregeln nach [Governance](governance).

## Einstieg und lokale Umgebung

- [Entwicklungs-Playbook](development--playbook)
- [Runtime-Profile und Betriebsmodi](development--runtime-profile-betrieb)
- [PostgreSQL-Setup](development--postgres-setup)
- [Redis-Setup für lokale Entwicklung](development--redis-setup)
- [Lokaler Dev-Auth-Modus](development--lokaler-dev-auth-modus)
- [Monitoring-Stack](development--monitoring-stack)
- [Observability Best Practices](development--observability-best-practices)
- [App-E2E- und Integrationstests](development--app-e2e-integration-testing)
- [Testing-Strategie](development--testing-strategy)
- [Testing und Coverage](development--testing-coverage)

## Server, IAM und Daten

- [IAM-Baseline-Seeding](development--iam-baseline-seeding)
- [IAM-Schlüsselmanagement-Strategie](development--iam-schluesselmanagement-strategie)
- [IAM-Server-Modularisierung](development--iam-server-modularization)
- [Permission-Denial-Vertrag](development--permission-denial-contract)
- [Plugin-Operations-Plattform](development--plugin-operations-platform)
- [SVA-Mainserver-Runbook für Entwicklung](development--runbook-sva-mainserver)
- [Server-Package-Runtime-Guards](development--server-package-runtime-guards)
- [Studio-DB-Schema](development--studio-db-schema)
- [SQL-Snapshot des Studio-DB-Schemas (Quellartefakt)](https://github.com/smart-village-solutions/sva-studio/blob/main/docs/development/studio-db-schema-final.sql "Quellartefakt im Repository")
- [Waste-Management-Portierungsstrategie](development--waste-management-portierungsstrategie)

## Studio-UI und Interaktionsverträge

### Studio-Patterns

Die Patterns beschreiben wiederkehrende Aufgaben und den Ablauf über mehrere Ansichten oder Zustände hinweg. Sie dienen als Gestaltungsleitlinien für Studio und seine Plugins.

Der [Flächenstandard](development--studio-uebersichts-und-detailseiten-standard#flächen-und-ihre-aufgaben) beschreibt, welche Bereiche Übersichts-, Anlage- und Detailseiten brauchen und welche Aufgaben diese Bereiche übernehmen.

| Aufgabe                                                                           | Pattern                                                                                                                                                                                                                                                                     |
| --------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Eine Übersicht oder einen Listenreiter aufbauen                                   | [Seitenkopf und Arbeitsfläche](development--studio-uebersichts-und-detailseiten-standard#flächen-und-ihre-aufgaben) · [Tabpanel und Aktionsleiste](development--studio-list-page-standard#tabpanel-als-eigenständiger-arbeitsbereich)                                       |
| Einen Detailreiter mit Eingaben gestalten                                         | [Detailreiter und fachliche Aktionsflächen](development--studio-uebersichts-und-detailseiten-standard#detailreiter-tabpanels-und-fachliche-aktionsflächen)                                                                                                                  |
| Einen Datensatz prüfen oder bearbeiten und zur Liste zurückkehren                 | [Vom Datensatz in der Liste zur Detailseite und zurück](development--studio-uebersichts-und-detailseiten-standard#vom-datensatz-in-der-liste-zur-detailseite-und-zurück)                                                                                                    |
| Eine Bearbeitung abschließen oder den gespeicherten Stand wiederherstellen        | [Änderungen speichern oder verwerfen](development--studio-uebersichts-und-detailseiten-standard#änderungen-speichern-oder-verwerfen) · [Position der Speicheraktion](development--studio-uebersichts-und-detailseiten-standard#primäraktion-auf-langen-bearbeitungsflächen) |
| Einen Inhalt prüfen und für die Ausgabe bereitstellen                             | [Vorschauen, freigeben und veröffentlichen](development--studio-uebersichts-und-detailseiten-standard#vorschauen-freigeben-und-veröffentlichen)                                                                                                                             |
| Eine Liste eingrenzen und durch die Ergebnisse blättern                           | [Filtern und suchen](development--studio-list-page-standard#filter-und-suche) · [Blättern](development--studio-list-page-standard#pagination)                                                                                                                               |
| Mehrere Datensätze auswählen und gemeinsam bearbeiten                             | [Mehrere Datensätze bearbeiten](development--studio-list-page-standard#mehrere-datensätze-bearbeiten)                                                                                                                                                                       |
| Einen gestarteten Vorgang später wiederfinden und mit dem Ergebnis weiterarbeiten | [Einen Vorgang verfolgen und wieder aufnehmen](development--action-feedback#einen-vorgang-verfolgen-und-wieder-aufnehmen)                                                                                                                                                   |
| Auf Ergebnisse warten oder nach einem Fehler weiterarbeiten                       | [Laden, leere Trefferlisten und Fehler](development--studio-list-page-standard#laden-leere-trefferlisten-und-fehler) · [Speicherfeedback](development--studio-save-feedback)                                                                                                |

Die [Figma-Themenübersicht „04 · Muster“](https://www.figma.com/design/TpqaB3bLGPK73ypkj7oE8G/Designsystem-SVA-Studio?node-id=119-581) ergänzt die Regeln mit editierbaren Beispielen. Die hier verlinkten Abschnitte halten die Kriterien für die Umsetzung und Abnahme fest.

#### Klickbare Studio-Muster

Im [lokalen Studio](development--runtime-profile-betrieb) und im gemeinsamen Dev öffnet **Studio-Muster** in der normalen Seitenleiste den Komponentenkatalog (`/ui-patterns`). Im Katalog sind die Beispiele dort nach Themen gruppiert. Die Musterübersicht bietet eine Suche und verweist auf die zuständigen Fachplugins. Ein bestimmter Zustand ist direkt verlinkbar, etwa `/ui-patterns?example=button&state=disabled`. Der Nachrichtenentwurf zeigt Liste, Detailansicht, Speicherfeedback und Rückweg mit synthetischen Beispieldaten.

Der Katalog liegt bei der [Studio-App (Quellartefakt)](https://github.com/smart-village-solutions/sva-studio/blob/main/apps/sva-studio-react/src/components/ui-patterns/catalog.ts "Quellartefakt im Repository"). Neue öffentliche UI-Bausteine erhalten dort ein Beispiel oder eine Zuordnung zum Beispiel, in dem sie zusammenspielen. Der vorhandene Vitest-Lauf prüft die Zuordnung gegen die öffentlichen Laufzeitexports. Varianten werden über die gemeinsamen Komponenten und deren Props gezeigt. Figma-Verweise ergänzen das laufende Beispiel.

Die **Plugin-Inventur** auf der Musterübersicht verlinkt Vorschläge für gemeinsame Muster mit ihrer Implementierung in den Plugins und verweist auf bereits klickbare Beispiele. Das linkbare Beispiel `/ui-patterns?example=repeatable-fields` zeigt, wie Linkzeilen hinzugefügt, verschoben und entfernt werden.

Die Rollenverwaltung zeigt dieselben Bausteine im Fachkontext. Die [Rollenliste (Quellartefakt)](https://github.com/smart-village-solutions/sva-studio/blob/main/apps/sva-studio-react/src/routes/admin/roles/-roles-page.tsx "Quellartefakt im Repository") verwendet `StudioListPageTemplate` und `StudioDataTable`. Die [Rollendetailseite (Quellartefakt)](https://github.com/smart-village-solutions/sva-studio/blob/main/apps/sva-studio-react/src/routes/admin/roles/-role-detail-page.tsx "Quellartefakt im Repository") verwendet `StudioDetailPageTemplate`, `StudioSaveButton` und `StudioPersistentFormError`.

Ein Beispiel für einen aufgabenbezogenen Pattern-Katalog sind die [Carbon Design System Patterns](https://www.carbondesignsystem.com/building-blocks/core/patterns/overview).

### Standards und weitere Referenzen

- [Briefing zur Vervollständigung des Figma-Designsystems](development--designsystem-figma-briefing)
- [Entwicklungsbriefing: Statushinweise im Abfallkalender (L19)](development--abfallkalender-status-entwicklungsbriefing)
- [SSF-Administration: Navigation, Seiten und Speicherung](development--ssf-v2-inhaltsverwaltung-ui)
- [Action Feedback](development--action-feedback)
- [Builder.io lokal bearbeiten](development--builder-io-local-editing)
- [Studio-Form-Migrationsinventur](development--studio-form-migrationsinventur)
- [Studio-Foundations-Governance](development--studio-foundations-governance)
- [Browser-Testgrundlage für Studio-Instanzen](development--studio-instanz-browser-testgrundlage)
- [Standard für Studio-Listen](development--studio-list-page-standard)
- [Inventar der Speicheraktionen](development--studio-save-action-inventory)
- [Feedback für Studio-Speicheraktionen](development--studio-save-feedback)
- [Standard für Übersichts- und Detailseiten](development--studio-uebersichts-und-detailseiten-standard)
- [UI-Shell und Theming](development--ui-shell-theming)

## Qualität, Reviews und Werkzeuge

- [Komplexitäts- und Qualitätsgovernance](development--complexity-quality-governance)
- [Dokumentations-Integritätsgate](development--dokumentations-integritaetsgate)
- [Fallow-Agent-Integration](development--fallow-agent-integration)
- [Fast-Check-Hotspots](development--fast-check-hotspots)
- [Improve-Agent-Integration](development--improve-agent-integration)
- [pnpm-Supply-Chain-Härtung](development--pnpm-supply-chain-hardening)
- [Lokale Bearbeitung des Projektberichts](development--project-report-lokale-bearbeitung)
- [QS-Mindeststandard](development--qs-mindeststandard-sva-studio)
- [Review-Agent-Governance](development--review-agent-governance)
- [System-Assurance für risikoreiche Großvorhaben](development--system-assurance)
- [SonarCloud Security Hotspots](development--sonarcloud-security-hotspots)
- [IAM-Admin-Exploration](development--admin-exploration)

## Migrierte Anleitungen und lokale Setups

- [Accessibility](development--accessibility)
- [i18n-Key-Konventionen für die Account-UI](development--i18n-key-konventionen-account-ui)
- [i18n-Abdeckung für Account- und Admin-UI](development--iam-i18n-abdeckung)
- [Lokale Entwicklung mit Instanz-Registry](development--instance-registry-local-development)
- [Keycloak-Login-Theme `sva-kern2`](development--keycloak-login-theme-kern2)
- [Keycloak-Theme `MQGB-Keycloak`](development--keycloak-mqgb-theme)
- [Lokale Instanz-Datenbank initialisieren](development--lokale-instanz-db-initialisierung)
- [Mainserver-DataProvider-Autorenschaft](development--mainserver-data-provider-authoring)
- [Migration auf namespaced Plugin-Action-IDs](development--plugin-action-migration)
- [Plugin-Entwicklung im Studio](development--plugin-development)
- [Redis-Setup für lokale Entwicklung](development--redis-setup)

Die vollständige Alt-/Neu-Pfadzuordnung steht im [Migrationsnachweis](governance--dokumentationsmigration).

## Benachbarte Bereiche

[Dokumentationsübersicht](dokumentation) · [Betrieb](operations) · [Referenz](reference) · [Governance](governance) · [Architektur](architecture)

## Gemeinsame Formularbausteine

- [Datumseingabe mit Tastatur und Kalender](development--datumseingabe)
