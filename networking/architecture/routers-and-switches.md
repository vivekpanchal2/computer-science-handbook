# Routers and Switches

[Engineering Notes](../../README.md) › [Networking](../README.md) › Architecture

> **Definition:** An Ethernet switch forwards frames inside a Layer 2 network using MAC addresses. A router forwards IP packets between Layer 3 networks using IP prefixes and next hops.

## Contents

- [From Hubs to Switches](#from-hubs-to-switches)
- [How a Switch Forwards Frames](#how-a-switch-forwards-frames)
- [VLANs and Spanning Tree](#vlans-and-spanning-tree)
- [How a Router Chooses a Path](#how-a-router-chooses-a-path)
- [What Happens at Each Router Hop](#what-happens-at-each-router-hop)
- [Routing Between VLANs](#routing-between-vlans)
- [Inspect Forwarding on Linux](#inspect-forwarding-on-linux)
- [Important Terminology](#important-terminology)
- [Common Misconceptions](#common-misconceptions)
- [Key Takeaways](#key-takeaways)
- [Related Concepts](#related-concepts)
- [References and Further Reading](#references-and-further-reading)

## From Hubs to Switches

| Device | What it does | Effect on local traffic |
| --- | --- | --- |
| Hub | Repeats the signal on one port to the other ports | Connected half-duplex devices share one collision domain |
| Bridge | Connects Layer 2 segments and selectively forwards frames based on MAC addresses | Separates collision domains while bridging broadcasts between the segments |
| Ethernet switch | Implements a multiport bridge, commonly with hardware forwarding | Gives endpoints separate links and can place ports in different VLANs |
| Router | Connects IP networks and selects a next hop or directly connected destination | Separates Layer 2 broadcast domains and forwards traffic according to IP routes |

A *collision domain* is a shared half-duplex medium where concurrent transmissions can interfere. Switched full-duplex point-to-point connections avoid Ethernet collisions on those links. A *broadcast domain* is the set of devices that receive an Ethernet broadcast. Several switches can share one broadcast domain if they extend the same VLAN.

A home gateway commonly combines a router, an Ethernet switch, a wireless access point, and a firewall. Two wired devices on the same LAN can exchange frames through its switch. A connection from one of those devices to an internet server crosses its router.

## How a Switch Forwards Frames

When a switch receives a frame, it can learn the source MAC address and the port it arrived on. It stores the association in a *forwarding database* (FDB) within the appropriate Layer 2 forwarding context, typically a VLAN. It then looks up the destination MAC address.

| Destination | Typical forwarding behavior |
| --- | --- |
| Known unicast on another port | Send the frame to the learned egress port |
| Known unicast on the ingress port | Filter the frame because the destination is on the incoming segment |
| Unknown unicast | Flood to other eligible forwarding ports in the VLAN |
| Broadcast | Flood to other eligible forwarding ports in the VLAN |

Dynamic FDB entries age out, so the switch can recover from stale mappings. A device that moves can also update the entry by sending frames from its new port. See [What Is a MAC Address?](../fundamentals/what-is-a-mac-address.md) for address learning and ARP.

Switch hardware differs in when it starts transmitting a frame.

- **Store-and-forward** receives the entire frame and checks its frame check sequence (FCS) before forwarding. That lets the switch discard corrupt frames before they leave the egress port.
- **Cut-through** can start transmitting after reading enough of the header to choose an egress port. It reduces forwarding latency in suitable conditions, but the complete FCS is unavailable when transmission begins. Buffering may still be necessary if the egress is busy or link speeds differ.

[Cisco's forwarding guide](https://www.cisco.com/c/en/us/support/docs/cloud-systems-management/application-policy-infrastructure-controller-apic/217991-troubleshoot-aci-intra-fabric-forwarding.html) describes how this timing affects where frame errors are detected.

## VLANs and Spanning Tree

A *virtual LAN* (VLAN) defines a logical Layer 2 network. A switch can put office and guest devices in different VLANs even when their cables lead to the same switch. Broadcast and unknown-unicast traffic normally stays within the source VLAN.

An access port commonly carries one VLAN for an endpoint and sends untagged frames to that endpoint. A trunk can carry multiple VLANs on one link. IEEE 802.1Q adds a four-byte tag that includes a 12-bit VLAN identifier (VID), three priority bits, and one drop eligibility bit. The identifier values used for ordinary VLANs are 1 through 4094. Value 0 is used in priority-tagged frames, and 4095 is reserved. Matching VLAN membership and tagging on both ends of a trunk keeps each frame in the expected broadcast domain. [IEEE 802.1Q](https://standards.ieee.org/ieee/802.1Q/10323/)

Redundant links provide an alternate path after a failure, but a Layer 2 loop can keep broadcasts and unknown unicasts circulating. Ethernet frames have no Layer 2 TTL to expire after a fixed number of switch hops. Repeated copies can saturate links and make switches relearn the same source MAC on alternating ports.

The **Spanning Tree Protocol** (STP) uses bridge protocol data units (BPDUs) to select a root bridge and a loop-free set of forwarding links. Redundant paths can remain physically connected while their ports are held out of forwarding. After a link failure, the topology can reconverge and use an alternate path. Rapid Spanning Tree Protocol (RSTP) shortens convergence under suitable conditions. [IEEE 802.1Q](https://standards.ieee.org/ieee/802.1Q/10323/)

## How a Router Chooses a Path

The *control plane* learns routes, applies policy, and selects which routes to use. The *data plane* applies the resulting forwarding decisions to individual packets. An implementation can keep candidate routes in a routing information base (RIB) and program selected forwarding entries into a forwarding information base (FIB). A hardware router often performs the packet lookup in forwarding chips. A software router can forward packets in the operating system kernel.

| Route source | How it enters the routing table |
| --- | --- |
| Connected | An active interface has an address and prefix for a directly attached network |
| Static | An administrator configures a destination prefix and how to reach it |
| Dynamic | A routing protocol learns reachable prefixes or calculates paths from exchanged information |

[OSPFv2](https://www.rfc-editor.org/rfc/rfc2328) is a link-state protocol for IPv4 within a routing domain. Routers exchange information about links and use it to compute shortest paths. [BGP](https://www.rfc-editor.org/rfc/rfc4271) exchanges prefix reachability and path attributes between routing peers. It commonly connects autonomous systems and lets operators select routes using policy.

When the router forwards a packet, the longest matching prefix wins among eligible forwarding entries. Suppose it has both of these routes.

| Destination prefix | Next hop | Egress interface |
| --- | --- | --- |
| `198.51.100.0/24` | `192.0.2.1` | `eth1` |
| `0.0.0.0/0` | `203.0.113.1` | `eth2` |

A packet to `198.51.100.7` matches both entries but takes `eth1` because `/24` is more specific than `/0`. The default route is used when no more specific route matches. Route selection for competing routes to the same prefix happens separately from the forwarding lookup. [RFC 1812](https://www.rfc-editor.org/rfc/rfc1812)

## What Happens at Each Router Hop

A router receiving a transit packet over Ethernet generally does the following.

1. Accepts and decapsulates the incoming Ethernet frame.
2. Checks the IP header and forwarding policy and looks up the destination IP to select an egress interface and next hop.
3. Decrements the IPv4 TTL or IPv6 Hop Limit. If the limit expires, it drops the packet and normally reports the failure with ICMP. For IPv4, the changed TTL requires an updated header checksum.
4. On an Ethernet egress link, finds the next hop's MAC address using ARP for IPv4 or Neighbor Discovery for IPv6. If the destination is directly connected, the next hop is the destination itself.
5. Builds a new frame with the router's egress MAC as the source and the next hop's MAC as the destination.

Ordinary routing preserves the packet's source and destination IP addresses. The link-layer addresses change when the packet is placed into a new Ethernet frame. A function such as NAT can additionally rewrite IP addresses or ports. [RFC 1812](https://www.rfc-editor.org/rfc/rfc1812) · [RFC 8200](https://www.rfc-editor.org/rfc/rfc8200)

## Routing Between VLANs

A **Layer 3 switch** can both bridge frames within a VLAN and route packets between VLANs. It commonly provides a *switched virtual interface* (SVI), a logical IP interface acting as the gateway for a VLAN. A separate router can serve the same role, for example through tagged subinterfaces over a trunk.

In this example a laptop in VLAN 10 sends an IP packet to a server in VLAN 20. The port and VLAN labels show how the packet crosses two Layer 2 networks.

```mermaid
flowchart LR
    Laptop["Laptop<br/>192.168.1.42"] -->|"Office access port"| Office["VLAN 10<br/>Layer 2 forwarding"]
    Office -->|"Frame for the gateway"| Router["Layer 3 switch<br/>192.168.1.1 and 192.168.20.1"]
    Router -->|"New frame for the server"| Servers["VLAN 20<br/>Layer 2 forwarding"]
    Servers -->|"Server access port"| Server["Server<br/>192.168.20.7"]
```

The laptop sees that `192.168.20.7` is outside its local `192.168.1.0/24`. It resolves the MAC for its gateway at `192.168.1.1` and uses that MAC in the first frame. The Layer 3 switch routes the packet to VLAN 20 using its connected route and creates the second frame for the server. A routing access policy can allow or deny that hop. ARP requests on VLAN 10 stay in VLAN 10, even though IP traffic can cross to VLAN 20.

## Inspect Forwarding on Linux

> [!NOTE]
> **Implementation-specific:** These examples use a Linux lab router with `iproute2`. Interface names and output differ by system. The examples that enable forwarding and add a route change live configuration, so run them only in a lab with the interfaces and networks shown.

`bridge fdb show br br0` can show the switch ports where a Linux bridge learned MAC addresses. This example assumes `br0` already has VLAN filtering configured. Output is illustrative and abridged.

```console
$ bridge fdb show br br0
3c:22:fb:91:5e:07 dev swp1 vlan 10 master br0
02:00:00:00:20:07 dev swp2 vlan 20 master br0
```

If the Linux host should route IPv4 packets between interfaces, `net.ipv4.ip_forward` must be enabled. The following static route assumes `eth1` can already reach `192.0.2.1` through a directly connected network. A forwarding firewall policy must also permit the traffic.

```bash
sudo sysctl -w net.ipv4.ip_forward=1
sudo ip route add 198.51.100.0/24 via 192.0.2.1 dev eth1
```

Use `ip route get` to see the route the kernel would select for one destination. It performs a lookup without sending a packet. Output is illustrative and abridged.

```console
$ ip route get 198.51.100.7
198.51.100.7 via 192.0.2.1 dev eth1 src 192.0.2.2
```

## Important Terminology

| Term | Meaning |
| --- | --- |
| FDB | Layer 2 forwarding database mapping MAC addresses to egress ports |
| VLAN | Logical Layer 2 network with its own broadcast scope |
| Trunk | Link that carries multiple VLANs, typically by tagging frames |
| STP | Protocol that selects loop-free Layer 2 forwarding paths |
| RIB | Routing information base containing routes considered by the control plane |
| FIB | Forwarding information base used to look up packet destinations |
| Next hop | Neighbor or direct destination to which a router sends a packet |
| SVI | Logical Layer 3 interface for a VLAN |

## Common Misconceptions

- **Switches and routers differ only in speed.** Ethernet switching looks up MAC addresses inside a Layer 2 network. Routing looks up IP prefixes and connects Layer 3 networks.
- **A switched network has one broadcast domain per port.** Each modern full-duplex port has its own point-to-point link. Ports in the same VLAN can share a broadcast domain.
- **Routing changes the destination IP at every hop.** Ordinary routing preserves the destination IP and replaces the link-layer header. Address translation is a separate function.

## Key Takeaways

- Switches learn where devices are by looking at source MAC addresses and forward frames using destination MAC addresses.
- VLANs define broadcast scope. Spanning Tree keeps redundant Layer 2 paths free of forwarding loops.
- Routing protocols and configuration supply routes. The forwarding path selects the longest matching prefix and sends the packet to its next hop.
- A Layer 3 switch can bridge within each VLAN and route between them using logical gateway interfaces.

## Related Concepts

- [What Is a MAC Address?](../fundamentals/what-is-a-mac-address.md) covers Ethernet addresses, ARP, and switch learning.
- [What Is an IP Address?](../fundamentals/what-is-an-ip-address.md) walks through host and router decisions at each hop.
- [Subnetting](../addressing/subnetting.md) explains IP prefix boundaries and route summaries.
- [OSI Model](osi-model.md) describes the Layer 2 and Layer 3 responsibilities.
- [How the Internet Works](how-the-internet-works.md) covers routing between independently operated networks.

## References and Further Reading

- [IEEE 802.1Q-2022](https://standards.ieee.org/ieee/802.1Q/10323/). Bridges, VLANs, and spanning tree.
- [Cisco forwarding guide](https://www.cisco.com/c/en/us/support/docs/cloud-systems-management/application-policy-infrastructure-controller-apic/217991-troubleshoot-aci-intra-fabric-forwarding.html). Store-and-forward and cut-through timing.
- [RFC 1812](https://www.rfc-editor.org/rfc/rfc1812) and [RFC 8200](https://www.rfc-editor.org/rfc/rfc8200). IPv4 router requirements and IPv6 Hop Limit.
- [RFC 2328](https://www.rfc-editor.org/rfc/rfc2328) and [RFC 4271](https://www.rfc-editor.org/rfc/rfc4271). OSPFv2 link-state routing and BGP route exchange.
- [Linux bridge manual](https://man7.org/linux/man-pages/man8/bridge.8.html), [ip-route manual](https://man7.org/linux/man-pages/man8/ip-route.8.html), and [Linux IP sysctl documentation](https://docs.kernel.org/networking/ip-sysctl.html). Bridge FDB, route inspection, and IP forwarding.

---

**Previous:** [HTTP vs HTTPS](../protocols/http-vs-https.md) · **Next:** [How the Internet Works](how-the-internet-works.md)
