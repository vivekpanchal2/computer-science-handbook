# What Is a MAC Address?

[Engineering Notes](../../README.md) › [Networking](../README.md) › Fundamentals

> **Definition:** A MAC (Media Access Control) address is a 48-bit link-layer identifier assigned to a network interface. Ethernet, Wi-Fi, and related IEEE 802 technologies use it to deliver frames between devices on the same local network.

## Contents

- [Introduction](#introduction)
- [Why Do MAC Addresses Exist?](#why-do-mac-addresses-exist)
- [Structure of a MAC Address](#structure-of-a-mac-address)
- [How MAC Addresses Are Used](#how-mac-addresses-are-used)
- [Types of MAC Addresses](#types-of-mac-addresses)
- [Real-World Examples](#real-world-examples)
- [Commands and Examples](#commands-and-examples)
- [Important Terminology](#important-terminology)
- [Common Misconceptions](#common-misconceptions)
- [Key Takeaways](#key-takeaways)
- [Related Concepts](#related-concepts)
- [References and Further Reading](#references-and-further-reading)

## Introduction

Every Ethernet or Wi-Fi frame starts with two MAC addresses: the **destination** and the **source**. When your laptop sends a packet to your home router, the IP header says where the packet is ultimately going, but the frame around it is addressed to the router's MAC address, because the router is the next device on the local network.

MAC addresses therefore answer a narrower question than IP addresses. An IP address answers "which interface, anywhere on the internet?". A MAC address answers "which interface, on *this* local network?". Both are needed, and the [IP address document](what-is-an-ip-address.md#why-do-ip-addresses-exist) explains why one could not replace the other.

## Why Do MAC Addresses Exist?

The original Ethernet was a single shared cable. Every frame transmitted on it reached every connected station, so each station needed a way to recognize the frames meant for it and ignore the rest. A unique hardware address, burned into each interface at the factory, solved that problem without any configuration.

That design still matters today, for three reasons:

- **Local delivery needs no configuration.** A brand-new device can send and receive frames before it has an IP address. This is how a device asks for an address with [DHCP](../addressing/dhcp.md) in the first place.
- **The link layer is independent of the network layer.** Ethernet carries IPv4, IPv6, ARP, and other protocols. Each needs to reach a device on the local network, and MAC addresses provide that service to all of them.
- **Switches need a stable key.** A switch forwards frames by looking up the destination MAC address in a table, which is far simpler and faster than understanding every protocol a frame might carry.

## Structure of a MAC Address

A MAC address is **48 bits** (6 bytes) long, which allows 2^48, about 281 trillion, addresses. The IEEE calls this format **EUI-48**.

### Notation

The same address is written differently by different systems:

| Format | Example | Common in |
| --- | --- | --- |
| Colon-separated | `3c:22:fb:91:5e:07` | Linux, macOS, most documentation |
| Hyphen-separated | `3C-22-FB-91-5E-07` | Windows, IEEE documents |
| Dot-separated groups of four | `3c22.fb91.5e07` | Cisco network equipment |

### Manufacturer and device parts

A globally unique MAC address has two halves:

```text
3c : 22 : fb  :  91 : 5e : 07
└─── OUI ───┘    └─ device ──┘
 assigned by      assigned by the
 the IEEE         manufacturer
```

- The first 24 bits are the **OUI** (Organizationally Unique Identifier). The IEEE Registration Authority assigns OUIs to manufacturers, and publishes the list, so you can look up who made an interface.
- The last 24 bits are assigned by the manufacturer, which must make each one unique within its OUI.

### The two flag bits

The two lowest bits of the **first byte** have special meaning:

| Bit | Value 0 | Value 1 |
| --- | --- | --- |
| Bit 0, the I/G (individual/group) bit | Unicast: one interface | Multicast: a group of interfaces |
| Bit 1, the U/L (universal/local) bit | Universally administered: assigned through the IEEE | Locally administered: set by software or an administrator |

For `3c:22:fb:91:5e:07`, the first byte `3c` is `00111100` in binary. Both low bits are `0`, so it is a universally administered unicast address.

> [!TIP]
> A quick way to spot a locally administered unicast address, such as a randomized Wi-Fi address or a virtual machine's address, is the **second hex digit**: `2`, `6`, `a`, or `e`. For example, `da:4f:...` and `02:42:...` are both locally administered.

### Special addresses

| Address | Meaning |
| --- | --- |
| `ff:ff:ff:ff:ff:ff` | Broadcast: every interface on the local network |
| `01:00:5e:xx:xx:xx` | IPv4 multicast; the low 23 bits come from the multicast IP address |
| `33:33:xx:xx:xx:xx` | IPv6 multicast; the low 32 bits come from the multicast IP address |
| `00:00:5e:00:53:00` to `00:00:5e:00:53:ff` | Reserved for documentation ([RFC 9542](https://www.rfc-editor.org/rfc/rfc9542)) |

## How MAC Addresses Are Used

### Inside an Ethernet frame

An Ethernet frame puts the destination address first:

| Field | Size | Purpose |
| --- | --- | --- |
| Destination MAC | 6 bytes | Who the frame is for |
| Source MAC | 6 bytes | Who sent it |
| EtherType | 2 bytes | What the payload is: `0x0800` IPv4, `0x86DD` IPv6, `0x0806` ARP |
| Payload | 46 to 1,500 bytes | Usually an IP packet |
| Frame check sequence (FCS) | 4 bytes | A CRC-32 checksum that detects corrupted frames |

On the wire, the frame is preceded by a 7-byte preamble and a 1-byte start frame delimiter, which let the receiver synchronize with the signal. The minimum frame size is 64 bytes including the FCS, so short payloads are padded.

Putting the destination first is deliberate: a switch can start deciding where to send a frame as soon as the first 6 bytes arrive.

### How a network card filters frames

A network interface card receives every frame that reaches it, but passes a frame up to the operating system only if the destination is:

- its own MAC address,
- the broadcast address, or
- a multicast address it has been told to listen to.

Everything else is dropped in hardware. Packet-capture tools can switch the card into **promiscuous mode**, which disables this filter.

### How a switch learns where devices are

A switch keeps a **MAC address table** (also called a CAM table) that maps MAC addresses to switch ports. It builds the table automatically:

1. **Learn:** when a frame arrives, the switch records its *source* MAC address against the port it arrived on.
2. **Forward:** if the *destination* MAC address is in the table, the switch sends the frame out of that one port only.
3. **Flood:** if the destination is unknown, or is a broadcast, the switch sends the frame out of every port except the one it arrived on.
4. **Age out:** entries that are not refreshed are removed after a timeout, so the table follows devices that move. IEEE 802.1D recommends a default of 300 seconds.

```mermaid
sequenceDiagram
    participant A as Laptop A<br/>port 1
    participant SW as Switch
    participant B as Printer B<br/>port 2
    participant C as PC C<br/>port 3

    A->>SW: Frame from A to B
    Note over SW: Learn: A is on port 1<br/>B is unknown, so flood
    SW->>B: Copy of frame
    SW->>C: Copy of frame, C ignores it
    B->>SW: Reply from B to A
    Note over SW: Learn: B is on port 2<br/>A is known, port 1
    SW->>A: Frame delivered to port 1 only
```

After this exchange, traffic between A and B goes only to their two ports. C no longer sees it.

### ARP: finding the MAC address for an IP address

A host knows the IP address it wants to reach, but to build a frame it needs a MAC address. For IPv4, the **Address Resolution Protocol** ([RFC 826](https://www.rfc-editor.org/rfc/rfc826)) provides the mapping:

```mermaid
sequenceDiagram
    participant L as Laptop<br/>192.168.1.42<br/>3c:22:fb:91:5e:07
    participant ALL as Every device on the LAN
    participant R as Router<br/>192.168.1.1<br/>a4:91:b1:2c:7e:10

    L->>ALL: ARP request to ff:ff:ff:ff:ff:ff<br/>Who has 192.168.1.1? Tell 192.168.1.42
    Note over ALL: Every host receives the broadcast<br/>only 192.168.1.1 answers
    R->>L: ARP reply, unicast<br/>192.168.1.1 is at a4:91:b1:2c:7e:10
    Note over L: Cache the mapping<br/>and send the waiting packet
```

The answer is stored in the **ARP cache** for a while, typically seconds to minutes depending on the operating system, so the broadcast is not repeated for every packet.

IPv6 does not use ARP. It uses **Neighbor Discovery** ([RFC 4861](https://www.rfc-editor.org/rfc/rfc4861)), which does the same job with ICMPv6 messages sent to a multicast address rather than a broadcast, so far fewer devices are disturbed.

### MAC addresses do not leave the local network

A MAC address is only meaningful on one link. When a router forwards a packet, it removes the incoming frame and builds a new one with its own MAC address as the source and the next hop's as the destination. The IP addresses stay the same, but the MAC addresses change at every hop. The [IP address document](what-is-an-ip-address.md#step-3-ip-addresses-travel-end-to-end-mac-addresses-change-at-every-hop) shows this hop by hop.

This is why a website can never see your device's MAC address: by the time your packet leaves your home network, the original frame no longer exists.

## Types of MAC Addresses

### By recipient

- **Unicast:** one interface. The I/G bit is `0`.
- **Multicast:** every interface that has joined a group. The I/G bit is `1`.
- **Broadcast:** every interface on the network: `ff:ff:ff:ff:ff:ff`.

### By administration

- **Universally administered (burned-in):** assigned by the manufacturer from its IEEE OUI and stored in the hardware.
- **Locally administered:** set by software. This includes randomized privacy addresses and addresses for virtual machines and containers. The U/L bit is `1`.

### Randomized (private) addresses

Because a fixed MAC address is broadcast in every Wi-Fi frame, it can be used to track a device as it moves between networks. Modern operating systems therefore use **randomized, locally administered** addresses on Wi-Fi.

> [!NOTE]
> **Implementation-specific:** Apple calls this a *private Wi-Fi address*, and Android and Windows offer similar features. Typically a device uses a different random address for each network it joins, and some systems also rotate the address over time. Defaults and settings differ between operating systems and versions.

### Virtual interfaces

Virtual machines, containers, and virtual network interfaces need MAC addresses too:

- Hypervisors usually assign addresses from their vendor's OUI. VirtualBox, for example, uses addresses starting with `08:00:27`.
- Docker's default bridge network assigns container addresses starting with `02:42`, which are locally administered.

## Real-World Examples

### DHCP reservations

A home router can be told to always give a printer the same IP address. The reservation is keyed on the printer's MAC address, because that is what the device presents when it asks for an address. If a phone uses a randomized MAC address that changes, a reservation for it stops working, which is one of the side effects of MAC randomization.

### Wi-Fi MAC filtering

Some routers can allow only listed MAC addresses to join the network. This is weak protection: MAC addresses are sent unencrypted in every frame, so anyone nearby can capture an allowed address and copy it onto their own device. Use WPA2 or WPA3 with a strong password instead.

### Identifying unknown devices

If an unfamiliar device appears in your router's client list, looking up the first three bytes in the [IEEE OUI registry](https://regauth.standards.ieee.org/standards-ra-web/pub/view.html#registries) often reveals the manufacturer. That narrows the search to, for example, "a smart TV from this vendor". Randomized addresses have no meaningful OUI, so this lookup fails for them.

## Commands and Examples

The output below is illustrative and abridged.

### Show your MAC address

Linux:

```console
$ ip link show wlan0
3: wlan0: <BROADCAST,MULTICAST,UP,LOWER_UP> mtu 1500 qdisc noqueue state UP mode DORMANT group default qlen 1000
    link/ether 3c:22:fb:91:5e:07 brd ff:ff:ff:ff:ff:ff
```

`link/ether` is the interface's MAC address, and `brd` is the broadcast address.

Windows:

```console
PS> Get-NetAdapter -Name Wi-Fi | Select-Object Name, MacAddress

Name  MacAddress
----  ----------
Wi-Fi 3C-22-FB-91-5E-07
```

macOS:

```console
$ ifconfig en0 ether
en0: flags=8863<UP,BROADCAST,SMART,RUNNING,SIMPLEX,MULTICAST> mtu 1500
    ether 3c:22:fb:91:5e:07
```

### Show the ARP cache

Windows:

```console
PS> arp -a

Interface: 192.168.1.42 --- 0xc
  Internet Address      Physical Address      Type
  192.168.1.1           a4-91-b1-2c-7e-10     dynamic
  192.168.1.50          00-1b-a9-4f-22-c3     dynamic
  192.168.1.255         ff-ff-ff-ff-ff-ff     static
```

On Linux, use `ip neigh`, as shown in [What Is a Computer Network?](what-is-a-computer-network.md#see-devices-on-the-local-network).

### Watch ARP on the wire

`tcpdump` with `-e` prints the MAC addresses of each frame:

```console
$ sudo tcpdump -i wlan0 -e -n arp
14:02:11.483920 3c:22:fb:91:5e:07 > ff:ff:ff:ff:ff:ff, ethertype ARP (0x0806), length 42: Request who-has 192.168.1.1 tell 192.168.1.42, length 28
14:02:11.486102 a4:91:b1:2c:7e:10 > 3c:22:fb:91:5e:07, ethertype ARP (0x0806), length 60: Reply 192.168.1.1 is-at a4:91:b1:2c:7e:10, length 46
```

The request goes to the broadcast address, and the reply comes back to the laptop alone. The reply is 60 bytes because the router padded it to the minimum Ethernet frame size; the request was captured before padding, as it left the laptop.

### Change a MAC address (Linux)

```bash
sudo ip link set dev wlan0 down
sudo ip link set dev wlan0 address 02:00:5e:10:00:01
sudo ip link set dev wlan0 up
```

The new address begins with `02`, so it is correctly marked as locally administered. The change lasts until reboot. Network managers may also apply their own randomization settings, so check `ip link show` afterwards.

## Important Terminology

| Term | Meaning |
| --- | --- |
| MAC address | A 48-bit link-layer address identifying a network interface on a local network |
| EUI-48 | The IEEE name for the 48-bit MAC address format |
| OUI | Organizationally Unique Identifier: the 24-bit prefix the IEEE assigns to a manufacturer |
| Frame | The link-layer unit of data, addressed with MAC addresses |
| EtherType | The frame field that identifies the payload protocol |
| Broadcast address | `ff:ff:ff:ff:ff:ff`, delivered to every interface on the network |
| MAC address table | A switch's mapping of MAC addresses to ports |
| Flooding | Sending a frame out of all ports except the one it arrived on |
| ARP | Address Resolution Protocol: maps IPv4 addresses to MAC addresses |
| Neighbor Discovery | The IPv6 replacement for ARP, built on ICMPv6 |
| Promiscuous mode | A NIC setting that passes all frames to the OS, used for packet capture |
| Locally administered address | A MAC address set by software, with the U/L bit set to `1` |

## Common Misconceptions

**"A MAC address is permanent and globally unique."**
The burned-in address is meant to be unique, but the address an interface actually uses can be changed in software, randomized by the OS, or duplicated by a manufacturing error. Treat it as unique on one local network, not as a permanent identity.

**"Websites can see my MAC address."**
MAC addresses never leave the local network. Each router replaces the frame, so remote servers only see IP addresses.

**"MAC filtering makes Wi-Fi secure."**
MAC addresses are visible to anyone nearby and are easy to copy. Encryption and authentication protect a network; MAC filtering does not.

**"Switches send every frame to every port."**
That describes a *hub*. A switch learns where each address is and floods only broadcasts and frames for unknown destinations.

**"Every IPv6 address contains the device's MAC address."**
Some IPv6 interface identifiers were derived from the MAC address, but most modern systems use random or hashed identifiers for privacy, as explained in the [IP address document](what-is-an-ip-address.md#show-your-addresses).

## Key Takeaways

- A MAC address is a 48-bit identifier for delivering frames **within one local network**.
- The first 24 bits identify the manufacturer (the OUI). Two bits in the first byte mark multicast and locally administered addresses.
- Switches learn MAC addresses from incoming frames and forward each frame only where it needs to go.
- **ARP** (IPv4) and **Neighbor Discovery** (IPv6) translate IP addresses into MAC addresses.
- MAC addresses are rewritten at every router hop and never reach remote servers.
- Modern devices often use **randomized** MAC addresses on Wi-Fi for privacy.

## Related Concepts

- [What Is an IP Address?](what-is-an-ip-address.md): the end-to-end address that MAC addresses complement (previous in this series)
- [What Is a Port?](what-is-a-port.md): addressing applications on a host (next in this series)
- [Routers and Switches](../architecture/routers-and-switches.md): how forwarding devices use MAC and IP addresses
- [DHCP](../addressing/dhcp.md): how a device uses its MAC address to obtain an IP address
- [OSI Model](../architecture/osi-model.md): where the data link layer fits

## References and Further Reading

- [RFC 826: An Ethernet Address Resolution Protocol](https://www.rfc-editor.org/rfc/rfc826). The ARP specification.
- [RFC 4861: Neighbor Discovery for IP version 6](https://www.rfc-editor.org/rfc/rfc4861). The IPv6 equivalent of ARP.
- [RFC 9542: IANA Considerations and IETF Protocol and Documentation Usage for IEEE 802 Parameters](https://www.rfc-editor.org/rfc/rfc9542). MAC address structure as used by IETF protocols, including the documentation range.
- [IEEE Registration Authority](https://standards.ieee.org/products-programs/regauth/). How OUIs are assigned, with a link to the public registry.
- [Android: MAC randomization behavior](https://source.android.com/docs/core/connect/wifi-mac-randomization-behavior). How one major OS implements randomized Wi-Fi addresses.
- James F. Kurose and Keith W. Ross, *Computer Networking: A Top-Down Approach*, 8th edition, Pearson. Chapter 6 covers link-layer addressing, ARP, Ethernet, and switches.

---

**Previous:** [What Is an IP Address?](what-is-an-ip-address.md) · **Next:** [What Is a Port?](what-is-a-port.md)
