# Multi-Cloud Security Governance Playbook

**Independent fictional case study — proposed operational procedure. Not implemented or tested.**

## Case 1: Review and introduce a new public-access guardrail

| Phase | Proposed operator activity | Evidence / stop condition |
| --- | --- | --- |
| Intake | Identify service, classification, current access paths, recovery requirements, relevant policy scope and owner | Approved design; if existing access is unclear, investigate before enforcement |
| Discovery | Inventory applicable Azure policy assignments and AWS policies; distinguish ARM configuration, IAM authorization and data-plane controls | Inventory with exact scope, inherited assignments, endpoint/DNS dependencies |
| Pilot | Assign Azure Policy in audit mode to a test subscription; evaluate a candidate AWS SCP against synthetic nonproduction roles in a designated pilot OU | Expected compliant and noncompliant findings, deployment compatibility and approval |
| Change | Add targeted enforcement after risk review, including plan to recover if legitimate access is impacted | Reviewed change with responsible operator, approved scope and tested rollback plan |
| Acceptance | Verify allowed operations and controlled refusals; ensure logs arrive and reviewer can retrieve evidence | Evidence with UTC timestamps; stop if expected behavior fails or remains unknown |
| Handover | Document ownership, recurrence, known exceptions and next review | Accepted by security owner, platform owner and affected workload owner |

### Illustrative control definitions (design intent only)

**Azure public key vault access**: use an applicable supported Azure Policy built-in for restricting public network access. Confirm the supported resource type and policy metadata in the active cloud before enabling deny. Start with audit, classify exceptions, configure approved private access paths, and remediate existing public settings before enforcing the baseline.

**AWS audit protection**: review an SCP that denies member-account workload principals from stopping or deleting designated CloudTrail audit trails, unless an approved protected administrative recovery workflow specifically requires an exception. Guardrails should address applicable resources/actions and preserve authorized audit administration. SCPs do not grant access and don't restrict AWS service-linked roles or the management account. A configuration rule can detect logging gaps that a permission guardrail alone cannot prevent.

## Case 2: Triage access failure after moving a secrets endpoint to private-only access

1. Identify exact service endpoint DNS name, originating subnet and requesting identity.
2. Check DNS resolution, route and network/endpoint security policy. Compare with a representative approved client.
3. Distinguish refused connection or timeout from an authentication/authorization error. A successful TCP connection is not a successful secret request.
4. Review identity permissions, relevant data-plane/resource policies and KMS/key-vault authorization. Never retrieve real secret contents as troubleshooting evidence.
5. Use an approved synthetic secret read with a dedicated least-privilege identity.
6. Verify the service audit event at the central log destination; document elapsed time and observed outcome.
7. Restore approved DNS, network or authorization configuration only after relevant owner approval. Do not add a broad public network or wildcard administrator exception as a shortcut.

## Exception record template

| Field | Synthetic example |
| --- | --- |
| Control / scope | G03 — nonproduction legacy connector |
| Business reason | Temporary dependency migration |
| Exact scope and conditions | One connector path and resource; no production scope |
| Compensating controls | Approved source allow-list, temporary identity, audited requests |
| Accountable owner / reviewer | Fictional workload owner and security reviewer |
| Start and expiry | Example: approved date + 14 days |
| Closure criteria | Private DNS path available; approved synthetic request passes; temporary exception removed |
| Status | Proposed (not approved, not active) |

Review exceptions independently of security score dashboards. A suppressed finding does not change underlying permission or network configuration. Record actual change approvals, closure evidence and exception expiry in the authorized system of record, not public repositories.

## Audit evidence record template

| UTC timestamp | Control ID | Environment and synthetic resource | Expected | Observed | Evidence pointer | Result |
| --- | --- | --- | --- | --- | --- | --- |
| Not executed | G02 | Nonprod privileged test role | Approved scoped access, expires | Pending | Pending | Unknown |
| Not executed | G03 | Synthetic secrets endpoint | Private read succeeds; external path denied | Pending | Pending | Unknown |
| Not executed | G05 | Central archive | Synthetic audit event delivered | Pending | Pending | Unknown |

Result vocabulary: **Pass**, **Fail**, **Unknown**, **Not applicable** with documented rationale. No deployment, policy change, verification or audit result is represented by these rows.
