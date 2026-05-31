# What Is a Computer Network?

[Engineering Notes](../../README.md) › [Networking](../README.md) › Fundamentals

> **Definition:** A computer network is a set of devices, called *nodes*, connected by communication *links* that exchange data according to shared rules called *protocols*.

## Contents

- [Introduction](#introduction)
- [Why Do Computer Networks Exist?](#why-do-computer-networks-exist)
- [Problems Networks Solve](#problems-networks-solve)
- [The Building Blocks of a Network](#the-building-blocks-of-a-network)
- [How a Network Works](#how-a-network-works)
- [Measuring Network Performance](#measuring-network-performance)
- [Types and Classifications](#types-and-classifications)
- [Real-World Examples](#real-world-examples)
- [Exploring Your Own Network](#exploring-your-own-network)
- [Important Terminology](#important-terminology)
- [Common Misconceptions](#common-misconceptions)
- [Advantages and Limitations](#advantages-and-limitations)
- [Key Takeaways](#key-takeaways)
- [Related Concepts](#related-concepts)
- [References and Further Reading](#references-and-further-reading)

## Introduction

When you open a web page, your laptop sends a small request that crosses your home Wi-Fi, your internet service provider's equipment, several long-distance links, and finally a server's network card. The reply makes the same journey in reverse, usually in a fraction of a second. Every step of that journey happens on a computer network.

A network can be as small as a phone connected to wireless headphones, or as large as the internet: tens of thousands of independently operated networks that agree to carry each other's traffic. The same core ideas apply at every scale:

- **Nodes** produce, consume, or forward data.
- **Links** carry signals between nodes.
- **Protocols** define how data is formatted, addressed, and delivered so that devices from different manufacturers can understand each other.

This document explains those ideas from the ground up. Later documents in the [networking series](../README.md) examine each piece in detail.

## Why Do Computer Networks Exist?

Early computers were isolated. Moving data between them meant physically carrying punched cards, tapes, or disks. Expensive resources such as a powerful mainframe could only be used by people who were in the same room.

Networks exist because **information is more valuable when it can move**, and because **many machines working together can do things one machine cannot**. Practical needs drove their development:

- **Sharing scarce resources.** In the 1960s, computers were expensive. Letting remote users share one machine's processing power was a major motivation for early research networks such as the ARPANET, which connected its first nodes in 1969.
- **Communication.** Email was one of the first widely used network applications, and messaging remains one of the main uses of networks today.
- **Distributing work.** Modern applications spread work across many machines. A single search query or video stream may involve hundreds of servers that coordinate over a network.

## Problems Networks Solve

| Without a network | With a network |
| --- | --- |
| Data moves only as fast as someone can carry a storage device | Data moves in milliseconds, across a room or across the world |
| Every computer needs its own printer, storage, and software copy | Printers, storage, and services are shared |
| Each machine holds its own, possibly outdated, copy of data | A single source of truth can live on a server that everyone reaches |
| One machine is a single point of failure | Work and data can be replicated across machines and locations |
| An application can only use one machine's CPU and memory | Applications can scale out across many machines |

Networks also introduce problems of their own: data can be lost, delayed, reordered, or intercepted. Much of networking is about handling those problems, and later documents cover the protocols that do so.

## The Building Blocks of a Network

### Nodes

A **node** is any device attached to the network. Nodes fall into two broad groups:

- **End systems**, also called **hosts**, are where data starts and ends: laptops, phones, servers, smart TVs, and IoT sensors. They run the applications people use.
- **Intermediate devices** forward data between other devices without being its final destination: switches, routers, wireless access points, and firewalls.

### Links

A **link** is the physical or wireless medium that carries signals between two nodes.

| Medium | How data is carried | Typical use |
| --- | --- | --- |
| Twisted-pair copper (Ethernet cable) | Electrical signals | Connecting computers to switches in homes and offices |
| Optical fiber | Pulses of light | Long-distance links, ISP backbones, data centers |
| Coaxial cable | Electrical signals | Cable internet service |
| Radio (Wi-Fi, cellular, Bluetooth) | Electromagnetic waves | Mobile and wireless devices |

### Network interface

A **network interface** connects a node to a link. A physical interface is usually a **network interface card (NIC)**, which may be built into the motherboard or wireless chip. A laptop often has several interfaces, for example Wi-Fi, Ethernet, and Bluetooth, plus a virtual *loopback* interface that lets the machine send traffic to itself.

### Protocols

A **protocol** is a set of rules for communication: the message format, the meaning of each field, and what each side does when it sends or receives a message. Protocols are what allow a phone from one manufacturer to load a web page from a server built by another. Most internet protocols are published as open standards called **RFCs** (Requests for Comments) by the Internet Engineering Task Force (IETF).

### Addresses

To deliver data, a network needs to know where it is going. Networks use several kinds of addresses, each for a different job:

| Address | Identifies | Scope | Example |
| --- | --- | --- | --- |
| MAC address | A network interface on a local network | One local network segment | `a4:91:b1:2c:7e:10` |
| IP address | A network interface across interconnected networks | End to end, across the internet | `192.168.1.42` or `2001:db8::42` |
| Port number | An application or service on a host | One host | `443` (HTTPS) |

The [IP address document](what-is-an-ip-address.md) explains why the network needs both MAC and IP addresses.

## How a Network Works

### Layering: dividing the problem

Getting data from an application on one machine to an application on another involves many separate problems: turning bits into electrical signals, delivering a frame to the next device, finding a route across many networks, recovering lost data, and agreeing on what the bytes mean.

Networks handle this complexity with **layering**. Each layer solves one problem and offers a service to the layer above it, without needing to know how the other layers work. The internet's protocol suite is commonly described in these layers:

| Layer | Responsibility | Example protocols | Unit of data |
| --- | --- | --- | --- |
| Application | What the data means to the program | HTTP, DNS, SMTP | Message |
| Transport | Delivery between applications, optionally reliable and in order | TCP, UDP | Segment (TCP) or datagram (UDP) |
| Network (Internet) | Delivery between hosts across multiple networks | IP | Packet |
| Link | Delivery to the next device on the same local network | Ethernet, Wi-Fi (IEEE 802.11) | Frame |
| Physical | Turning bits into signals on a medium | Copper, fiber, radio specifications | Bits |

Because the layers are independent, a web browser works the same way whether the laptop is on Wi-Fi, Ethernet, or a cellular connection. Only the lower layers change.

> [!NOTE]
> The five-layer view above is a common teaching model. The formal [TCP/IP model](../protocols/tcp-ip-model.md) merges link and physical into one layer, and the seven-layer [OSI model](../architecture/osi-model.md) splits the application layer further. All three describe the same underlying idea.

### Encapsulation: wrapping data for each layer

As data moves down the layers on the sending host, each layer adds its own **header**: control information such as addresses, lengths, and sequence numbers. This is called **encapsulation**. The receiver reverses the process, with each layer reading and removing its own header. This is **decapsulation**.

```mermaid
flowchart TD
    A["Application data<br/>an HTTP request"] --> B["TCP segment<br/>TCP header + data<br/>adds source and destination ports"]
    B --> C["IP packet<br/>IP header + segment<br/>adds source and destination IP addresses"]
    C --> D["Ethernet frame<br/>Ethernet header + packet + trailer<br/>adds source and destination MAC addresses"]
    D --> E["Bits on the wire<br/>electrical, optical, or radio signals"]
```

Real sizes give a sense of the overhead. On a standard Ethernet link, a frame carries up to **1,500 bytes** of payload (the *MTU*, maximum transmission unit). A minimal IPv4 header uses 20 bytes of that, and a minimal TCP header another 20, which leaves **1,460 bytes** for application data in each packet. Larger messages are split across many packets.

### Packet switching: sharing the links

The internet is a **packet-switched** network. Data is broken into packets, and each packet carries its own destination address. Every router along the way examines the address, chooses the next hop, and forwards the packet. This approach is called **store-and-forward**: a router receives a packet, decides where it goes, and sends it on.

The alternative is **circuit switching**, used by the traditional telephone network: before a call starts, a dedicated path with fixed capacity is reserved end to end, and it stays reserved until the call ends, even during silence.

| | Circuit switching | Packet switching |
| --- | --- | --- |
| Capacity | Reserved per connection | Shared among all traffic |
| Setup before sending | Required | Not required |
| Idle periods | Reserved capacity is wasted | Others use the capacity |
| Delay | Constant once connected | Varies with congestion |
| Failure of a link | Active connections drop | Packets can be routed around it |

Computer traffic is **bursty**: a browser is silent for seconds, then downloads a few megabytes at once. Reserving capacity for each connection would waste most of it, so packet switching lets many users share the same links efficiently. This is called **statistical multiplexing**. The cost is variable delay: when many packets arrive at a router at once, they wait in a queue, and if the queue fills up, packets are dropped. Protocols such as TCP detect those losses and resend the data.

### Forwarding inside and between networks

Two kinds of intermediate devices do most of the forwarding:

- A **switch** connects devices within one local network. It reads the destination MAC address of each frame and sends the frame only out of the port where that device is connected. Switches learn which MAC address is on which port by observing the source addresses of incoming frames.
- A **router** connects *different* networks. It reads the destination IP address of each packet, looks it up in its **routing table**, and forwards the packet toward the next router or the final host.

```mermaid
flowchart LR
    subgraph LAN_A["Network A: 192.168.1.0/24"]
        L["Laptop<br/>192.168.1.42"] --- SW1["Switch"]
        P["Printer<br/>192.168.1.50"] --- SW1
    end
    subgraph LAN_B["Network B: 10.20.0.0/16"]
        SW2["Switch"] --- S["File server<br/>10.20.5.10"]
    end
    SW1 --- R["Router"]
    R --- SW2
```

In this diagram, when the laptop prints a document, the switch delivers the frames directly to the printer because both are on network A. When the laptop reaches the file server, the traffic must pass through the router, because the server is on a different network.

### The journey of a packet, step by step

Here is what happens, in outline, when the laptop above sends a packet to a server on another network:

1. **The application hands data to the operating system**, which adds transport and IP headers.
2. **The operating system decides where to send the packet next.** The destination is not on the local network, so the next hop is the **default gateway**: the router that leads out of the local network.
3. **The laptop finds the router's MAC address** using the Address Resolution Protocol (ARP) for IPv4, or Neighbor Discovery for IPv6, and wraps the packet in a frame addressed to the router.
4. **The switch delivers the frame** to the router's port.
5. **The router removes the frame**, reads the destination IP address, consults its routing table, and puts the packet in a new frame for the next link.
6. **Each router along the path repeats step 5** until the packet reaches the destination network.
7. **The destination host decapsulates the packet** layer by layer and hands the data to the right application, identified by the port number.

The [IP address document](what-is-an-ip-address.md#how-hosts-and-routers-use-ip-addresses) walks through this process in detail, including how addresses change and stay the same at each hop.

## Measuring Network Performance

Four measurements describe how a network performs:

- **Bandwidth** is the maximum rate a link can carry, measured in bits per second. A "1 Gbit/s" Ethernet link can carry at most 1,000,000,000 bits per second.
- **Throughput** is the rate actually achieved. It is always lower than bandwidth because of protocol overhead, congestion, and the slowest link on the path.
- **Latency** is how long data takes to travel from sender to receiver. It is often measured as **round-trip time (RTT)**: the time for a packet to reach the destination and for the reply to come back.
- **Packet loss** is the fraction of packets that never arrive, usually because a queue overflowed or a signal was corrupted.

Latency has four main components:

| Component | Cause | Example |
| --- | --- | --- |
| Propagation delay | The signal's travel time over distance | Light in optical fiber travels at about 200,000 km/s, roughly 5 µs per km |
| Transmission delay | Time to push all bits of a packet onto the link | A 1,500-byte packet is 12,000 bits: 120 µs at 100 Mbit/s, 12 µs at 1 Gbit/s |
| Queuing delay | Waiting behind other packets in a router's buffer | Ranges from zero on an idle link to many milliseconds under congestion |
| Processing delay | Time for a device to examine headers and choose the next hop | Typically microseconds on modern hardware |

Propagation delay sets a hard physical limit. The great-circle distance between London and New York is about 5,570 km, so even a perfectly straight fiber would need about 28 ms one way and 56 ms for a round trip. Real round-trip times are higher because cables do not follow the shortest path and packets pass through queues and routers along the way. No amount of extra bandwidth removes this delay, which is why services place servers close to their users.

## Types and Classifications

Networks can be classified along several independent dimensions.

### By geographic scope

| Type | Full name | Typical span | Example |
| --- | --- | --- | --- |
| PAN | Personal area network | A few meters | A phone connected to a smartwatch over Bluetooth |
| LAN | Local area network | A room, home, or building | Home Wi-Fi, or an office's Ethernet network |
| WLAN | Wireless LAN | Same as a LAN | A LAN built on Wi-Fi |
| MAN | Metropolitan area network | A city | A city-wide fiber network linking campuses or government buildings |
| WAN | Wide area network | Countries or continents | A company network linking offices in different countries |

The spans are approximate. The real distinction is that LANs are usually owned and operated by one organization, while WANs typically rely on links leased from carriers.

The **internet** is not a single WAN. It is a *network of networks*: tens of thousands of independently operated networks, called **autonomous systems**, that exchange traffic using shared protocols.

### By topology

**Topology** is the arrangement of nodes and links. The *physical* topology describes the cabling, while the *logical* topology describes how data actually flows.

```mermaid
flowchart LR
    subgraph Star["Star"]
        direction TB
        H(("Switch")) --- s1["Host"]
        H --- s2["Host"]
        H --- s3["Host"]
        H --- s4["Host"]
    end
    subgraph Mesh["Partial mesh"]
        direction TB
        m1["Router"] --- m2["Router"]
        m1 --- m3["Router"]
        m2 --- m3
        m2 --- m4["Router"]
        m3 --- m4
    end
```

| Topology | Structure | Strengths | Weaknesses | Where it is used |
| --- | --- | --- | --- | --- |
| Star | Every node connects to a central device | Simple, and one failed cable affects only one node | The central device is a single point of failure | Almost all modern Ethernet and Wi-Fi LANs |
| Bus | All nodes share one cable | Little cabling | One break disrupts everything, and nodes contend for the medium | Early Ethernet over coaxial cable, now legacy |
| Ring | Each node connects to two neighbors in a loop | Predictable access | A break disrupts the ring unless it is doubled | Legacy Token Ring and FDDI, some metro fiber rings |
| Mesh | Nodes have multiple paths between them | Survives link failures | More links to build and manage | Internet backbones, Wi-Fi mesh systems |
| Tree (hierarchical) | Stars connected in layers | Scales to large sites | Upper layers are critical | Enterprise campus networks |

### By architecture

- **Client-server:** dedicated servers provide a service, and clients request it. Web browsing, email, and most business applications work this way.
- **Peer-to-peer (P2P):** every node can act as both client and server. BitTorrent file sharing is a well-known example.
- Many real systems are **hybrids**. For example, a video call may use a server to help participants find each other and then send media directly between them.

### By transmission medium

- **Wired** networks (Ethernet over copper or fiber) offer higher and more consistent throughput with lower latency.
- **Wireless** networks (Wi-Fi, cellular) offer mobility but share the radio medium, which makes performance more variable.

### Virtual networks

A network can also be defined in software on top of physical infrastructure:

- A **VLAN** (virtual LAN) splits one physical switch network into several isolated logical LANs.
- A **VPN** (virtual private network) creates an encrypted tunnel across another network, such as the internet, so remote devices behave as if they were on a private network.

## Real-World Examples

### A home network

A typical home network is a small LAN connected to an internet service provider (ISP).

```mermaid
flowchart LR
    subgraph Home["Home LAN: 192.168.1.0/24"]
        L["Laptop<br/>192.168.1.42"] -. Wi-Fi .- R
        P["Phone<br/>192.168.1.43"] -. Wi-Fi .- R
        TV["Smart TV<br/>192.168.1.60"] -- Ethernet --- R
        R["Home router<br/>192.168.1.1<br/>router + switch + access point"]
    end
    R -- "public IP<br/>203.0.113.25" --- M["Modem or ONT"]
    M --- ISP["ISP network"]
    ISP --- NET(("Internet"))
    NET --- WS["Web server<br/>198.51.100.7"]
```

The "home router" is really several devices in one box:

- a **switch** that connects the wired devices,
- a **wireless access point** that connects the Wi-Fi devices,
- a **router** that forwards traffic between the home LAN and the ISP,
- a **DHCP server** that hands out addresses like `192.168.1.42` automatically,
- **NAT** (network address translation), which lets every device share the single public address the ISP assigned, and
- usually a **firewall** and a **DNS forwarder**.

The **modem** (or **ONT**, optical network terminal, for fiber service) converts between the home's Ethernet signals and the ISP's line technology. Many ISPs supply a single box that combines the modem and router.

### An office network

A company office usually has:

- **Access switches** where desks, printers, and Wi-Fi access points connect.
- **VLANs** that separate traffic, for example employee devices, guest Wi-Fi, and phones, so a guest's laptop cannot reach internal servers.
- A **firewall** that controls traffic between VLANs and the internet.
- **WAN or VPN links** connecting branch offices to headquarters or to a cloud provider.

### A data center network

Data centers connect thousands of servers. A common modern design is the **leaf-spine** architecture: every server rack has a *leaf* switch, and every leaf switch connects to every *spine* switch. Traffic between servers in different racks always crosses the same number of switches (leaf → spine → leaf), which keeps latency predictable, and adding spines adds capacity.

```mermaid
flowchart TB
    subgraph Spine["Spine layer"]
        S1["Spine 1"]
        S2["Spine 2"]
    end
    subgraph Leaf["Leaf layer: one switch per rack"]
        L1["Leaf 1"]
        L2["Leaf 2"]
        L3["Leaf 3"]
    end
    S1 --- L1
    S1 --- L2
    S1 --- L3
    S2 --- L1
    S2 --- L2
    S2 --- L3
    L1 --- A["Rack 1 servers"]
    L2 --- B["Rack 2 servers"]
    L3 --- C["Rack 3 servers"]
```

### The internet

The internet connects home, office, mobile, and data center networks into one system. ISPs, cloud providers, universities, and content networks each operate their own autonomous systems. They connect at **internet exchange points (IXPs)** and through private links, and they exchange information about which addresses they can reach using the **Border Gateway Protocol (BGP)**. No single organization controls the whole system; it works because every network follows the same protocols.

## Exploring Your Own Network

These commands show the concepts above on your own machine. The output shown is illustrative and abridged: your interface names, addresses, and timings will differ.

### See your interfaces and addresses

Linux:

```console
$ ip addr show
1: lo: <LOOPBACK,UP,LOWER_UP> mtu 65536 qdisc noqueue state UNKNOWN group default qlen 1000
    link/loopback 00:00:00:00:00:00 brd 00:00:00:00:00:00
    inet 127.0.0.1/8 scope host lo
3: wlan0: <BROADCAST,MULTICAST,UP,LOWER_UP> mtu 1500 qdisc noqueue state UP group default qlen 1000
    link/ether 3c:22:fb:91:5e:07 brd ff:ff:ff:ff:ff:ff
    inet 192.168.1.42/24 brd 192.168.1.255 scope global dynamic noprefixroute wlan0
```

This shows two interfaces: the loopback interface `lo`, and the Wi-Fi interface `wlan0` with a MAC address (`link/ether`), an IPv4 address (`inet`), and an MTU of 1,500 bytes.

Windows:

```console
PS> ipconfig

Wireless LAN adapter Wi-Fi:

   Connection-specific DNS Suffix  . : home
   IPv4 Address. . . . . . . . . . . : 192.168.1.42
   Subnet Mask . . . . . . . . . . . : 255.255.255.0
   Default Gateway . . . . . . . . . : 192.168.1.1
```

### Find your default gateway

Linux:

```console
$ ip route
default via 192.168.1.1 dev wlan0 proto dhcp src 192.168.1.42 metric 600
192.168.1.0/24 dev wlan0 proto kernel scope link src 192.168.1.42 metric 600
```

The second line says that the whole `192.168.1.0/24` network is reachable directly on `wlan0`. The first line says that everything else goes to the router at `192.168.1.1`, the default gateway. On Windows, run `route print`; on macOS, run `netstat -rn`.

### Test reachability and latency

```console
$ ping -c 4 192.168.1.1
PING 192.168.1.1 (192.168.1.1) 56(84) bytes of data.
64 bytes from 192.168.1.1: icmp_seq=1 ttl=64 time=2.41 ms
64 bytes from 192.168.1.1: icmp_seq=2 ttl=64 time=1.87 ms
64 bytes from 192.168.1.1: icmp_seq=3 ttl=64 time=1.92 ms
64 bytes from 192.168.1.1: icmp_seq=4 ttl=64 time=2.05 ms

--- 192.168.1.1 ping statistics ---
4 packets transmitted, 4 received, 0% packet loss, time 3004ms
rtt min/avg/max/mdev = 1.870/2.062/2.410/0.211 ms
```

`ping` sends ICMP *echo request* messages and measures how long each *echo reply* takes, which is the round-trip time. A few milliseconds is typical for a router on the same Wi-Fi network. On Windows, use `ping -n 4` instead of `-c 4`.

> [!NOTE]
> Some hosts and firewalls are configured not to answer `ping`. A lack of reply does not always mean the host is down.

### See the path across networks

```console
$ traceroute 198.51.100.7
traceroute to 198.51.100.7 (198.51.100.7), 30 hops max, 60 byte packets
 1  _gateway (192.168.1.1)  2.104 ms  1.987 ms  2.311 ms
 2  100.64.0.1 (100.64.0.1)  9.452 ms  9.210 ms  9.873 ms
 3  203.0.113.1 (203.0.113.1)  11.034 ms  10.887 ms  11.502 ms
 4  * * *
 5  198.51.100.7 (198.51.100.7)  18.665 ms  18.391 ms  18.902 ms
```

Each line is a **hop**: a router that forwarded the packet, except the last line, which is the destination itself. Hop 1 is the home router, and hop 2 is inside the ISP. The `* * *` on hop 4 means that router did not send the reply `traceroute` relies on, which many routers are configured not to do; it does not necessarily mean packets were lost there. On Windows, use `tracert`.

### See devices on the local network

```console
$ ip neigh
192.168.1.1 dev wlan0 lladdr a4:91:b1:2c:7e:10 REACHABLE
192.168.1.50 dev wlan0 lladdr 00:1b:a9:4f:22:c3 STALE
```

This is the neighbor (ARP) cache: the IP-to-MAC address mappings your machine has learned for devices it recently talked to on the local network. On Windows and macOS, use `arp -a`.

## Important Terminology

| Term | Meaning |
| --- | --- |
| Node | Any device attached to a network |
| Host (end system) | A node that runs applications and is the source or destination of data |
| Link | The physical or wireless medium connecting two nodes |
| Network interface (NIC) | The hardware or virtual component that connects a node to a link |
| Protocol | Rules defining message format and behavior for communication |
| Packet | A unit of data at the network layer, with an IP header |
| Frame | A unit of data at the link layer, with a header (such as Ethernet) and usually a trailer |
| Encapsulation | Wrapping data in a header for each layer as it moves down the stack |
| Switch | A device that forwards frames within a local network using MAC addresses |
| Router | A device that forwards packets between networks using IP addresses |
| Default gateway | The router a host sends traffic to when the destination is not on its local network |
| Topology | The arrangement of nodes and links |
| Bandwidth | The maximum data rate of a link |
| Throughput | The data rate actually achieved |
| Latency | The time data takes to travel between two points |
| Round-trip time (RTT) | The time for a message to reach its destination and for the reply to return |
| MTU | Maximum transmission unit: the largest payload a link-layer frame can carry |
| ISP | Internet service provider: an organization that connects customers to the internet |

## Common Misconceptions

**"The internet and the web are the same thing."**
The internet is the global network infrastructure. The World Wide Web is one application that runs on it, using HTTP. Email, video calls, online games, and DNS also use the internet without being part of the web.

**"Wi-Fi is the internet."**
Wi-Fi is a wireless LAN technology that connects your device to a local network. You can have a working Wi-Fi connection with no internet access, for example when the ISP link is down, and devices on the same Wi-Fi can still reach each other.

**"A router and a modem are the same device."**
A modem converts signals between your network and the ISP's line technology. A router forwards packets between networks. Consumer devices often combine both, which is why the terms get mixed up.

**"A network needs the internet to be useful."**
Many networks are deliberately isolated: factory control systems, some government networks, and simply a printer and a laptop on a home LAN.

**"More bandwidth always makes things faster."**
Bandwidth limits how much data can flow per second, not how quickly a single small message arrives. Loading a web page involves many small, sequential round trips, so latency often matters more than bandwidth. Doubling bandwidth does nothing to the propagation delay between London and New York.

**"Data travels as one continuous stream between two computers."**
Data is split into packets that are forwarded independently. TCP presents a continuous stream to applications, but underneath it is packets that may be delayed, lost, and resent.

## Advantages and Limitations

**Advantages:**

- Resources, data, and services can be shared instead of duplicated.
- Communication is near-instant across any distance.
- Systems can scale beyond one machine and survive the failure of individual machines.
- Open protocols let equipment and software from different vendors work together.

**Limitations:**

- **Latency is bounded by physics.** Distance always costs time.
- **Networks are unreliable by default.** Packets can be lost, duplicated, reordered, or corrupted, so higher layers must handle these cases.
- **Shared links mean variable performance.** Congestion causes queuing delay and loss.
- **Connectivity creates attack surface.** Every reachable service is a potential target, so networks need firewalls, encryption, and authentication.
- **Complexity grows with scale.** Large networks need careful design, monitoring, and operation.

## Key Takeaways

- A computer network is nodes connected by links, communicating through shared protocols.
- **Layering** splits the communication problem into independent pieces, and **encapsulation** adds a header for each layer.
- The internet uses **packet switching**: data travels in independently forwarded packets, so links are shared efficiently at the cost of variable delay.
- **Switches** forward frames within a local network using MAC addresses. **Routers** forward packets between networks using IP addresses.
- Performance is described by **bandwidth, throughput, latency, and packet loss**, and latency has a physical lower bound set by distance.
- Networks are classified by scope (PAN, LAN, MAN, WAN), topology (star, mesh, and others), and architecture (client-server, peer-to-peer).
- The internet is a **network of networks**, held together by shared protocols rather than central control.

## Related Concepts

- [What Is an IP Address?](what-is-an-ip-address.md): how hosts are identified across networks (next in this series)
- [What Is a MAC Address?](what-is-a-mac-address.md): addressing within a local network
- [What Is a Port?](what-is-a-port.md): how traffic reaches the right application
- [OSI Model](../architecture/osi-model.md) and [TCP/IP Model](../protocols/tcp-ip-model.md): the layered models in detail
- [Routers and Switches](../architecture/routers-and-switches.md): how forwarding devices work internally
- [How the Internet Works](../architecture/how-the-internet-works.md): ISPs, autonomous systems, and BGP

## References and Further Reading

- James F. Kurose and Keith W. Ross, *Computer Networking: A Top-Down Approach*, 8th edition, Pearson. Chapter 1 covers network edges and cores, packet switching, delay, and layering in depth.
- Andrew S. Tanenbaum, Nick Feamster, and David J. Wetherall, *Computer Networks*, 6th edition, Pearson. A thorough reference on network types, topologies, and every protocol layer.
- [RFC 1122: Requirements for Internet Hosts - Communication Layers](https://www.rfc-editor.org/rfc/rfc1122). The IETF's description of the internet's layered architecture as implemented by hosts.
- [RFC 1958: Architectural Principles of the Internet](https://www.rfc-editor.org/rfc/rfc1958). Why the internet is designed the way it is, including the end-to-end principle.
- [RFC 826: An Ethernet Address Resolution Protocol](https://www.rfc-editor.org/rfc/rfc826). The original specification of ARP, which maps IP addresses to MAC addresses.
- [Internet Society: A Brief History of the Internet](https://www.internetsociety.org/internet/history-internet/brief-history-internet/). A history written by several of the internet's original designers, covering the ARPANET and packet switching.
- [RFC 1180: A TCP/IP Tutorial](https://www.rfc-editor.org/rfc/rfc1180). A short, readable walkthrough of how Ethernet, ARP, and IP routing fit together on real networks. It dates from 1991, so its examples use classful addressing, but the mechanisms it describes are unchanged.

---

**Next:** [What Is an IP Address?](what-is-an-ip-address.md)
