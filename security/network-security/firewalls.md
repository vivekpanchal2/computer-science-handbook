# Firewalls

[Engineering Notes](../../README.md) › [Security](../README.md) › Network Security

> **Definition:** A firewall enforces network traffic policy between interfaces, hosts, or network segments. It matches packet or connection properties and decides whether to allow, reject, or drop the traffic.

## Contents

- [Decide Which Traffic a Boundary Should Carry](#decide-which-traffic-a-boundary-should-carry)
- [Understand Connection State](#understand-connection-state)
- [Check Where Policy Applies](#check-where-policy-applies)
- [Key Takeaways](#key-takeaways)
- [Related Concepts](#related-concepts)
- [References and Further Reading](#references-and-further-reading)

## Decide Which Traffic a Boundary Should Carry

A public HTTPS server may need to accept TCP connections on port 443. A database used by that server can use a separate policy that permits connections only from the application network. Start with the traffic the service requires. Identify the source, destination, direction, protocol, and port, plus how the replies should travel.

| Boundary | Example permitted traffic | Purpose |
| --- | --- | --- |
| Internet to web service | TCP destination port 443 to the public web listener | Serve HTTPS |
| Application to database | TCP destination port 5432 from the application segment to the database | Run application queries |
| Management to servers | Approved management services from the administrative network | Restrict operational access |
| Other inbound connections | Drop or reject according to policy | Enforce default deny |

A host firewall applies rules near an endpoint. A network firewall operates between networks or segments and can control traffic that crosses that boundary. Internal segmentation can limit access between workloads even when they are all behind the same perimeter. [NIST firewall guidance](https://csrc.nist.gov/pubs/sp/800/41/r1/final)

## Understand Connection State

A stateless rule evaluates the fields available in each packet. A stateful firewall tracks flows and can permit reply traffic associated with a flow that policy allowed. A new inbound TCP connection can still be denied even while replies to established connections are accepted. UDP can also have tracked state based on packet tuples and timeouts even though the protocol has no connection handshake.

A firewall can evaluate addresses, transport ports, interfaces, and connection state. An application-aware gateway can apply rules to parsed protocol messages. Encrypted HTTP hides the request method and path from a basic packet filter. When an authorized proxy terminates TLS, it can apply application-layer rules for its part of the path.

## Check Where Policy Applies

A packet destined for a router itself can traverse different rules from a packet that transits the router. In Linux nftables these are typically handled using the input and forward hooks. Inspect the rule order and consider the relevant interface, address family, and direction. A rule that restricts IPv4 traffic has no effect on IPv6 unless it is implemented in a family or policy that also matches IPv6 traffic.

Test permitted requests, denied requests, and replies. Include the control traffic that the deployment needs. For example, IPv6 Neighbor Discovery and Packet Too Big messages have roles in basic connectivity and path MTU discovery.

> [!NOTE]
> **Implementation-specific:** On Linux systems using nftables, `sudo nft list ruleset` displays the current chains and rules. It is a read-only inspection command and may require elevated permissions. Trace the appropriate hook and policy instead of assuming an input rule controls forwarded traffic.

## Key Takeaways

- Start with allowed flows and an explicit default policy. Put a rule at the boundary where the traffic crosses.
- Stateful policy can allow replies for approved flows. Transport protocol and encryption determine what the firewall can inspect.
- Review both IP versions and test permitted traffic, denied traffic, and required control messages.

## Related Concepts

- [Routers and Switches](../../networking/architecture/routers-and-switches.md) explains the forwarding path.
- [IPv4 vs IPv6](../../networking/addressing/ipv4-vs-ipv6.md) covers discovery and path MTU behavior.
- [Principle of Least Privilege](../identity-and-access/principle-of-least-privilege.md) applies scoped policy to identities and actions.

## References and Further Reading

- [NIST SP 800-41 Rev. 1](https://csrc.nist.gov/pubs/sp/800/41/r1/final). Firewall types, policy design, and deployment.
- [nftables manual](https://netfilter.org/projects/nftables/manpage.html). Rule listing, hooks, and connection tracking.

---

**Previous:** [Secrets Management](../identity-and-access/secrets-management.md) · **Next:** [VPNs](vpns.md)
