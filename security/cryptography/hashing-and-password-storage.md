# Hashing and Password Storage

[Engineering Notes](../../README.md) › [Security](../README.md) › Cryptography

> **Definition:** A password verifier stores the output of a salted password hashing function with its parameters. During login it recomputes that output for the submitted password and compares the results.

## Contents

- [Why Password Hashing Uses Different Tools](#why-password-hashing-uses-different-tools)
- [Store Enough Metadata to Upgrade](#store-enough-metadata-to-upgrade)
- [Verify a Password with Node.js](#verify-a-password-with-nodejs)
- [Key Takeaways](#key-takeaways)
- [Related Concepts](#related-concepts)
- [References and Further Reading](#references-and-further-reading)

## Why Password Hashing Uses Different Tools

A fast hash such as SHA-256 can help identify data or detect accidental changes. Password verification has a different requirement. If someone obtains a verifier database, the server's login rate limit no longer controls how often the stored values can be tested. A purpose-built password hashing function makes each guess cost more compute or memory. A unique salt makes records for the same password produce different values.

| Value | What it does | Where it belongs |
| --- | --- | --- |
| Salt | Separates the computation for each password record | Stored with the verifier |
| Work factor | Sets the time or memory cost of computing a verifier | Stored with the verifier |
| Pepper | Optional application secret used as additional protection | Kept separately from the verifier database |
| Verifier | Derived value compared during login | Stored with its algorithm, parameters, and salt |

A salt is public metadata. It should be generated from a cryptographically secure random source, with a new value for each password record. A pepper has different storage and rotation requirements because the application must keep it secret. [NIST digital identity guidance](https://pages.nist.gov/800-63-4/sp800-63b.html) · [OWASP password storage guidance](https://cheatsheetseries.owasp.org/cheatsheets/Password_Storage_Cheat_Sheet.html)

## Store Enough Metadata to Upgrade

Prefer a password hashing scheme with tunable cost, such as Argon2id. Scrypt is another memory-hard option when Argon2id is unavailable. Store the algorithm and parameters alongside each verifier so the service can still verify older records. When an existing user successfully signs in with old parameters, the service can derive a new verifier from the supplied password and replace the old record. Inactive accounts may need a password reset to migrate.

Tune the cost at the expected authentication concurrency as well as on a single development machine. A configuration must leave enough capacity for legitimate logins. Online rate limits and multi-factor authentication still protect the separate login path. [RFC 9106](https://www.rfc-editor.org/rfc/rfc9106) · [OWASP password storage guidance](https://cheatsheetseries.owasp.org/cheatsheets/Password_Storage_Cheat_Sheet.html)

## Verify a Password with Node.js

This local example uses a synthetic password and Node's built-in scrypt. The verifier holds a fixed-length value, so the comparison can use `timingSafeEqual` with two buffers of equal length. The synchronous call suits a small demonstration. A server needs to manage hashing concurrency and avoid blocking its event loop.

```javascript
const { randomBytes, scryptSync, timingSafeEqual } = require('node:crypto');

const params = { N: 2 ** 17, r: 8, p: 1, maxmem: 256 * 1024 * 1024 };
const salt = randomBytes(16);
const password = 'example-only password';
const expected = scryptSync(password, salt, 32, params);

function verify(candidate) {
  const derived = scryptSync(candidate, salt, expected.length, params);
  return timingSafeEqual(derived, expected);
}

console.log('Correct password:', verify('example-only password'));
console.log('Different password:', verify('different example'));
```

Output from the Node.js example.

```text
Correct password: true
Different password: false
```

## Key Takeaways

- A password verifier needs per-record salts and an intentionally costly computation.
- Keep the algorithm and work factors with the record so old parameters can be upgraded after verification.
- A verifier protects against some consequences of database exposure. Online login defenses and recovery policies still matter.

## Related Concepts

- [Authentication Factors and MFA](../identity-and-access/authentication-factors-and-mfa.md) explains controls beyond a password.
- [Secrets Management](../identity-and-access/secrets-management.md) explains custody and rotation for application secrets.

## References and Further Reading

- [NIST SP 800-63B-4](https://pages.nist.gov/800-63-4/sp800-63b.html). Requirements for password verifiers and authenticators.
- [OWASP Password Storage Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Password_Storage_Cheat_Sheet.html). Scheme selection, parameter guidance, and upgrades.
- [RFC 9106](https://www.rfc-editor.org/rfc/rfc9106). Argon2 and its variants.
- [Node.js crypto API](https://nodejs.org/api/crypto.html). Scrypt and fixed-length comparison.

---

**Previous:** [Symmetric vs Asymmetric Encryption](symmetric-vs-asymmetric-encryption.md) · **Next:** [Digital Signatures and Certificates](digital-signatures-and-certificates.md)
