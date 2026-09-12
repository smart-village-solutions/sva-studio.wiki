> Automatisch aus [`docs/operations/README.md`](https://github.com/smart-village-solutions/sva-studio/blob/main/docs/operations/README.md) veröffentlicht. Änderungen bitte im Repository vornehmen.

# Betrieb

## Bereichsvertrag

| Merkmal        | Festlegung                                                                                                                                                                     |
| -------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| Zweck          | Ausführungssichere Runbooks für Deployment, Diagnose, Incident Response, Recovery und fachliche Betriebsabläufe                                                                |
| Zielgruppe     | Operatoren, On-Call-Verantwortliche, Release-Verantwortliche und technische Maintainer                                                                                         |
| Autorität      | Führend für konkrete Betriebsabläufe; der einzige normative reguläre Studio-Rollout bleibt dauerhaft [`docs/guides/studio-rollout-process.md`](guides--studio-rollout-process) |
| Ownership      | Das Team, das den beschriebenen Dienst oder Betriebsablauf verantwortet                                                                                                        |
| Pflege-Trigger | Änderungen an Deployment, Runtime-Konfiguration, Infrastruktur, Alarmierung, Recovery, Backup oder operativen Fachabläufen                                                     |

Die Dokumente unterscheiden bewusst zwischen Überblick, technischer Infrastruktur, ausführbaren Runbooks und historisch gekennzeichneten Recovery-Pfaden. Keines dieser Dokumente ersetzt den kanonischen regulären Studio-Rollout.

## Aktuelle betriebliche Einstiege

- [Kanonischer Studio-Rollout](guides--studio-rollout-process)
- [Eigenständige Studio-/SSF-Host-Zuordnung](operations--ssf-standalone-hosts)
- [Studio-Branding je Server-Umgebung](operations--studio-branding)
- [Deployment-Übersicht](operations--deployment-overview)
- [Swarm-Runbook](operations--swarm-deployment-runbook)
- [Incident Response](operations--incident-response)
- [Troubleshooting](operations--troubleshooting)
- [IAM-Deployment-Runbook](operations--iam-deployment-runbook)
- [IAM-Acceptance-Runbook](operations--iam-acceptance-runbook)
- [Studio-Instanz-MCP-Betrieb](operations--studio-instance-mcp-betrieb)
- [Plugin-Tenant-Lifecycle-Betrieb](operations--plugin-tenant-lifecycle-operations)
- [Waste-Tenant-Datenbankbetrieb](operations--waste-tenant-database-operations)

## Weitere Runbooks und Betriebsverträge

- [Betriebsnachweise Datenschutz und Compliance](operations--datenschutz-compliance-betriebsnachweise)
- [IAM-Konten-Löschregeln](operations--iam-account-deletion-rules-runbook)
- [IAM-Alerting-Konzept](operations--iam-alerting-konzept)
- [IAM Data Subject Rights](operations--iam-data-subject-rights-runbook)
- [IAM Retention-Automation](operations--iam-retention-automation)
- [Instanzverwaltung als Keycloak-Control-Plane](operations--instance-keycloak-provisioning)
- [Keycloak-Sonderrollen-Sync und Reconcile](operations--keycloak-rollen-sync-runbook)
- [Keycloak Service-Account Setup für IAM](operations--keycloak-service-account-setup-iam)
- [Keycloak-Reverse-Proxy und sicherer Cookie-Kontext](operations--keycloak-reverse-proxy-secure-context)
- [SSF-Runtime-Service-Identität](operations--ssf-runtime-service-identitaet)
- [Keycloak-Tenant-Realm-Bootstrap](operations--keycloak-tenant-realm-bootstrap)
- [Public-Waste-Web-Release](operations--public-waste-web-release-runbook)
- [Docker-Swarm- und Planetary-Quantum-Infrastruktur](operations--swarm-deployment-guide)
- [Tenant-Admin-Client-Rollback (historisch)](operations--tenant-admin-client-swarm-rollback-runbook)
- [Tenant-Admin-Client-Cutover (historisch)](operations--tenant-admin-client-swarm-rollout-runbook)
- [Waste-Cutover auf die Tenant-Datenbank](operations--waste-postgresql-cutover)
- [Portainer-Ansatz ohne Monitoring (historisch)](operations--portainer-deployment-ohne-monitoring)

Der [kanonische Studio-Rollout](guides--studio-rollout-process) behält dauerhaft seinen Pfad und seine alleinige normative Rolle. Die vollständige Alt-/Neu-Pfadzuordnung und die Konsolidierungsentscheidungen stehen im [Migrationsnachweis](governance--dokumentationsmigration).

## Benachbarte Bereiche

[Dokumentationsübersicht](dokumentation) · [Entwicklung](development) · [Referenz](reference) · [Governance](governance) · [Architektur](architecture)
