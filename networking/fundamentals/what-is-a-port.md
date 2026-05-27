# What Is a Port?

[Engineering Notes](../../README.md) › [Networking](../README.md) › Fundamentals

> **Definition:** A port is a 16-bit number in a TCP or UDP header that identifies a specific application or service on a host. Ports let a single IP address carry traffic for many applications at the same time.

## Contents

- [Introduction](#introduction)
- [Why Do Ports Exist?](#why-do-ports-exist)
- [How Ports Work](#how-ports-work)
- [Port Number Ranges](#port-number-ranges)
- [Well-Known Ports](#well-known-ports)
- [Port States](#port-states)
- [Real-World Examples](#real-world-examples)
- [Commands and Code Examples](#commands-and-code-examples)
- [Important Terminology](#important-terminology)
- [Common Misconceptions](#common-misconceptions)
- [Key Takeaways](#key-takeaways)
- [Related Concepts](#related-concepts)
- [References and Further Reading](#references-and-further-reading)

## Introduction

A laptop with one IP address can have a browser with twenty tabs open, a video call running, an email client syncing, and a music app streaming, all at once. Every packet that arrives carries the same destination IP address. Ports are how the operating system decides which application each packet belongs to.

If an IP address is like the street address of an apartment building, a port is like the apartment number: the address gets the delivery to the building, and the port gets it to the right door.

## Why Do Ports Exist?

IP delivers packets to a **host**, not to a program. Once a packet arrives, the host must hand its contents to the correct process. Delivering data from many senders to the right receiving programs is called **demultiplexing**, and the transport layer does it using ports.

Ports also solve the opposite problem, **multiplexing**: combining the outgoing traffic of many applications onto one network interface while keeping each conversation separate.

Ports belong to the transport layer, not to IP. Both TCP and UDP headers begin with a 16-bit **source port** and a 16-bit **destination port**, so port numbers range from 0 to 65,535.

## How Ports Work

### Servers listen on known ports, clients use temporary ones

A **server** application asks the operating system to *bind* to a specific port and *listen* for incoming traffic. A web server listens on port 443 for HTTPS, so clients know where to find it.

A **client** does not need a fixed port. When a browser connects to a server, the operating system picks an unused **ephemeral port** (a short-lived port number) for the client side of the connection.

```mermaid
flowchart LR
    subgraph Laptop["Laptop 192.168.1.42"]
        T1["Browser tab 1<br/>port 51514"]
        T2["Browser tab 2<br/>port 51515"]
        M["Email client<br/>port 51602"]
    end
    subgraph Server["Server 198.51.100.7"]
        W["Web server<br/>port 443"]
        I["Mail server<br/>port 993"]
    end
    T1 --> W
    T2 --> W
    M --> I
```

### A connection is identified by five values

The operating system tells connections apart using the **5-tuple**:

```text
(protocol, source IP, source port, destination IP, destination port)
```

Both browser tabs above connect to `198.51.100.7:443`. Their connections are still distinct because their source ports differ:

| Connection | Protocol | Source | Destination |
| --- | --- | --- | --- |
| Tab 1 | TCP | `192.168.1.42:51514` | `198.51.100.7:443` |
| Tab 2 | TCP | `192.168.1.42:51515` | `198.51.100.7:443` |

This is why a server needs only **one** listening port to serve thousands of clients at once: each client connection has a different source IP, source port, or both.

### Sockets

A **socket** is the operating system object an application uses to send and receive network data. It is bound to a local IP address and port. A listening TCP socket accepts new connections, and each accepted connection gets its own socket, identified by the full 5-tuple.

The notation `IP:port` refers to one endpoint, for example `198.51.100.7:443`. For IPv6, the address is written in brackets: `[2001:db8::7]:443`.

### TCP and UDP ports are separate

TCP port 53 and UDP port 53 are different ports. A program can listen on one without affecting the other. DNS uses both: UDP 53 for most queries, and TCP 53 for large responses and zone transfers.

## Port Number Ranges

IANA divides the 65,536 port numbers into three ranges ([RFC 6335](https://www.rfc-editor.org/rfc/rfc6335)):

| Range | Name | Purpose |
| --- | --- | --- |
| 0 to 1023 | System (well-known) ports | Core services such as SSH, DNS, and HTTPS |
| 1024 to 49151 | User (registered) ports | Services registered with IANA, such as PostgreSQL on 5432 |
| 49152 to 65535 | Dynamic (private) ports | Never assigned to services; intended for ephemeral use |

Port 0 is reserved. Asking the OS to bind to port 0 means "choose any free port for me".

> [!NOTE]
> **Implementation-specific:** The range an OS actually uses for ephemeral ports varies. Linux defaults to 32768 to 60999 (set by `net.ipv4.ip_local_port_range`), while Windows and macOS use 49152 to 65535 by default.

> [!NOTE]
> **Implementation-specific:** On Linux and other Unix-like systems, binding to a port below 1024 traditionally requires root privileges, or on Linux the `CAP_NET_BIND_SERVICE` capability. This is why development servers often use ports such as 3000 or 8080. Some systems, including recent macOS versions, have relaxed this rule.

## Well-Known Ports

Port assignments are a convention recorded in the [IANA registry](https://www.iana.org/assignments/service-names-port-numbers/service-names-port-numbers.xhtml). Nothing stops a service from running on a different port; clients just need to know where to connect.

| Port | Protocol | Service |
| --- | --- | --- |
| 22 | TCP | SSH (secure remote shell) |
| 25 | TCP | SMTP (mail transfer between servers) |
| 53 | UDP and TCP | DNS |
| 67, 68 | UDP | DHCP server and client |
| 80 | TCP | HTTP |
| 123 | UDP | NTP (time synchronization) |
| 443 | TCP, and UDP for HTTP/3 | HTTPS |
| 587 | TCP | SMTP submission (mail clients sending mail) |
| 993 | TCP | IMAP over TLS (mail retrieval) |
| 3306 | TCP | MySQL |
| 3389 | TCP | Remote Desktop Protocol |
| 5432 | TCP | PostgreSQL |
| 6379 | TCP | Redis |
| 8080 | TCP | Common alternative HTTP port, often for development and proxies |

## Port States

When you probe a port on a host, three outcomes are possible:

| State | Meaning | What the prober sees |
| --- | --- | --- |
| **Open** | An application is listening | TCP: the connection succeeds |
| **Closed** | The host is reachable, but nothing is listening | TCP: a reset (RST) packet. UDP: an ICMP "port unreachable" message |
| **Filtered** | A firewall drops the traffic | No response at all, so the attempt times out |

The difference between *closed* and *filtered* matters when troubleshooting. An immediate "connection refused" means you reached the host and nothing is listening there. A timeout usually means a firewall is in the way, or the host is not reachable.

## Real-World Examples

### Running several services on one server

A single server can run a website (443), an SSH daemon (22), and a database (5432) on one IP address. A firewall typically exposes only 443 to the internet, allows 22 only from an administrator's network, and keeps 5432 reachable only from the application servers.

### Port forwarding on a home router

A home network shares one public IP address through NAT, so incoming connections have nowhere to go by default. **Port forwarding** tells the router to send traffic arriving on a chosen public port to a specific device and port inside the network, for example public port 8443 to `192.168.1.60:443`. [Public vs Private IP](../addressing/public-vs-private-ip.md) explains how NAT uses ports to share one address.

### "Address already in use"

If you start a development server and see `EADDRINUSE` or "address already in use", another process is already bound to that port, often an earlier copy of the same server that is still running. Find it with the commands below, and stop it or choose another port.

## Commands and Code Examples

The output below is illustrative and abridged.

### See which ports are listening

Linux:

```console
$ sudo ss -tlnp
State   Recv-Q  Send-Q  Local Address:Port   Peer Address:Port  Process
LISTEN  0       128           0.0.0.0:22          0.0.0.0:*      users:(("sshd",pid=901,fd=3))
LISTEN  0       511         127.0.0.1:3000        0.0.0.0:*      users:(("node",pid=4821,fd=19))
LISTEN  0       244         127.0.0.1:5432        0.0.0.0:*      users:(("postgres",pid=1102,fd=7))
```

The flags are `-t` for TCP, `-l` for listening sockets, `-n` for numeric output, and `-p` to show the owning process. SSH is bound to `0.0.0.0`, so it accepts connections on every IPv4 address, while Node and PostgreSQL are bound to `127.0.0.1`, so they accept connections only from this machine.

Windows:

```console
PS> Get-NetTCPConnection -State Listen -LocalPort 443 | Select-Object LocalAddress, LocalPort, OwningProcess

LocalAddress LocalPort OwningProcess
------------ --------- -------------
0.0.0.0            443          4120
```

macOS:

```console
$ lsof -nP -iTCP -sTCP:LISTEN
COMMAND   PID  USER   FD   TYPE  DEVICE SIZE/OFF NODE NAME
node     4821  dev    19u  IPv4  0x1a2b      0t0  TCP 127.0.0.1:3000 (LISTEN)
```

### Test whether a remote port is open

```console
$ nc -zv 192.168.1.20 5432
Connection to 192.168.1.20 5432 port [tcp/postgresql] succeeded!
```

On Windows, use `Test-NetConnection 192.168.1.20 -Port 5432`.

### See ephemeral ports in action (Node.js)

This script starts a server on a port the OS chooses, then opens two client connections to it:

```js
const net = require("node:net");

// Port 0 asks the operating system to choose any free port.
const server = net.createServer((socket) => {
  console.log(`server: connection from ${socket.remoteAddress}:${socket.remotePort}`);
  socket.end("hello\n");
});

server.listen(0, "127.0.0.1", () => {
  const { port } = server.address();
  console.log(`server: listening on 127.0.0.1:${port}`);

  let open = 2;
  for (let i = 1; i <= 2; i++) {
    const client = net.connect(port, "127.0.0.1", () => {
      console.log(`client ${i}: ${client.localAddress}:${client.localPort} -> ${client.remoteAddress}:${client.remotePort}`);
    });
    client.on("data", () => client.end());
    client.on("close", () => { if (--open === 0) server.close(); });
  }
});
```

Output from one run on Windows (the port numbers and line order will differ):

```text
server: listening on 127.0.0.1:53713
server: connection from 127.0.0.1:53714
client 1: 127.0.0.1:53714 -> 127.0.0.1:53713
server: connection from 127.0.0.1:53715
client 2: 127.0.0.1:53715 -> 127.0.0.1:53713
```

Both clients connect to the same server port, `53713`, but each gets its own ephemeral source port, `53714` and `53715`. That difference in the 5-tuple is what keeps the two connections apart.

## Important Terminology

| Term | Meaning |
| --- | --- |
| Port | A 16-bit number identifying an application endpoint on a host |
| Socket | The OS object an application uses for network communication, bound to an IP address and port |
| Bind | Associating a socket with a local IP address and port |
| Listen | Waiting for incoming connections on a bound port |
| Ephemeral port | A temporary port the OS assigns to the client side of a connection |
| 5-tuple | Protocol, source IP, source port, destination IP, and destination port: the values that identify a connection |
| Multiplexing / demultiplexing | Combining many applications' traffic onto one interface, and separating it again on arrival |
| Port forwarding | A NAT rule sending traffic for a public port to a device and port inside a private network |

## Common Misconceptions

**"A port is a physical connector."**
The physical sockets on a switch or a laptop are also called ports, but they are unrelated. TCP and UDP ports are numbers in a packet header.

**"A server needs a separate port for each client."**
One listening port serves any number of clients. Connections are told apart by the full 5-tuple, not by the server's port alone.

**"Port 443 means the traffic is encrypted."**
Port numbers are conventions. Port 443 usually carries HTTPS, but encryption comes from TLS, not from the number. Any protocol can run on any port.

**"Closing ports makes a system secure."**
Reducing exposed ports reduces attack surface, which is good practice, but the services that remain open still need to be secure, patched, and authenticated.

**"TCP port 53 and UDP port 53 are the same port."**
TCP and UDP have separate port spaces.

## Key Takeaways

- IP gets data to a host; **ports get it to the right application**.
- Ports are 16-bit numbers (0 to 65,535) in TCP and UDP headers, and TCP and UDP ports are independent.
- Servers listen on well-known ports. Clients use **ephemeral ports** chosen by the OS.
- A connection is identified by its **5-tuple**, so one server port can serve many clients.
- Port numbers are conventions recorded by IANA, not guarantees about the traffic.
- Probing a port gives *open*, *closed*, or *filtered*, and the difference helps with troubleshooting.

## Related Concepts

- [What Is a MAC Address?](what-is-a-mac-address.md): local network addressing (previous in this series)
- [OSI Model](../architecture/osi-model.md): the layered model, where ports belong to the transport layer (next in this series)
- [TCP vs UDP](../protocols/tcp-vs-udp.md): the two transport protocols that use ports
- [Public vs Private IP](../addressing/public-vs-private-ip.md): how NAT uses ports to share one public address
- [What Is an IP Address?](what-is-an-ip-address.md#a-development-server-bound-to-the-wrong-address): binding to `127.0.0.1` versus `0.0.0.0`

## References and Further Reading

- [RFC 6335: IANA Procedures for the Management of the Service Name and Transport Protocol Port Number Registry](https://www.rfc-editor.org/rfc/rfc6335). Defines the three port ranges and how ports are assigned.
- [IANA Service Name and Transport Protocol Port Number Registry](https://www.iana.org/assignments/service-names-port-numbers/service-names-port-numbers.xhtml). The authoritative list of assigned ports.
- [RFC 9293: Transmission Control Protocol (TCP)](https://www.rfc-editor.org/rfc/rfc9293). The TCP specification, including the header's port fields.
- [RFC 768: User Datagram Protocol](https://www.rfc-editor.org/rfc/rfc768). The UDP specification.
- [Linux kernel IP sysctl documentation](https://docs.kernel.org/networking/ip-sysctl.html). Documents `ip_local_port_range` and related settings.
- [Node.js `net` module](https://nodejs.org/api/net.html). The API used in the example.

---

**Previous:** [What Is a MAC Address?](what-is-a-mac-address.md) · **Next:** [OSI Model](../architecture/osi-model.md)
