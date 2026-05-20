# Digital Signatures and Certificates

[Engineering Notes](../../README.md) › [Security](../README.md) › Cryptography

> **Definition:** A digital signature lets a verifier check that a message was signed with a particular private key. A public-key certificate binds a public key to an identity or permitted use through a signed statement.

## Contents

- [What a Signature Proves](#what-a-signature-proves)
- [What a Certificate Adds](#what-a-certificate-adds)
- [Verify a Signature with Node.js](#verify-a-signature-with-nodejs)
- [Key Takeaways](#key-takeaways)
- [Related Concepts](#related-concepts)
- [References and Further Reading](#references-and-further-reading)

## What a Signature Proves

A signer generates a signature over a defined byte sequence using a private key. A verifier supplies the expected message, signature, and public key. Verification succeeds only when those inputs are consistent with the signing key and algorithm.

For example, a release service can sign a manifest that includes the version and a file digest. A client that trusts the release verification key can check that manifest and compare the downloaded file's digest against it. A manifest signed by an unknown key still needs a trust decision. Signing also leaves the content readable. [NIST Digital Signature Standard](https://csrc.nist.gov/pubs/fips/186-5/final)

## What a Certificate Adds

An X.509 certificate includes a public key, issuer and subject information, validity dates, and extensions. A TLS server certificate usually identifies the service through its Subject Alternative Name extension. The issuer signs the certificate and its contents. An intermediate certificate can authorize another public key to issue certificates under the limits set by its extensions.

```mermaid
flowchart LR
    Root["Configured trust anchor"] -->|"Authenticates issuing CA"| Intermediate["Intermediate certificate"]
    Intermediate -->|"Signs the leaf"| Leaf["Service certificate"]
    Leaf -->|"Binds a public key to a service name"| Service["Expected service identity"]
```

A client builds and validates a path to a configured trust anchor. It checks signatures, validity periods, relevant extensions and constraints, and the service name it originally expected. The service must also prove possession of the associated private key in the protocol. In TLS 1.3 it does this by signing the handshake transcript in `CertificateVerify`. A correctly signed certificate for `api.example.com` cannot satisfy a connection to `www.example.com` unless that name is also covered. [RFC 5280](https://www.rfc-editor.org/rfc/rfc5280) · [RFC 9525](https://www.rfc-editor.org/rfc/rfc9525)

## Verify a Signature with Node.js

This example signs a short release manifest using a temporary Ed25519 key pair. The verifier sees the public key and returns different results for the original and a modified message.

```javascript
const { generateKeyPairSync, sign, verify } = require('node:crypto');

const { privateKey, publicKey } = generateKeyPairSync('ed25519');
const manifest = Buffer.from('release=1.2.0');
const modified = Buffer.from('release=1.2.1');
const signature = sign(null, manifest, privateKey);

console.log('Original:', verify(null, manifest, publicKey, signature));
console.log('Modified:', verify(null, modified, publicKey, signature));
```

Output from the Node.js example.

```text
Original: true
Modified: false
```

## Key Takeaways

- A signature protects the integrity and authenticity of the signed bytes for a trusted verification key.
- A certificate makes a signed claim about a public key. The verifier checks the claim, the issuer chain, and the identity it expects.
- Proof of private-key possession in a live protocol complements validation of the certificate itself.

## Related Concepts

- [Symmetric vs Asymmetric Encryption](symmetric-vs-asymmetric-encryption.md) distinguishes signing from confidentiality and key agreement.
- [HTTP vs HTTPS](../../networking/protocols/http-vs-https.md) shows the certificate checks a web client performs.

## References and Further Reading

- [FIPS 186-5](https://csrc.nist.gov/pubs/fips/186-5/final). Digital signature algorithms and requirements.
- [RFC 5280](https://www.rfc-editor.org/rfc/rfc5280) and [RFC 9525](https://www.rfc-editor.org/rfc/rfc9525). X.509 certificate paths and matching the expected TLS service identity.
- [Node.js crypto API](https://nodejs.org/api/crypto.html). Ed25519 key generation, signing, and verification.

---

**Previous:** [Hashing and Password Storage](hashing-and-password-storage.md) · **Next:** [How TLS Works](how-tls-works.md)
