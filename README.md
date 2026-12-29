# Secure Multi-Cloud Governance | Architecture Case Study

**Status:** Architecture design and proposed controls · Not deployed · Validation not executed

## Executive summary

This independent portfolio case study designs a security baseline for a fictional organization, Northstar Services, that operates an internal records application across Microsoft Azure and AWS. The objective is to establish consistent security outcomes while preserving each platform's native authorization model. It does not assume that Azure Policy and AWS service control policies are interchangeable.

All workloads, requirements and examples are synthetic. No employer or client information, credentials, resource IDs, production configurations or test results are included.

## 1. Requirements and threat model

| ID | Requirement | Failure mode addressed |
| --- | --- | --- |
| G01 | Separate production, nonproduction and security operations | Privilege or compromise propagates across environments |
| G02 | Require scoped, temporary privileged access | Persistent administrator access and excessive service permissions |
| G03 | Prevent unsupported public exposure | Internet-reachable storage, databases or secrets |
| G04 | Use managed identity or workload roles, encrypt sensitive data | Long-lived keys in workloads and unauthorized data access |
| G05 | Centralize security telemetry with protected retention | Undetected unauthorized changes and missing audit evidence |
| G06 | Enforce guardrails gradually and track exceptions | Legitimate deployment blocked or permanent policy bypass |

## 2. Target architecture

```mermaid
flowchart TB
  people[Human administrators]
  identity[Enterprise identity provider and MFA]
  people --> identity
  change[Reviewed infrastructure change]
  sec[Security operations and control owners]
  subgraph Azure[Azure tenant]
    pim[Entra PIM and scoped Azure RBAC]
    mg[Management group policy initiatives]
    ap[Production subscription]
    an[Nonproduction subscription]
    azapp[Application managed identity]
    azpe[Private endpoint and private DNS]
    kv[Key Vault and protected data services]
    azlogs[Central Azure Monitor logs]
    pim --> ap
    pim --> an
    mg -.-> ap
    mg -.-> an
    ap --> azapp
    azapp --> azpe --> kv
    ap -.-> azlogs
    an -.-> azlogs
    kv -.-> azlogs
  end
  subgraph AWS[AWS organization]
    sso[IAM Identity Center and permission sets]
    scp[Organizational unit SCP guardrails]
    wp[Production workload account]
    wn[Nonproduction workload account]
    role[Application IAM workload role]
    vpce[PrivateLink endpoint and endpoint policy]
    secrets[Secrets Manager and protected data services]
    trail[Organization CloudTrail and log archive]
    sso --> wp
    sso --> wn
    scp -.-> wp
    scp -.-> wn
    wp --> role
    role --> vpce --> secrets
    wp -.-> trail
    wn -.-> trail
    secrets -.-> trail
  end
  identity --> pim
  identity --> sso
  change --> mg
  change --> scp
  azlogs --> sec
  trail --> sec
```

Solid arrows represent access or configuration flows. Dashed arrows represent policy scope or audit telemetry; they do not imply packet routing. Each platform retains separate network and identity boundaries. Any cross-cloud workload access is an explicit design decision, not an implicit trust relationship.

### Ownership model

| Owner | Responsibility |
| --- | --- |
| Enterprise identity team | Authentication policy, joiner/mover/leaver process, privileged eligibility, emergency access accounts |
| Cloud platform team | Management groups / organizational units, guardrail assignments, network and DNS design, approved deployment identities |
| Workload owners | Service identities, resource-level access, data classification and remediation |
| Security operations | Detection, alert routing, investigation and exception review |
| Independent audit / risk owner | Evidence review, risk acceptance and follow-up |

Production and nonproduction subscriptions or accounts are separate. Central security operations receive read access to approved evidence, not blanket control over every workload. Restrict organization management account use to organization-level administration and keep workload resources out of it.

## 3. Control mapping and implementation decisions

| Control objective | Azure design | AWS design |
| --- | --- | --- |
| Workforce access | Entra groups, Conditional Access and MFA; PIM eligible roles with approval, reason and short activation window; narrowly scoped Azure RBAC | IAM Identity Center group assignments by account and permission set; time-limited role credentials; approved privileged access workflow |
| Deployment and workload identity | Federated deployment identities and managed identities with minimum resource roles, separate prod/nonprod | Federated CI role and workload IAM role; narrowly scoped identity policy; permission boundaries for delegated role creation |
| Configuration guardrails | Management-group Azure Policy initiatives; audit first, then selected deny controls; remediation of existing resources | Organizations SCPs restrict allowed API actions for member accounts; AWS Config and Security Hub CSPM evaluate configuration and findings |
| Private service access | Private endpoints, service-level public data-plane access disabled, central private DNS | PrivateLink interface endpoints or gateway endpoints where applicable; private DNS, security groups, endpoint policy and service-specific resource policy |
| Sensitive material | Key Vault with authorized managed identities; audited secret operations, key ownership and rotation policy | Secrets Manager with IAM workload roles, customer-managed KMS keys where required, controlled rotation and resource policies |
| Audit | Azure Activity Log, service diagnostic settings and Entra audit/sign-in telemetry sent to approved central workspace/archive; Defender for Cloud recommendations | Multi-Region organization CloudTrail to dedicated log archive; service/data events configured by risk; AWS Config and Security Hub CSPM findings |
| Exception | Scoped policy exemption with an owner, approval, expiry and compensating control | Narrowly reviewed guardrail condition or isolated approved scope; AWS Config/Security Hub finding suppression separately recorded; expiry enforced by review automation |

### Important authorization differences

Azure RBAC grants permissions to a principal at a defined resource scope. Azure Policy evaluates supported resource configuration against policy rules; a deny effect can reject a noncompliant create/update even if a caller has a role granting the operation. An audit effect records compliance information but does not prevent the request. Existing noncompliance requires a remediation plan; an assignment with `deny` does not repair existing resources.

An AWS SCP establishes a permission ceiling for principals in covered **member accounts**; it does not grant permissions or inspect arbitrary resource configuration. It does not restrict actions performed by the management account or service-linked roles. An identity-based policy or other applicable grant is still needed. IAM permissions boundaries limit identity-policy permissions on individual roles or users; resource-based grants to a role session or user can have different evaluation behavior. Evaluate all applicable policy types, including explicit denies and cross-account trusts, rather than relying on a single boundary.

### Practical private access pattern

For the fictional records app, give its workload identity permission to retrieve only the required secret. Azure clients resolve the Key Vault hostname through linked private DNS zones (e.g., `privatelink.vaultcore.azure.net`) and reach an approved endpoint; disable public data-plane access where feasible. AWS clients reach Secrets Manager through an interface endpoint with private DNS and endpoint security groups. An endpoint policy adds a layer of access restriction where supported. Service authorization and resource/KMS controls still apply.

A private endpoint alone does not prove the public endpoint is blocked, the workload can resolve the right IP, or it has valid authorization. Verify each layer independently. Retaining public DNS records for a private Azure service is expected; they do not establish public data-plane access.

## 4. Deployment and change governance

1. Define the minimum baseline, environment scope, control owners, known exceptions and evidence requirements.
2. Store policy definitions and configuration declarations in version control. Require reviewed pull requests, least-privilege deployment identity and environment-specific approvals.
3. Establish the audit/log destination and verify authorized readers before enforcement.
4. Pilot Azure Policy in audit mode in nonproduction; pilot AWS SCP changes in a dedicated nonproduction OU with representative deployment activities. Review findings and false positives.
5. Roll out high-confidence guardrails incrementally, with a documented rollback that does not enumerate or expose sensitive configurations.
6. Re-evaluate effective policy after any parent-scope, role, endpoint, DNS, resource-policy or account/subscription move.
7. Track time-bound exceptions and verify that compensating controls continue to work.

Use a deliberate recovery process for identity or policy misconfiguration. Emergency access identities and approvals must be designed independently of the regular access path, monitored, tightly restricted, and rehearsed by authorized administrators. Don't treat root or tenant-wide privilege as a routine path.

## 5. Proposed evidence and acceptance criteria

| Evidence area | Positive case | Negative case |
| --- | --- | --- |
| Privileged access | Approved operator activates a scoped role for an agreed duration; approval and expiry are recorded | Noneligible user cannot activate it; workload operator cannot access unrelated environment |
| Guardrails | Conforming private resource configuration deploys within approved sandbox | Explicitly noncompliant deployment rejected by applicable deny rule; demonstrate exact policy/event |
| IAM ceiling | Approved role can perform narrowly required action | Action outside the approved role/boundary/SCP scope denied; review actual effective policies and resource policies |
| Network and data | Authorized private client resolves service privately and makes approved synthetic read | Unauthorized identity or external path is refused, with evidence from service/network controls |
| Audit completeness | Representative management operation and authorized synthetic secret-access event appear in expected destination | Unauthorized workload operator cannot alter audit configuration or read restricted archive; alert routes correctly in sandbox |
| Exceptions | Record documents scope, owner, business reason, expiry and verified compensating controls | Expired exception is reviewed and removed or explicitly renewed with fresh approval |

For an approved exercise, capture timestamps, principal role, non-sensitive resource label, expected and observed result, approving change reference, policy version and evidence location. Treat missing events, inconsistent results, excluded scopes or evaluation delays as **Unknown**, not pass. Do not include secret values or personal information in evidence. See [governance playbook](GOVERNANCE-PLAYBOOK.md) for a proposed review sequence.

### Tradeoffs and residual risk

- **Central guardrails vs. autonomy:** A consistent baseline reduces drift but increases change coordination. Use measured rollout rather than applying broad deny controls on all accounts and subscriptions at once.
- **Private access vs. operability:** Private endpoints and DNS improve access boundaries but add endpoint cost and troubleshooting complexity. Centralize conventions, test both application and deployment-agent connectivity, and don't use broad public exceptions to solve DNS issues.
- **Audit depth vs. cost:** Data-plane audit events and retention add ingestion and storage cost. Capture mandatory sensitive-resource events, size retention to approved requirements and review coverage rather than disabling needed logs.
- **Temporary access vs. recovery:** Short-lived roles reduce exposure; availability of the identity/approval flow must be considered in recovery planning.
- **Posture score vs. security:** Findings indicate selected checks, not proof that an environment is secure. Test real behavior and review the controls not covered by automation.

## 6. Official references

- Microsoft: [Privileged Identity Management](https://learn.microsoft.com/en-us/entra/id-governance/privileged-identity-management/pim-configure), [Azure RBAC role assignments](https://learn.microsoft.com/en-us/azure/role-based-access-control/role-assignments), [Azure Policy overview](https://learn.microsoft.com/en-us/azure/governance/policy/overview), [Azure Policy impact evaluation](https://learn.microsoft.com/en-us/azure/governance/policy/concepts/evaluate-impact).
- Microsoft: [Secure Azure Key Vault](https://learn.microsoft.com/en-us/azure/key-vault/general/secure-key-vault), [Key Vault Private Link](https://learn.microsoft.com/en-us/azure/key-vault/private-link-service), [Azure Monitor activity log](https://learn.microsoft.com/en-us/azure/azure-monitor/essentials/activity-log), [Diagnostic settings](https://learn.microsoft.com/en-us/azure/azure-monitor/essentials/diagnostic-settings).
- AWS: [IAM Identity Center permission sets](https://docs.aws.amazon.com/singlesignon/latest/userguide/permissionsetsconcept.html), [Service control policies](https://docs.aws.amazon.com/organizations/latest/userguide/orgs_manage_policies_scps.html), [IAM permissions boundaries](https://docs.aws.amazon.com/IAM/latest/UserGuide/access_policies_boundaries.html).
- AWS: [Secrets Manager VPC endpoints](https://docs.aws.amazon.com/secretsmanager/latest/userguide/vpc-endpoint-overview.html), [CloudTrail organization trails](https://docs.aws.amazon.com/awscloudtrail/latest/userguide/creating-trail-organization.html), [Security Hub CSPM controls](https://docs.aws.amazon.com/securityhub/latest/userguide/controls-view-manage.html).

**Validation status:** No live policy assignment, role activation, endpoint, network, log or cloud deployment was executed. All acceptance checks remain proposed.
