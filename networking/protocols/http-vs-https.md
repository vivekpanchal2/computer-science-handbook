# HTTP vs HTTPS

[Engineering Notes](../../README.md) › [Networking](../README.md) › Protocols

> **Definition:** HTTP defines how clients and servers exchange requests and responses. HTTPS protects those HTTP exchanges with TLS to authenticate the server and protect the confidentiality and integrity of the messages in transit.

## Contents

- [What HTTP Messages Contain](#what-http-messages-contain)
- [How HTTP Versions Carry Messages](#how-http-versions-carry-messages)
- [How HTTPS Establishes Trust](#how-https-establishes-trust)
- [Certificate Automation and HSTS](#certificate-automation-and-hsts)
- [What an Observer Can See](#what-an-observer-can-see)
- [Connection Setup and Performance](#connection-setup-and-performance)
- [Inspect HTTPS from the Command Line](#inspect-https-from-the-command-line)
- [Important Terminology](#important-terminology)
- [Common Misconceptions](#common-misconceptions)
- [Key Takeaways](#key-takeaways)
- [Related Concepts](#related-concepts)
- [References and Further Reading](#references-and-further-reading)

## What HTTP Messages Contain

A request identifies the operation to perform and the resource it targets. Headers carry information such as the target host, accepted content types, and credentials. Some requests carry content, such as a JSON document. A response reports the result through a status code and can include headers and content. The method, status, and headers have shared meanings across HTTP versions. [RFC 9110](https://www.rfc-editor.org/rfc/rfc9110)

In HTTP/1.1, the request and response start with readable text lines. This request asks for information about a status endpoint without requesting its response body.

```http
HEAD /status HTTP/1.1
Host: example.com
Accept: text/plain

```

A successful response might look like this. The response headers can describe what the content would be for a corresponding `GET` request.

```http
HTTP/1.1 200 OK
Content-Type: text/plain
Content-Length: 2

```

| Method | Typical meaning |
| --- | --- |
| `GET` | Retrieve a representation of the target resource |
| `HEAD` | Request the response metadata that a `GET` would return, with no response content |
| `POST` | Submit data for the target resource to process |
| `PUT` | Create or replace the state of the target resource |
| `DELETE` | Remove the association between the target URI and its current functionality |

| Status class | Meaning | Example |
| --- | --- | --- |
| `1xx` | Informational | `100 Continue` |
| `2xx` | Success | `200 OK` |
| `3xx` | Redirection or reuse of a cached response | `308 Permanent Redirect` or `304 Not Modified` |
| `4xx` | Client error | `404 Not Found` |
| `5xx` | Server error | `503 Service Unavailable` |

An HTTP request to an `http://` URL normally uses port 80. It can be read and changed by an on-path observer when carried without a separate protection layer. An `https://` URL normally uses port 443 and requires a secure connection. The application still uses HTTP methods and status codes over that connection.

## How HTTP Versions Carry Messages

| Version | Message framing | Transport |
| --- | --- | --- |
| HTTP/1.1 | Text start lines and headers, with rules for delimiting content | TCP, with TLS for HTTPS |
| HTTP/2 | Binary frames, compressed headers, and multiple logical streams on one connection | TCP. HTTPS commonly negotiates `h2` via TLS |
| HTTP/3 | HTTP frames carried on independent QUIC streams | QUIC over UDP with TLS 1.3 integrated into the transport |

HTTP/2 can carry several requests concurrently over one TCP connection. A missing TCP segment can still delay all HTTP/2 streams that need later bytes from that connection. HTTP/3 uses separate QUIC streams, so a loss that affects one stream can leave another stream's received data available. See [TCP vs UDP](tcp-vs-udp.md) for the transport behavior and connection timing. [RFC 9112](https://www.rfc-editor.org/rfc/rfc9112) · [RFC 9113](https://www.rfc-editor.org/rfc/rfc9113) · [RFC 9114](https://www.rfc-editor.org/rfc/rfc9114)

## How HTTPS Establishes Trust

In a typical full TLS 1.3 handshake, the client sends a **ClientHello** with its supported versions and an ephemeral key share. The server replies with a **ServerHello** that selects parameters and supplies its own key share. Both endpoints can derive handshake keys at that point. The remaining server handshake messages are encrypted, including its certificate chain and proof that it controls the leaf certificate's private key.

The client validates the certificate chain and the server's identity for the requested host. It also verifies the server's signature and Finished message, which bind authentication to the handshake. It then sends its own Finished message. Application traffic uses the negotiated traffic keys. The diagram shows a full TLS 1.3 handshake with server authentication, without a resumption attempt or a client certificate.

```mermaid
sequenceDiagram
    participant Client as "Client"
    participant Server as "Server"
    Client->>Server: ClientHello with key share
    Server-->>Client: ServerHello with key share
    Server-->>Client: Encrypted extensions, certificate, signature, Finished
    Note over Client: Validate chain, hostname, and handshake
    Client->>Server: Encrypted Finished
    Client->>Server: Encrypted HTTP request
    Server-->>Client: Encrypted HTTP response
```

### Verify the certificate chain and hostname

The server normally presents its leaf certificate and any intermediate certificates needed to build a chain. The client verifies their signatures up to a trust anchor in its own trust store and checks validity periods and relevant usage constraints. It also matches the name in the URL against an appropriate Subject Alternative Name in the leaf certificate. A certificate from a trusted issuer for `api.example.com` does not authenticate `www.example.com` unless the certificate covers that name too.

Trust can fail for separate reasons. A server might present the correct name but omit an intermediate certificate that the client needs. It might present a complete chain for a different name. Testing both chain verification and hostname verification distinguishes those cases. [RFC 8446](https://www.rfc-editor.org/rfc/rfc8446) · [RFC 9525](https://www.rfc-editor.org/rfc/rfc9525)

## Certificate Automation and HSTS

**ACME** automates certificate issuance and renewal. An ACME client places an order, completes a challenge to prove control of the requested domain, and submits a certificate signing request. For example, a DNS challenge asks the client to publish a specific TXT record. The application or server still needs to load the new certificate after renewal. [RFC 8555](https://www.rfc-editor.org/rfc/rfc8555)

**HTTP Strict Transport Security** (HSTS) is a policy a host announces in a `Strict-Transport-Security` response header over valid HTTPS. A supporting browser remembers the policy for the stated `max-age` and upgrades future HTTP navigations before making an unencrypted request. A plain HTTP redirect can only tell a browser to switch after the first insecure request has reached the server. Browser preload lists can provide an initial policy for listed sites. [RFC 6797](https://www.rfc-editor.org/rfc/rfc6797)

## What an Observer Can See

TLS protects the exchange between its endpoints. For example, if a load balancer terminates TLS, it can read the HTTP request. The load balancer's connection to the application has its own encryption policy.

| Information | Visibility to an on-path observer |
| --- | --- |
| HTTP method, path, query string, headers, and body | Encrypted inside HTTPS traffic |
| Destination IP, transport protocol, port, packet sizes, and timing | Visible on the underlying network path |
| DNS queries | Visible on a plaintext DNS hop. DoH or DoT can encrypt the hop to the resolver |
| TLS Server Name Indication (SNI) | Usually visible in ClientHello. With Encrypted Client Hello (ECH) successfully negotiated, the true target name is inside the encrypted inner ClientHello |

ECH uses a public outer ClientHello and an encrypted inner one. A client can discover an ECH configuration through a DNS HTTPS or SVCB record. An observer can still see the destination IP and outer public name, and a plaintext DNS lookup can separately disclose the requested hostname. See [DNS](dns.md) for encrypted DNS and service bindings. [RFC 9848](https://www.rfc-editor.org/rfc/rfc9848) · [RFC 9849](https://www.rfc-editor.org/rfc/rfc9849)

## Connection Setup and Performance

A fresh TLS connection adds setup work relative to plaintext HTTP over the same TCP path. A typical full TLS 1.3 handshake adds one round trip after TCP connection establishment. On a 40 ms path, that is roughly 40 ms before the first ordinary encrypted request, assuming no loss or extra handshake exchanges. Certificate verification and encryption also use CPU time.

Connections can carry many HTTP requests, so applications can reuse the handshake for later requests. TLS resumption can reduce setup work on a new connection, and a resumed session may permit early data for requests safe to replay. HTTP/3 can combine transport establishment with TLS negotiation through QUIC. Compare the negotiated protocol, connection reuse, and path conditions when interpreting a performance measurement.

## Inspect HTTPS from the Command Line

### Check an HTTP response with curl

The `-I` option sends a `HEAD` request and `-v` shows negotiation and HTTP headers. Look for the negotiated HTTP version and the response status. The output below came from a run with curl on Windows and is abridged.

```console
$ curl -v -I --max-time 10 https://example.com/
* ALPN: server accepted http/1.1
> HEAD / HTTP/1.1
< HTTP/1.1 200 OK
```

Use `curl.exe` if your Windows PowerShell session defines `curl` as a PowerShell alias. Builds with other TLS backends or HTTP versions can print different negotiation details.

### Check a TLS handshake with OpenSSL

`-servername` sets SNI, `-verify_hostname` checks the requested name against the certificate, and `-verify_return_error` stops on verification errors. The example reads from empty standard input so it can exit after showing the handshake details. Use a trust store appropriate to your OpenSSL installation. The output is from an OpenSSL run and is abridged.

```console
$ openssl s_client -connect example.com:443 -servername example.com \
  -verify_hostname example.com -verify_return_error -brief < /dev/null
Protocol version: TLSv1.3
Ciphersuite: TLS_AES_256_GCM_SHA384
Verification: OK
Verified peername: example.com
```

## Important Terminology

| Term | Meaning |
| --- | --- |
| HTTP semantics | Meaning of methods, status codes, headers, and content |
| TLS | Transport Layer Security, the protocol securing HTTPS |
| Leaf certificate | End-entity certificate identifying the server |
| Trust anchor | Trusted certificate or key used as a starting point for chain validation |
| ALPN | Negotiation of an application protocol, such as HTTP/2, during connection setup |
| SNI | Server name indication used to select the appropriate configuration on a shared endpoint |
| ECH | Extension that encrypts the inner TLS ClientHello |
| HSTS | Policy that directs a supporting browser to use HTTPS for a host |

## Common Misconceptions

- **HTTPS means HTTP/2.** HTTPS describes a secure exchange. A client can use HTTP/1.1, HTTP/2, or HTTP/3 for it.
- **An SSL certificate means the connection uses SSL.** The label survives in product names, but modern HTTPS uses TLS. SSL 2.0 and SSL 3.0 are prohibited by current IETF guidance. [RFC 6176](https://www.rfc-editor.org/rfc/rfc6176) · [RFC 7568](https://www.rfc-editor.org/rfc/rfc7568)
- **A valid certificate makes the site trustworthy.** Certificate checks authenticate the requested hostname to the client. The site's content and intent are separate judgments.

## Key Takeaways

- HTTP defines the messages and their meaning. HTTPS authenticates the server and protects those messages in transit.
- Successful TLS validation requires both a trusted certificate chain and an identity matching the URL's hostname.
- HTTPS encrypts content and headers, while transport metadata and separate DNS traffic can still reveal information.
- Connection reuse, TLS resumption, and QUIC can reduce the impact of handshake setup.

## Related Concepts

- [DNS](dns.md) explains name resolution, encrypted DNS, and HTTPS service records.
- [TCP vs UDP](tcp-vs-udp.md) explains the transport and handshake timing for HTTP connections.
- [What Is a Port?](../fundamentals/what-is-a-port.md) covers application endpoints and port numbers.
- [How the Internet Works](../architecture/how-the-internet-works.md) follows a page load across the network.

## References and Further Reading

- [RFC 9110](https://www.rfc-editor.org/rfc/rfc9110), [RFC 9112](https://www.rfc-editor.org/rfc/rfc9112), [RFC 9113](https://www.rfc-editor.org/rfc/rfc9113), and [RFC 9114](https://www.rfc-editor.org/rfc/rfc9114). HTTP semantics and the HTTP/1.1, HTTP/2, and HTTP/3 wire protocols.
- [RFC 8446](https://www.rfc-editor.org/rfc/rfc8446) and [RFC 9525](https://www.rfc-editor.org/rfc/rfc9525). TLS 1.3 handshakes and service identity verification.
- [RFC 8555](https://www.rfc-editor.org/rfc/rfc8555) and [RFC 6797](https://www.rfc-editor.org/rfc/rfc6797). ACME issuance and HSTS policy.
- [RFC 9848](https://www.rfc-editor.org/rfc/rfc9848) and [RFC 9849](https://www.rfc-editor.org/rfc/rfc9849). ECH discovery and TLS handshake protection.
- [curl manual](https://curl.se/docs/manpage.html) and [OpenSSL s_client manual](https://docs.openssl.org/master/man1/openssl-s_client/). Options for inspecting HTTP and TLS.

---

**Previous:** [DNS](dns.md) · **Next:** [Routers and Switches](../architecture/routers-and-switches.md)
