# Scripts

This folder is intentionally empty for this project. The exercise is scoped as a beginner-to-intermediate, 10–15-hour manual administration and documentation lab; PowerShell automation is out of scope.

## Manual alternatives

| Task | Manual path / query-based alternative |
|---|---|
| Security groups and users | Microsoft Entra admin center → Identity → Groups / Users |
| PIM role eligibility | Entra admin center → Identity Governance → Privileged Identity Management → Microsoft Entra roles |
| Conditional Access | Entra admin center → Protection → Conditional Access |
| Team creation restrictions | Microsoft 365 admin center / Entra group settings; verify current supported controls |
| Shared mailboxes and mail rules | Exchange admin center → Recipients / Mail flow |
| DNS authentication | Microsoft 365 admin center → Settings → Domains; publish values at DNS host |
| SharePoint sites and sharing | SharePoint admin center → Sites / Policies → Sharing |
| Teams and labels | Teams admin center; Microsoft Purview portal for sensitivity labels and applicable governance |
| Evidence | Admin-center screenshots with secrets and personal data redacted |

Graph Explorer can be used for read-only verification of supported Microsoft Graph resources, with least-privilege delegated permissions and consent. Record the exact endpoint, permissions, response date, and redacted output in workload evidence. Do not paste access tokens or raw tenant exports into this public repository.
