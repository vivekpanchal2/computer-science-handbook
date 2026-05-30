# OSI Model

[Engineering Notes](../../README.md) › [Networking](../README.md) › Architecture

> **Definition:** The OSI (Open Systems Interconnection) reference model is a conceptual framework, standardized by ISO as ISO/IEC 7498-1, that divides network communication into seven layers. Each layer provides services to the layer above it and relies on the layer below.

## Contents

- [Introduction](#introduction)
- [Why Does the OSI Model Exist?](#why-does-the-osi-model-exist)
- [The Seven Layers](#the-seven-layers)
- [How Data Moves Through the Layers](#how-data-moves-through-the-layers)
- [OSI Compared with TCP/IP](#osi-compared-with-tcpip)
- [Using the OSI Model in Practice](#using-the-osi-model-in-practice)
- [Important Terminology](#important-terminology)
- [Common Misconceptions](#common-misconceptions)
- [Advantages and Limitations](#advantages-and-limitations)
- [Key Takeaways](#key-takeaways)
- [Related Concepts](#related-concepts)
- [References and Further Reading](#references-and-further-reading)

## Introduction

Engineers constantly describe things by layer: a "Layer 2 switch", a "Layer 7 load balancer", "a Layer 3 problem". Those numbers come from the OSI model.

The OSI model is a **reference model**: a shared vocabulary for describing what a network has to do, split into seven well-defined responsibilities. The internet does not run OSI protocols; it runs the TCP/IP suite, described in the [TCP/IP model](../protocols/tcp-ip-model.md). But the OSI model remains the standard way to reason about and discuss networks.

## Why Does the OSI Model Exist?

In the 1970s, computer networks were proprietary. IBM's SNA and Digital Equipment Corporation's DECnet worked well within one vendor's equipment but could not talk to each other. Organizations that bought from several vendors could not connect their systems.

The International Organization for Standardization (ISO) started the OSI project to define an open, vendor-neutral architecture. The reference model was published in 1984, and the current edition is ISO/IEC 7498-1:1994, also published by the ITU as Recommendation X.200.

The plan was to build a complete OSI protocol suite on top of the model. In practice, TCP/IP was already working, freely available, and spreading with the ARPANET and Unix, so the OSI protocols saw little use. The **model**, however, was so useful for teaching and discussion that it outlived the protocols it was designed for.

The core idea is **separation of concerns**:

- Each layer has one job and a defined interface to the layers next to it.
- A layer can be changed without affecting the others. Replacing copper with fiber changes Layer 1 only.
- Each layer on one host conceptually talks to the **same layer** on the other host, using its own header.

## The Seven Layers

Layers are numbered from the bottom (closest to the hardware) to the top (closest to the user).

| # | Layer | Responsibility | Data unit | Examples |
| --- | --- | --- | --- | --- |
| 7 | Application | Network services used directly by applications | Data | HTTP, DNS, SMTP, SSH |
| 6 | Presentation | Data representation: encoding, serialization, compression, encryption | Data | Character encodings, TLS (by some descriptions) |
| 5 | Session | Opening, managing, and closing dialogues between applications | Data | RPC session handling, NetBIOS sessions |
| 4 | Transport | End-to-end delivery between applications, optionally reliable | Segment (TCP), datagram (UDP) | TCP, UDP |
| 3 | Network | Logical addressing and routing across networks | Packet | IPv4, IPv6, ICMP |
| 2 | Data link | Delivery between neighbors on one link, framing, error detection | Frame | Ethernet, Wi-Fi (802.11), PPP |
| 1 | Physical | Transmitting raw bits as signals over a medium | Bit | Cables, connectors, fiber, radio |

A common way to remember the order from Layer 1 upward is "**P**lease **D**o **N**ot **T**hrow **S**ausage **P**izza **A**way": Physical, Data link, Network, Transport, Session, Presentation, Application.

### Layer 1: Physical

The physical layer turns bits into signals and back: voltage levels on copper, pulses of light in fiber, or modulated radio waves. It defines cables, connectors, pin layouts, and signaling rates. It knows nothing about addresses or meaning; it only moves bits.

*Example problems:* a damaged cable, a dirty fiber connector, weak Wi-Fi signal.

### Layer 2: Data link

The data link layer delivers **frames** between devices on the same local link. It adds [MAC addresses](../fundamentals/what-is-a-mac-address.md), detects corrupted frames with a checksum, and controls access to a shared medium. IEEE standards split it into two sublayers: Logical Link Control (LLC) and Media Access Control (MAC).

*Devices:* switches, bridges, wireless access points.

### Layer 3: Network

The network layer delivers **packets** between hosts on different networks. It provides logical, hierarchical [IP addresses](../fundamentals/what-is-an-ip-address.md) and **routing**: choosing a path across many interconnected networks.

*Devices:* routers, and Layer 3 switches.

### Layer 4: Transport

The transport layer delivers data between **applications**, identified by [ports](../fundamentals/what-is-a-port.md). Depending on the protocol, it can add reliability, ordering, flow control, and congestion control (TCP), or provide minimal, fast delivery (UDP). See [TCP vs UDP](../protocols/tcp-vs-udp.md).

### Layer 5: Session

The session layer manages **dialogues**: establishing, maintaining, synchronizing, and ending conversations between applications. It can define checkpoints so that a long transfer resumes from the last checkpoint instead of restarting.

### Layer 6: Presentation

The presentation layer ensures both sides interpret data the same way: character encoding, data serialization, compression, and encryption.

### Layer 7: Application

The application layer provides network services to software: web browsing ([HTTP](../protocols/http-vs-https.md)), name resolution ([DNS](../protocols/dns.md)), email (SMTP, IMAP), and remote login (SSH). It is not the application itself, but the protocols an application uses to communicate.

> [!NOTE]
> In the TCP/IP world, Layers 5 and 6 rarely exist as separate protocols. Their functions are usually implemented inside the application or its libraries. For example, TLS provides encryption (a presentation function) and session resumption (a session function), and HTTP handles content encoding itself.

## How Data Moves Through the Layers

On the sending host, data passes **down** the layers. Each layer adds its header (and Layer 2 also adds a trailer); this is **encapsulation**. On the receiving host, data passes **up**, and each layer removes its own header.

Intermediate devices only process the layers they need. A switch works up to Layer 2; a router works up to Layer 3.

```mermaid
flowchart LR
    subgraph HA["Host A"]
        direction TB
        A7["7 Application"] --> A4["4 Transport"]
        A4 --> A3["3 Network"]
        A3 --> A2["2 Data link"]
        A2 --> A1["1 Physical"]
    end
    subgraph SW["Switch"]
        direction TB
        S1["1 Physical"] --> S2["2 Data link"]
        S2 --> S1b["1 Physical"]
    end
    subgraph RT["Router"]
        direction TB
        R1["1 Physical"] --> R2["2 Data link"]
        R2 --> R3["3 Network"]
        R3 --> R2b["2 Data link"]
        R2b --> R1b["1 Physical"]
    end
    subgraph HB["Host B"]
        direction TB
        B1["1 Physical"] --> B2["2 Data link"]
        B2 --> B3["3 Network"]
        B3 --> B4["4 Transport"]
        B4 --> B7["7 Application"]
    end
    A1 --> S1
    S1b --> R1
    R1b --> B1
```

Layers 5 and 6 are omitted from the hosts in the diagram for space; as noted above, they are usually part of the application in practice.

Reading the diagram:

1. Host A's application data is wrapped in a transport header, then a network header, then a frame.
2. The **switch** reads only the frame's MAC addresses and forwards it. The packet inside is untouched.
3. The **router** removes the frame, reads the destination IP address, chooses the next hop, and builds a **new** frame for the next link.
4. Host B unwraps each layer and delivers the data to the right application.

Each layer's header is read only by the **same layer** on the other side. The transport header that Host A adds is read by Host B's transport layer, and routers in between do not need to understand it. This is called **peer-to-peer communication between layers**.

## OSI Compared with TCP/IP

| OSI layer | TCP/IP layer | Example protocols |
| --- | --- | --- |
| 7 Application | Application | HTTP, DNS, SMTP, SSH, TLS |
| 6 Presentation | Application | |
| 5 Session | Application | |
| 4 Transport | Transport | TCP, UDP, QUIC |
| 3 Network | Internet | IP, ICMP |
| 2 Data link | Link | Ethernet, Wi-Fi |
| 1 Physical | Link | |

| | OSI model | TCP/IP model |
| --- | --- | --- |
| Number of layers | 7 | 4 |
| Origin | ISO standards process | ARPANET research and IETF practice |
| Developed | Model first, then protocols | Protocols first, then a model describing them |
| Used for | Vocabulary, teaching, troubleshooting | Running the actual internet |

The [TCP/IP model](../protocols/tcp-ip-model.md) document covers the internet's architecture in detail.

## Using the OSI Model in Practice

### Troubleshooting from the bottom up

The layers give a natural order for troubleshooting: a higher layer cannot work if a lower one is broken.

| Layer | Question | How to check |
| --- | --- | --- |
| 1 Physical | Is there a link? | Link lights, Wi-Fi signal, `ip link` shows `state UP` |
| 2 Data link | Can I reach my neighbors? | `ip neigh` has an entry for the gateway |
| 3 Network | Can I reach the destination's IP address? | `ping 192.168.1.1`, then `ping` a remote IP, `traceroute` |
| 4 Transport | Is the port reachable? | `nc -zv host 443` or `Test-NetConnection host -Port 443` |
| 7 Application | Does the service respond correctly? | `curl -v https://example.com`, DNS lookups with `dig` |

For example, if `ping 8.8.8.8` works but `curl https://example.com` fails with "could not resolve host", Layers 1 to 4 are fine and the problem is name resolution at Layer 7.

### Describing equipment and attacks

The layer numbers are a precise shorthand:

- A **Layer 2 switch** forwards by MAC address. A **Layer 3 switch** can also route by IP address. See [Routers and Switches](routers-and-switches.md).
- A **Layer 4 load balancer** distributes connections based on IP addresses and ports without reading the content. A **Layer 7 load balancer** reads HTTP requests and can route by URL path, host name, or headers.
- A **Layer 3/4 DDoS attack** floods a network with packets or connection attempts. A **Layer 7 DDoS attack** sends valid-looking HTTP requests that are expensive for the server to answer.
- A **packet-filtering firewall** decides using Layer 3 and 4 information. A **web application firewall** inspects Layer 7 content.

## Important Terminology

| Term | Meaning |
| --- | --- |
| Reference model | An abstract description of functions, not an implementation |
| Layer | A group of related functions with a defined interface to the layers above and below |
| PDU | Protocol data unit: the unit of data at a layer, such as a frame, packet, or segment |
| Encapsulation | Adding a layer's header (and trailer) around the data from the layer above |
| Decapsulation | Removing a layer's header on the receiving side |
| Peer layers | The same layer on two communicating devices, which exchange information through their headers |
| Service interface | How a layer offers its functions to the layer above |

## Common Misconceptions

**"The internet runs on the OSI model."**
The internet runs on the TCP/IP protocol suite. OSI is a reference model used to describe and teach networking. The OSI protocols themselves were rarely deployed.

**"Every protocol fits neatly into exactly one layer."**
Many do not. ARP connects Layers 2 and 3. TLS sits between TCP and the application and performs presentation and session functions. QUIC combines transport, encryption, and parts of session management. The model is a guide, not a strict classification.

**"Layers 5 and 6 are separate pieces of software on my computer."**
In TCP/IP systems, their functions are usually built into applications and libraries rather than separate protocol layers.

**"Each layer must be processed by every device on the path."**
Intermediate devices only process the layers they need: switches up to Layer 2, routers up to Layer 3. Only the endpoints process all the layers.

## Advantages and Limitations

**Advantages:**

- Provides a common vocabulary across vendors and teams.
- Breaks a complex system into parts that can be learned, built, and debugged separately.
- Gives a systematic order for troubleshooting.

**Limitations:**

- Real protocols, especially in the TCP/IP suite, do not map cleanly onto seven layers.
- The session and presentation layers are rarely distinct in practice.
- Strict layering can hide useful information. Real systems sometimes deliberately cross layers for performance, as [RFC 3439](https://www.rfc-editor.org/rfc/rfc3439) discusses under the heading "layering considered harmful".

## Key Takeaways

- The OSI model divides networking into **seven layers**: Physical, Data link, Network, Transport, Session, Presentation, and Application.
- It is a **reference model** for describing networks. The internet itself runs on the TCP/IP suite.
- Data is **encapsulated** going down the stack and **decapsulated** going up, with each layer talking to its peer.
- Switches operate at **Layer 2**, routers at **Layer 3**, and endpoints use all the layers.
- The layer numbers are everyday shorthand for equipment, attacks, and troubleshooting.

## Related Concepts

- [What Is a Port?](../fundamentals/what-is-a-port.md): addressing at the transport layer (previous in this series)
- [TCP/IP Model](../protocols/tcp-ip-model.md): the four-layer architecture the internet actually uses (next in this series)
- [What Is a Computer Network?](../fundamentals/what-is-a-computer-network.md#layering-dividing-the-problem): layering and encapsulation from first principles
- [Routers and Switches](routers-and-switches.md): Layer 2 and Layer 3 devices in depth

## References and Further Reading

- [ITU-T Recommendation X.200: Open Systems Interconnection, Basic Reference Model](https://www.itu.int/rec/T-REC-X.200-199407-I/en). The model's text, technically aligned with ISO/IEC 7498-1, and freely available from the ITU.
- [ISO/IEC 7498-1:1994](https://www.iso.org/standard/20269.html). The ISO standard defining the reference model.
- [RFC 3439: Some Internet Architectural Guidelines and Philosophy](https://www.rfc-editor.org/rfc/rfc3439). Includes the IETF's perspective on the costs of strict layering.
- [RFC 1122: Requirements for Internet Hosts - Communication Layers](https://www.rfc-editor.org/rfc/rfc1122). The layering the internet actually uses, for comparison.
- Andrew S. Tanenbaum, Nick Feamster, and David J. Wetherall, *Computer Networks*, 6th edition, Pearson. Chapter 1 compares the OSI and TCP/IP reference models and discusses why OSI's protocols did not succeed.

---

**Previous:** [What Is a Port?](../fundamentals/what-is-a-port.md) · **Next:** [TCP/IP Model](../protocols/tcp-ip-model.md)
