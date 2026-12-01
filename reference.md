> Automatisch aus [`docs/reference/README.md`](https://github.com/smart-village-solutions/sva-studio/blob/main/docs/reference/README.md) veröffentlicht. Änderungen bitte im Repository vornehmen.

# Referenz

- [Keycloak-Rollenzuweisungen in der Benutzerverwaltung](reference--keycloak-rollenzuweisungen)

## Bereichsvertrag

| Merkmal        | Festlegung                                                                                                                                                                                                                                                            |
| -------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Zweck          | Stabile technische Verträge, Datenmodelle, Mapping-Tabellen und fachliche Nachschlagewerke                                                                                                                                                                            |
| Zielgruppe     | Entwicklerinnen und Entwickler, Integratoren, Reviewer und technische Redaktionen                                                                                                                                                                                     |
| Autorität      | Führend für den beschriebenen Vertrag; maschinenlesbare API-Schemata unter [`docs/api/` (Quellartefakt)](https://github.com/smart-village-solutions/sva-studio/tree/main/docs/api "Quellartefakt im Repository") haben bei Abweichungen Vorrang vor erläuterndem Text |
| Ownership      | Das Package, Modul oder die Schnittstelle, die den jeweiligen Vertrag implementiert                                                                                                                                                                                   |
| Pflege-Trigger | Änderungen an APIs, Reason Codes, Datenformaten, Mapping-Regeln, Inhaltsmodellen oder fachlichen Invarianten                                                                                                                                                          |

How-to-Anleitungen gehören nach [Entwicklung](development), ausführbare Runbooks nach [Betrieb](operations).

## Aktuelle Referenzeinstiege

- [IAM API v1 (Quellartefakt)](https://github.com/smart-village-solutions/sva-studio/blob/main/docs/api/iam-v1.yaml "Quellartefakt im Repository")
- [Monorepo-Struktur](reference--monorepo)
- [Routing](reference--routing)
- [Browser-Unterstützung](reference--browser-support)

## Technische und fachliche Verträge

- [Komponenten-Mapping für die Account-UI](reference--account-ui-komponenten-mapping)
- [Content-Management-Core-Vertrag](reference--content-management-core-contract)
- [Static JSONs im SVA Mainserver und in der App](reference--static-jsons-mainserver-app)
- [Statische Seiten im Studio](reference--static-pages)
- [Inhaber von Inhalten übertragen](reference--content-ownership-transfer)
- [Gutscheine im Studio](reference--vouchers)
- [Baustellen im Studio](reference--construction-sites)
- [Stellenanzeigen im Studio](reference--jobs)
- [Featured Projects](reference--featured-projects)
- [IAM-Authorization-API-Vertrag](reference--iam-authorization-api-contract)
- [IAM-Authorization-Reason-Codes](reference--iam-authorization-reason-codes)
- [Direkte Nutzerrechte im IAM](reference--iam-direkte-nutzerrechte)
- [IAM-Service-API](reference--iam-service-api-dokumentation)
- [Instanz-Lebenszyklus und Navigation](reference--instance-lifecycle-navigation)
- [Instanz-Modulverwaltung](reference--instance-module-management)
- [Public-Waste-API](reference--public-waste-api)
- [Waste-Datenaustausch](reference--waste-data-exchange)
- [Medienverwaltung](reference--media-management)
- [UI-Zugriff und Server-Enforcement](reference--ui-access-server-enforcement)
- [Waste-Abholpunkte global sortieren und auswählen](reference--waste-management-abholorte-sortieren)
- [Gültigkeitszeiträume von Waste-Touren](reference--waste-management-tour-gueltigkeit)

Das ergänzende Authorization-OpenAPI-Schema liegt unter [`docs/api/iam-authorization-openapi-3.0.yaml` (Quellartefakt)](https://github.com/smart-village-solutions/sva-studio/blob/main/docs/api/iam-authorization-openapi-3.0.yaml "Quellartefakt im Repository"). Alle finalen Zielpfade und Konsolidierungsentscheidungen sind im [Migrationsnachweis](governance--dokumentationsmigration) festgehalten.

## Benachbarte Bereiche

[Dokumentationsübersicht](dokumentation) · [Entwicklung](development) · [Betrieb](operations) · [Governance](governance) · [Architektur](architecture)
