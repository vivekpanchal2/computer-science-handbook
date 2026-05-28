# DHCP

[Engineering Notes](../../README.md) › [Networking](../README.md) › Addressing

> **Definition:** The Dynamic Host Configuration Protocol (DHCP) supplies network settings automatically. A server can lease an address for a limited time and provide settings such as subnet information, routes, and DNS servers.

## Contents

- [Why DHCP Exists](#why-dhcp-exists)
- [How a Client Acquires an IPv4 Address](#how-a-client-acquires-an-ipv4-address)
- [Options and Other Messages](#options-and-other-messages)
- [How an IPv4 Lease Renews](#how-an-ipv4-lease-renews)
- [Relays and Reservations](#relays-and-reservations)
- [DHCPv6 and Router Advertisements](#dhcpv6-and-router-advertisements)
- [Rogue Servers and DHCP Snooping](#rogue-servers-and-dhcp-snooping)
- [Inspect DHCP on Linux and Windows](#inspect-dhcp-on-linux-and-windows)
- [Important Terminology](#important-terminology)
- [Common Misconceptions](#common-misconceptions)
- [Key Takeaways](#key-takeaways)
- [Related Concepts](#related-concepts)
- [References and Further Reading](#references-and-further-reading)

## Why DHCP Exists

A laptop joining a network needs an address that fits that link, a route for off-link destinations, and usually a DNS resolver. Managing all of this manually makes duplicate addresses and stale settings easy to introduce. A DHCP server chooses an available address from a configured pool, keeps track of leases, and lets expired addresses return to the pool.

DHCP builds on BOOTP, which was designed to bootstrap network configuration and boot information for clients such as diskless systems. DHCP added reuse of addresses through timed leases and expanded the configuration delivered by options. [RFC 951](https://www.rfc-editor.org/rfc/rfc951) · [RFC 2131](https://www.rfc-editor.org/rfc/rfc2131)

## How a Client Acquires an IPv4 Address

DHCPv4 uses UDP port **67** at the server and **68** at the client. A client with no configured address can send from `0.0.0.0:68` to the local broadcast `255.255.255.255:67`. A transaction ID lets the client match responses to its request. Initial server responses can be broadcast or unicast according to the client flags and delivery context.

Consider a laptop that joins `192.168.1.0/24` for the first time. The first four messages are often called **DORA**.

```mermaid
sequenceDiagram
    participant Client as "Laptop"
    participant Server as "DHCPv4 server"
    Client->>Server: DHCPDISCOVER (find servers)
    Server-->>Client: DHCPOFFER (offer 192.168.1.42)
    Client->>Server: DHCPREQUEST (choose this offer)
    Server-->>Client: DHCPACK (confirm the lease and options)
```

1. **Discover.** The client broadcasts a `DHCPDISCOVER` to find servers serving the link.
2. **Offer.** A server proposes an address, a lease duration, and configuration. The client can receive offers from several servers.
3. **Request.** The client broadcasts a `DHCPREQUEST` naming the chosen server and requested address. The other servers can see that their offers were not selected.
4. **Acknowledge.** The selected server confirms the lease with `DHCPACK`. The client checks whether the address is already in use before configuring it.

For IPv4 address conflict detection, a host can broadcast ARP probes for the proposed address. If the DHCP client detects that another host is already using it, it sends `DHCPDECLINE` and restarts address acquisition. [RFC 5227](https://www.rfc-editor.org/rfc/rfc5227)

## Options and Other Messages

Options carry typed values beyond the fixed part of a DHCP message. For example, the server for the home LAN can supply a `/24` subnet mask, the router at `192.168.1.1`, and DNS settings in the same acknowledgement.

| Option | Name | What it supplies |
| --- | --- | --- |
| 1 | Subnet Mask | The mask used for local IPv4 routing decisions |
| 3 | Router | A list of routers on the client subnet, in preference order |
| 6 | Domain Name Server | A list of DNS resolver addresses |
| 51 | IP Address Lease Time | The lease duration in seconds |
| 53 | DHCP Message Type | Identifies messages such as Discover, Offer, Request, and ACK |
| 54 | Server Identifier | The server's IPv4 address, used to select a server and direct later requests |
| 121 | Classless Static Route | Destination prefixes and next hops, which can include a default route |

If a client supports Option 121 and receives it together with Option 3, it uses the classless routes and ignores the Router option. To supply a default route in that case, the server includes `0.0.0.0/0` in Option 121. [RFC 2132](https://www.rfc-editor.org/rfc/rfc2132) · [RFC 3442](https://www.rfc-editor.org/rfc/rfc3442)

| Message | Direction | When it is used |
| --- | --- | --- |
| `DHCPDECLINE` | Client to server | The offered address appears to be in use |
| `DHCPRELEASE` | Client to server | The client gives up its lease early |
| `DHCPNAK` | Server to client | The requested or previously used address is invalid for the client |
| `DHCPINFORM` | Client to server | A client that already has an address requests additional configuration without asking for a lease |

## How an IPv4 Lease Renews

Two timers govern when the client asks to extend an IPv4 lease. **T1** defaults to 50% of the lease duration. At T1, the client tries to renew by unicasting a `DHCPREQUEST` to the issuing server. **T2** defaults to 87.5%. If the client still has no acknowledgement at T2, it enters rebinding and broadcasts a request so any suitable DHCP server can respond.

For an eight-hour lease with default timers, T1 occurs at four hours and T2 at seven hours. A successful acknowledgement restarts the timers using the granted lease. If the lease expires first, the client stops using that address and reacquires configuration. A server can override the defaults with options 58 and 59. [RFC 2131](https://www.rfc-editor.org/rfc/rfc2131) · [RFC 2132](https://www.rfc-editor.org/rfc/rfc2132)

```mermaid
stateDiagram-v2
    state "Discovering" as Discovering
    state "Bound" as Bound
    state "Renewing" as Renewing
    state "Rebinding" as Rebinding
    [*] --> Discovering
    Discovering --> Bound: ACK and address checked
    Bound --> Renewing: T1 (unicast request)
    Renewing --> Rebinding: T2 (broadcast request)
    Renewing --> Bound: ACK
    Rebinding --> Bound: ACK
    Renewing --> Discovering: NAK
    Rebinding --> Discovering: lease expires or NAK
```

## Relays and Reservations

A client's local broadcast stays on its subnet. A **DHCP relay** on that subnet listens for client messages and forwards them to a configured server, often across a routed link. The relay fills the IPv4 `giaddr` field with an address that identifies the client-side subnet. The server uses it to select the correct address pool and routes the reply back to the relay for delivery to the client.

For example, a server in a data center can serve both an office and a guest subnet. The relay on each subnet gives the server the information it needs to select the corresponding pool even when the client has no configured address.

A **reservation** associates a client identity with a specific address so the device can obtain the same configuration through DHCP. Depending on the server, the reservation may use the client's DHCP identifier or its hardware address. If a device starts using a randomized MAC address and its reservation is keyed by MAC, the server can treat the device as a different client. Avoid overlapping manually configured addresses with the dynamic pool.

## DHCPv6 and Router Advertisements

DHCPv6 uses UDP port **546** at clients and **547** at servers and relays. A common exchange is `Solicit`, `Advertise`, `Request`, and `Reply`. The current specification, RFC 9915, supersedes RFC 8415. [RFC 9915](https://www.rfc-editor.org/rfc/rfc9915)

A router communicates configuration hints in IPv6 Router Advertisements (RAs).

| RA flag | Meaning when set |
| --- | --- |
| **M** (Managed) | Addresses are available through DHCPv6 |
| **O** (Other) | Other settings, such as DNS information, are available through DHCPv6 |

When M is set, O is redundant because DHCPv6 can return the other settings as well. The prefix information in an RA separately controls whether a prefix is suitable for Stateless Address Autoconfiguration (SLAAC). IPv6 hosts use Router Advertisements to discover default routers. DHCPv6 can coexist with SLAAC and can provide settings without leasing a host address. [RFC 4861](https://www.rfc-editor.org/rfc/rfc4861)

With **prefix delegation**, a provider can delegate an entire prefix to a customer's router. For example, from `2001:db8:1200:3400::/56` the router can allocate `2001:db8:1200:3401::/64` to the main LAN and `2001:db8:1200:3402::/64` to a guest LAN. It advertises those LAN prefixes to downstream hosts while the provider routes the delegated block toward the customer router.

## Rogue Servers and DHCP Snooping

An unauthorized DHCP server on the same link can respond to clients and supply incorrect addresses, routes, or DNS servers. A client that accepts those settings can lose connectivity or send its traffic to the wrong system.

**DHCP snooping** on a managed switch distinguishes trusted interfaces facing approved servers or relays from untrusted client ports. The switch drops server responses arriving from untrusted ports and can record legitimate address bindings. When troubleshooting a DHCP failure, check that replies enter the switch on a trusted interface for the relevant VLAN.

## Inspect DHCP on Linux and Windows

These outputs are illustrative and abridged. The example client uses `192.168.1.42` and the router acts as the DHCP server at `192.168.1.1`.

> [!NOTE]
> **Implementation-specific:** On a Linux test interface managed by the ISC DHCP client, `dhclient -v` requests a lease and displays the exchange. Running it can change the interface configuration. On systems that manage the interface through other tooling, use that manager's logs.

```console
$ sudo dhclient -v eth0
DHCPDISCOVER on eth0 to 255.255.255.255 port 67 interval 3
DHCPOFFER of 192.168.1.42 from 192.168.1.1
DHCPREQUEST for 192.168.1.42 on eth0 to 255.255.255.255 port 67
DHCPACK of 192.168.1.42 from 192.168.1.1
bound to 192.168.1.42 -- renewal in 14400 seconds.
```

On Windows, `ipconfig /all` displays whether DHCP is enabled, which server provided the lease, and when the lease was obtained and expires. The example omits the dates and unrelated fields.

```console
PS> ipconfig /all

Ethernet adapter Ethernet:

   DHCP Enabled. . . . . . . . . . . : Yes
   IPv4 Address. . . . . . . . . . . : 192.168.1.42(Preferred)
   Subnet Mask . . . . . . . . . . . : 255.255.255.0
   Lease Obtained. . . . . . . . . . : 9:00:00 AM
   Lease Expires . . . . . . . . . . : 5:00:00 PM
   Default Gateway . . . . . . . . . : 192.168.1.1
   DHCP Server . . . . . . . . . . . : 192.168.1.1
   DNS Servers . . . . . . . . . . . : 192.168.1.1
```

## Important Terminology

| Term | Meaning |
| --- | --- |
| Lease | Time-limited permission for a client to use an address |
| Address pool | Server-managed range from which addresses can be assigned |
| Reservation | Server configuration associating a client identity with a specific address |
| T1 and T2 | Thresholds for starting IPv4 renewal and rebinding |
| Relay | Agent that carries DHCP messages between a client subnet and a remote server |
| Prefix delegation | DHCPv6 assignment of an address block to a downstream client such as a router |
| DHCP snooping | Switch feature that filters DHCP traffic according to interface trust |

## Common Misconceptions

- **DHCP assigns a permanent address after the first exchange.** A dynamic lease expires unless the client renews it. A reservation can make the same address available across future leases.
- **DHCP and DNS do the same job.** DHCP supplies configuration such as resolver addresses. DNS resolves names using that configuration.
- **DHCPv6 provides the IPv6 default gateway.** Router Advertisements provide default router information. DHCPv6 provides other configuration, addresses, or prefixes.

## Key Takeaways

- DHCPv4 uses UDP 67 and 68 to assign time-limited leases and distribute network settings.
- Renewal contacts the issuing server. Rebinding lets another suitable server extend the lease if the original server is unavailable.
- Relays let a central server serve several subnets, using `giaddr` to identify the IPv4 client network.
- DHCPv6 works with Router Advertisements and can delegate prefixes for downstream networks.

## Related Concepts

- [Subnetting](subnetting.md) explains how DHCP pools fit within an address block.
- [What Is a MAC Address?](../fundamentals/what-is-a-mac-address.md) covers ARP and link-layer identity.
- [IPv4 vs IPv6](ipv4-vs-ipv6.md) compares neighbor discovery and address configuration.
- [DNS](../protocols/dns.md) covers the resolver service configured by DHCP.

## References and Further Reading

- [RFC 951](https://www.rfc-editor.org/rfc/rfc951) and [RFC 2131](https://www.rfc-editor.org/rfc/rfc2131). BOOTP history and the DHCPv4 protocol.
- [RFC 2132](https://www.rfc-editor.org/rfc/rfc2132) and [RFC 3442](https://www.rfc-editor.org/rfc/rfc3442). DHCPv4 options and classless static routes.
- [RFC 5227](https://www.rfc-editor.org/rfc/rfc5227). IPv4 address conflict detection with ARP.
- [RFC 4861](https://www.rfc-editor.org/rfc/rfc4861) and [RFC 9915](https://www.rfc-editor.org/rfc/rfc9915). Neighbor Discovery and DHCPv6.
- [Cisco DHCP snooping documentation](https://www.cisco.com/c/en/us/td/docs/switches/lan/catalyst1000/software/releases/15_2_7_e/configuration_guides/ip/b_1527e_ip_2960l_cg.html). Trusted interfaces and DHCP traffic filtering.
- [dhclient manual](https://manpages.debian.org/bookworm/isc-dhcp-client/dhclient.8.en.html) and [Microsoft ipconfig reference](https://learn.microsoft.com/en-us/windows-server/administration/windows-commands/ipconfig). Platform-specific DHCP inspection commands.

---

**Previous:** [Subnetting](subnetting.md) · **Next:** [TCP vs UDP](../protocols/tcp-vs-udp.md)
