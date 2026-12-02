# Implementation and validation tracker

Use this register during the lab. Update status only when the stated evidence exists. A configuration screenshot alone may show a setting but does not prove the end-to-end behavior.

**Status key:** Planned · In progress · Configured · Verified · Blocked (license/dependency) · Not applicable

## Entra IAM and PIM

| ID | Control / task | Target state | Validation | Status | Evidence path / notes |
|---|---|---|---|---|---|
| IAM-01 | Department security groups | Design, PM, Finance, Business Development; group owners assigned | Membership and ownership reviewed | Planned | |
| IAM-02 | Operations admin group | Admin duties scoped and documented | Membership is limited and approved | Planned | |
| IAM-03 | Eligible admin roles | GA, Teams, SharePoint, Exchange eligible; no standing assignment | Role assignment review | Planned | |
| IAM-04 | PIM activation | MFA, justification, max 4 hours; approval if policy requires | Test activation and audit event | Planned | |
| IAM-05 | Conditional Access MFA | All users covered, staged deployment | Sign-in test; policy insights | Planned | |
| IAM-06 | Legacy authentication | Blocked | Legacy auth attempt denied | Planned | |
| IAM-07 | Device/location controls | Compliant-device and risk-based location conditions where justified | Positive and negative sign-in tests | Planned | |
| IAM-08 | Team creation | Only Operations group can create Teams | Standard user denied; Operations succeeds | Planned | |
| IAM-09 | Naming policy | Department prefix and blocked words | Create compliant and noncompliant group/team | Planned | |

## Exchange Online

| ID | Control / task | Target state | Validation | Status | Evidence path / notes |
|---|---|---|---|---|---|
| EXO-01 | Shared mailboxes | info, careers, projects, finance | Delegate access and Send As test | Planned | |
| EXO-02 | Department distribution | One group/list per department | Confirm recipients against department attribute | Planned | |
| EXO-03 | Anti-spam/anti-phishing | Appropriate protection policy | Policy review, quarantine and simulation | Planned | |
| EXO-04 | SPF | Single valid SPF record includes authorized senders | DNS lookup and message header | Planned | |
| EXO-05 | DKIM | Microsoft selectors published and signing enabled | Header signature / DKIM check | Planned | |
| EXO-06 | DMARC | Monitoring first; enforcement after alignment | DNS check and report review | Planned | |
| EXO-07 | External file-transfer review | Relevant external messages routed to reviewer | Test supported URLs and false positives | Planned | |

## SharePoint and OneDrive

| ID | Control / task | Target state | Validation | Status | Evidence path / notes |
|---|---|---|---|---|---|
| SPO-01 | Intranet communication site | News, policies, quick links | Navigation and permissions check | Planned | |
| SPO-02 | Hub and department sites | Department sites associated; access remains site-specific | Hub navigation and access tests | Planned | |
| SPO-03 | Project site template | Repeatable libraries, metadata, owners, closure steps | Create a sample project site | Planned | |
| SPO-04 | Tenant sharing | New and existing guests, if risk-approved | Guest sharing test | Planned | |
| SPO-05 | Finance sharing | Existing guests only | New guest invitation fails as expected | Planned | |
| OD-01 | OneDrive quota | 1 TB target, subject to entitlement | Admin setting and user storage check | Planned | |
| OD-02 | Offboarding | Transfer, access removal, 90-day retention process | Test account offboarding tabletop | Planned | |

## Teams and governance

| ID | Control / task | Target state | Validation | Status | Evidence path / notes |
|---|---|---|---|---|---|
| TEAMS-01 | Department Teams | Four Teams aligned to groups | Membership and channel permissions | Planned | |
| TEAMS-02 | Sensitivity labels | Public, Internal, Confidential | Label publishing and container behavior | Planned | |
| TEAMS-03 | Design shared channel | Partner tenant collaboration | Partner confirms both-way messages/files | Planned | |
| TEAMS-04 | Expiration | 180 days; Finance 365 days | Policy scope and renewal test | Planned | |

## Portfolio release checklist

- [ ] Both editable draw.io diagrams reviewed in diagrams.net
- [ ] PNG exports committed beside each diagram source
- [ ] Reflection word count checked against assignment target
- [ ] Screenshots redacted and categorized
- [ ] Every Verified row has reproducible evidence
- [ ] License/dependency gaps clearly disclosed
- [ ] README links checked
- [ ] Public repository reviewed for secrets and identifying data

## Evidence naming

Use `<workload>-<control>-<result>-YYYYMMDD.png`, for example:

`entra-pim-global-admin-activation-verified-20261202.png`

Include a short adjacent note with test date, tester role (not real name in public repo), expected result, observed result, and remediation if failed.
