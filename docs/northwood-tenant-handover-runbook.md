# Northwood Architects tenant handover

**Audience:** Head of Operations and delegated Microsoft 365 administrators  
**Environment:** Portfolio lab; confirm identifiers and actual configuration before operational use  
**Status:** Build and validation procedure—not a declaration of completed deployment

---

## Page 1 of 5 — Service overview and ownership

### Purpose

This handover describes the intended secure Microsoft 365 operating model for a 45-person architecture practice with Design, Project Management, Finance, and Business Development departments. It replaces unmanaged personal email and file-sharing practices with governed identity, communication, and collaboration services.

### Workloads

- Microsoft Entra ID: identities, department groups, Conditional Access, privileged access.
- Exchange Online: shared mailboxes, distribution, mail hygiene, domain authentication.
- SharePoint Online: intranet, department sites, project workspaces, external-sharing boundaries.
- OneDrive: individual work files and offboarding transfer/retention.
- Microsoft Teams: department collaboration and controlled partner access.

### Ownership model

| Role | Responsibility |
|---|---|
| Head of Operations | Service owner, approvals, access review |
| Operations group | Routine administration; no standing Global Admin |
| Department leads | Membership requests and business access approval |
| Finance lead | Finance-site access and sensitive data approval |
| Project owner | Project guest lifecycle and workspace closure |
| External partner | Guest or shared-channel access only to approved resources |

Record actual named owners in the private operational handover, not in a public portfolio repository.

### Tenant and domain

The lab identifiers provided are `cosatech.onmicrosoft.com` and `adnusktech.com.ng`. Treat these as environment metadata; verify ownership, DNS, and tenant relationship before any production change.

---

## Page 2 of 5 — Identity, access, and privileged administration

### Department groups

Create security groups using the naming convention `DES-`, `PM-`, `FIN-`, `BD-`, plus `OPS-Administrators`. Use groups to assign site, mailbox, and team access. Maintain a documented owner and membership approval for each group.

### Privileged Identity Management

For supported eligible roles, configure Global Administrator, Teams Administrator, SharePoint Administrator, and Exchange Administrator as **eligible** assignments rather than permanently active assignments. Require MFA, justification, and a four-hour maximum activation window. Use a separate emergency-access procedure for break-glass accounts; protect and monitor them and exclude them only where Microsoft guidance requires.

**License check:** PIM for Entra roles generally requires Entra ID P2 or a qualifying governance license. Confirm actual entitlement; Business Premium alone should not be assumed to include every P2 capability.

### Conditional Access baseline

1. Require MFA for users, using staged rollout and report-only evaluation before enforcement.
2. Block legacy authentication.
3. Require compliant devices for selected access scenarios after device enrollment and compliance policies exist.
4. Apply location controls only with a documented risk rationale. Do not treat country blocking as a substitute for MFA; account for travel, VPNs, and false positives.
5. Require strong authentication for administrators and PIM activation.
6. Exclude emergency accounts only from policies that could lock out recovery; alert on their use.

### Team creation and naming

Restrict Team creation to the approved Operations group using the supported Microsoft 365 group creation controls. Configure naming policy with department prefix and blocked words where the tenant’s licensing and policy support permit. Test both permitted and denied user paths.

---

## Page 3 of 5 — Exchange Online operations

### Shared mailboxes

Create `info@`, `careers@`, `projects@`, and `finance@` shared mailboxes. Grant Full Access and Send As only to the approved department or workflow groups. Do not grant Finance mailbox access to broad all-staff groups. Confirm delegate access and send behavior with test accounts.

### Department distribution

Create department-scoped distribution lists. A dynamic distribution group uses recipient filters and requires careful attribute consistency; validate department values before relying on membership. Review membership results after user onboarding and attribute changes.

### Mail protection

Use Microsoft preset security policies or carefully tuned anti-phishing and anti-spam policies. Enable impersonation protection for leadership and finance-sensitive identities, configure safe links/attachments as licensed, and monitor quarantine. Avoid overly aggressive thresholds that disrupt legitimate design partners.

### DNS authentication

For the verified custom domain:
- Publish the SPF record with all authorized senders and a single SPF TXT record.
- Enable DKIM and publish the two selector CNAME records generated by Microsoft 365.
- Publish DMARC initially in monitoring mode, review aggregate reports, then move toward quarantine/reject when legitimate senders are aligned.

Never copy example DNS values into production. Obtain exact values from the tenant/domain wizard and verify with independent DNS and mail-testing tools.

### External-link review rule

Create a mail-flow rule matching external messages containing approved file-transfer domains/URLs and route or redirect them to a designated reviewer mailbox. Define exceptions, message handling, privacy, and reviewer SLA. Test inbound and outbound direction, URL variations, false positives, and whether the rule can actually inspect the relevant content. Do not claim every link is detectable by a simple transport rule.

---

## Page 4 of 5 — SharePoint, OneDrive, and Teams

### SharePoint structure

Create a communication site for the intranet, with news, policies, quick links, and service contacts. Register it as a hub only after planning navigation and permissions. Associate department sites with the hub; hub association does not automatically grant access.

Create a project team-site template containing approved libraries, metadata, retention expectations, guest instructions, and closure checklist. Provision a new site per client project rather than reusing a single unrestricted workspace.

### Sharing and OneDrive

Set tenant external sharing to **New and existing guests** only if this matches risk acceptance. Set Finance to **Existing guests only** and validate the more restrictive site setting takes precedence. Confirm guest access through a test invitation and document the expected denial.

Set OneDrive storage quota to the approved value (target: 1 TB per user, subject to license and service settings). Define offboarding: block sign-in, revoke sessions, transfer business files to manager/owner, retain or delete according to approved policy, and record the 90-day retention requirement. Do not rely on a single retention toggle as a complete offboarding process.

### Teams and labels

Create four department Teams aligned to department groups. Apply Public, Internal, and Confidential sensitivity labels only after confirming the tenant’s label and container-setting capabilities. Define guest, external sharing, privacy, and unmanaged-device behavior for each label.

Configure a Design shared channel with the structural engineering partner tenant. Both organizations must configure cross-tenant access and shared-channel prerequisites. Validate membership, files, messages, and removal from both sides.

### Lifecycle

Set the intended guest/team expiration to 180 days and Finance to 365 days where supported. Confirm policy scope and renewal behavior. Finance’s longer period is a documented exception, not an absence of review.

---

## Page 5 of 5 — Validation, incidents, and handover

### Acceptance test register

| Test | Expected result | Evidence |
|---|---|---|
| Guest requests Finance access | Denied by site policy | Redacted error screenshot |
| Standard user creates Team | Denied | Test account result |
| External message with transfer link | Routed to reviewer | Message trace + sanitized message |
| Shared channel partner test | Bidirectional collaboration | Both-tenant confirmation |
| SPF/DKIM/DMARC | DNS/authentication checks pass | Redacted checker result |
| Global Admin activation | MFA + justification + bounded duration | PIM audit evidence |

Record actual result, date, tester, and remediation for each. If a feature is unavailable under the assigned SKU, mark it **license/configuration blocker** and document the alternative; do not fabricate a passing test.

### Routine operations

- Weekly: review quarantine, sign-in risk, admin activation, and guest invitations.
- Monthly: check group owners, inactive guests, shared mailbox delegates, and external site permissions.
- Quarterly: review privileged assignments, Conditional Access impact, retention exceptions, and recovery accounts.
- On project closure: remove guests, archive/retain project content, transfer ownership, and close the Team/site according to policy.

### Incident response quick path

1. Identify affected user, resource, and time window.
2. Disable or restrict compromised identity; revoke sessions as appropriate.
3. Review sign-in, audit, mail trace, and sharing logs.
4. Remove unauthorized guest links and rotate exposed secrets.
5. Preserve evidence, notify service owner, and follow applicable privacy/legal obligations.
6. Document root cause, corrective action, and follow-up control test.

### Handover checklist

- [ ] Owners and escalation contacts recorded in private operations documentation
- [ ] Emergency access tested and securely stored
- [ ] Admin role assignments reviewed
- [ ] DNS records verified and documented
- [ ] Guest/project closure process assigned
- [ ] Acceptance tests completed with evidence
- [ ] Open risks, license gaps, and exceptions accepted by service owner
