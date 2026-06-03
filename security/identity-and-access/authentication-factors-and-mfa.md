# Authentication Factors and MFA

[Engineering Notes](../../README.md) › [Security](../README.md) › Identity and Access

> **Definition:** An authentication factor is a kind of evidence used to verify a claimant. Multi-factor authentication (MFA) combines evidence from two or more distinct factors.

## Contents

- [What Counts as a Factor](#what-counts-as-a-factor)
- [Compare Common Methods](#compare-common-methods)
- [How a WebAuthn Sign-In Works](#how-a-webauthn-sign-in-works)
- [Design Enrollment and Recovery](#design-enrollment-and-recovery)
- [Key Takeaways](#key-takeaways)
- [Related Concepts](#related-concepts)
- [References and Further Reading](#references-and-further-reading)

## What Counts as a Factor

| Factor | What the claimant demonstrates | Examples |
| --- | --- | --- |
| Something you know | Knowledge of a secret | Password or PIN |
| Something you have | Control of an authenticator | Security key or device containing a private key |
| Something you are | A biometric characteristic | Fingerprint or face measurement |

A password followed by a second password is still one type of evidence. A physical authenticator can combine factors when possession of the authenticator is required and a local PIN or biometric is required to activate it. In that design, the service can receive proof of user verification without receiving the raw biometric. [NIST SP 800-63B-4](https://pages.nist.gov/800-63-4/sp800-63b.html)

## Compare Common Methods

| Method | What it demonstrates | Design consideration |
| --- | --- | --- |
| Password plus SMS code | Knowledge of the password and access to the number receiving the message | Delivery relies on the phone number and carrier account |
| Password plus TOTP | Knowledge of the password and access to a time-based authenticator's secret | The user manually supplies a code, which can be forwarded to another site |
| WebAuthn credential with user verification | Control of the private key plus local user verification | The authenticator and service use site-bound public-key credentials |

TOTP is a time-based one-time password. It helps when only the service password is exposed, but manually entered codes are not bound to the site where they are typed. In WebAuthn, the cryptographic assertion is scoped to a relying party and the service verifies the actual request origin. That binding supports phishing-resistant authentication when the deployment uses WebAuthn correctly. [NIST SP 800-63B-4](https://pages.nist.gov/800-63-4/sp800-63b.html) · [W3C WebAuthn](https://www.w3.org/TR/webauthn-2/)

## How a WebAuthn Sign-In Works

During registration the service stores the credential's public key. During sign-in it generates a short-lived, single-use challenge. The authenticator uses its private key to sign an assertion tied to that challenge and the relying party. The service checks the challenge, origin, relying party, signature, and required verification flags before issuing a session.

```mermaid
sequenceDiagram
    participant Browser as "Browser"
    participant Service as "Service"
    participant Auth as "Authenticator"
    Browser->>Service: Start sign-in
    Service-->>Browser: Issue challenge and relying party parameters
    Browser->>Auth: Request an assertion
    Auth-->>Browser: Verify user locally and sign assertion
    Browser->>Service: Return signed assertion
    Service-->>Browser: Issue session after checks pass
```

*User presence* confirms that a person interacted with the authenticator, such as by touching a security key. *User verification* involves stronger local verification, such as a PIN or biometric. The service must request and verify the appropriate assurance when it needs user verification. [W3C WebAuthn](https://www.w3.org/TR/webauthn-2/)

## Design Enrollment and Recovery

An account's assurance also depends on how credentials are added, replaced, and recovered. Require suitable reauthentication before adding a factor. Provide a recovery path that matches the value of the account, such as a second registered authenticator or one-time recovery codes with secure storage. Notify the account holder when an authenticator changes. A recovery procedure that uses weaker proof can reduce the protection offered by the normal sign-in flow.

An MFA check establishes identity at a point in time. The resulting session still needs expiration and protection, and the service still makes authorization decisions for each protected operation.

## Key Takeaways

- MFA combines different kinds of evidence. Two secrets from the same factor category still count as one factor.
- Origin-bound public-key authentication can provide phishing resistance, subject to enrollment and verification policy.
- Enrollment, recovery, and subsequent session handling determine how much protection the sign-in flow provides.

## Related Concepts

- [Hashing and Password Storage](../cryptography/hashing-and-password-storage.md) covers the password verifier.
- [Digital Signatures and Certificates](../cryptography/digital-signatures-and-certificates.md) explains public-key signatures.
- [Principle of Least Privilege](principle-of-least-privilege.md) explains how the service limits actions after authentication.

## References and Further Reading

- [NIST SP 800-63B-4](https://pages.nist.gov/800-63-4/sp800-63b.html). Authentication factors, phishing resistance, and account recovery.
- [W3C WebAuthn Level 2](https://www.w3.org/TR/webauthn-2/). Registration, assertions, and relying party verification.

---

**Previous:** [How TLS Works](../cryptography/how-tls-works.md) · **Next:** [Principle of Least Privilege](principle-of-least-privilege.md)
