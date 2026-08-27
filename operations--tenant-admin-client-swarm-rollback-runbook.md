> Automatisch aus [`docs/operations/tenant-admin-client-swarm-rollback-runbook.md`](https://github.com/smart-village-solutions/sva-studio/blob/main/docs/operations/tenant-admin-client-swarm-rollback-runbook.md) veröffentlicht. Änderungen bitte im Repository vornehmen.

# Historischer Tenant-Admin-Client-Rollback

Status: **abgeschlossen – keine Betriebsanweisung**

Dieses Dokument bleibt nur als stabiler Verweis auf die frühere Rollback-Planung für den einmaligen Tenant-Admin-Client-Cutover erhalten. Manuelle Goose-Down- und Keycloak-Einzelschritte wurden entfernt, damit sie nicht als aktueller Recovery-Pfad missverstanden werden.

Aktuelle Recovery folgt den Grenzen des [kanonischen Studio-Rollouts](guides--studio-rollout-process) und dem [Swarm-Betriebsrunbook](operations--swarm-deployment-runbook): zunächst kompatiblen App-Digest bewerten, Datenbankmigrationen niemals automatisch zurückrollen und einen Restore nur nach expliziter Freigabe im Wartungsfenster durchführen.
