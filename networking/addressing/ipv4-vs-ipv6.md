# IPv4 vs IPv6

[Engineering Notes](../../README.md) › [Networking](../README.md) › Addressing

> **Definition:** IPv4 and IPv6 are two versions of the Internet Protocol that routers use to deliver packets between networks. IPv6 expands the address space and changes the packet header, local network discovery, and fragmentation rules.

## Contents

- [Why IPv6 Exists](#why-ipv6-exists)
- [Compare the Packet Headers](#compare-the-packet-headers)
- [How Packet Size Affects Forwarding](#how-packet-size-affects-forwarding)
- [Configuration and Neighbor Discovery](#configuration-and-neighbor-discovery)
- [IPsec and Firewall Policy](#ipsec-and-firewall-policy)
- [How IPv4 and IPv6 Coexist](#how-ipv4-and-ipv6-coexist)
- [Calculate a NAT64 Address with Node.js](#calculate-a-nat64-address-with-nodejs)
- [Important Terminology](#important-terminology)
- [Common Misconceptions](#common-misconceptions)
- [Key Takeaways](#key-takeaways)
- [Related Concepts](#related-concepts)
- [References and Further Reading](#references-and-further-reading)

## Why IPv6 Exists

The pool of public IPv4 addresses is too small to give every connected network and device its own global address. Address sharing through network address translation (NAT) stretched that pool, but sharing makes inbound connectivity and some peer-to-peer applications harder. IPv6 gives operators space to allocate larger blocks and assign globally unique addresses to many more interfaces. [RFC 8200](https://www.rfc-editor.org/rfc/rfc8200) specifies IPv6. The [IP address note](../fundamentals/what-is-an-ip-address.md) explains both versions' address structure and notation.

Routers generally forward each version according to its own routing table. When an IPv6-only client must reach an IPv4-only service, a translator can convert traffic between them. The transition therefore depends on how the two endpoints and the intervening networks are connected.

## Compare the Packet Headers

| Field or property | IPv4 | IPv6 |
| --- | --- | --- |
| Base header length | 20 bytes, up to 60 bytes with options | Fixed 40 bytes before any extension headers |
| Payload identification | Protocol identifies the next protocol, such as TCP | Next Header identifies an extension header or the upper-layer protocol |
| Loop prevention | Time to Live (TTL) decreases at every forwarding hop | Hop Limit decreases at every forwarding hop |
| Header checksum | Covers the IPv4 header and must be updated when TTL changes | Absent from the base header. Upper-layer protocols still implement integrity checks where specified |
| Options and fragmentation | Options and fragmentation fields are in the IPv4 header | Optional information and fragmentation fields go in extension headers |

An IPv6 packet can have a chain of headers, such as an IPv6 header followed by a Fragment header and then TCP. A fixed base header gives a router predictable offsets for fields such as the destination address. Extension headers add bytes and may require extra processing by nodes that need to inspect them.

## How Packet Size Affects Forwarding

The *maximum transmission unit* (MTU) is the largest IP packet a link can carry as one unit. The *path MTU* is the smallest MTU along a source-to-destination path. Encapsulation can reduce the space available for the inner packet because the outer header also occupies bytes.

- **IPv4:** A router can fragment an oversized packet if the Don't Fragment (DF) flag is clear. If DF is set, the router drops the packet and normally sends an ICMP error indicating that fragmentation is needed. The receiver reassembles fragments.
- **IPv6:** A router drops an oversized packet and sends an ICMPv6 Packet Too Big message with the next-hop MTU. The source can send smaller packets or fragment subsequent packets itself using a Fragment header. The destination reassembles fragments. IPv6 links must support an MTU of at least 1280 bytes at the IPv6 layer. Links with a smaller underlying frame capacity need a mechanism below IPv6 to carry a packet of that size.

Path MTU Discovery uses feedback from the path to adjust packet size. For example, a sender might start at 1500 bytes and then receive Packet Too Big with an MTU of 1400. It can reduce the packet size and keep the flow moving. Filtering that ICMPv6 message can let a connection establish and then stall when it tries to send larger packets. [RFC 8201](https://www.rfc-editor.org/rfc/rfc8201) describes the feedback and response.

## Configuration and Neighbor Discovery

| Task | IPv4 | IPv6 |
| --- | --- | --- |
| Find a neighbor's link-layer address | Address Resolution Protocol (ARP), typically using a local broadcast request | ICMPv6 Neighbor Discovery, typically using a solicited-node multicast group for address resolution |
| Learn network settings | Static configuration or DHCPv4 can supply an address, gateway, and DNS settings | Router Advertisements identify routers and announce prefixes and other link settings. SLAAC and DHCPv6 can supply address configuration |
| Reach a group of receivers | Broadcast reaches all hosts in a broadcast domain. Multicast targets a group | IPv6 uses multicast groups for one-to-many delivery |

*Stateless Address Autoconfiguration* (SLAAC) lets a host form its own address from a suitable prefix advertised by a router. The host checks for duplicate use before assigning the address. DHCPv6 can assign addresses, provide additional configuration, or delegate a prefix to a downstream router. IPv6 hosts learn their default routers through Router Advertisements. [RFC 4861](https://www.rfc-editor.org/rfc/rfc4861) · [RFC 4862](https://www.rfc-editor.org/rfc/rfc4862) · [RFC 9915](https://www.rfc-editor.org/rfc/rfc9915)

## IPsec and Firewall Policy

Earlier IPv6 node requirements treated IPsec support as mandatory. RFC 6434 changed support for the IPsec architecture to a **SHOULD**, and RFC 8504 retains that recommendation. Using IPsec on a particular connection still requires peers to establish security associations and apply a policy. [RFC 8504](https://www.rfc-editor.org/rfc/rfc8504)

IPv6 generally needs no address sharing for native connectivity. A stateful firewall can permit return traffic for outbound flows and reject unsolicited inbound connections even when every host has a global address. Firewall policy and address translation serve different purposes. [RFC 6092](https://www.rfc-editor.org/rfc/rfc6092)

## How IPv4 and IPv6 Coexist

| Mechanism | Where it fits | Trade-off |
| --- | --- | --- |
| Dual stack | A host or network runs IPv4 and IPv6 and uses whichever version can reach the peer | Operators manage routing, filtering, and diagnostics for both versions |
| Tunneling | An ingress wraps a packet in another protocol so it can cross an intermediate network, such as IPv6 across IPv4 | Tunnel endpoints must agree on encapsulation, and the extra header reduces the inner MTU |
| NAT64 and DNS64 | An IPv6-only client uses a synthesized IPv6 address to reach a named IPv4-only service through a translator | Ordinary DNS64 synthesis depends on a DNS name. An application using an IPv4 literal needs a different path |
| 464XLAT | A client-side translator (CLAT) converts IPv4 packets to IPv6. A provider-side translator (PLAT) converts them back to IPv4 | IPv4 applications can operate over IPv6 access, with translation state and troubleshooting concentrated at the provider side |

### NAT64 and DNS64

Suppose an IPv6-only client asks for the AAAA record for an IPv4-only service. DNS64 can synthesize an IPv6 address by embedding the service's A record in the translation prefix. The resulting address directs the client's traffic to NAT64, which translates between IP versions and handles replies. An existing usable AAAA record generally lets the client take a native IPv6 path.

```mermaid
flowchart LR
    Client["IPv6-only client"] -->|"1. AAAA lookup"| Resolver["DNS64 resolver"]
    Resolver -->|"2. Synthesized AAAA"| Client
    Client -->|"3. IPv6 connection"| Translator["NAT64 translator"]
    Translator -->|"4. IPv4 connection"| Server["IPv4-only server"]
```

### Happy Eyeballs

On a dual-stack host, a DNS answer can provide both IPv6 and IPv4 destinations even if one path is broken or slow. Happy Eyeballs v2 orders the candidate addresses and starts additional connection attempts after a delay while earlier attempts are still pending. The first successful connection wins. RFC 8305 recommends a **250 ms** connection attempt delay in the absence of round-trip timing data. This policy improves connection setup on mixed networks and can mask reachability problems during troubleshooting. [RFC 8305](https://www.rfc-editor.org/rfc/rfc8305)

## Calculate a NAT64 Address with Node.js

RFC 6052 defines `64:ff9b::/96` as the well-known prefix. A `/96` leaves 32 bits for the four IPv4 octets. For the reserved example `198.51.100.7`, those octets are `c6 33 64 07` in hexadecimal. This is an arithmetic example. In a real deployment the well-known prefix is reserved for globally reachable IPv4 addresses, and the documentation address is outside that set.

```javascript
const prefix = '64:ff9b::';
const address = Buffer.from([198, 51, 100, 7]);
const high = address.readUInt16BE(0).toString(16);
const low = address.readUInt16BE(2).toString(16);

console.log(prefix + high + ':' + low);
```

Output from running the example with Node.js.

```text
64:ff9b::c633:6407
```

## Important Terminology

| Term | Meaning |
| --- | --- |
| Extension header | Optional IPv6 header linked through a Next Header field |
| Path MTU | Largest packet size that fits every link on the selected path |
| Router Advertisement | ICMPv6 message that announces default-router and local-network information |
| SLAAC | Address configuration in which the host forms an address from an advertised prefix |
| NAT64 | Translation between IPv6 and IPv4 so an IPv6 client can reach an IPv4 service |
| DNS64 | DNS synthesis of AAAA records for IPv4 destinations reachable through NAT64 |

## Common Misconceptions

- **A 40-byte IPv6 header means smaller packets.** The smallest IPv4 header is 20 bytes. IPv6 uses a simpler base header and can carry additional extension headers.
- **Global IPv6 addresses make hosts publicly accessible.** Reachability depends on routing, inbound firewall policy, and the services that accept connections.
- **A working IPv4 connection proves IPv6 works too.** The two versions can use different routes and firewall rules, and a dual-stack client can succeed over IPv4 after an IPv6 attempt stalls.

## Key Takeaways

- IPv6 keeps a fixed base header and places optional information in extension headers.
- IPv6 routers report oversized packets through ICMPv6. The sender adjusts packet size and owns any fragmentation.
- Neighbor Discovery and Router Advertisements provide local signaling. SLAAC and DHCPv6 solve different configuration tasks.
- Dual stack, tunneling, and translation address different compatibility problems during migration.

## Related Concepts

- [TCP/IP Model](../protocols/tcp-ip-model.md) covers the internet layer and how it carries transports.
- [What Is an IP Address?](../fundamentals/what-is-an-ip-address.md) covers addressing, prefixes, and reserved ranges.
- [Public vs Private IP](public-vs-private-ip.md) covers NAT and address scope.
- [DHCP](dhcp.md) covers lease-based configuration and prefix delegation.

## References and Further Reading

- [RFC 791](https://www.rfc-editor.org/rfc/rfc791). IPv4 header fields and fragmentation.
- [RFC 8200](https://www.rfc-editor.org/rfc/rfc8200). IPv6 base header, extension headers, and fragmentation.
- [RFC 8201](https://www.rfc-editor.org/rfc/rfc8201). Path MTU Discovery for IPv6.
- [RFC 4861](https://www.rfc-editor.org/rfc/rfc4861) and [RFC 4862](https://www.rfc-editor.org/rfc/rfc4862). Neighbor Discovery and SLAAC.
- [RFC 9915](https://www.rfc-editor.org/rfc/rfc9915). DHCPv6, including address configuration and prefix delegation.
- [RFC 8504](https://www.rfc-editor.org/rfc/rfc8504) and [RFC 6092](https://www.rfc-editor.org/rfc/rfc6092). IPv6 node requirements and residential firewall behavior.
- [RFC 4213](https://www.rfc-editor.org/rfc/rfc4213). Dual stack and configured tunneling.
- [RFC 6052](https://www.rfc-editor.org/rfc/rfc6052), [RFC 6146](https://www.rfc-editor.org/rfc/rfc6146), and [RFC 6147](https://www.rfc-editor.org/rfc/rfc6147). Embedded addresses, stateful NAT64, and DNS64.
- [RFC 6877](https://www.rfc-editor.org/rfc/rfc6877). The 464XLAT architecture.
- [RFC 8305](https://www.rfc-editor.org/rfc/rfc8305). Happy Eyeballs v2 candidate selection and connection attempt timing.

---

**Previous:** [TCP/IP Model](../protocols/tcp-ip-model.md) · **Next:** [Public vs Private IP](public-vs-private-ip.md)
