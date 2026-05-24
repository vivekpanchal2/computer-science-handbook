# How TLS Works

[Engineering Notes](../../README.md) › [Security](../README.md) › Cryptography

> **Definition:** Transport Layer Security (TLS) authenticates peers as required by the application and derives traffic keys to protect data in transit. TLS 1.3 separates handshake authentication, key derivation, and protection of application records.

## Contents

- [Where the Keys Come From](#where-the-keys-come-from)
- [What Authenticates the Handshake](#what-authenticates-the-handshake)
- [How Records Are Protected](#how-records-are-protected)
- [Resumption and Early Data](#resumption-and-early-data)
- [Key Takeaways](#key-takeaways)
- [Related Concepts](#related-concepts)
- [References and Further Reading](#references-and-further-reading)

## Where the Keys Come From

In a typical full TLS 1.3 handshake, the client and server exchange ephemeral public key shares. Each side uses its own temporary private value and the peer's share to derive the same secret. The shared secret is never sent directly. TLS combines it with handshake context in a key schedule based on the HMAC-based Extract-and-Expand Key Derivation Function (HKDF).

TLS uses the key schedule to derive separate secrets for different purposes and directions. The client can decrypt the server's protected handshake messages after processing `ServerHello`, before it has finished verifying the server. A later authentication check determines whether the client can trust that connection. [RFC 8446](https://www.rfc-editor.org/rfc/rfc8446) · [RFC 5869](https://www.rfc-editor.org/rfc/rfc5869)

```mermaid
flowchart LR
    Shares["Ephemeral key shares"] --> Secret["Shared secret"]
    Secret --> Schedule["HKDF key schedule"]
    Transcript["Handshake transcript hash"] --> Schedule
    Schedule --> Handshake["Handshake traffic keys"]
    Schedule --> Application["Application traffic keys"]
```

## What Authenticates the Handshake

| Input or message | What it establishes |
| --- | --- |
| Certificate chain | The public key and identity the issuer vouches for |
| CertificateVerify | A signature that binds the authenticated key to this handshake transcript |
| Finished | A keyed check of the transcript based on the negotiated secrets |

The *transcript* is the sequence of handshake messages included in the protocol's hash calculations. Checking it connects the advertised parameters, identity, and negotiated secrets to the same exchange. If a check fails, affected application data should not be accepted. The [HTTP vs HTTPS note](../../networking/protocols/http-vs-https.md) shows the message order in a full web handshake.

## How Records Are Protected

TLS 1.3 creates a symmetric authenticated-encryption key and a static initialization vector for each sending direction. The record layer derives a nonce for each encrypted record from that vector and the record sequence number. The receiver computes the corresponding nonce and verifies the record's authentication tag before delivering its contents. Direction-specific keys and sequential record numbers let the peers account for each record under a given key.

The TLS version, cipher suite, key exchange group, and signature algorithm are distinct negotiated properties. A TLS 1.3 cipher suite specifies the AEAD algorithm and the HKDF hash. It need not name the certificate signature algorithm or the key exchange group. QUIC uses the TLS handshake to establish secrets and applies its own packet protection over UDP. [RFC 8446](https://www.rfc-editor.org/rfc/rfc8446) · [RFC 9001](https://www.rfc-editor.org/rfc/rfc9001)

## Resumption and Early Data

A server can issue a session ticket that lets a client resume using a pre-shared key derived from a previous connection. When resumption includes a fresh ephemeral exchange, it adds fresh shared-secret material. A client may also be able to send *early data* before the new handshake completes. Such data can be replayed, so protocols and applications that permit it need to restrict the operations accepted in that phase.

Ephemeral key agreement in a full handshake provides forward secrecy when the ephemeral secrets are discarded. Later possession of the server's long-term signing key alone is insufficient to recover earlier traffic keys. The application still needs to protect plaintext and keys at both endpoints.

## Key Takeaways

- The key schedule derives separate handshake and application traffic keys for each direction.
- Certificate validation, the signature, and the Finished check connect the expected peer to the negotiated handshake.
- TLS records use symmetric AEAD. Early data and resumption have their own security properties.

## Related Concepts

- [Digital Signatures and Certificates](digital-signatures-and-certificates.md) explains path validation and verification keys.
- [Symmetric vs Asymmetric Encryption](symmetric-vs-asymmetric-encryption.md) covers AEAD and the different jobs of cryptographic keys.
- [TCP vs UDP](../../networking/protocols/tcp-vs-udp.md) compares TCP plus TLS with QUIC setup.

## References and Further Reading

- [RFC 8446](https://www.rfc-editor.org/rfc/rfc8446). TLS 1.3 handshake, key schedule, records, and resumption.
- [RFC 5869](https://www.rfc-editor.org/rfc/rfc5869). The HKDF extract and expand construction.
- [RFC 9001](https://www.rfc-editor.org/rfc/rfc9001). How QUIC uses TLS and protects packets.

---

**Previous:** [Digital Signatures and Certificates](digital-signatures-and-certificates.md) · **Next:** [Authentication Factors and MFA](../identity-and-access/authentication-factors-and-mfa.md)
