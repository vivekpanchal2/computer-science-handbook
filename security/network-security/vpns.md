# VPNs

[Engineering Notes](../../README.md) › [Security](../README.md) › Network Security

> **Definition:** A virtual private network (VPN) carries selected network traffic through a logical tunnel. A secure VPN authenticates the tunnel peer and protects the encapsulated traffic between tunnel endpoints.

## Contents

- [Follow a Packet Through a Tunnel](#follow-a-packet-through-a-tunnel)
- [Choose the Tunnel Scope](#choose-the-tunnel-scope)
- [How Peers Establish Trust](#how-peers-establish-trust)
- [Key Takeaways](#key-takeaways)
- [Related Concepts](#related-concepts)
- [References and Further Reading](#references-and-further-reading)

## Follow a Packet Through a Tunnel

A routing rule can send a packet for an internal service to a VPN interface. The VPN authenticates and encrypts that inner packet and transmits an outer packet whose destination is the remote VPN endpoint. The remote endpoint verifies the protected data and sends the inner packet toward its original destination.

```mermaid
flowchart LR
    Client["Client with VPN interface"] -->|"Encrypt inner packet"| Tunnel["Outer packet crosses the internet"]
    Tunnel -->|"Authenticate and decapsulate"| Gateway["VPN gateway"]
    Gateway -->|"Forward inner packet"| Service["Internal service"]
```

The outer packet needs to be routable between tunnel endpoints. The inner addresses can belong to internal networks. If the VPN ends at a gateway, traffic beyond that gateway follows the destination network's own routing and security policy. An application can still use TLS all the way to its server.

## Choose the Tunnel Scope

| Design | Traffic carried | Operational concern |
| --- | --- | --- |
| Site-to-site | Prefixes routed between two gateways | Both sides need return routes, and overlapping address plans need special handling |
| Remote access | Selected traffic from an individual device to a gateway | Authenticate the device or user and restrict access to the services they need |
| Full tunnel | General client traffic is routed through the VPN, subject to explicit exceptions | Account for IPv4, IPv6, resolver settings, and how the outer endpoint remains reachable |
| Split tunnel | Selected destinations use the VPN and other traffic follows local routes | Confirm that protected service routes and DNS queries use the intended path |

A VPN has a routing policy as well as a cryptographic protocol. A connected status can show that the tunnel has a peer without proving that traffic for a particular destination enters the tunnel. Check the selected route, resolver behavior, firewall policy, and return path for that destination.

## How Peers Establish Trust

IPsec deployments commonly use IKEv2 to authenticate peers and negotiate security associations. A security association contains the state needed to apply a particular set of IPsec protections. WireGuard uses peer public keys and associates peers with allowed IP prefixes. An operator still needs a process for distributing identities, removing retired devices, and replacing keys. [RFC 7296](https://www.rfc-editor.org/rfc/rfc7296) · [WireGuard overview](https://www.wireguard.com/)

Encapsulation consumes space on the outer link, so the inner path can have a smaller effective MTU. A tunnel that works for small probes but stalls for larger transfers may have an MTU or Path MTU Discovery issue. Compare packet sizes and ensure required network error messages can reach the sender. [IPv4 vs IPv6](../../networking/addressing/ipv4-vs-ipv6.md)

## Key Takeaways

- Tunnel endpoints protect traffic during the tunnel portion of its path. The application and destination network still have their own security boundaries.
- Routing, DNS, and access policy determine what the VPN actually carries.
- Check both directions and account for encapsulation overhead when troubleshooting a working tunnel.

## Related Concepts

- [Firewalls](firewalls.md) explains traffic policy at tunnel gateways and hosts.
- [Subnetting](../../networking/addressing/subnetting.md) covers the prefixes assigned to tunneled networks.
- [How TLS Works](../cryptography/how-tls-works.md) explains protection between application endpoints.

## References and Further Reading

- [RFC 7296](https://www.rfc-editor.org/rfc/rfc7296). IKEv2 peer authentication and security association establishment.
- [WireGuard overview](https://www.wireguard.com/). Public-key peers and cryptokey routing.

---

**Previous:** [Firewalls](firewalls.md) · **Next:** [Same-Origin Policy and CORS](../web-application-security/same-origin-policy-and-cors.md)
