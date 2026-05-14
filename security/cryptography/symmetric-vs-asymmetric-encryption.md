# Symmetric vs Asymmetric Encryption

[Engineering Notes](../../README.md) › [Security](../README.md) › Cryptography

> **Definition:** Symmetric encryption uses a shared secret key to encrypt and decrypt data. Asymmetric encryption uses a public key to encrypt data that the corresponding private key can decrypt.

## Contents

- [What Each Key Can Do](#what-each-key-can-do)
- [Authenticate the Ciphertext](#authenticate-the-ciphertext)
- [Why Systems Combine the Two](#why-systems-combine-the-two)
- [Encrypt and Decrypt with Node.js](#encrypt-and-decrypt-with-nodejs)
- [Key Takeaways](#key-takeaways)
- [Related Concepts](#related-concepts)
- [References and Further Reading](#references-and-further-reading)

## What Each Key Can Do

A system that encrypts a backup with a symmetric key must make that same key available when it restores the backup. A sender using public-key encryption can encrypt to a recipient whose public key it knows, while the recipient keeps the private key needed to decrypt. Either design depends on controlling who can use the relevant keys.

| Mechanism | Key material | Typical use |
| --- | --- | --- |
| Symmetric encryption | A shared secret key | Encrypt files, backups, and application traffic |
| Public-key encryption | Public encryption key and private decryption key | Protect small values for a known recipient |
| Key agreement | A private value and a peer's public value | Derive a shared secret across a connection |
| Digital signature | Private signing key and public verification key | Verify the source and integrity of a message |

These are different operations. An asymmetric key pair may be defined for key agreement or signing, depending on the algorithm. For example, X25519 is used for key agreement and Ed25519 for signatures. Public keys that belong to remote parties need authentication before they are trusted. [NIST key management guidance](https://csrc.nist.gov/pubs/sp/800/57/pt1/r5/final)

## Authenticate the Ciphertext

AES is a block cipher. To encrypt application data, a protocol needs a mode that defines how to use it. AES-GCM is an *authenticated encryption with associated data* (AEAD) mode. It takes a key, a nonce, an optional piece of unencrypted metadata, and plaintext. It returns ciphertext and an authentication tag. A matching key, nonce, metadata, and valid tag are required to recover and accept the plaintext.

A nonce is normally sent with the ciphertext. Its security requirement is uniqueness for a given GCM key. A new nonce with the same key is safe only under that key's nonce-allocation and usage limits. Authenticated metadata remains visible, which is useful for a record header that must be read before decryption. [FIPS 197](https://csrc.nist.gov/pubs/fips/197/final) · [RFC 5116](https://www.rfc-editor.org/rfc/rfc5116)

## Why Systems Combine the Two

In a typical TLS connection, asymmetric key agreement gives the peers a shared secret. A signature authenticates the server's handshake, and a key derivation function turns the shared secret and handshake context into symmetric traffic keys. Symmetric authenticated encryption then protects the records. This avoids pre-sharing a new symmetric key with each server and lets the connection encrypt data efficiently. [RFC 8446](https://www.rfc-editor.org/rfc/rfc8446)

## Encrypt and Decrypt with Node.js

This example generates a fresh key and nonce for a single message and authenticates a visible header. When decrypting with Node's streaming API, wait for `final()` to succeed before using any plaintext. The example discards the key when the process exits.

```javascript
const { createCipheriv, createDecipheriv, randomBytes } = require('node:crypto');

const algorithm = 'aes-256-gcm';
const key = randomBytes(32);
const nonce = randomBytes(12);
const header = Buffer.from('record-v1');

const cipher = createCipheriv(algorithm, key, nonce);
cipher.setAAD(header);
const ciphertext = Buffer.concat([cipher.update('example record'), cipher.final()]);
const tag = cipher.getAuthTag();

const decipher = createDecipheriv(algorithm, key, nonce);
decipher.setAAD(header);
decipher.setAuthTag(tag);
const plaintext = Buffer.concat([decipher.update(ciphertext), decipher.final()]);
console.log(plaintext.toString());
```

Output from the Node.js example.

```text
example record
```

## Key Takeaways

- Symmetric encryption needs the same secret at both ends. Public-key encryption separates the encryption and decryption keys.
- AEAD verifies ciphertext integrity and can authenticate metadata that stays visible.
- Protocols can combine key agreement, digital signatures, and symmetric encryption to solve distinct problems.

## Related Concepts

- [Digital Signatures and Certificates](digital-signatures-and-certificates.md) explains how a public key can verify identity and integrity.
- [HTTP vs HTTPS](../../networking/protocols/http-vs-https.md) shows where these operations appear in a web connection.

## References and Further Reading

- [NIST SP 800-57 Part 1 Rev. 5](https://csrc.nist.gov/pubs/sp/800/57/pt1/r5/final). Key types, use, and protection.
- [RFC 5116](https://www.rfc-editor.org/rfc/rfc5116). The AEAD interface and AES-GCM nonce requirements.
- [Node.js crypto API](https://nodejs.org/api/crypto.html). Cipher and decipher APIs used in the example.

---

[Security roadmap](../README.md#learning-roadmap) · **Next:** [Hashing and Password Storage](hashing-and-password-storage.md)
