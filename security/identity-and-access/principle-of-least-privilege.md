# Principle of Least Privilege

[Engineering Notes](../../README.md) › [Security](../README.md) › Identity and Access

> **Definition:** The principle of least privilege limits each identity to the permissions it needs, on the resources it needs, for the time it needs them.

## Contents

- [Begin with the Required Operation](#begin-with-the-required-operation)
- [Put the Decision at the Resource Boundary](#put-the-decision-at-the-resource-boundary)
- [Test the Allowed and Denied Paths](#test-the-allowed-and-denied-paths)
- [Key Takeaways](#key-takeaways)
- [Related Concepts](#related-concepts)
- [References and Further Reading](#references-and-further-reading)

## Begin with the Required Operation

Authentication answers who is making a request. Authorization checks whether that identity can perform the requested action on the specified resource. Start with a concrete task and decide which subject, action, resource, and conditions are required. For example, an invoice viewer might be able to read invoices for assigned accounts. Refunds require a separate permission and may require approval.

| Identity | Task | Authorized resource scope | Duration |
| --- | --- | --- | --- |
| Support agent | Read an invoice | Invoices for assigned accounts | While assigned to the role |
| Finance approver | Approve an authorized refund | Refund requests within the assigned region | While assigned to the role |
| Invoice worker | Generate a PDF | Its work queue and invoice output storage | Short-lived workload identity |
| On-call operator | Diagnose a production incident | Read-only logs for the affected service | Time-limited elevation |

Roles group capabilities for common jobs. Attributes such as account assignment, resource ownership, and environment can constrain those capabilities further. Keep production and test roles separate when they need different access. [NIST least privilege glossary](https://csrc.nist.gov/glossary/term/least_privilege) · [OWASP authorization guidance](https://cheatsheetseries.owasp.org/cheatsheets/Authorization_Cheat_Sheet.html)

## Put the Decision at the Resource Boundary

Apply a deny-by-default policy. An API should evaluate the request against the authenticated subject, the action, and the specific record being accessed. A UI can hide an unavailable button, but the service that handles the operation still makes the decision. The service's own database credential should also have only the database permissions it needs to perform that work.

Separate powerful operations from routine ones. An on-call operator can use short-lived read access to investigate an issue and request elevated privileges for a specific repair. A workflow can log who requested, approved, and used the access. Closing the task should expire or revoke the relevant grant.

## Test the Allowed and Denied Paths

Use a small decision matrix with synthetic identities and records. For the support role above, the following cases exercise both the action and resource constraints.

| Action | Account relationship | Expected decision |
| --- | --- | --- |
| Read invoice | Assigned account | Allow |
| Read invoice | Different account | Deny |
| Approve refund | Assigned account | Deny |
| Read invoice | Former assignment has ended | Deny |

Add checks for missing policy data, expired grants, and cross-environment access when they are relevant. During review, compare what a role can actually do with the task it was created for. Permission bundles can accumulate when teams change responsibilities. Auditing usage helps identify grants to remove, while documenting exceptions helps operators understand why a broader grant exists.

## Key Takeaways

- Scope permissions to the identity, action, resource, and required time.
- Enforce the decision at the server or service that owns the resource.
- Tests should cover legitimate access, sibling resources, and the end of a grant.

## Related Concepts

- [Authentication Factors and MFA](authentication-factors-and-mfa.md) covers how the system establishes identity.
- [Secrets Management](secrets-management.md) covers restricted access to workload credentials.
- [Firewalls](../network-security/firewalls.md) applies similarly explicit policy to network traffic.

## References and Further Reading

- [NIST least privilege glossary](https://csrc.nist.gov/glossary/term/least_privilege). The principle and its scope.
- [OWASP Authorization Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Authorization_Cheat_Sheet.html). Least privilege, default-deny decisions, and authorization testing.

---

**Previous:** [Authentication Factors and MFA](authentication-factors-and-mfa.md) · **Next:** [Secrets Management](secrets-management.md)
