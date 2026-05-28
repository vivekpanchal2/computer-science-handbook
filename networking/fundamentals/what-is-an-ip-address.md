# What Is an IP Address?

[Engineering Notes](../../README.md) › [Networking](../README.md) › Fundamentals

> **Definition:** An IP address is a numeric identifier assigned to a network interface. The Internet Protocol (IP) uses it to deliver packets to that interface across any number of interconnected networks.

## Contents

- [Introduction](#introduction)
- [Why Do IP Addresses Exist?](#why-do-ip-addresses-exist)
- [Problems IP Addresses Solve](#problems-ip-addresses-solve)
- [Anatomy of an IP Address](#anatomy-of-an-ip-address)
- [How Hosts and Routers Use IP Addresses](#how-hosts-and-routers-use-ip-addresses)
- [Types of IP Addresses](#types-of-ip-addresses)
- [How IP Addresses Are Allocated](#how-ip-addresses-are-allocated)
- [Real-World Examples](#real-world-examples)
- [Commands and Code Examples](#commands-and-code-examples)
- [Important Terminology](#important-terminology)
- [Common Misconceptions](#common-misconceptions)
- [Limitations of IP Addressing](#limitations-of-ip-addressing)
- [Key Takeaways](#key-takeaways)
- [Related Concepts](#related-concepts)
- [References and Further Reading](#references-and-further-reading)

## Introduction

Every packet that crosses the internet carries two IP addresses in its header: a **source address** (where it came from) and a **destination address** (where it is going). Routers read the destination address to decide where to forward the packet next, and the receiver uses the source address to send its reply.

An IP address does two jobs at once:

- **Identification:** it names a specific network interface, so a packet can be delivered to exactly one place.
- **Location:** it describes *where* that interface sits in the network, so routers can find a path to it without knowing about every device in the world.

Two versions of IP are in use today:

| Version | Size | Example |
| --- | --- | --- |
| IPv4 | 32 bits | `192.168.1.42` |
| IPv6 | 128 bits | `2001:db8:4a2c:1f00::42` |

This document explains how both versions are structured, how hosts and routers use them, the special ranges you will encounter, and the common mistakes people make about them.

## Why Do IP Addresses Exist?

Network interfaces already have a hardware address, the **MAC address**, so why does the network need another one?

The answer lies in how each address is assigned:

- **MAC addresses are flat.** A manufacturer assigns them, and they say nothing about where the device is. A laptop with MAC address `3c:22:fb:91:5e:07` could be in Tokyo or Toronto. Inside one local network that is fine, because a switch learns which port each MAC address is behind. Across the internet it is impossible: every router would need an entry for every device on Earth, updated every time a device moved.
- **IP addresses are hierarchical.** They are assigned according to the network a device is attached to. All addresses beginning with `203.0.113.` might belong to one network, so a router far away needs only **one** entry for that whole block. It does not need to know anything about individual devices inside it.

This is similar to a postal address. A sorting office in another country only looks at the country and city to decide where to send a letter; only the local post office cares about the street and house number. IP routing works the same way: distant routers look at the *network* part of the address, and only the final network cares about the *host* part.

There is a second reason. Networks are built from many different link technologies, such as Ethernet, Wi-Fi, cellular, and fiber, each with its own way of addressing devices, or none at all. IP provides **one uniform address space on top of all of them**, so a packet can cross a Wi-Fi network, a fiber backbone, and a cellular network on its way to a phone without any of those networks needing to understand the others.

## Problems IP Addresses Solve

| Problem | How IP addressing solves it |
| --- | --- |
| Routers cannot store a route to every device | Hierarchical prefixes let one route cover millions of addresses (route **aggregation**) |
| Networks use incompatible link technologies | IP is a common addressing layer that works over all of them |
| Replies need to find their way back | Every packet carries its source address |
| Hardware changes should not break reachability | A server can keep its IP address when its network card is replaced |
| Devices need to tell "local" from "remote" traffic | The prefix shows whether a destination is on the same network |

## Anatomy of an IP Address

### IPv4 addresses

An IPv4 address is **32 bits** long. For readability, it is written in **dotted-decimal notation**: four 8-bit groups, called **octets**, written as decimal numbers from 0 to 255 and separated by dots.

```text
Dotted decimal:      192   .   168    .    1     .    42
Binary:           11000000 . 10101000 . 00000001 . 00101010
As one integer:   3,232,235,818
```

The dotted form exists only for humans. To the computer, the address is a single 32-bit number. That gives 2^32 = **4,294,967,296** possible IPv4 addresses, and a large share of them are reserved for special purposes, as described in [Special-purpose IPv4 ranges](#special-purpose-ipv4-ranges).

### Network prefix and host identifier

An IP address is divided into two parts:

- The **network prefix** identifies the network the interface is on. Every interface on the same network shares it.
- The **host identifier** identifies the interface within that network.

Where the split falls is given by the **prefix length**, written after a slash in **CIDR notation** (Classless Inter-Domain Routing). In `192.168.1.42/24`, the first 24 bits are the network prefix and the remaining 8 bits are the host identifier.

The same split can be written as a **subnet mask**: a 32-bit value with a `1` for every network bit and a `0` for every host bit. A `/24` prefix corresponds to the mask `255.255.255.0`.

```text
Address:      11000000.10101000.00000001.00101010   192.168.1.42
Mask (/24):   11111111.11111111.11111111.00000000   255.255.255.0
              └─── network: 24 bits ───┘ └ host ┘
Network:      11000000.10101000.00000001.00000000   192.168.1.0
```

Applying a bitwise **AND** between the address and the mask keeps the network bits and clears the host bits, producing the **network address**. For `192.168.1.42/24`:

| Property | Value | Meaning |
| --- | --- | --- |
| Network address | `192.168.1.0` | Identifies the network itself (all host bits `0`) |
| Broadcast address | `192.168.1.255` | Reaches every host on the network (all host bits `1`) |
| Usable host addresses | `192.168.1.1` to `192.168.1.254` | 2^8 − 2 = 254 addresses for interfaces |
| Total addresses | 256 | 2^8, because there are 8 host bits |

The network and broadcast addresses are traditionally not assigned to hosts, which is why a `/24` has 254 usable addresses rather than 256. Exceptions exist: `/31` networks for point-to-point links ([RFC 3021](https://www.rfc-editor.org/rfc/rfc3021)) and `/32` single-address routes. Calculating ranges for other prefix lengths is covered in the [subnetting document](../addressing/subnetting.md).

### IPv6 addresses

An IPv6 address is **128 bits** long, which gives 2^128 ≈ **3.4 × 10^38** possible addresses. It is written as **eight groups of 16 bits**, each group as four hexadecimal digits, separated by colons:

```text
Full form:        2001:0db8:0000:0000:0000:ff00:0042:8329
Compressed form:  2001:db8::ff00:42:8329
```

Because full IPv6 addresses are long, [RFC 5952](https://www.rfc-editor.org/rfc/rfc5952) defines a canonical shortened form:

1. **Drop leading zeros** in each group: `0db8` becomes `db8`, and `0042` becomes `42`.
2. **Replace the longest run of consecutive all-zero groups with `::`**, once per address. If there is a tie, replace the first run. Do not use `::` for a single zero group.
3. **Use lowercase** hexadecimal letters.

Like IPv4, an IPv6 address has a network part and an interface part. On almost every LAN, the split is at **/64**:

```text
2001:0db8:4a2c:1f00:3e22:fbff:fe91:5e07
└──── network ────┘ └── interface ID ─┘
      64 bits             64 bits
```

The network half is itself divided into a routing prefix, assigned from outside the site, and a subnet ID, chosen inside it:

| Part | Bits | Assigned by | Example |
| --- | --- | --- | --- |
| Global routing prefix | Typically 48 or 56 | The ISP, to a customer site | `2001:db8:4a2c` |
| Subnet ID | The rest of the first 64 bits | The site's network administrator | `1f00` |
| Interface identifier | 64 | The host itself, or DHCPv6 | `3e22:fbff:fe91:5e07` |

A single `/64` subnet contains 2^64 ≈ 1.8 × 10^19 addresses, which is the size of the entire IPv4 address space squared. The size is deliberate: with 64 bits to choose from, hosts can generate their own interface identifiers with a negligible chance of two choosing the same one.

> [!TIP]
> In URLs, an IPv6 address must be enclosed in square brackets so its colons are not confused with the port separator: `http://[2001:db8::42]:8080/`.

### Where addresses appear in a packet

Every IP packet begins with a header containing both addresses:

| | IPv4 header | IPv6 header |
| --- | --- | --- |
| Header size | 20 bytes minimum (up to 60 with options) | 40 bytes, fixed |
| Source address field | 32 bits | 128 bits |
| Destination address field | 32 bits | 128 bits |
| Loop-prevention counter | Time to Live (TTL) | Hop Limit |
| Defined in | [RFC 791](https://www.rfc-editor.org/rfc/rfc791) | [RFC 8200](https://www.rfc-editor.org/rfc/rfc8200) |

## How Hosts and Routers Use IP Addresses

### Step 1: the host decides whether the destination is local

Before sending a packet, a host must decide where to send the frame that carries it: **directly to the destination**, if it is on the same network, or **to the default gateway**, a router, if it is not.

It does this by comparing network prefixes. Take a laptop at `192.168.1.42/24`:

| Destination | Destination AND `255.255.255.0` | Same as `192.168.1.0`? | Decision |
| --- | --- | --- | --- |
| `192.168.1.50` | `192.168.1.0` | Yes | Deliver directly |
| `198.51.100.7` | `198.51.100.0` | No | Send to the default gateway `192.168.1.1` |

```mermaid
flowchart TD
    A["Outgoing packet<br/>destination IP known"] --> B{"Is the destination inside<br/>my network prefix?"}
    B -- "Yes" --> C["Find the destination's MAC address<br/>using ARP or IPv6 Neighbor Discovery"]
    C --> D["Send the frame directly<br/>to the destination"]
    B -- "No" --> E["Find the default gateway's MAC address"]
    E --> F["Send the frame to the gateway<br/>IP destination is unchanged"]
```

In practice, the operating system implements this decision with its **routing table**: a list of prefixes and where to send traffic for each. A typical host has a route for its own network ("directly connected") and a **default route** (`0.0.0.0/0` in IPv4 or `::/0` in IPv6), which matches everything else and points to the gateway. You can see both with `ip route`, as shown in [Commands and Code Examples](#commands-and-code-examples).

### Step 2: routers forward by longest prefix match

A router has many routes, and several of them can match the same destination. The router always picks the **most specific** one, the route with the longest prefix. This rule is called **longest prefix match**.

Consider a router with this routing table:

| Prefix | Next hop |
| --- | --- |
| `0.0.0.0/0` | ISP uplink (default route) |
| `10.0.0.0/8` | Router R2 |
| `10.1.0.0/16` | Router R3 |
| `10.1.2.0/24` | Directly connected on interface `eth2` |

| Destination | Matching prefixes | Chosen route |
| --- | --- | --- |
| `10.1.2.77` | `/0`, `/8`, `/16`, `/24` | `10.1.2.0/24`, delivered on `eth2` |
| `10.1.9.4` | `/0`, `/8`, `/16` | `10.1.0.0/16`, via R3 |
| `10.200.3.3` | `/0`, `/8` | `10.0.0.0/8`, via R2 |
| `172.16.0.5` | `/0` | Default route, via the ISP |

Longest prefix match is what makes hierarchical addressing work. A broad route such as `10.0.0.0/8` can cover a whole organization, and more specific routes override it only where traffic must go somewhere different.

### Step 3: IP addresses travel end to end, MAC addresses change at every hop

A packet keeps its source and destination IP addresses across the whole path. The **frame** around it, with its MAC addresses, is rebuilt at every hop, because MAC addresses only have meaning on one local network.

The one common exception is **NAT** (network address translation). A home router rewrites the private source address of outgoing packets to its own public address and reverses the change for replies.

```mermaid
sequenceDiagram
    participant L as Laptop<br/>192.168.1.42
    participant R as Home router with NAT<br/>LAN 192.168.1.1, WAN 203.0.113.25
    participant I as ISP router
    participant S as Server<br/>198.51.100.7

    L->>R: Frame: laptop MAC → router LAN MAC<br/>Packet: 192.168.1.42 → 198.51.100.7
    Note over R: NAT rewrites the source to 203.0.113.25<br/>and records the mapping
    R->>I: Frame: router WAN MAC → ISP router MAC<br/>Packet: 203.0.113.25 → 198.51.100.7
    Note over I: Longest prefix match on 198.51.100.7<br/>new frame for the next link
    I->>S: Frame: ISP router MAC → next hop MAC<br/>Packet: 203.0.113.25 → 198.51.100.7
    S-->>I: Reply packet: 198.51.100.7 → 203.0.113.25
    I-->>R: Reply packet: 198.51.100.7 → 203.0.113.25
    Note over R: NAT finds the mapping and rewrites<br/>the destination to 192.168.1.42
    R-->>L: Reply packet: 198.51.100.7 → 192.168.1.42
```

The diagram compresses the internet into a single ISP router. In reality a path across the internet often passes through a dozen or more routers, and each one repeats the same steps: remove the incoming frame, look up the destination IP, and build a new frame for the next link. Each router also decrements the packet's **TTL** (IPv4) or **Hop Limit** (IPv6) and discards the packet if it reaches zero, so a packet caught in a routing loop cannot circulate forever. The `traceroute` tool exploits this: it sends packets with TTL 1, 2, 3, and so on, and records which router reports each expiry.

## Types of IP Addresses

### By version

| | IPv4 | IPv6 |
| --- | --- | --- |
| Address size | 32 bits | 128 bits |
| Notation | Dotted decimal: `203.0.113.25` | Hexadecimal groups: `2001:db8::25` |
| Address space | About 4.3 billion | About 3.4 × 10^38 |
| Broadcast | Yes | No; uses multicast instead |
| Automatic configuration | DHCP | SLAAC and/or DHCPv6 |
| Addresses per interface | Usually one | Usually several (link-local, global, temporary) |
| NAT | Very common | Usually unnecessary |

The two versions cannot communicate directly: a host that only has an IPv4 address cannot exchange packets with an IPv6-only host without a translation mechanism. Most networks today run both, which is called **dual stack**. The differences are covered in [IPv4 vs IPv6](../addressing/ipv4-vs-ipv6.md).

### Public and private addresses

- A **public address** is globally unique and reachable across the internet. It is allocated through the registry system described in [How IP Addresses Are Allocated](#how-ip-addresses-are-allocated).
- A **private address** comes from a range reserved for internal use ([RFC 1918](https://www.rfc-editor.org/rfc/rfc1918)). Anyone can use these ranges inside their own network, so the same private address exists in millions of homes at once. Internet routers do not route private addresses, so traffic from them must pass through **NAT** to reach the internet.

| Private IPv4 range | CIDR | Number of addresses | Typical use |
| --- | --- | --- | --- |
| `10.0.0.0` to `10.255.255.255` | `10.0.0.0/8` | 16,777,216 | Enterprises, cloud networks |
| `172.16.0.0` to `172.31.255.255` | `172.16.0.0/12` | 1,048,576 | Enterprises, container networks |
| `192.168.0.0` to `192.168.255.255` | `192.168.0.0/16` | 65,536 | Home and small office networks |

IPv6 has a similar concept, **unique local addresses (ULA)**, in `fc00::/7` ([RFC 4193](https://www.rfc-editor.org/rfc/rfc4193)). In practice, ULAs use `fd00::/8` with a randomly generated 40-bit identifier, which makes collisions between organizations unlikely. Public and private addressing, NAT, and carrier-grade NAT are covered in [Public vs Private IP](../addressing/public-vs-private-ip.md).

### Special-purpose IPv4 ranges

IANA maintains a [registry of special-purpose IPv4 addresses](https://www.iana.org/assignments/iana-ipv4-special-registry/). The ranges you will meet most often:

| Range | Purpose | Defined in |
| --- | --- | --- |
| `0.0.0.0/8` | "This network". `0.0.0.0` means "no address yet" as a source, and "all local addresses" when a server binds to it | [RFC 1122](https://www.rfc-editor.org/rfc/rfc1122) |
| `10.0.0.0/8`, `172.16.0.0/12`, `192.168.0.0/16` | Private addresses | [RFC 1918](https://www.rfc-editor.org/rfc/rfc1918) |
| `100.64.0.0/10` | Shared address space for carrier-grade NAT inside ISPs | [RFC 6598](https://www.rfc-editor.org/rfc/rfc6598) |
| `127.0.0.0/8` | Loopback: traffic never leaves the host | [RFC 1122](https://www.rfc-editor.org/rfc/rfc1122) |
| `169.254.0.0/16` | Link-local: self-assigned when no other address is available | [RFC 3927](https://www.rfc-editor.org/rfc/rfc3927) |
| `192.0.2.0/24`, `198.51.100.0/24`, `203.0.113.0/24` | Documentation and examples only | [RFC 5737](https://www.rfc-editor.org/rfc/rfc5737) |
| `224.0.0.0/4` | Multicast | [RFC 5771](https://www.rfc-editor.org/rfc/rfc5771) |
| `240.0.0.0/4` | Reserved for future use | [RFC 1112](https://www.rfc-editor.org/rfc/rfc1112) |
| `255.255.255.255/32` | Limited broadcast: every host on the local network | [RFC 919](https://www.rfc-editor.org/rfc/rfc919) |

### Special-purpose IPv6 ranges

IANA maintains an equivalent [IPv6 special-purpose registry](https://www.iana.org/assignments/iana-ipv6-special-registry/), and [RFC 4291](https://www.rfc-editor.org/rfc/rfc4291) defines the addressing architecture.

| Range | Purpose |
| --- | --- |
| `::/128` | Unspecified address: "no address" |
| `::1/128` | Loopback, the equivalent of `127.0.0.1` |
| `::ffff:0:0/96` | IPv4-mapped addresses, for example `::ffff:192.0.2.1`, used by dual-stack software to represent IPv4 peers |
| `2000::/3` | Global unicast: public internet addresses |
| `2001:db8::/32` | Documentation and examples only ([RFC 3849](https://www.rfc-editor.org/rfc/rfc3849)) |
| `fc00::/7` | Unique local addresses, the private-address equivalent |
| `fe80::/10` | Link-local: valid only on one link, and present on every IPv6 interface |
| `ff00::/8` | Multicast |

### By delivery method

| Type | Delivered to | Example |
| --- | --- | --- |
| **Unicast** | Exactly one interface | Almost all everyday traffic |
| **Broadcast** | Every host on the local network (IPv4 only) | A DHCP client looking for a server |
| **Multicast** | Every interface that has joined a group | Video distribution, router protocols, IPv6 Neighbor Discovery |
| **Anycast** | The *nearest* of several interfaces sharing one address | Public DNS resolvers such as `8.8.8.8` and `1.1.1.1` |

Anycast works through routing rather than through a special address format: the same prefix is announced from many locations, and each router's normal path selection delivers packets to the nearest one. That is why a query to `8.8.8.8` from Europe and one from Asia reach different servers.

### By assignment method

- **Static:** configured manually and never changes unless an administrator changes it. Used for routers, servers, and printers that others need to find at a known address.
- **Dynamic (DHCP):** leased automatically from a DHCP server for a limited time. This is how most laptops and phones get IPv4 addresses. See [DHCP](../addressing/dhcp.md) for the lease lifecycle.
- **SLAAC (IPv6):** with Stateless Address Autoconfiguration ([RFC 4862](https://www.rfc-editor.org/rfc/rfc4862)), routers advertise the network's `/64` prefix and each host generates its own interface identifier. No server needs to track assignments.
- **Link-local (self-assigned):** generated by the host itself so it can talk to neighbors on the same link without any configuration.

> [!TIP]
> If a Windows or macOS machine shows an address in `169.254.0.0/16`, it asked for an address through DHCP and got no answer, so it assigned itself a link-local address. Windows calls this APIPA (Automatic Private IP Addressing). It usually means the DHCP server is unreachable: check the cable, the Wi-Fi connection, or the router.

### Historical: classful addressing

Before 1993, IPv4 addresses were divided into fixed **classes** according to their first bits:

| Class | First octet | Default network size | Use |
| --- | --- | --- | --- |
| A | 0 to 127 | `/8` (16,777,216 addresses) | Very large networks |
| B | 128 to 191 | `/16` (65,536 addresses) | Medium networks |
| C | 192 to 223 | `/24` (256 addresses) | Small networks |
| D | 224 to 239 | Not applicable | Multicast |
| E | 240 to 255 | Not applicable | Reserved |

Classes wasted addresses on a large scale. An organization needing 2,000 addresses was too big for a Class C, so it received a Class B with 65,536. **CIDR** replaced classes in 1993 (current specification: [RFC 4632](https://www.rfc-editor.org/rfc/rfc4632)), allowing a prefix of any length. Classes are obsolete, but you will still see the terms in older documentation and some equipment.

## How IP Addresses Are Allocated

Public addresses must be globally unique, so they are distributed through a hierarchy:

1. **IANA** (the Internet Assigned Numbers Authority) manages the global pool.
2. IANA allocates large blocks to five **Regional Internet Registries (RIRs)**: AFRINIC (Africa), APNIC (Asia-Pacific), ARIN (North America), LACNIC (Latin America and the Caribbean), and RIPE NCC (Europe, the Middle East, and Central Asia).
3. RIRs allocate blocks to ISPs, cloud providers, and large organizations.
4. ISPs assign smaller blocks or single addresses to their customers.
5. The customer's network assigns addresses to individual interfaces.

The example below uses addresses from the IPv6 documentation range:

```mermaid
flowchart TD
    A["IANA<br/>global address pool"] --> B["Regional Internet Registry<br/>for example RIPE NCC"]
    B --> C["ISP<br/>2001:db8::/32"]
    C --> D["Customer site<br/>2001:db8:4a2c::/48"]
    D --> E["One LAN subnet<br/>2001:db8:4a2c:1f00::/64"]
    E --> F["Laptop interface<br/>2001:db8:4a2c:1f00:3e22:fbff:fe91:5e07"]
```

This hierarchy is what makes route aggregation possible. Every customer address of this ISP starts with `2001:db8:`, so the rest of the internet needs only one route, `2001:db8::/32`, to reach all of them.

### IPv4 exhaustion

IPv4's 4.3 billion addresses turned out to be far too few for a world with billions of phones, computers, and connected devices. IANA allocated its last free IPv4 blocks to the RIRs in February 2011, and the RIRs have since exhausted, or nearly exhausted, their general free pools. IPv4 addresses are now mostly obtained by transfer between organizations.

This scarcity shaped the modern internet:

- **NAT** lets many devices share one public IPv4 address.
- **Carrier-grade NAT (CGNAT)** lets an ISP share one public address among many *customers*.
- **IPv6** removes the scarcity altogether, and its deployment has grown steadily. Google publishes [continuously updated statistics](https://www.google.com/intl/en/ipv6/statistics.html) on the share of its users who connect over IPv6.

## Real-World Examples

### A laptop on a home network

The laptop has the private address `192.168.1.42`, assigned by the home router over DHCP. The ISP assigned the router one public address, `203.0.113.25`. Every device in the home shares it through NAT, so a website sees requests from all of them coming from `203.0.113.25`. If the ISP also provides IPv6, the same laptop may additionally have a public IPv6 address such as `2001:db8:4a2c:1f00:3e22:fbff:fe91:5e07`, and IPv6 traffic to dual-stack websites does not need NAT.

### A server in the cloud

Cloud virtual machines usually have a **private** address inside the provider's virtual network, and optionally a **public** address. On Amazon EC2, for example, the public IPv4 address is mapped to the instance's private address by the provider's network, and the operating system only sees the private address. A server can therefore have a public address that never appears in its own `ip addr` output.

### A development server bound to the wrong address

A web application started on a laptop often listens on `127.0.0.1:3000`. It works in the laptop's own browser but cannot be reached from a phone on the same Wi-Fi network. The reason is that `127.0.0.1` is the loopback address, which only accepts connections from the same machine. Binding to `0.0.0.0` instead tells the operating system to accept connections on **all** of the machine's IPv4 addresses, including `192.168.1.42`. The same issue explains why a service inside a Docker container must listen on `0.0.0.0` to be reachable through a published port.

> [!WARNING]
> Binding to `0.0.0.0` exposes the service to every network the machine is connected to, including public Wi-Fi. Use it only when other machines genuinely need access, and keep a firewall in place.

### Public DNS resolvers

Google Public DNS (`8.8.8.8`) and Cloudflare's resolver (`1.1.1.1`) each use one address worldwide. Through **anycast**, that address is announced from data centers on several continents, and a query goes to the nearest one, which keeps latency low and spreads load.

## Commands and Code Examples

The output below is illustrative and abridged: your interface names and addresses will differ.

### Show your addresses

Linux, IPv4:

```console
$ ip -4 addr show dev wlan0
3: wlan0: <BROADCAST,MULTICAST,UP,LOWER_UP> mtu 1500 qdisc noqueue state UP group default qlen 1000
    inet 192.168.1.42/24 brd 192.168.1.255 scope global dynamic noprefixroute wlan0
       valid_lft 85974sec preferred_lft 85974sec
```

- `inet 192.168.1.42/24` is the address and prefix length.
- `brd 192.168.1.255` is the broadcast address.
- `dynamic` and `valid_lft` show that the address was assigned dynamically (here, by DHCP) and how many seconds remain before it expires unless renewed.

Linux, IPv6:

```console
$ ip -6 addr show dev wlan0
3: wlan0: <BROADCAST,MULTICAST,UP,LOWER_UP> mtu 1500 state UP qlen 1000
    inet6 2001:db8:4a2c:1f00:9d3e:5b1a:c7e2:41f0/64 scope global temporary dynamic
       valid_lft 86321sec preferred_lft 14321sec
    inet6 2001:db8:4a2c:1f00:3e22:fbff:fe91:5e07/64 scope global dynamic mngtmpaddr noprefixroute
       valid_lft 86321sec preferred_lft 14321sec
    inet6 fe80::3e22:fbff:fe91:5e07/64 scope link noprefixroute
       valid_lft forever preferred_lft forever
```

One interface has **three** IPv6 addresses:

- a **temporary** global address with a random interface identifier, used for outgoing connections and replaced periodically for privacy ([RFC 8981](https://www.rfc-editor.org/rfc/rfc8981)),
- a **stable** global address, and
- a **link-local** address (`fe80::`), valid only on this Wi-Fi network.

In this example, the stable address's interface identifier `3e22:fbff:fe91:5e07` is derived from the MAC address `3c:22:fb:91:5e:07` using the *modified EUI-64* method: `ff:fe` is inserted in the middle, and the seventh bit of the first byte is flipped, turning `3c` into `3e`.

> [!NOTE]
> **Implementation-specific:** Because MAC-derived identifiers make a device trackable across networks, many current systems generate stable interface identifiers differently, for example with the method in [RFC 7217](https://www.rfc-editor.org/rfc/rfc7217) or randomly. On those systems, the interface identifier will not resemble the MAC address.

macOS:

```console
$ ipconfig getifaddr en0
192.168.1.42
```

Windows (PowerShell):

```console
PS> Get-NetIPAddress -AddressFamily IPv4 -InterfaceAlias Wi-Fi | Select-Object IPAddress, PrefixLength, PrefixOrigin

IPAddress    PrefixLength PrefixOrigin
---------    ------------ ------------
192.168.1.42           24 Dhcp
```

### See the local-or-remote decision

On Linux, `ip route get` shows exactly which route the kernel would use for a destination:

```console
$ ip route get 192.168.1.50
192.168.1.50 dev wlan0 src 192.168.1.42 uid 1000
    cache

$ ip route get 198.51.100.7
198.51.100.7 via 192.168.1.1 dev wlan0 src 192.168.1.42 uid 1000
    cache
```

The first destination is on the local network, so it is delivered directly on `wlan0`. The second is remote, so it goes `via 192.168.1.1`, the default gateway. This is [Step 1](#step-1-the-host-decides-whether-the-destination-is-local) in action.

### Find your public address

Your public address is assigned to your router, not to your machine, so the machine cannot see it directly. Ask an external service what address your requests come from:

```console
$ curl -4 https://icanhazip.com
203.0.113.25
```

The `-4` flag forces IPv4; use `-6` to see your public IPv6 address instead. This queries a third-party service, so only use services you trust.

### Work with addresses in Python

Python's standard library includes the [`ipaddress`](https://docs.python.org/3/library/ipaddress.html) module, which handles parsing, prefixes, and membership tests for both versions:

```python
import ipaddress

iface = ipaddress.ip_interface("192.168.1.42/24")
net = iface.network

print(iface.ip)                # 192.168.1.42
print(net)                     # 192.168.1.0/24
print(net.netmask)             # 255.255.255.0
print(net.broadcast_address)   # 192.168.1.255
print(net.num_addresses)       # 256
print(int(iface.ip))           # 3232235818
print(iface.ip.is_private)     # True

# The host's local-or-remote decision
print(ipaddress.ip_address("192.168.1.50") in net)   # True: deliver directly
print(ipaddress.ip_address("198.51.100.7") in net)   # False: send to the gateway

# IPv6 compression follows RFC 5952
addr6 = ipaddress.ip_address("2001:0db8:0000:0000:0000:ff00:0042:8329")
print(addr6)                   # 2001:db8::ff00:42:8329
print(addr6.exploded)          # 2001:0db8:0000:0000:0000:ff00:0042:8329
```

Longest prefix match, using the routing table from [Step 2](#step-2-routers-forward-by-longest-prefix-match):

```python
import ipaddress

routes = {
    ipaddress.ip_network("0.0.0.0/0"): "ISP uplink",
    ipaddress.ip_network("10.0.0.0/8"): "router R2",
    ipaddress.ip_network("10.1.0.0/16"): "router R3",
    ipaddress.ip_network("10.1.2.0/24"): "directly connected on eth2",
}

def lookup(destination: str) -> str:
    address = ipaddress.ip_address(destination)
    matches = [network for network in routes if address in network]
    best = max(matches, key=lambda network: network.prefixlen)
    return f"{destination:<11} -> {str(best):<12} {routes[best]}"

for destination in ["10.1.2.77", "10.1.9.4", "10.200.3.3", "172.16.0.5"]:
    print(lookup(destination))
```

Output:

```text
10.1.2.77   -> 10.1.2.0/24  directly connected on eth2
10.1.9.4    -> 10.1.0.0/16  router R3
10.200.3.3  -> 10.0.0.0/8   router R2
172.16.0.5  -> 0.0.0.0/0    ISP uplink
```

Real routers implement this with specialized data structures, such as tries and dedicated hardware lookup tables, rather than a linear search, but the rule they apply is the same.

## Important Terminology

| Term | Meaning |
| --- | --- |
| IP (Internet Protocol) | The network-layer protocol that addresses and forwards packets between networks |
| Interface | A connection point between a device and a network. IP addresses belong to interfaces, not devices |
| Octet | An 8-bit group, one of the four numbers in an IPv4 address |
| Network prefix | The leading bits of an address that identify its network |
| Host identifier (interface identifier) | The remaining bits that identify an interface within the network |
| Prefix length | The number of bits in the network prefix, written as `/n` |
| CIDR | Classless Inter-Domain Routing: prefixes of any length, written in `address/length` notation |
| Subnet mask | The prefix length written as a 32-bit dotted-decimal mask, such as `255.255.255.0` for `/24` |
| Network address | The address with all host bits set to `0`, identifying the network itself |
| Broadcast address | In IPv4, the address with all host bits set to `1`, reaching every host on the network |
| Default gateway | The router a host sends packets to when the destination is not on its own network |
| Default route | The catch-all route, `0.0.0.0/0` or `::/0`, that matches any destination |
| Longest prefix match | The routing rule that the most specific matching route wins |
| NAT | Network address translation: rewriting addresses in packets, usually to share one public address |
| DHCP | Dynamic Host Configuration Protocol: automatically leases IP configuration to hosts |
| SLAAC | Stateless Address Autoconfiguration: IPv6 hosts build their own addresses from a router-advertised prefix |
| RIR | Regional Internet Registry: allocates IP address blocks within a region |
| TTL / Hop Limit | A per-packet counter decremented by each router, so looping packets are discarded |

## Common Misconceptions

**"An IP address identifies a device."**
It identifies a network *interface*, and only for as long as that address is assigned. A laptop with Wi-Fi and Ethernet connected has separate addresses on each, plus loopback and often several IPv6 addresses. Behind NAT, many devices share one public address, so a public IP may represent an entire household or, with CGNAT, thousands of customers.

**"My IP address is `192.168.1.42`."**
That is your *private* address on your local network, and the same address is in use in millions of other homes. The internet sees your router's *public* address.

**"An IP address reveals your exact location."**
IP geolocation databases estimate location from registry records and network measurements. They are often accurate to the country, less reliably to the city, and do not reveal a street address. Mobile and CGNAT addresses may geolocate to a carrier's facility far from the user.

**"Each device has one IP address that never changes."**
Most client devices get addresses dynamically, and those addresses change when leases expire, when the device joins another network, or, for IPv6 temporary addresses, on a regular schedule.

**"IP address classes still determine network size."**
Classful addressing was replaced by CIDR in 1993. A network starting with `10.` is not necessarily a `/8`; the prefix length is whatever the administrator configured.

**"`127.0.0.1` is the only loopback address."**
The entire `127.0.0.0/8` block is reserved for loopback.

> [!NOTE]
> **Implementation-specific:** Linux and Windows answer on any address in `127.0.0.0/8` by default, for example `ping 127.5.5.5`. macOS answers only on `127.0.0.1` by default; other loopback addresses must be added as aliases.

**"IPv6 is just IPv4 with longer addresses."**
IPv6 also removes broadcast in favor of multicast, lets hosts configure their own addresses with SLAAC, gives each interface several addresses by design, uses a simpler fixed-size header, and makes NAT largely unnecessary.

**"A packet's source IP address proves who sent it."**
The source field is written by the sender and is not authenticated by IP itself, so it can be forged (*spoofed*). This is why IP addresses alone are a weak basis for authentication; protocols such as TLS add real identity verification.

## Limitations of IP Addressing

- **IPv4 is exhausted.** There are not enough IPv4 addresses for every device, which forced widespread NAT and a gradual transition to IPv6.
- **NAT breaks end-to-end reachability.** Devices behind NAT cannot easily accept incoming connections, which complicates peer-to-peer applications, video calls, and hosting. These need workarounds such as port forwarding or NAT traversal techniques.
- **Addresses combine identity and location.** Because the address encodes where a device is, moving to a different network changes its address and breaks existing connections. Changing ISPs can mean renumbering an entire network.
- **Addresses are not authenticated.** IP provides no proof that a packet came from the address in its source field.
- **Running two versions adds complexity.** During the long transition, networks, applications, and firewalls must handle both IPv4 and IPv6 correctly.

## Key Takeaways

- An IP address identifies a network **interface** and also describes its **location** in the network, which is what makes internet-scale routing possible.
- IPv4 addresses are 32 bits, written in dotted decimal. IPv6 addresses are 128 bits, written in compressed hexadecimal.
- An address is split into a **network prefix** and a **host identifier**. CIDR notation (`/24`) or a subnet mask (`255.255.255.0`) marks the split.
- Hosts compare prefixes to decide whether to deliver **directly** or via the **default gateway**. Routers choose the **longest matching prefix**.
- IP addresses stay the same end to end, except where NAT rewrites them, while MAC addresses change at every hop.
- Learn the special ranges: private (`10/8`, `172.16/12`, `192.168/16`), loopback (`127/8`, `::1`), link-local (`169.254/16`, `fe80::/10`), and documentation (`192.0.2/24`, `198.51.100/24`, `203.0.113/24`, `2001:db8::/32`).
- Public addresses are allocated hierarchically: IANA, then RIRs, then ISPs, then customers. That hierarchy enables route aggregation.
- IPv4 exhaustion is why NAT is everywhere and why IPv6 exists.

## Related Concepts

- [What Is a Computer Network?](what-is-a-computer-network.md): nodes, links, layering, and packet switching (previous in this series)
- [What Is a MAC Address?](what-is-a-mac-address.md): link-layer addressing and ARP
- [What Is a Port?](what-is-a-port.md): addressing applications within a host
- [IPv4 vs IPv6](../addressing/ipv4-vs-ipv6.md): the two versions compared in depth
- [Public vs Private IP](../addressing/public-vs-private-ip.md): NAT and carrier-grade NAT
- [Subnetting](../addressing/subnetting.md): dividing networks and calculating address ranges
- [DHCP](../addressing/dhcp.md): how hosts obtain addresses automatically
- [DNS](../protocols/dns.md): how names are translated into IP addresses

## References and Further Reading

**Specifications:**

- [RFC 791: Internet Protocol](https://www.rfc-editor.org/rfc/rfc791). The original IPv4 specification, including the header format.
- [RFC 8200: Internet Protocol, Version 6 (IPv6) Specification](https://www.rfc-editor.org/rfc/rfc8200). The current IPv6 specification.
- [RFC 4291: IP Version 6 Addressing Architecture](https://www.rfc-editor.org/rfc/rfc4291). IPv6 address types, scopes, and formats, including the modified EUI-64 interface identifier.
- [RFC 5952: A Recommendation for IPv6 Address Text Representation](https://www.rfc-editor.org/rfc/rfc5952). The canonical rules for writing IPv6 addresses.
- [RFC 4632: Classless Inter-domain Routing (CIDR)](https://www.rfc-editor.org/rfc/rfc4632). Prefix notation and route aggregation.
- [RFC 1918: Address Allocation for Private Internets](https://www.rfc-editor.org/rfc/rfc1918). The private IPv4 ranges.
- [RFC 6890: Special-Purpose IP Address Registries](https://www.rfc-editor.org/rfc/rfc6890). How IANA's special-purpose registries are defined.

**Registries:**

- [IANA IPv4 Special-Purpose Address Registry](https://www.iana.org/assignments/iana-ipv4-special-registry/) and [IANA IPv6 Special-Purpose Address Registry](https://www.iana.org/assignments/iana-ipv6-special-registry/). The authoritative lists of reserved ranges.
- [IANA Number Resources](https://www.iana.org/numbers). How IANA and the Regional Internet Registries distribute addresses.

**Practical documentation:**

- [Python `ipaddress` module](https://docs.python.org/3/library/ipaddress.html). Official documentation for the module used in the examples.
- [Amazon EC2 instance IP addressing](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/using-instance-addressing.html). How private and public addresses work for cloud instances.
- [Google IPv6 statistics](https://www.google.com/intl/en/ipv6/statistics.html). Ongoing measurements of IPv6 adoption.

**Books:**

- James F. Kurose and Keith W. Ross, *Computer Networking: A Top-Down Approach*, 8th edition, Pearson. Chapter 4 covers IPv4 and IPv6 addressing, CIDR, DHCP, and NAT.

---

**Previous:** [What Is a Computer Network?](what-is-a-computer-network.md) · **Next:** [What Is a MAC Address?](what-is-a-mac-address.md)
