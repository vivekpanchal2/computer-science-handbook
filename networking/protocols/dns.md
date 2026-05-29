# DNS

[Engineering Notes](../../README.md) › [Networking](../README.md) › Protocols

> **Definition:** The Domain Name System (DNS) is a distributed database of names and resource records. Clients query it to find addresses, mail servers, name servers, and other information associated with a name.

## Contents

- [Why DNS Exists](#why-dns-exists)
- [DNS Names and Zone Delegation](#dns-names-and-zone-delegation)
- [How a Name Is Resolved](#how-a-name-is-resolved)
- [Common Record Types](#common-record-types)
- [Caching and Record Changes](#caching-and-record-changes)
- [Transport and Security](#transport-and-security)
- [Inspect DNS from the Command Line](#inspect-dns-from-the-command-line)
- [Important Terminology](#important-terminology)
- [Common Misconceptions](#common-misconceptions)
- [Key Takeaways](#key-takeaways)
- [Related Concepts](#related-concepts)
- [References and Further Reading](#references-and-further-reading)

## Why DNS Exists

Before DNS, hosts on the ARPANET relied on a centrally maintained host table. As networks and hosts multiplied, distributing updates through one file became unwieldy. DNS delegated responsibility for parts of the namespace to different operators and let resolvers cache answers near clients. The original architecture and wire format are described in RFC 1034 and RFC 1035. [RFC 1034](https://www.rfc-editor.org/rfc/rfc1034) · [RFC 1035](https://www.rfc-editor.org/rfc/rfc1035)

A name can also outlive a server's address. An operator moving a site can change the addresses published for `www.example.com.` while clients keep using that name. Configuring the name and connecting to the resulting address are separate operations.

## DNS Names and Zone Delegation

A DNS name consists of labels separated by dots. Read `www.example.com.` from right to left. The final dot represents the DNS root. The next label, `com`, is a top-level domain. Below it are `example.com.` and `www.example.com.`. The trailing dot marks an absolute name and prevents a resolver from appending a local search suffix.

A *domain* is a subtree of names. A *zone* is the portion of that subtree served under one administrative authority. The top of a zone is its *apex*. For example, the `example.com.` zone might contain `www.example.com.` and delegate `lab.example.com.` to another team. The parent then publishes name server (NS) records for the child. The child servers maintain the records below that delegation.

If the child's name server is named inside the child zone, such as `ns1.example.com.` for `example.com.`, following the delegation would otherwise require resolving a name inside a zone whose server address is still unknown. The parent can provide a *glue* address in the referral so the recursive resolver can reach that server.

## How a Name Is Resolved

Three roles handle the lookup.

| Role | Responsibility |
| --- | --- |
| Stub resolver | Sends a query on behalf of an application, usually to a recursive resolver supplied by the OS or network configuration |
| Recursive resolver | Returns an answer or failure to the stub, using a cache or querying other DNS servers |
| Authoritative server | Answers from zones it serves and returns referrals for delegated children |

Suppose an application asks for the IPv4 address of `www.example.com.` and the recursive resolver lacks a useful cached answer or delegation. The stub asks the recursive resolver to complete the lookup. The resolver follows referrals from a root server to a `com.` server and then to an `example.com.` server. The latter supplies the record. The diagram shows the logical path for an illustrative zone.

```mermaid
sequenceDiagram
    participant Stub as "Stub resolver"
    participant Rec as "Recursive resolver"
    participant Root as "Root server"
    participant Tld as ".com authority"
    participant Zone as "example.com authority"
    Stub->>Rec: Resolve www.example.com A
    Rec->>Root: Where is the next authority?
    Root-->>Rec: Referral to .com
    Rec->>Tld: Where is the example.com authority?
    Tld-->>Rec: Referral to example.com
    Rec->>Zone: Query www.example.com A
    Zone-->>Rec: Authoritative A record and TTL
    Rec-->>Stub: Return the answer
```

The resolver might already know the relevant zone's servers from a previous lookup. In that case it starts at the closest cached delegation. If it has a valid cached answer, it can respond immediately. An upstream query that follows a referral is *iterative*. The request from the stub is *recursive* because the stub delegates completion of the query to the resolver. [RFC 9499](https://www.rfc-editor.org/rfc/rfc9499)

## Common Record Types

A resource record contains a name, type, class, TTL, and type-specific data. Most internet records use class `IN`. Records with the same name, class, and type form an *RRset*. For example, a name can have several `A` records in one RRset.

| Type | What it describes | Illustrative value |
| --- | --- | --- |
| `A` | IPv4 address | `198.51.100.7` |
| `AAAA` | IPv6 address | `2001:db8::7` |
| `CNAME` | Alias to another DNS name | `web.example.net.` |
| `MX` | Mail exchanger, with lower preference values tried first | `10 mail.example.net.` |
| `NS` | Authoritative name server for a zone | `ns1.example.com.` |
| `SOA` | Zone metadata including its serial and timing values | A serial used to detect zone updates |
| `TXT` | Text interpreted by the consuming application | `"v=spf1 -all"` |
| `PTR` | Pointer to another name, often for reverse DNS | `www.example.com.` |
| `SRV` | Target host and port for a named service, with priority and weight | `10 5 443 service.example.net.` |
| `CAA` | Certificate issuance policy consulted by certificate authorities | `0 issue "ca.example.net"` |
| `HTTPS` | HTTP service binding with a target and optional connection parameters | `1 . alpn="h3,h2"` |

A `CNAME` owner generally cannot have other record types. Since a zone apex requires `SOA` and `NS` records, a standard `CNAME` cannot be added there. A provider's alias or flattening feature can publish synthesized address records at the apex. An `HTTPS` record in AliasMode can also provide apex aliasing for clients that support it and coexist with the required zone records. [RFC 2181](https://www.rfc-editor.org/rfc/rfc2181) · [RFC 9460](https://www.rfc-editor.org/rfc/rfc9460)

## Caching and Record Changes

The *time to live* (TTL) is how long a record can be cached, in seconds. If a resolver fetches a record at 12:00 with a TTL of 300 and the operator changes it at 12:01, the resolver can keep returning the old value until 12:05. Another resolver that queries the updated authority at 12:02 can already return the new value. Lowering a TTL takes effect for answers fetched after the change. Previously cached answers retain the TTL they received.

Resolvers also cache negative answers.

| Answer | What it means | Example |
| --- | --- | --- |
| `NXDOMAIN` | The name does not exist | `missing.example.com.` is absent |
| `NODATA` | The name exists but lacks the requested type. The response normally has status `NOERROR` | `www.example.com.` has an `A` record but no `AAAA` record |

An authoritative negative response includes the zone's SOA. The starting negative TTL is the lesser of the SOA TTL and its MINIMUM field. For example, an SOA TTL of 600 seconds and a MINIMUM of 300 seconds yield a negative TTL of 300 seconds. A cached negative answer explains why a newly added name can still appear absent to clients of one resolver. Resolution failures such as unreachable authorities also have caching rules and are distinct from definitive negative answers. [RFC 2308](https://www.rfc-editor.org/rfc/rfc2308) · [RFC 9520](https://www.rfc-editor.org/rfc/rfc9520)

What operators call *DNS propagation* after a change often combines two separate effects. Authoritative servers can take time to synchronize a new zone version, and resolvers refresh their caches on different schedules. Check the authoritative answer first, then compare it with the answer and remaining TTL returned by the recursive resolver that the affected client uses.

## Transport and Security

### DNS over UDP and TCP

Conventional DNS uses UDP or TCP on **port 53**. A client often starts with UDP. The original UDP payload limit was 512 bytes. *Extension Mechanisms for DNS* (EDNS(0)) let peers advertise a larger UDP payload size and carry options in an OPT pseudo-record. If a server sets the truncated (TC) flag in a UDP response, a client can retry over TCP for the complete answer. TCP can also be used directly. [RFC 6891](https://www.rfc-editor.org/rfc/rfc6891) · [RFC 7766](https://www.rfc-editor.org/rfc/rfc7766)

### Encrypted transport and signed data

| Mechanism | What it protects |
| --- | --- |
| DNS over TLS (DoT) | Encrypts DNS messages over a TLS connection, normally to port 853 |
| DNS over HTTPS (DoH) | Carries DNS messages over HTTPS, commonly on port 443 |
| DNS Security Extensions (DNSSEC) | Let a validator check that a signed RRset or denial of existence came from the relevant zone and was not altered |

DoT and DoH protect messages on the encrypted hop, such as between a device and its chosen resolver. That resolver still sees the queries. The resolver's own queries to authoritative servers may use a different transport. DNSSEC uses signatures and a chain of trust, with DNSKEY and parent DS records linking signed zones back to a trust anchor. DNSSEC provides data origin authentication and integrity while leaving query names and records readable on an unencrypted transport. [RFC 7858](https://www.rfc-editor.org/rfc/rfc7858) · [RFC 8484](https://www.rfc-editor.org/rfc/rfc8484) · [RFC 4033](https://www.rfc-editor.org/rfc/rfc4033)

## Inspect DNS from the Command Line

The outputs below are illustrative and abridged. The example IP is reserved for documentation. A live lookup of the reserved domain can return different records.

### Query the configured resolver

On systems with BIND's `dig` utility, `+noall +answer` limits the display to the answer section. The number after the name is the TTL remaining in the answer from that server.

```console
$ dig www.example.com. A +noall +answer
www.example.com.    300    IN    A    198.51.100.7
```

For a missing name, run `dig missing.example.com. A` without the display filters to see the response status and the authority section. Check the status to distinguish `NXDOMAIN` from a `NOERROR` response that lacks records of the requested type.

### Follow the delegation

`dig +trace` performs iterative queries so you can see the referrals. It can help diagnose a broken delegation. It requires direct access to the authoritative servers and therefore may behave differently from a query to the configured recursive resolver.

```console
$ dig +trace www.example.com. A
.                   518400 IN    NS   a.root-servers.net.
com.                172800 IN    NS   a.gtld-servers.net.
example.com.        172800 IN    NS   ns1.example.com.
www.example.com.    300    IN    A    198.51.100.7
```

### Query from Windows PowerShell

`Resolve-DnsName` can request a record type explicitly. `-DnsOnly` uses DNS for the query. Adding `-Server` with a resolver's address lets you compare responses from different resolvers.

```console
PS> Resolve-DnsName -Name www.example.com. -Type A -DnsOnly

Name                 Type TTL Section IPAddress
----                 ---- --- ------- ---------
www.example.com      A    300 Answer  198.51.100.7
```

## Important Terminology

| Term | Meaning |
| --- | --- |
| Zone | Portion of the namespace served by a particular authority |
| Apex | Highest name in a zone, where its SOA and NS records live |
| Delegation | Assignment of responsibility for a child zone to its authoritative servers |
| Referral | Response directing a resolver to other name servers |
| Glue | Address information provided with a delegation to help reach a child name server |
| RRset | Group of records with the same owner, type, and class |
| TTL | Cache lifetime associated with a record or negative answer |

## Common Misconceptions

- **Every resolver updates at the same time.** Different cache ages and authoritative server synchronization can leave clients seeing different answers after an edit.
- **DNS uses UDP only.** Both UDP and TCP are standard transports, with TCP available for truncated UDP replies and direct queries.
- **A CNAME can point the apex anywhere.** The required SOA and NS records at the apex conflict with a standard CNAME. Address records and compatible service bindings can express different kinds of indirection.

## Key Takeaways

- Authoritative servers publish zone data. Recursive resolvers follow delegations and cache answers for clients.
- TTLs control the lifetime of both positive and negative cached answers and are central to diagnosing changes.
- DNS commonly uses UDP or TCP on port 53. DoT and DoH encrypt a transport hop, while DNSSEC validates signed DNS data.

## Related Concepts

- [TCP vs UDP](tcp-vs-udp.md) compares the transports used by conventional DNS.
- [DHCP](../addressing/dhcp.md) explains how a client can learn its resolver addresses.
- [IPv4 vs IPv6](../addressing/ipv4-vs-ipv6.md) describes DNS64 and its role in reaching IPv4 services.
- [HTTP vs HTTPS](http-vs-https.md) covers the security and transport protocols used by web clients and DoH.

## References and Further Reading

- [RFC 1034](https://www.rfc-editor.org/rfc/rfc1034), [RFC 1035](https://www.rfc-editor.org/rfc/rfc1035), and [RFC 9499](https://www.rfc-editor.org/rfc/rfc9499). The DNS architecture, wire format, and current terminology.
- [RFC 2181](https://www.rfc-editor.org/rfc/rfc2181), [RFC 8659](https://www.rfc-editor.org/rfc/rfc8659), and [RFC 9460](https://www.rfc-editor.org/rfc/rfc9460). CNAME constraints, CAA policy, and HTTPS service bindings.
- [RFC 2308](https://www.rfc-editor.org/rfc/rfc2308) and [RFC 9520](https://www.rfc-editor.org/rfc/rfc9520). Negative caching and resolution failure caching.
- [RFC 6891](https://www.rfc-editor.org/rfc/rfc6891) and [RFC 7766](https://www.rfc-editor.org/rfc/rfc7766). EDNS(0) and DNS over TCP.
- [RFC 7858](https://www.rfc-editor.org/rfc/rfc7858), [RFC 8484](https://www.rfc-editor.org/rfc/rfc8484), and [RFC 4033](https://www.rfc-editor.org/rfc/rfc4033). DoT, DoH, and the DNSSEC trust model.
- [BIND dig manual](https://bind9.readthedocs.io/en/latest/manpages.html#dig-dns-lookup-utility) and [Microsoft Resolve-DnsName reference](https://learn.microsoft.com/en-us/powershell/module/dnsclient/resolve-dnsname?view=windowsserver2025-ps). Command options and examples.

---

**Previous:** [TCP vs UDP](tcp-vs-udp.md) · **Next:** [HTTP vs HTTPS](http-vs-https.md)
