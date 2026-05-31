# How the Internet Works

[Engineering Notes](../../README.md) › [Networking](../README.md) › Architecture

> **Definition:** The internet is a network of independently operated networks that exchange IP traffic. Shared protocols let a device discover a service and reach it across networks that have their own operators, equipment, and routing policies.

## Contents

- [From a Local Network to the Internet](#from-a-local-network-to-the-internet)
- [Autonomous Systems and Interconnection](#autonomous-systems-and-interconnection)
- [How BGP Exchanges Reachability](#how-bgp-exchanges-reachability)
- [What Routing Incidents Reveal](#what-routing-incidents-reveal)
- [CDNs and the Physical Internet](#cdns-and-the-physical-internet)
- [Follow a Page Load](#follow-a-page-load)
- [Who Coordinates the Internet](#who-coordinates-the-internet)
- [Trace a Path](#trace-a-path)
- [Important Terminology](#important-terminology)
- [Common Misconceptions](#common-misconceptions)
- [Key Takeaways](#key-takeaways)
- [Related Concepts](#related-concepts)
- [References and Further Reading](#references-and-further-reading)

## From a Local Network to the Internet

A laptop first connects to a local Wi-Fi or Ethernet network. Its gateway connects that network to an internet service provider (ISP) or another upstream network. The upstream network may pass the traffic through several other networks before it reaches the destination.

What makes those networks interoperable is that their routers understand IP addresses and can forward packets toward reachable prefixes. Each network chooses how to operate its own equipment and which neighboring networks to exchange routes and traffic with. The web is an application that uses this infrastructure. Mail, video calls, and other services use the same internet.

## Autonomous Systems and Interconnection

An *autonomous system* (AS) is a network or group of networks that presents a common routing policy to other networks. Public autonomous systems are identified by *autonomous system numbers* (ASNs). An ISP, a university, or a cloud provider might operate one or more ASes. BGP originally used two-byte ASNs, and RFC 6793 defines support for four-byte ASNs. [RFC 6793](https://www.rfc-editor.org/rfc/rfc6793)

| Relationship | What it provides |
| --- | --- |
| Transit | An upstream network carries traffic toward the wider internet for its customer. The provider typically charges for that service |
| Peering | Two networks exchange traffic for their own destinations and any customer networks covered by their agreement. Peering can be paid or settlement-free |
| Internet exchange point (IXP) | Shared switching infrastructure where networks can connect and establish peering or other interconnection arrangements |

An ISP can buy transit for general reachability and peer with a CDN for traffic to that CDN's customers and services. Peering can keep those packets within a region and reduce reliance on an upstream provider. IXPs make many interconnections possible over shared infrastructure. Each participating network still decides which routes to import and export. [Internet Society on peering and IXPs](https://www.internetsociety.org/our-work/connectivity/peering/)

## How BGP Exchanges Reachability

The **Border Gateway Protocol** (BGP) lets neighboring routers advertise and withdraw reachable IP prefixes. A BGP announcement carries attributes including an AS path. As an external advertisement crosses AS boundaries, the advertising AS generally adds its own ASN to the path. A router can recognize a routing loop when its own ASN is already in the received path. BGP is called a *path-vector* protocol because advertisements carry this path information alongside the destination prefixes. [RFC 4271](https://www.rfc-editor.org/rfc/rfc4271)

An operator's routing policy can prefer a customer path over a transit path, even if the transit path has fewer ASes. Policy selects which routes to install and advertise for a prefix. When forwarding a packet, the router uses the longest matching installed prefix for that destination. The AS path describes an advertised route between networks. A packet can traverse several routers within a single AS, and the response can take a different path.

### Route origin validation

The **Resource Public Key Infrastructure** (RPKI) lets a resource holder publish a signed *Route Origin Authorization* (ROA). The ROA authorizes an ASN to originate a prefix and can specify the maximum prefix length allowed under that authorization. A network can use validated ROA information to classify BGP announcements.

| Validation result | Meaning |
| --- | --- |
| Valid | At least one covering authorization permits both the announced origin ASN and the prefix length |
| Invalid | One or more authorizations cover the prefix, but none permits both its origin ASN and its prefix length |
| NotFound | No validated authorization covers the announcement |

The result informs routing policy. For example, an operator can reject Invalid routes. Route origin validation checks which AS can originate the prefix. It leaves verification of intermediate path relationships to other mechanisms and operator policy. [RFC 6811](https://www.rfc-editor.org/rfc/rfc6811) · [RFC 8481](https://www.rfc-editor.org/rfc/rfc8481) · [RFC 9582](https://www.rfc-editor.org/rfc/rfc9582)

## What Routing Incidents Reveal

### YouTube prefix hijack in 2008

On February 24, 2008, Pakistan Telecom originated an unauthorized announcement for part of YouTube's address space. Upstream provider PCCW propagated the route beyond Pakistan Telecom's network. The affected announcement covered a `/24` inside YouTube's advertised `/22`. Where the more specific route was accepted, routers used it for matching traffic. The incident illustrates how an unauthorized origin and longest-prefix forwarding can draw traffic away from the legitimate destination. [RIPE NCC Routing Information Service case study](https://www.ripe.net/about-us/news/youtube-hijacking-a-ripe-ncc-ris-case-study/)

### Facebook backbone outage in 2021

On October 4, 2021, a maintenance command disrupted Facebook's backbone connectivity. Its DNS locations lost connectivity to the company's data centers and withdrew BGP routes for their authoritative DNS servers as part of their health checks. The servers were still running, but outside resolvers lost a route to them. The episode shows how a failure in network reachability can appear to users as a DNS failure. [Meta engineering incident report](https://engineering.fb.com/2021/10/05/networking-traffic/outage-details/)

## CDNs and the Physical Internet

A *content delivery network* (CDN) operates servers in multiple locations. A CDN edge can serve cached responses near users and contact the origin when it needs a fresh response or when the request cannot be served from cache. DNS-based selection can direct clients toward different edges. With anycast, several sites advertise reachability to the same address, and routing policy helps determine which site receives a particular client's packets. [Cloudflare CDN overview](https://www.cloudflare.com/learning/cdn/what-is-a-cdn/)

BGP expresses how to reach prefixes. Physical links carry the packets. Those links can include a fiber access line, a metro network, a cross-connect in a data center, and a long-haul optical link. Submarine cables carry much of the traffic between continents. When a cable or landing station fails, networks may reroute over available alternatives, which can change latency and capacity. If content is available at a nearby CDN edge, the corresponding request can stay within the region. [ITU Global Connectivity Report](https://www.itu.int/itu-d/reports/statistics/global-connectivity-report-2025/)

## Follow a Page Load

Suppose a laptop at `192.168.1.42` opens `https://www.example.com/`. For this walkthrough, the site's IPv4 address is `198.51.100.7`, the local gateway is `192.168.1.1`, and the gateway uses `203.0.113.25` as its public IPv4 address. The public addresses are reserved for documentation.

1. **Join the local network.** The laptop joins a [computer network](../fundamentals/what-is-a-computer-network.md) over Wi-Fi or Ethernet. [DHCP](../addressing/dhcp.md) supplies an address, the gateway, and a DNS resolver. The `/24` prefix defines the local network and determines which destinations are on-link. See [Subnetting](../addressing/subnetting.md).
2. **Resolve the name.** The browser gets `A` or `AAAA` records from [DNS](../protocols/dns.md). If both address families are available, connection selection can try IPv6 and IPv4 in a staggered order. This example follows the IPv4 path. See [IPv4 vs IPv6](../addressing/ipv4-vs-ipv6.md).
3. **Reach the gateway.** The laptop sees that the destination [IP address](../fundamentals/what-is-an-ip-address.md) is outside the local prefix. It uses ARP to find the gateway's [MAC address](../fundamentals/what-is-a-mac-address.md) and sends a frame to that next hop. [Routers and Switches](routers-and-switches.md) explains how the frame moves locally and how a router forwards the packet between networks. The gateway translates the laptop's private source address and possibly its source port. See [Public vs Private IP](../addressing/public-vs-private-ip.md).
4. **Cross the provider networks.** Routers use installed routes to forward the packet across one or more ASes. BGP exchanges reachability information, while the forwarding path moves the packet. The distinction maps to the internet layer of the [TCP/IP Model](../protocols/tcp-ip-model.md) and the network layer of the [OSI Model](osi-model.md).
5. **Set up the web connection.** The browser uses an ephemeral source [port](../fundamentals/what-is-a-port.md) and normally connects to destination port `443` over either TCP with TLS or QUIC over UDP. See [TCP vs UDP](../protocols/tcp-vs-udp.md). The browser authenticates the server and sends the HTTP request over the encrypted connection. See [HTTP vs HTTPS](../protocols/http-vs-https.md).
6. **Receive and render the response.** A CDN edge can serve cached content or fetch the response from an origin. The returning traffic reaches the home gateway, which uses its translation state to deliver it to the laptop. The browser processes the response and can use the existing connection for further requests.

The diagram shows the request path through a peering link. A different user or destination could take a transit path instead.

```mermaid
flowchart LR
    Laptop["Laptop<br/>192.168.1.42"] --> Home["Home gateway<br/>203.0.113.25"]
    Home --> ISP["Access ISP"]
    ISP -->|"Peering at an IXP"| CDN["CDN edge network<br/>198.51.100.7"]
    CDN -->|"Cache miss or dynamic request"| Origin["Origin server"]
```

## Who Coordinates the Internet

| Organization or function | What it coordinates |
| --- | --- |
| Internet Engineering Task Force (IETF) | Develops open technical standards, including many of the RFCs used in this series |
| ICANN and the IANA functions | Coordinate globally unique identifiers. Public Technical Identifiers (PTI), an ICANN affiliate, performs the IANA functions for the DNS root, number resources, and protocol parameter registries |
| Regional Internet Registries (RIRs) | Distribute and register IPv4 addresses, IPv6 addresses, and ASNs in their service regions |

The five RIRs are AFRINIC, APNIC, ARIN, LACNIC, and RIPE NCC. Network operators use allocated addresses and ASNs and make their own operational decisions. The coordination bodies supply shared rules and registries that let those independent decisions interoperate. [IETF introduction](https://www.ietf.org/about/introduction/) · [IANA functions](https://www.iana.org/about) · [Number Resource Organization](https://www.nro.net/about/rirs/)

## Trace a Path

Traceroute sends probes with increasing IP TTL or Hop Limit values. Routers that report expiration reveal some of the hops along the path. The Linux `traceroute` implementation's `-A` option looks up AS information for responding hop addresses. The example uses IPv4 and omits reverse DNS names and some probe results. The output is illustrative and abridged, with reserved IP addresses and documentation ASNs from the range 64496–64511. [Linux traceroute manual](https://man7.org/linux/man-pages/man8/traceroute.8.html) · [RFC 5398](https://www.rfc-editor.org/rfc/rfc5398)

```console
$ traceroute -4 -n -A example.com
traceroute to example.com (198.51.100.7), 30 hops max, 60 byte packets
 1  192.168.1.1  0.6 ms
 2  192.0.2.9 [AS64496]  4.8 ms
 3  *
 4  203.0.113.18 [AS64497]  11.2 ms
 5  198.51.100.7 [AS64498]  12.1 ms
```

Each timing is a round trip to that responding hop. A `*` means no reply arrived for the probe, which can happen even when the router forwards traffic successfully. AS labels are registry lookups for interface addresses and can be missing or differ from the BGP AS path seen by a particular router. A working traceroute also does not establish that an HTTP application or a TLS handshake succeeds.

## Important Terminology

| Term | Meaning |
| --- | --- |
| AS and ASN | A routing domain that presents a common policy, and the number that identifies it |
| Prefix | Contiguous block of IP addresses described by a network address and prefix length |
| BGP | Border Gateway Protocol, used to exchange prefix reachability and attributes |
| Transit | A service that provides access to destinations across other networks |
| Peering | An agreement between networks to exchange traffic directly |
| IXP | Shared infrastructure offering interconnection among networks |
| RPKI and ROA | A public-key infrastructure for number resources and a signed statement authorizing a route origin |
| CDN edge | A nearby content delivery server that can cache or relay requests |

## Common Misconceptions

- **The internet and the web are the same system.** The internet moves IP packets. The web is one application that runs over it using HTTP and related protocols.
- **BGP always chooses the physically shortest route.** Operators choose routes according to policy and path attributes. Geography and steady-state latency are different measurements.
- **A traceroute timeout identifies where packets stop.** A hop can suppress or rate-limit diagnostic replies while still forwarding traffic. Compare later hops and test the application itself.

## Key Takeaways

- Independent networks interconnect through peering and transit and exchange reachability through BGP.
- BGP policy selects routes, and routers forward packets using the longest matching prefix.
- DNS reachability, routing, physical links, and application services depend on each other. Their failures can produce similar symptoms.
- Name resolution, local forwarding, interdomain routing, transport, and HTTP each play a distinct role in loading a page.

## Related Concepts

- [Networking roadmap](../README.md#learning-roadmap) links the full series in reading order.
- [Routers and Switches](routers-and-switches.md) explains what happens at each hop.
- [DNS](../protocols/dns.md) explains how names resolve to service endpoints.
- [HTTP vs HTTPS](../protocols/http-vs-https.md) explains how a browser authenticates and communicates with the server.

## References and Further Reading

- [RFC 4271](https://www.rfc-editor.org/rfc/rfc4271) and [RFC 6793](https://www.rfc-editor.org/rfc/rfc6793). BGP and four-byte ASNs.
- [RFC 6811](https://www.rfc-editor.org/rfc/rfc6811), [RFC 8481](https://www.rfc-editor.org/rfc/rfc8481), and [RFC 9582](https://www.rfc-editor.org/rfc/rfc9582). Route origin validation and ROA format.
- [RIPE NCC YouTube case study](https://www.ripe.net/about-us/news/youtube-hijacking-a-ripe-ncc-ris-case-study/) and [Meta outage report](https://engineering.fb.com/2021/10/05/networking-traffic/outage-details/). Two routing incidents and their observed effects.
- [Internet Society on peering and IXPs](https://www.internetsociety.org/our-work/connectivity/peering/), [Cloudflare CDN overview](https://www.cloudflare.com/learning/cdn/what-is-a-cdn/), and [ITU Global Connectivity Report](https://www.itu.int/itu-d/reports/statistics/global-connectivity-report-2025/). Interconnection, edge caching, and submarine cable infrastructure.
- [IETF introduction](https://www.ietf.org/about/introduction/), [IANA functions](https://www.iana.org/about), and [Number Resource Organization](https://www.nro.net/about/rirs/). Technical standards and global Internet number coordination.
- [Linux traceroute manual](https://man7.org/linux/man-pages/man8/traceroute.8.html) and [RFC 5398](https://www.rfc-editor.org/rfc/rfc5398). Route tracing and documentation ASN ranges.

---

**Previous:** [Routers and Switches](routers-and-switches.md) · [Back to the networking roadmap](../README.md#learning-roadmap)
