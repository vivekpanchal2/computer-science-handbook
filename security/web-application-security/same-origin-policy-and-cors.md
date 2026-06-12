# Same-Origin Policy and CORS

[Engineering Notes](../../README.md) › [Security](../README.md) › Web Application Security

> **Definition:** The same-origin policy limits how browser code interacts with resources from other origins. Cross-Origin Resource Sharing (CORS) lets a server authorize a browser to expose selected cross-origin responses to code.

## Contents

- [What Counts as the Same Origin](#what-counts-as-the-same-origin)
- [How a Browser Checks CORS](#how-a-browser-checks-cors)
- [Return Headers That Match Policy](#return-headers-that-match-policy)
- [Key Takeaways](#key-takeaways)
- [Related Concepts](#related-concepts)
- [References and Further Reading](#references-and-further-reading)

## What Counts as the Same Origin

For ordinary HTTP URLs, an origin is the scheme, hostname, and effective port. Paths, queries, and fragments do not change it. Subdomains normally have different origins, even when they belong to the same site.

| URL compared with `https://app.example.com/account` | Relationship |
| --- | --- |
| `https://app.example.com/settings` | Same origin |
| `https://app.example.com:443/settings` | Same origin because 443 is the default HTTPS port |
| `https://api.example.com/account` | Different hostname |
| `http://app.example.com/account` | Different scheme and effective port |
| `https://app.example.com:8443/account` | Different port |

The policy restricts cross-origin reads and access to documents. Browsers can still make some cross-origin requests or embed certain resources, such as images, without giving the reading script access to the response data. [MDN same-origin policy](https://developer.mozilla.org/en-US/docs/Web/Security/Defenses/Same-origin_policy)

## How a Browser Checks CORS

Suppose JavaScript at `https://app.example.com` needs to update an account through `https://api.example.com`. The browser sends an `Origin` header. For a cross-origin `PUT` with JSON, it first makes an `OPTIONS` request called a *preflight*. The preflight asks whether the origin, method, and request headers are allowed. The server's response controls whether the browser can send the actual request.

```mermaid
sequenceDiagram
    participant Browser as "Browser at app.example.com"
    participant API as "API at api.example.com"
    Browser->>API: OPTIONS with origin, method, and requested headers
    API-->>Browser: Allow the origin, PUT, and Content-Type
    Browser->>API: PUT with Origin and JSON body
    API-->>Browser: Response with Access-Control-Allow-Origin
```

The API must include a matching `Access-Control-Allow-Origin` on the actual response for the browser to expose that response to the calling script. Requests that meet the CORS safelist requirements can be sent without preflight. The browser can still restrict access to their responses. [Fetch Standard](https://fetch.spec.whatwg.org/#http-cors-protocol) · [MDN CORS guide](https://developer.mozilla.org/en-US/docs/Web/HTTP/Guides/CORS)

## Return Headers That Match Policy

The following is an illustrative preflight response for the application origin above. A preflight carries no request body for the application update. Authorization for that update still happens when the API receives the actual request.

```http
HTTP/1.1 204 No Content
Access-Control-Allow-Origin: https://app.example.com
Access-Control-Allow-Methods: PUT
Access-Control-Allow-Headers: Content-Type
Vary: Origin
```

If the server chooses a response origin from an allowlist, it should compare the complete request origin and vary the cached response by `Origin`. For an eligible credentialed browser request, the response needs the explicit allowed origin and `Access-Control-Allow-Credentials: true`. The wildcard origin cannot be used for that credentialed response. Cookie scope and browser cookie policy still affect whether a cookie is sent.

CORS controls a browser's access to a response. The API must enforce authentication and authorization itself because other clients can send requests independently of a browser. Cross-site request forgery prevention is also a separate requirement for state-changing operations that rely on ambient credentials such as session cookies. Successful responses and error responses should follow the intended CORS policy so permitted frontends can diagnose application failures.

## Key Takeaways

- Compare scheme, hostname, and effective port when deciding whether two HTTP URLs share an origin.
- A preflight checks the browser's proposed method and headers. The actual response still needs an appropriate CORS header.
- Use an explicit origin allowlist for credentialed browser access and enforce resource permissions on the server.

## Related Concepts

- [HTTP vs HTTPS](../../networking/protocols/http-vs-https.md) covers HTTP messages and protected transport.
- [Principle of Least Privilege](../identity-and-access/principle-of-least-privilege.md) explains server-side authorization decisions.
- [Security roadmap](../README.md#learning-roadmap) links the other notes in the module.

## References and Further Reading

- [WHATWG Fetch Standard](https://fetch.spec.whatwg.org/#http-cors-protocol). CORS requests, preflights, credentials, and response checks.
- [MDN same-origin policy](https://developer.mozilla.org/en-US/docs/Web/Security/Defenses/Same-origin_policy) and [MDN CORS guide](https://developer.mozilla.org/en-US/docs/Web/HTTP/Guides/CORS). Browser origin and response-handling examples.

---

**Previous:** [VPNs](../network-security/vpns.md) · [Security roadmap](../README.md#learning-roadmap)
