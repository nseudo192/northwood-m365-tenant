# Northwood Architects — Governed Microsoft 365 Tenant

> **Portfolio lab | Beginner–Intermediate | Estimated effort: 10–15 hours over two weeks**

A documented Microsoft 365 Business Premium governance build for a growing 45-person architecture practice opening a second office. The project explores identity lifecycle, privileged access, secure email, controlled collaboration, and operational handover.

## Scenario and lab context

Northwood Architects is the fictional business scenario: four departments—Design, Project Management, Finance, and Business Development—with frequent external collaboration. Design intellectual property must remain protected; Finance information must remain internal.

**Lab tenant supplied for this project:** `cosatech.onmicrosoft.com`  
**Custom domain supplied:** `adnusktech.com.ng`

These tenant identifiers describe the lab environment, not the fictional Northwood company. Before publishing publicly, replace them with placeholders if they identify a real organization. Never commit credentials, tenant exports containing personal data, client files, or unredacted security configuration.

## Objectives

- Apply least privilege with department groups, an Operations administration group, and eligible privileged roles.
- Establish a Conditional Access baseline and restrict who can create Teams.
- Configure Exchange shared mailboxes, department distribution, mail protection, domain authentication, and an external-link review workflow.
- Organize SharePoint, OneDrive, and Teams around departmental and project collaboration.
- Apply sensitivity, external-sharing, retention, and guest lifecycle controls.
- Validate controls with repeatable evidence and hand over the environment clearly.

## Repository map

| Path | Purpose |
|---|---|
| `docs/` | Runbook, handover, implementation tracker, reflection, sample invoice |
| `diagrams/` | Editable draw.io architecture and identity-flow sources |
| `screenshots/` | Sanitized implementation evidence by workload |
| `scripts/` | Intentionally empty; manual admin-center/Graph Explorer alternatives documented |

## Project status

This repository currently contains **design and documentation artifacts**. Configuration steps are a target build/runbook, not proof that every control has been deployed or tested. Update the implementation status and evidence links as you complete each workload. Do not mark a success criterion passed until you have captured a sanitized result.

## Key design principles

1. Least privilege and just-in-time administration.
2. Department-based access, not individual ad hoc permissions.
3. Default internal collaboration; explicit, reviewed external exceptions.
4. Sensitivity-aware controls for intellectual property and Finance.
5. Documented verification, rollback, and ownership.

## Success criteria

- Finance guest invitation is blocked by the site’s external-sharing setting.
- Standard users cannot create Teams.
- External messages containing WeTransfer/Dropbox links are routed to a reviewer, subject to rule scope and test conditions.
- Shared channel collaboration works in both tenants after partner configuration.
- SPF, DKIM, and DMARC are independently verified for the custom domain.
- Global Administrator PIM activation requires MFA and justification and is time-limited.
- Editable diagrams and exported PNGs are committed; screenshots are redacted and organized.

## Implementation tracking

Use the [implementation and validation matrix](docs/implementation-validation-matrix.md) to record progress and test evidence. Copy the [workload notes template](docs/implementation-notes-template.md) for each service area. Status must reflect actual configuration and validation—not the design intent.

## Diagrams

- [Tenant architecture](diagrams/tenant-architecture.drawio)
- [Identity and privileged activation flow](diagrams/identity-access-flow.drawio)
- [Diagram export instructions](diagrams/README.md) (PNG exports are pending)

Open the `.drawio` files in [diagrams.net](https://app.diagrams.net/). Export PNG copies after reviewing the layout and place them beside the source files.

## Learning disclaimer

Microsoft licensing and feature availability change. Confirm the tenant’s assigned licenses and current Microsoft documentation before implementing PIM, Conditional Access, sensitivity labels, retention, or cross-tenant shared channels. A feature listed in this design may require a license or configuration beyond the base Business Premium subscription.

## License

Documentation and original diagrams are provided under the repository’s selected license. Microsoft product names are trademarks of their respective owners.
