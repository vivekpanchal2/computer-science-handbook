# TCP vs UDP

[Engineering Notes](../../README.md) › [Networking](../README.md) › Protocols

> **Definition:** TCP delivers a reliable, ordered stream of bytes between endpoints. UDP sends individual datagrams and leaves delivery guarantees to the application or another protocol above it.

## Contents

- [What Both Transports Provide](#what-both-transports-provide)
- [How TCP Establishes a Connection](#how-tcp-establishes-a-connection)
- [How TCP Handles Loss and Slow Receivers](#how-tcp-handles-loss-and-slow-receivers)
- [Closing a TCP Connection](#closing-a-tcp-connection)
- [How UDP Delivers Messages](#how-udp-delivers-messages)
- [QUIC and Connection Setup Latency](#quic-and-connection-setup-latency)
- [Choosing a Transport](#choosing-a-transport)
- [Observe UDP Message Boundaries in Node.js](#observe-udp-message-boundaries-in-nodejs)
- [Important Terminology](#important-terminology)
- [Common Misconceptions](#common-misconceptions)
- [Key Takeaways](#key-takeaways)
- [Related Concepts](#related-concepts)
- [References and Further Reading](#references-and-further-reading)

## What Both Transports Provide

IP gets a packet to a host. TCP and UDP add source and destination [ports](../fundamentals/what-is-a-port.md) so the receiving host can deliver the data to the correct application endpoint. Their behavior differs once the application starts sending.

| Property | TCP | UDP |
| --- | --- | --- |
| Protocol data unit | Segment | Datagram |
| Header size | 20 to 60 bytes, depending on options | 8 bytes |
| Main header fields | Ports, sequence and acknowledgement numbers, flags, receive window, and checksum | Ports, length, and checksum |
| What the application reads | An ordered byte stream. The application defines its message boundaries | One datagram at a time, subject to the receiving buffer size |
| Setup | Three-way handshake | The application can send immediately |
| Delivery behavior | Detects loss, retransmits data, and delivers bytes in order while the connection can make progress | Datagrams can arrive late, out of order, more than once, or never |
| Rate control | Built-in flow control and congestion control | The application or an upper-layer protocol manages its sending rate |

The header sizes above exclude the IP header and any encryption overhead. [RFC 9293](https://www.rfc-editor.org/rfc/rfc9293) · [RFC 768](https://www.rfc-editor.org/rfc/rfc768)

## How TCP Establishes a Connection

A TCP connection gives each endpoint a sequence space for the bytes it sends. The three-way handshake synchronizes the starting sequence numbers. This example uses small illustrative numbers. A real client and server select their own initial sequence numbers.

```mermaid
sequenceDiagram
    participant Client as "Client"
    participant Server as "Server"
    Client->>Server: SYN, seq 1000
    Server-->>Client: SYN-ACK, seq 7000, ack 1001
    Client->>Server: ACK, seq 1001, ack 7001
    Client->>Server: Data, seq 1001, 5 bytes
    Server-->>Client: ACK, ack 1006
```

The SYN consumes one sequence number, so the client's first data byte starts at `1001`. Sending five bytes occupies sequence numbers `1001` through `1005`. The acknowledgement `1006` means the receiver has the contiguous bytes up to `1005` and expects `1006` next. A TCP ACK confirms receipt by the remote TCP stack. An application-level acknowledgement is needed when the sender must know that the receiving application processed or stored the data.

A TCP connection is full duplex. Each endpoint can send and acknowledge bytes independently. A sender can also put data in the third handshake segment. The diagram shows the ACK and data as separate segments so their roles are visible.

## How TCP Handles Loss and Slow Receivers

### Retransmission and ordered delivery

A cumulative TCP ACK identifies the next byte the receiver expects. When a segment is missing, later segments can cause duplicate ACKs that repeat the same number. If three duplicate ACKs arrive, the classic *fast retransmit* algorithm retransmits the missing data before waiting for the timer. TCP implementations can also use more recent loss detectors. [RFC 5681](https://www.rfc-editor.org/rfc/rfc5681)

The *retransmission timeout* (RTO) handles loss when there is too little feedback for fast retransmit. It is calculated using measured round-trip time and its variation. On a timeout, TCP retransmits the earliest unacknowledged data and backs off the timer. [RFC 6298](https://www.rfc-editor.org/rfc/rfc6298)

If bytes `1001` through `1005` are missing and bytes `1006` through `1010` arrive, the receiver can buffer the later bytes. The application still waits for the earlier bytes to be recovered. This is **head-of-line blocking**. For example, several HTTP/2 streams sharing one TCP connection can all wait for a gap in that underlying stream.

### Flow control and congestion control

| Mechanism | What it protects | How it works |
| --- | --- | --- |
| Flow control | The receiver's socket buffer | The receiver advertises a receive window (`rwnd`) based on how much data it can accept |
| Congestion control | The network path | The sender maintains a congestion window (`cwnd`) based on delivery feedback and congestion signals |

If the receiver can accept 64 KiB but the sender's congestion window permits only 16 KiB, the sender is limited to roughly 16 KiB of outstanding data. If the receiver's window shrinks to 8 KiB, the receiver becomes the limiting factor. This distinction helps diagnose whether a slow reader or the path is limiting a transfer.

> [!NOTE]
> **Implementation-specific:** CUBIC is the default on many Linux systems. It adjusts the congestion window using a cubic function of time since the last congestion event. Kernel configuration and administrator settings can select another algorithm. On Linux, `sysctl net.ipv4.tcp_congestion_control` shows the active default. [RFC 9438](https://www.rfc-editor.org/rfc/rfc9438) · [Linux IP sysctl documentation](https://docs.kernel.org/networking/ip-sysctl.html)

## Closing a TCP Connection

A TCP endpoint sends a FIN when it has no more bytes to send. The peer acknowledges the FIN and can keep sending in the other direction until it closes its own side. A reset (RST) instead aborts the connection.

The side that initiates a normal close generally enters **TIME_WAIT** after acknowledging the peer's FIN. It retains enough state to repeat that final ACK if the peer retransmits its FIN, and it gives old segments time to expire before the same endpoint pair is reused. The TCP specification describes a wait of twice the maximum segment lifetime (2 MSL). Operating systems set the effective timer values. [RFC 9293](https://www.rfc-editor.org/rfc/rfc9293)

## How UDP Delivers Messages

Each UDP send creates a separate datagram. A receive operation delivers one datagram's payload, so the receiver can tell where one message ends and the next begins. Applications must still handle datagram loss and reordering. When a receive buffer is too small, the details of truncation or error reporting depend on the socket API.

UDP has no built-in mechanism to retransmit a lost datagram or pace a sender as the network gets congested. A request-response application can add a timeout and retry policy. An audio application might discard a late datagram and keep playing. An application that sends substantial UDP traffic needs a rate and congestion-control strategy. [RFC 8085](https://www.rfc-editor.org/rfc/rfc8085)

## QUIC and Connection Setup Latency

**QUIC** runs over UDP and adds encrypted connection setup, congestion control, loss recovery, and independent streams. HTTP/3 maps HTTP exchanges to QUIC streams. Loss of data on one stream can delay that stream while other streams continue delivering received data. The streams still share the connection's congestion controller and network capacity. [RFC 9000](https://www.rfc-editor.org/rfc/rfc9000) · [RFC 9114](https://www.rfc-editor.org/rfc/rfc9114)

A round-trip time (RTT) is the time a message takes to reach the peer and a reply takes to return. The estimates below are for a fresh transport connection to the first application response byte, excluding DNS lookup, server processing, retransmissions, and extra handshake exchanges.

| Connection | Exchanges before first response | Approximate latency |
| --- | --- | --- |
| TCP plus TLS 1.3, full handshake | One RTT to establish TCP, one RTT for the TLS handshake, then one RTT for the request and first response | 3 RTT |
| QUIC, full handshake | One RTT for the combined transport and TLS handshake, then one RTT for the request and first response | 2 RTT |
| QUIC, resumed with accepted 0-RTT data | The client sends an eligible request with its first flight. The server can reply within the first RTT | 1 RTT |

On a 40 ms path, those estimates are 120 ms, 80 ms, and 40 ms respectively. QUIC 0-RTT requires compatible state from a previous connection, server acceptance, and requests safe to replay. A connection already open can reuse its established transport and security state. [RFC 8446](https://www.rfc-editor.org/rfc/rfc8446) · [RFC 9001](https://www.rfc-editor.org/rfc/rfc9001)

## Choosing a Transport

| Situation | Typical choice | Why |
| --- | --- | --- |
| File transfer or a database connection | TCP | The application needs complete, ordered bytes and benefits from built-in loss recovery |
| Name lookup | Often UDP with TCP also supported | A small query can fit in one datagram. The DNS protocol defines retries and how to handle truncated replies |
| Live audio or frequent position updates | Often UDP with an application protocol | A newer update may be more useful than waiting for a retransmission of an older one |
| HTTP/3 | QUIC over UDP | QUIC supplies reliable streams and faster setup in the cases above |

## Observe UDP Message Boundaries in Node.js

Save this example as `udp-boundaries.mjs` and run `node udp-boundaries.mjs`. It binds to a loopback address and lets the OS select a free port. The socket sends two messages to itself and waits for each receive event before sending the next one. This makes the output easy to reproduce and shows that each receive event yields a separate datagram.

```javascript
import { createSocket } from 'node:dgram';
import { once } from 'node:events';

const socket = createSocket('udp4');
const loopback = '127.0.0.1';

try {
  const listening = once(socket, 'listening');
  socket.bind(0, loopback);
  await listening;
  const { port } = socket.address();

  for (const payload of ['hello', 'goodbye']) {
    const received = once(socket, 'message', { signal: AbortSignal.timeout(3000) });
    socket.send(payload, port, loopback);
    const [message] = await received;
    console.log(message.length + ' bytes: ' + message.toString());
  }
} finally {
  socket.close();
}
```

Output from running the example with Node.js.

```text
5 bytes: hello
7 bytes: goodbye
```

With a TCP stream, two writes of the same sizes could arrive in a single read or be split across several reads. A TCP application that needs discrete messages can use a delimiter or a length field to reconstruct them.

## Important Terminology

| Term | Meaning |
| --- | --- |
| Segment | TCP header and any accompanying data |
| Datagram | A self-contained UDP message |
| Sequence number | Position of a byte or control flag in one TCP direction's sequence space |
| Cumulative ACK | Acknowledgement identifying the next contiguous byte the receiver expects |
| RTO | Timer used to retransmit when acknowledgement feedback is missing |
| Receive window | Receiver-advertised limit for unacknowledged data |
| Congestion window | Sender's limit on outstanding data based on network conditions |
| Head-of-line blocking | A delay caused by an earlier gap that prevents delivery of later data |

## Common Misconceptions

- **Each TCP write becomes one read.** TCP preserves byte order. The application supplies its own message boundaries.
- **UDP is always faster.** UDP can send without a transport handshake. Overall completion time also depends on loss handling, congestion control, connection reuse, and what the application must deliver.
- **HTTP/3 inherits UDP's lack of reliability.** QUIC supplies reliable streams for HTTP/3 and carries its own packets over UDP.

## Key Takeaways

- TCP uses a handshake and delivers an ordered stream using sequence numbers, acknowledgements, and retransmissions.
- Flow control protects the receiver. Congestion control manages how much data the network path can sustain.
- UDP preserves datagram boundaries and leaves retry and pacing policy to higher layers.
- QUIC uses UDP as its packet carrier and supplies encrypted, reliable streams for HTTP/3.

## Related Concepts

- [DHCP](../addressing/dhcp.md) shows how a protocol uses UDP before a client has a configured address.
- [TCP/IP Model](tcp-ip-model.md) explains where transport fits in the internet stack.
- [What Is a Port?](../fundamentals/what-is-a-port.md) covers application addressing and socket endpoints.
- [DNS](dns.md) covers an application protocol that uses both transports.
- [HTTP vs HTTPS](http-vs-https.md) covers the HTTP versions and TLS in more depth.

## References and Further Reading

- [RFC 9293](https://www.rfc-editor.org/rfc/rfc9293) and [RFC 768](https://www.rfc-editor.org/rfc/rfc768). TCP and UDP wire formats and behavior.
- [RFC 6298](https://www.rfc-editor.org/rfc/rfc6298), [RFC 5681](https://www.rfc-editor.org/rfc/rfc5681), and [RFC 9438](https://www.rfc-editor.org/rfc/rfc9438). Retransmission timers, classic TCP congestion control, and CUBIC.
- [RFC 8085](https://www.rfc-editor.org/rfc/rfc8085). Design guidelines for UDP applications.
- [RFC 8446](https://www.rfc-editor.org/rfc/rfc8446), [RFC 9000](https://www.rfc-editor.org/rfc/rfc9000), and [RFC 9001](https://www.rfc-editor.org/rfc/rfc9001). TLS 1.3, QUIC transports, and QUIC handshake behavior.
- [RFC 9114](https://www.rfc-editor.org/rfc/rfc9114). HTTP semantics mapped onto QUIC streams.
- [Node.js UDP sockets](https://nodejs.org/api/dgram.html). The `node:dgram` API for sending and receiving datagrams.

---

**Previous:** [DHCP](../addressing/dhcp.md) · **Next:** [DNS](dns.md)
