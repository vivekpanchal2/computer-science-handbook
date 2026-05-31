# Networking

[Engineering Notes](../README.md) › Networking

How data moves from one machine to another: how devices are identified, how they find each other, which protocols they speak, and how billions of independent networks combine into the internet.

Networking underpins almost everything else in this repository. Backend services talk over TCP and HTTP, databases replicate across networks, distributed systems are shaped by latency and partial failure, and many security problems are network problems. Learning the fundamentals here makes those topics much easier.

## Contents

- [Learning Roadmap](#learning-roadmap)
- [Topics by Section](#topics-by-section)
- [Prerequisites](#prerequisites)
- [Tools Used in This Series](#tools-used-in-this-series)

## Learning Roadmap

The topics build on each other. Read them in this order if you are new to networking:

```mermaid
flowchart TD
    A["1. Computer networks"] --> B["2. IP addresses"]
    B --> C["3. MAC addresses"]
    C --> D["4. Ports"]
    D --> E["5. OSI model"]
    E --> F["6. TCP/IP model"]
    F --> G["7. IPv4 vs IPv6"]
    G --> H["8. Public vs private IPs"]
    H --> I["9. Subnetting"]
    I --> J["10. DHCP"]
    J --> K["11. TCP vs UDP"]
    K --> L["12. DNS"]
    L --> M["13. HTTP vs HTTPS"]
    M --> N["14. Routers and switches"]
    N --> O["15. How the internet works"]

    classDef available fill:#d4edda,stroke:#28a745,color:#155724
    class A,B,C,D,E,F,G,H,I,J,K,L,M,N,O available
```

All 15 topics are available.

| # | Topic | Section | What you will learn | Status |
| --- | --- | --- | --- | --- |
| 1 | [What Is a Computer Network?](fundamentals/what-is-a-computer-network.md) | Fundamentals | What networks are made of, packet switching, encapsulation, and network types | ✅ Available |
| 2 | [What Is an IP Address?](fundamentals/what-is-an-ip-address.md) | Fundamentals | IPv4 and IPv6 structure, prefixes, special ranges, and how hosts and routers use addresses | ✅ Available |
| 3 | [What Is a MAC Address?](fundamentals/what-is-a-mac-address.md) | Fundamentals | Hardware addressing and delivery inside a local network | ✅ Available |
| 4 | [What Is a Port?](fundamentals/what-is-a-port.md) | Fundamentals | How one machine runs many network services at once | ✅ Available |
| 5 | [OSI Model](architecture/osi-model.md) | Architecture | The seven-layer reference model and what each layer does | ✅ Available |
| 6 | [TCP/IP Model](protocols/tcp-ip-model.md) | Protocols | The four-layer model the internet actually uses | ✅ Available |
| 7 | [IPv4 vs IPv6](addressing/ipv4-vs-ipv6.md) | Addressing | Why IPv6 exists and how the two versions differ | ✅ Available |
| 8 | [Public vs Private IP](addressing/public-vs-private-ip.md) | Addressing | Private ranges, NAT, and carrier-grade NAT | ✅ Available |
| 9 | [Subnetting](addressing/subnetting.md) | Addressing | CIDR, subnet masks, and calculating address ranges | ✅ Available |
| 10 | [DHCP](addressing/dhcp.md) | Addressing | How devices get an address automatically | ✅ Available |
| 11 | [TCP vs UDP](protocols/tcp-vs-udp.md) | Protocols | Reliable streams versus lightweight datagrams | ✅ Available |
| 12 | [DNS](protocols/dns.md) | Protocols | How names like `example.com` become IP addresses | ✅ Available |
| 13 | [HTTP vs HTTPS](protocols/http-vs-https.md) | Protocols | The web's protocol and how TLS secures it | ✅ Available |
| 14 | [Routers and Switches](architecture/routers-and-switches.md) | Architecture | How traffic is forwarded inside and between networks | ✅ Available |
| 15 | [How the Internet Works](architecture/how-the-internet-works.md) | Architecture | ISPs, autonomous systems, BGP, and the path of a request | ✅ Available |

## Topics by Section

### [Fundamentals](fundamentals/)

The building blocks: what a network is and how devices and applications are identified on it.

- [What Is a Computer Network?](fundamentals/what-is-a-computer-network.md)
- [What Is an IP Address?](fundamentals/what-is-an-ip-address.md)
- [What Is a MAC Address?](fundamentals/what-is-a-mac-address.md)
- [What Is a Port?](fundamentals/what-is-a-port.md)

### Protocols

The rules that devices follow to exchange data.

- [TCP/IP Model](protocols/tcp-ip-model.md)
- [TCP vs UDP](protocols/tcp-vs-udp.md)
- [HTTP vs HTTPS](protocols/http-vs-https.md)
- [DNS](protocols/dns.md)

### Addressing

How addresses are structured, allocated, and assigned.

- [IPv4 vs IPv6](addressing/ipv4-vs-ipv6.md)
- [Public vs Private IP](addressing/public-vs-private-ip.md)
- [Subnetting](addressing/subnetting.md)
- [DHCP](addressing/dhcp.md)

### Architecture

How networks are structured, from layered models to the global internet.

- [OSI Model](architecture/osi-model.md)
- [Routers and Switches](architecture/routers-and-switches.md)
- [How the Internet Works](architecture/how-the-internet-works.md)

## Prerequisites

None. The series starts from first principles. Some familiarity with the command line helps, because documents include commands you can run on your own machine.

## Tools Used in This Series

Documents use standard tools that ship with most operating systems:

| Purpose | Linux | macOS | Windows |
| --- | --- | --- | --- |
| Show interfaces and addresses | `ip addr` | `ifconfig` | `ipconfig` |
| Show the routing table | `ip route` | `netstat -rn` | `route print` |
| Test reachability | `ping` | `ping` | `ping` |
| Trace the path to a host | `traceroute` | `traceroute` | `tracert` |
| Show the neighbor (ARP) cache | `ip neigh` | `arp -a` | `arp -a` |

> [!NOTE]
> On some minimal Linux distributions, `traceroute` is not installed by default. Install it with your package manager, or use `tracepath`, which is often preinstalled.
