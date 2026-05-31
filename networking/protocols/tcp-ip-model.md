# TCP/IP Model

[Engineering Notes](../../README.md) › [Networking](../README.md) › Protocols

> **Definition:** The TCP/IP model, also called the Internet protocol suite, is the layered architecture the internet actually uses. Named after its two central protocols, the Transmission Control Protocol (TCP) and the Internet Protocol (IP), it organizes communication into four layers: link, internet, transport, and application.

## Contents

- [Introduction](#introduction)
- [Why Does the TCP/IP Model Exist?](#why-does-the-tcpip-model-exist)
- [Design Principles](#design-principles)
- [The Four Layers](#the-four-layers)
- [Following a Request Through the Stack](#following-a-request-through-the-stack)
- [TCP/IP Compared with OSI](#tcpip-compared-with-osi)
- [Seeing the Layers Yourself](#seeing-the-layers-yourself)
- [Important Terminology](#important-terminology)
- [Common Misconceptions](#common-misconceptions)
- [Advantages and Limitations](#advantages-and-limitations)
- [Key Takeaways](#key-takeaways)
- [Related Concepts](#related-concepts)
- [References and Further Reading](#references-and-further-reading)

## Introduction

The [OSI model](../architecture/osi-model.md) is the vocabulary engineers use to talk about networks. The TCP/IP model describes how the internet is actually built. It is less tidy than OSI, but it has a decisive advantage: its protocols were implemented, deployed, and proven before the model was written down.

"TCP/IP" refers to the whole family of protocols, not just TCP and IP. UDP, ICMP, DNS, HTTP, and hundreds of others are part of the suite.

## Why Does the TCP/IP Model Exist?

In the early 1970s, several packet-switched networks existed side by side: the ARPANET, packet radio networks, and satellite networks. Each worked differently. The problem was **internetworking**: connecting networks with different technologies into one system, without requiring any of them to change.

Vint Cerf and Bob Kahn proposed a solution in their 1974 paper *A Protocol for Packet Network Intercommunication*. Its key ideas still define the internet:

- **Gateways** (today called routers) connect networks and forward packets between them.
- A **common internetwork protocol** with its own addressing runs on top of every network, hiding their differences.
- **Reliability is handled by the end hosts**, not by the networks in between.

The original single protocol was later split into **IP**, which moves packets between networks, and **TCP**, which provides reliable streams on top of IP. On 1 January 1983, the ARPANET switched to TCP/IP, a date often given as the birth of the internet.

## Design Principles

Four principles explain why TCP/IP looks the way it does.

### Best-effort delivery

IP promises only to *try* to deliver each packet. Packets can be lost, duplicated, delayed, or reordered, and IP does not report it. This keeps routers simple and fast, and lets IP run over almost any network technology.

### The end-to-end principle

Functions such as reliability and security can only be implemented correctly by the communicating endpoints, so they belong in the endpoints rather than in the network ([Saltzer, Reed, and Clark, 1984](https://web.mit.edu/Saltzer/www/publications/endtoend/endtoend.pdf)). TCP's reliability lives in the hosts; routers only forward packets.

### The narrow waist

Many applications sit above IP, and many link technologies sit below it, but there is essentially **one** internetwork protocol in the middle. This "hourglass" shape means a new application works over every network, and a new network technology can carry every application, as long as both speak IP.

```mermaid
flowchart TD
    subgraph Apps["Application layer: many protocols"]
        direction LR
        H["HTTP"]
        D["DNS"]
        S["SMTP"]
        SSH["SSH"]
        Q["HTTP/3"]
    end
    subgraph Trans["Transport layer: a few protocols"]
        direction LR
        T["TCP"]
        U["UDP"]
        QU["QUIC"]
    end
    IP["Internet layer: IP, the narrow waist"]
    subgraph Links["Link layer: many technologies"]
        direction LR
        E["Ethernet"]
        W["Wi-Fi"]
        C["Cellular"]
        F["Fiber"]
    end
    H --> T
    D --> U
    S --> T
    SSH --> T
    Q --> QU
    QU --> U
    T --> IP
    U --> IP
    IP --> E
    IP --> W
    IP --> C
    IP --> F
```

### Layering

Like OSI, TCP/IP divides the work into layers that each serve the layer above. Unlike OSI, its layers were drawn around working protocols rather than designed in advance.

## The Four Layers

[RFC 1122](https://www.rfc-editor.org/rfc/rfc1122) describes the internet's architecture in four layers:

| Layer | Responsibility | Addressing | Data unit | Key protocols |
| --- | --- | --- | --- | --- |
| Application | Application-specific communication | Names and URLs, such as `example.com` | Message | HTTP, DNS, TLS, SMTP, SSH |
| Transport | Delivery between applications | [Ports](../fundamentals/what-is-a-port.md) | Segment (TCP), datagram (UDP) | TCP, UDP, QUIC |
| Internet | Delivery between hosts across networks | [IP addresses](../fundamentals/what-is-an-ip-address.md) | Packet | IPv4, IPv6, ICMP |
| Link | Delivery to the next device on one network | [MAC addresses](../fundamentals/what-is-a-mac-address.md) | Frame | Ethernet, Wi-Fi, ARP |

### Link layer

The link layer moves frames across a single network: an Ethernet segment, a Wi-Fi network, or a cellular link. TCP/IP deliberately says little about it. Any technology that can carry IP packets will do, which is how IP came to run over everything from dial-up modems to 400 Gbit/s fiber.

ARP, which maps IPv4 addresses to MAC addresses, is usually placed here, although it serves the internet layer above.

### Internet layer

The internet layer moves **packets** from the source host to the destination host, across any number of networks. Its central protocol is IP, in two versions, [IPv4 and IPv6](../addressing/ipv4-vs-ipv6.md). Every router on the path runs this layer.

**ICMP** (Internet Control Message Protocol) also belongs here. It carries error and diagnostic messages, such as "destination unreachable" and "time exceeded", and it is what `ping` and `traceroute` use.

Routing protocols are a special case. OSPF runs directly over IP and BGP runs over TCP, but both exist to fill in the internet layer's routing tables.

### Transport layer

The transport layer delivers data between **applications** on the two hosts, using port numbers to tell them apart. It offers two classic services:

- **TCP:** a reliable, ordered byte stream with flow control and congestion control.
- **UDP:** individual datagrams with minimal overhead and no delivery guarantees.

**QUIC** is a newer transport that runs over UDP and provides reliable, encrypted streams. It carries HTTP/3. The trade-offs are covered in [TCP vs UDP](tcp-vs-udp.md).

### Application layer

The application layer contains the protocols applications use to talk to each other: [HTTP and HTTPS](http-vs-https.md) for the web, [DNS](dns.md) for names, SMTP and IMAP for email, and SSH for remote access. It also contains what OSI calls the session and presentation layers; TLS encryption, for example, is usually implemented as a library used by the application.

> [!NOTE]
> Some textbooks, including Kurose and Ross, use a **five-layer** model that splits the link layer into *link* and *physical*. It is the same architecture, divided slightly differently.

## Following a Request Through the Stack

Consider `curl http://example.com/`. The application sends a 74-byte HTTP request:

```text
GET / HTTP/1.1
Host: example.com
User-Agent: curl/8.5.0
Accept: */*

```

Each layer adds its header on the way down:

| Layer | Adds | Size after this layer |
| --- | --- | --- |
| Application | The HTTP request itself | 74 bytes |
| Transport | TCP header with source port, destination port 80, sequence number, and flags: 20 bytes minimum | 94 bytes (TCP segment) |
| Internet | IPv4 header with source and destination IP addresses and TTL: 20 bytes minimum | 114 bytes (IP packet) |
| Link | Ethernet header with MAC addresses and EtherType (14 bytes), plus a 4-byte checksum trailer | 132 bytes (Ethernet frame) |

In practice TCP options, such as timestamps, often add another 12 bytes, but the structure is the same.

Before this request can be sent, other protocols from the same suite have already done their jobs:

```mermaid
sequenceDiagram
    participant C as curl on the laptop
    participant R as DNS resolver
    participant S as Web server, port 80

    C->>R: DNS query over UDP: A record for example.com?
    R-->>C: DNS answer: an IP address for example.com
    C->>S: TCP SYN
    S-->>C: TCP SYN-ACK
    C->>S: TCP ACK, connection established
    C->>S: HTTP GET / inside TCP segments
    S-->>C: HTTP 200 OK with the page
    C->>S: TCP FIN, connection closed
```

1. **Application layer (DNS):** the name `example.com` is resolved to an IP address. DNS normally runs over UDP.
2. **Transport layer (TCP):** a connection is set up with the three-way handshake.
3. **Application layer (HTTP):** the request and response travel inside the TCP connection.
4. **Internet and link layers** carry every one of these messages, hop by hop, without knowing what is inside.

## TCP/IP Compared with OSI

| | TCP/IP model | OSI model |
| --- | --- | --- |
| Layers | 4 (or 5 in some textbooks) | 7 |
| Origin | ARPANET research, then IETF standards | ISO standards committee |
| Approach | Protocols first, model describes them | Model first, protocols designed to fit |
| Session and presentation | Part of the application layer | Separate layers 5 and 6 |
| Used for | Running the internet | Vocabulary, teaching, troubleshooting |

The full layer-by-layer mapping is in the [OSI model](../architecture/osi-model.md#osi-compared-with-tcpip) document.

## Seeing the Layers Yourself

`curl -v` prints what happens at several layers. The output below is illustrative and abridged, and the addresses are documentation examples:

```console
$ curl -v http://example.com/
* Host example.com:80 was resolved.
* IPv6: (none)
* IPv4: 203.0.113.10
*   Trying 203.0.113.10:80...
* Connected to example.com (203.0.113.10) port 80
> GET / HTTP/1.1
> Host: example.com
> User-Agent: curl/8.5.0
> Accept: */*
>
< HTTP/1.1 200 OK
< Content-Type: text/html
< Content-Length: 1256
<
```

| Output | Layer |
| --- | --- |
| `Host example.com:80 was resolved`, `IPv4: 203.0.113.10` | Application (DNS), producing an internet-layer address |
| `Trying 203.0.113.10:80`, `Connected to ...` | Transport (TCP handshake to port 80) over the internet layer |
| Lines starting with `>` and `<` | Application (HTTP request and response) |

The link layer is invisible to `curl`. To see every layer at once, capture the traffic with Wireshark, which shows each frame broken down into its Ethernet, IP, TCP, and HTTP headers.

## Important Terminology

| Term | Meaning |
| --- | --- |
| Protocol suite | A family of protocols designed to work together |
| Internetworking | Connecting separate networks so they work as one |
| Best effort | Delivery without guarantees: packets may be lost, duplicated, or reordered |
| End-to-end principle | The design rule that functions like reliability belong in the endpoints, not the network |
| Narrow waist | The single common protocol (IP) between many applications and many link technologies |
| ICMP | Internet Control Message Protocol, used for error reporting and diagnostics |
| Segment / datagram | The transport-layer data unit for TCP / UDP |

## Common Misconceptions

**"TCP/IP means only TCP and IP."**
The name refers to the whole suite, including UDP, ICMP, DNS, HTTP, and many more.

**"TCP/IP is a simplified version of OSI."**
TCP/IP was developed independently, and its protocols were running before the OSI model was published. The two models describe overlapping ideas from different starting points.

**"ICMP is a transport protocol because it is carried inside IP."**
ICMP is carried in IP packets, but it is part of the internet layer: it reports on IP's own operation and is not used to carry application data.

**"Applications always use TCP."**
DNS, video calls, online games, and HTTP/3 all rely on UDP, as explained in [TCP vs UDP](tcp-vs-udp.md).

## Advantages and Limitations

**Advantages:**

- **Proven at global scale:** it runs the internet.
- **Technology-independent:** IP runs over almost any link technology.
- **Simple core:** best-effort routers are cheap and fast, and new features can be added at the endpoints without changing the network.
- **Open standards:** RFCs are freely available, and anyone can implement them.

**Limitations:**

- **Layer boundaries are blurred in practice.** NAT devices rewrite IP addresses and ports, and firewalls and load balancers inspect higher layers. These *middleboxes* violate strict layering and make it harder to deploy new transport protocols, which is one reason QUIC runs over UDP.
- **Security was not part of the original design.** Encryption and authentication were added later through TLS, IPsec, and DNSSEC.
- **IPv4's address space was too small,** which led to NAT and the move to IPv6.

## Key Takeaways

- The TCP/IP model has **four layers**: link, internet, transport, and application.
- It was built around **internetworking**: connecting different networks through a common protocol, IP.
- **Best-effort delivery**, the **end-to-end principle**, and the **narrow waist** of IP explain most of its design.
- TCP/IP is what the internet runs; OSI is mainly vocabulary for describing it.
- A single web request uses protocols from every layer: DNS, TCP, HTTP, IP, and Ethernet or Wi-Fi.

## Related Concepts

- [OSI Model](../architecture/osi-model.md): the seven-layer reference model (previous in this series)
- [IPv4 vs IPv6](../addressing/ipv4-vs-ipv6.md): the two versions of the internet layer (next in this series)
- [TCP vs UDP](tcp-vs-udp.md): the transport layer in depth
- [How the Internet Works](../architecture/how-the-internet-works.md): the suite operating at global scale

## References and Further Reading

- [RFC 1122: Requirements for Internet Hosts - Communication Layers](https://www.rfc-editor.org/rfc/rfc1122). The definitive description of the link, internet, and transport layers as hosts implement them.
- [RFC 1123: Requirements for Internet Hosts - Application and Support](https://www.rfc-editor.org/rfc/rfc1123). The companion document for the application layer.
- [RFC 1958: Architectural Principles of the Internet](https://www.rfc-editor.org/rfc/rfc1958). The design philosophy behind TCP/IP.
- Vinton G. Cerf and Robert E. Kahn, "A Protocol for Packet Network Intercommunication", *IEEE Transactions on Communications*, vol. 22, no. 5, May 1974. The paper that introduced the design.
- [J. H. Saltzer, D. P. Reed, and D. D. Clark, "End-to-End Arguments in System Design"](https://web.mit.edu/Saltzer/www/publications/endtoend/endtoend.pdf), *ACM Transactions on Computer Systems*, 1984. The classic statement of the end-to-end principle.
- [Internet Society: A Brief History of the Internet](https://www.internetsociety.org/internet/history-internet/brief-history-internet/). Includes the move from NCP to TCP/IP in 1983.
- James F. Kurose and Keith W. Ross, *Computer Networking: A Top-Down Approach*, 8th edition, Pearson. Organized top-down through the five-layer internet model.

---

**Previous:** [OSI Model](../architecture/osi-model.md) · **Next:** [IPv4 vs IPv6](../addressing/ipv4-vs-ipv6.md)
