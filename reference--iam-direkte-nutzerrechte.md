> Automatisch aus [`docs/reference/iam-direkte-nutzerrechte.md`](https://github.com/smart-village-solutions/sva-studio/blob/main/docs/reference/iam-direkte-nutzerrechte.md) veröffentlicht. Änderungen bitte im Repository vornehmen.

# Direkte Nutzerrechte im IAM

Direkte Nutzerrechte sind stillgelegt und nicht mehr Teil des IAM-Zielmodells.

Effektive Berechtigungen entstehen ausschließlich aus Rollen- und Gruppen-Zuordnungen. Einzelne Account-Permissions, explizite `deny`-Effekte und die technische Herkunft `direct_user` werden nicht mehr verwendet.

Maßgeblich ist das Zielbild unter [./iam-autorisierungsmodell-zielbild.md](architecture--iam-autorisierungsmodell-zielbild).
