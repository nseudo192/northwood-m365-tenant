# Handover notes

## Current repository state

The repository contains design documentation and planned configuration. The tenant was identified by the project owner as `cosatech.onmicrosoft.com`, with custom domain `adnusktech.com.ng`. Verify whether these are safe to disclose before public release.

## Operational notes to complete during implementation

- Tenant region, subscription/license inventory, and verified domains
- Named service owner and escalation route (keep private if personal data)
- Emergency-access account location and monitoring procedure (never publish credentials)
- DNS record values and registrar change owner (store sensitive operational values privately)
- Group owners, department attributes, and onboarding approval workflow
- PIM role eligibility and activation settings
- Conditional Access policy names, exclusions, and staged rollout dates
- Mailbox delegates and mail-flow rule exceptions
- Site owners, hub associations, sharing settings, and project template version
- Label publishing scope, guest restrictions, and expiration policy scope
- Acceptance test results and evidence links

## Known design caveats

- PIM and some advanced identity governance functions may require Entra ID P2 or another qualifying license. Business Premium does not automatically satisfy every stated P2 requirement.
- Cross-tenant shared channels require configuration by both organizations.
- Team/group naming and creation restrictions depend on supported Microsoft 365/Entra controls and licensing.
- DMARC enforcement should follow monitoring and sender alignment, not be switched blindly to reject.
- A mail-flow rule for file-transfer links must be validated against actual message direction, URL format, and rule processing.
- Retention is a lifecycle process involving ownership, access, preservation, and deletion—not only a single setting.

## Change record

| Date | Change | Owner | Validation |
|---|---|---|---|
| TBD | Initial project documentation | Project author | Pending |
