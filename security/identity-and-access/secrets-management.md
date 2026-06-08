# Secrets Management

[Engineering Notes](../../README.md) › [Security](../README.md) › Identity and Access

> **Definition:** Secrets management controls how sensitive values such as tokens, credentials, and private keys are issued, stored, delivered, renewed, and revoked.

## Contents

- [Identify the Value and Its Consumers](#identify-the-value-and-its-consumers)
- [Deliver the Value Where It Is Needed](#deliver-the-value-where-it-is-needed)
- [Rotate a Credential Without Interrupting Consumers](#rotate-a-credential-without-interrupting-consumers)
- [Key Takeaways](#key-takeaways)
- [Related Concepts](#related-concepts)
- [References and Further Reading](#references-and-further-reading)

## Identify the Value and Its Consumers

Treat configuration and secrets according to what possession of the value allows. A service URL identifies a destination. A bearer token can authorize access to that destination. Store the URL as ordinary configuration and give the token narrower access, an owner, and a lifecycle.

| Secret | Who may need it | Example control |
| --- | --- | --- |
| Database credential | The application or migration job | Distinct identities with scoped database privileges |
| API token | A service making a specific class of requests | Scope, expiration, and revocation |
| Signing key | The service issuing signed artifacts or assertions | Isolate use of the private key and track the key identifier |
| Recovery credential | A restricted recovery workflow | Limit access and record use without logging the value |

A secrets manager is an access-controlled service that helps centralize these controls. Workloads can authenticate using their own identities and retrieve only the values they need. Some systems issue short-lived credentials on demand. For keys that can be used by a key management service, the application can request an authorized signing or decryption operation without receiving the raw private key. [OWASP secrets management guidance](https://cheatsheetseries.owasp.org/cheatsheets/Secrets_Management_Cheat_Sheet.html) · [NIST key management guidance](https://csrc.nist.gov/pubs/sp/800/57/pt1/r5/final)

## Deliver the Value Where It Is Needed

A service might read a secret through an API or receive it through its runtime. Limit which identities can retrieve it, avoid storing it in source code or build artifacts, and prevent it from being written into logs, crash reports, or URLs. Environment variables can be a delivery mechanism, but the value is still present in the process and can surface in diagnostic output. Review the lifetime and exposure of cached secrets, especially when workers persist after a credential expires.

For audit events, record the workload, secret identifier, version, time, and action. Identifiers and version metadata let operators investigate access without preserving the sensitive value in a second store.

## Rotate a Credential Without Interrupting Consumers

If the system supports overlapping credentials, issue a new credential before revoking the old one. Update consumers and confirm success across all instances, including workers or scheduled jobs. Revoke the old credential, then confirm it is rejected. For a system with only one active value, schedule the replacement around how consumers reload configuration.

```mermaid
flowchart LR
    Issue["Issue new credential"] --> Deploy["Update consumers"]
    Deploy --> Verify["Verify authentication with new version"]
    Verify --> Revoke["Revoke old credential"]
    Revoke --> Confirm["Confirm old credential is rejected"]
```

An exposed secret requires containment. Depending on its scope, revocation may have to happen before a smooth rollout is possible. Removing a value from a current source file does not revoke it. Investigate where it was distributed, replace or disable the credential at its issuer, and check for unauthorized use.

## Key Takeaways

- Track who owns a secret, where it is used, which permissions it grants, and how it can be revoked.
- Use workload identities and limit the number of systems that ever receive a raw secret value.
- Treat rotation as a verified transition across all consumers, and audit access without recording the secret.

## Related Concepts

- [Principle of Least Privilege](principle-of-least-privilege.md) explains how to scope credential access.
- [Digital Signatures and Certificates](../cryptography/digital-signatures-and-certificates.md) describes why a signing key must remain private.

## References and Further Reading

- [OWASP Secrets Management Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Secrets_Management_Cheat_Sheet.html). Secret lifecycles, automation, and auditing.
- [NIST SP 800-57 Part 1 Rev. 5](https://csrc.nist.gov/pubs/sp/800/57/pt1/r5/final). Cryptographic key protection and lifecycle considerations.

---

**Previous:** [Principle of Least Privilege](principle-of-least-privilege.md) · **Next:** [Firewalls](../network-security/firewalls.md)
