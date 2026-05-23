# Public vs Private IP

[Engineering Notes](../../README.md) › [Networking](../README.md) › Addressing

> **Definition:** A public IP address belongs to address space eligible for global routing. Private IPv4 addresses come from blocks reserved for reuse inside separate networks.

## Contents

- [Where Addresses Can Be Used](#where-addresses-can-be-used)
- [How NAT Shares One Public Address](#how-nat-shares-one-public-address)
- [Port Forwarding and Carrier-Grade NAT](#port-forwarding-and-carrier-grade-nat)
- [How Applications Traverse NAT](#how-applications-traverse-nat)
- [Address Scope in IPv6](#address-scope-in-ipv6)
- [Classify Example Addresses](#classify-example-addresses)
- [Inspect NAT on Linux](#inspect-nat-on-linux)
- [Important Terminology](#important-terminology)
- [Common Misconceptions](#common-misconceptions)
- [Key Takeaways](#key-takeaways)
- [Related Concepts](#related-concepts)
- [References and Further Reading](#references-and-further-reading)

## Where Addresses Can Be Used

Two homes can assign `192.168.1.42` to a laptop because their internal networks have separate routing domains. That reuse saves public addresses, but it also means that `192.168.1.42` is ambiguous outside either home. A public address can be announced on the internet by the network that controls it. Actual reachability depends on routing, firewalls, and whether a service is listening.

[RFC 1918](https://www.rfc-editor.org/rfc/rfc1918) reserves three IPv4 blocks for private use.

| Private block | First address | Last address |
| --- | --- | --- |
| `10.0.0.0/8` | `10.0.0.0` | `10.255.255.255` |
| `172.16.0.0/12` | `172.16.0.0` | `172.31.255.255` |
| `192.168.0.0/16` | `192.168.0.0` | `192.168.255.255` |

Other special-purpose blocks include loopback, link-local, shared carrier space, and addresses reserved for documentation. Check the [IANA IPv4 Special-Purpose Address Registry](https://www.iana.org/assignments/iana-ipv4-special-registry/iana-ipv4-special-registry.xhtml) when classification depends on global reachability.

## How NAT Shares One Public Address

*Network address translation* (NAT) changes an address in an IP packet. A typical home router uses network address and port translation (NAPT), commonly called port address translation (PAT), to let multiple private hosts share one public IPv4 address. It records enough information to reverse the translation for replies.

Say two laptops connect to the same HTTPS server, `198.51.100.7:443`, from TCP source port `51514`. Their internal addresses distinguish them before translation. After translation, the router needs two distinct public source ports so it can send each reply to the right laptop.

| Protocol | Inside source | Translated source | Remote destination |
| --- | --- | --- | --- |
| TCP | `192.168.1.42:51514` | `203.0.113.25:51514` | `198.51.100.7:443` |
| TCP | `192.168.1.43:51514` | `203.0.113.25:51515` | `198.51.100.7:443` |

A reply to `203.0.113.25:51515` maps back to `192.168.1.43:51514`. The router rewrites the destination and forwards it on the LAN. Mappings expire, which lets the translator reuse ports. The address and port combinations above are illustrative.

## Port Forwarding and Carrier-Grade NAT

*Port forwarding* creates a defined mapping for new inbound flows. For example, a router can translate TCP connections to `203.0.113.25:8443` into connections to `192.168.1.42:443`. The outside client connects to port `8443`. The server listens on port `443`, and the router applies the reverse translation to its replies. The applicable forwarding firewall policy must also allow the flow.

*Carrier-grade NAT* (CGNAT) lets a provider share public IPv4 addresses across customers. RFC 6598 reserves `100.64.0.0/10` as shared address space that providers commonly use between a customer router and the carrier NAT. It is a separate allocation from the RFC 1918 blocks.

With a home router doing NAT as well, an outbound connection can traverse both translations. The diagram shows the source address as it changes along that path.

```mermaid
flowchart LR
    Laptop["Laptop<br/>192.168.1.42"] -->|"Private source"| Router["Home NAT<br/>WAN 100.64.12.9"]
    Router -->|"Shared carrier source"| Provider["Carrier NAT<br/>203.0.113.25"]
    Provider -->|"Public source"| Server["Server<br/>198.51.100.7"]
```

A home port forward controls only the home translation. If the provider has no corresponding inbound mapping, the incoming connection stops at the carrier NAT. This often affects self-hosting, multiplayer sessions, and direct peer connections. Outbound flows still work when both layers can allocate mappings. A difference between the router's WAN IPv4 address and the public source IPv4 address seen by a remote service is a clue that another translation or proxy is present.

## How Applications Traverse NAT

| Mechanism | What it does | Where it fits |
| --- | --- | --- |
| STUN | Reports the source address and port seen by a server | A client learns the mapped address a peer might be able to reach |
| TURN | Allocates an address and port on a relay and forwards traffic through it | Two endpoints communicate through a server when direct connectivity checks fail |
| ICE | Gathers candidates, exchanges them through application signaling, and runs connectivity checks | An application selects a working pair from local, learned, and relayed addresses |

For example, two video-call clients can learn their mapped addresses with STUN and try those candidates through ICE. A NAT may assign a different mapping when the client talks to its peer, or filter a peer's traffic. If the direct candidates fail, ICE can select a TURN relay. Relaying supplies reachability at the cost of extra latency and relay bandwidth.

## Address Scope in IPv6

A globally routed IPv6 deployment can give hosts global addresses without sharing a small public address pool. A stateful firewall still controls which incoming connections the hosts accept.

*Unique local addresses* (ULAs) are for communication within sites or between cooperating sites. The ULA block is `fc00::/7`. Locally generated ULAs use the `fd00::/8` half and a random 40-bit global identifier, which reduces the chance of conflicts when networks join. A host can use a ULA for internal services and a global IPv6 address for external traffic at the same time. [RFC 4193](https://www.rfc-editor.org/rfc/rfc4193)

## Classify Example Addresses

Use the prefix boundaries to classify an address before reasoning about reachability.

| Address | Classification | Reason |
| --- | --- | --- |
| `172.31.255.254` | Private | The second octet is within the RFC 1918 range from 16 through 31 |
| `172.32.0.1` | Public address space | The second octet is outside `172.16.0.0/12`. This classification alone says nothing about reachability |
| `100.64.12.9` | Shared carrier space | It falls within `100.64.0.0/10` |
| `198.51.100.7` | Documentation space | RFC 5737 reserves `198.51.100.0/24` for examples |
| `127.0.0.1` | Loopback | The address refers to the local host |

## Inspect NAT on Linux

> [!NOTE]
> **Implementation-specific:** These examples apply to a Linux router with Netfilter connection tracking and the `conntrack` and `iptables` tools installed. The interface name and available tooling vary by system.

To inspect an active TCP connection to destination port 443, run `sudo conntrack -L -p tcp --dport 443` on the router. The first tuple shows the connection in the original direction and the second shows the reply direction. The reply destination below is the translated source address and port from the NAT table. Output is illustrative and abridged.

```console
$ sudo conntrack -L -p tcp --dport 443
tcp 6 431999 ESTABLISHED src=192.168.1.43 dst=198.51.100.7 sport=51514 dport=443 src=198.51.100.7 dst=203.0.113.25 sport=443 dport=51515 [ASSURED] mark=0 use=1
```

On a Linux lab router, the rule below translates traffic from `192.168.1.0/24` to the current IPv4 address of `wan0` as it leaves that interface. It assumes IPv4 forwarding is enabled and the firewall permits the forwarded traffic. `MASQUERADE` is intended for dynamically assigned egress addresses.

```bash
sudo iptables -t nat -A POSTROUTING -s 192.168.1.0/24 -o wan0 -j MASQUERADE
```

## Important Terminology

| Term | Meaning |
| --- | --- |
| Public address | Address in space eligible for global routing |
| Private IPv4 address | Address in one of the three blocks reserved by RFC 1918 |
| Source NAT | Translation of the packet's source address, and sometimes its source port |
| Port forwarding | Inbound mapping from an external destination address and port to an internal one |
| CGNAT | NAT operated by a provider to share public IPv4 addresses across customers |
| NAT mapping | State that associates a flow's original endpoints with translated endpoints |
| ULA | IPv6 unicast address for communication within or between cooperating sites |

## Common Misconceptions

- **Every `172.x.x.x` address is private.** The private range covers only `172.16.0.0` through `172.31.255.255`.
- **NAT encrypts traffic or makes it anonymous.** NAT rewrites addressing fields. Encryption needs a protocol such as TLS, and application identifiers can still expose identity.
- **A private address always means double NAT.** Private addressing describes scope. Double NAT means the path crosses two independent translation devices.

## Key Takeaways

- Private ranges can be reused in separate routing domains, while public reachability also requires an advertised route and a permitting firewall.
- Port translation lets multiple hosts share a single public IPv4 address, even when they use the same source port for the same destination.
- CGNAT moves part of the inbound mapping problem to the provider. ICE, STUN, and TURN help applications establish connectivity across translations.
- IPv6 can provide global addressing without address sharing, and a firewall can still enforce inbound policy.

## Related Concepts

- [IPv4 vs IPv6](ipv4-vs-ipv6.md) covers IPv6 coexistence and NAT64.
- [What Is a Port?](../fundamentals/what-is-a-port.md) explains how port numbers identify application endpoints.
- [What Is an IP Address?](../fundamentals/what-is-an-ip-address.md) explains prefix notation and special ranges.
- [Subnetting](subnetting.md) covers how to calculate private address ranges and boundaries.

## References and Further Reading

- [RFC 1918](https://www.rfc-editor.org/rfc/rfc1918). The three private IPv4 blocks.
- [RFC 3022](https://www.rfc-editor.org/rfc/rfc3022). Traditional NAT and port translation.
- [RFC 6598](https://www.rfc-editor.org/rfc/rfc6598). Shared address space for carrier-grade NAT.
- [RFC 8489](https://www.rfc-editor.org/rfc/rfc8489), [RFC 8656](https://www.rfc-editor.org/rfc/rfc8656), and [RFC 8445](https://www.rfc-editor.org/rfc/rfc8445). STUN, TURN, and ICE.
- [RFC 4193](https://www.rfc-editor.org/rfc/rfc4193). IPv6 unique local addresses.
- [IANA IPv4 Special-Purpose Address Registry](https://www.iana.org/assignments/iana-ipv4-special-registry/iana-ipv4-special-registry.xhtml). Classification of reserved and special-purpose space.
- [Netfilter conntrack tools manual](https://conntrack-tools.netfilter.org/manual.html) and [iptables extensions manual](https://man7.org/linux/man-pages/man8/iptables-extensions.8.html). Connection tracking and the MASQUERADE target.

---

**Previous:** [IPv4 vs IPv6](ipv4-vs-ipv6.md) · **Next:** [Subnetting](subnetting.md)
