# Subnetting

[Engineering Notes](../../README.md) › [Networking](../README.md) › Addressing

> **Definition:** Subnetting divides an IP address block into smaller blocks by using longer prefixes. Each prefix covers a contiguous, aligned range of addresses that can be assigned and routed as a unit.

## Contents

- [Why Divide an Address Block](#why-divide-an-address-block)
- [Calculate a Subnet Range](#calculate-a-subnet-range)
- [IPv4 Prefix Reference](#ipv4-prefix-reference)
- [Allocate Different Subnet Sizes](#allocate-different-subnet-sizes)
- [Summarize Routes](#summarize-routes)
- [IPv6 and Cloud Subnets](#ipv6-and-cloud-subnets)
- [Check the Calculations with Python](#check-the-calculations-with-python)
- [Important Terminology](#important-terminology)
- [Common Misconceptions](#common-misconceptions)
- [Key Takeaways](#key-takeaways)
- [Related Concepts](#related-concepts)
- [References and Further Reading](#references-and-further-reading)

## Why Divide an Address Block

An office might use separate subnets for employee devices, guest devices, and servers. Each subnet gives routing and firewall policy a clear boundary. Grouping contiguous addresses also lets routers advertise one prefix for a whole site instead of listing individual addresses.

In Classless Inter-Domain Routing (CIDR) notation, the number after the slash tells you how many leading bits are fixed. For example, `192.168.10.0/24` fixes 24 bits and leaves 8 variable bits. Splitting it into `/26` blocks fixes 2 more bits and produces four subnets of 64 addresses each. The [IP address note](../fundamentals/what-is-an-ip-address.md) explains how a host uses a prefix to decide whether to send traffic through a router.

## Calculate a Subnet Range

For an IPv4 prefix of length `p`, the block contains `2^(32-p)` addresses. The first address has all variable bits set to zero. The last address has all variable bits set to one. A bitwise AND of an IPv4 address and its subnet mask clears the variable bits to produce the first address.

In an ordinary IPv4 broadcast subnet, the first address identifies the network and the last address is its directed broadcast address. Hosts use the addresses in between. Point-to-point `/31` links and `/32` host routes have different rules.

### Example 1 - Find the subnet for 192.168.10.77/26

A `/26` mask is `255.255.255.192`. The first three octets are fixed. The last octet advances in blocks of `256 - 192 = 64`. The boundary values are `0`, `64`, `128`, and `192`.

1. `77` sits in the block beginning at `64`.
2. The next subnet starts at `128`, so this one ends at `127`.
3. The network is `192.168.10.64/26` and the broadcast is `192.168.10.127`.
4. The host range is `192.168.10.65` through `192.168.10.126`, for 62 usable addresses.

### Example 2 - Find the subnet for 172.16.37.200/20

A `/20` mask is `255.255.240.0`. The first two octets are fixed, and the boundary falls inside the third octet. The third octet advances in blocks of `256 - 240 = 16`.

1. `37` sits between the boundary at `32` and the next boundary at `48`.
2. The fourth octet is entirely variable, so the network starts with `.32.0` and the range ends with `.47.255`.
3. The network is `172.16.32.0/20` and the broadcast is `172.16.47.255`.
4. The host range is `172.16.32.1` through `172.16.47.254`, for 4094 usable addresses.

## IPv4 Prefix Reference

The ordinary host counts below reserve the network and broadcast addresses.

| Prefix | Subnet mask | Total addresses | Usable addresses or special case |
| --- | --- | --- | --- |
| `/16` | `255.255.0.0` | 65536 | 65534 |
| `/17` | `255.255.128.0` | 32768 | 32766 |
| `/18` | `255.255.192.0` | 16384 | 16382 |
| `/19` | `255.255.224.0` | 8192 | 8190 |
| `/20` | `255.255.240.0` | 4096 | 4094 |
| `/21` | `255.255.248.0` | 2048 | 2046 |
| `/22` | `255.255.252.0` | 1024 | 1022 |
| `/23` | `255.255.254.0` | 512 | 510 |
| `/24` | `255.255.255.0` | 256 | 254 |
| `/25` | `255.255.255.128` | 128 | 126 |
| `/26` | `255.255.255.192` | 64 | 62 |
| `/27` | `255.255.255.224` | 32 | 30 |
| `/28` | `255.255.255.240` | 16 | 14 |
| `/29` | `255.255.255.248` | 8 | 6 |
| `/30` | `255.255.255.252` | 4 | 2 |
| `/31` | `255.255.255.254` | 2 | 2 endpoints on a point-to-point link |
| `/32` | `255.255.255.255` | 1 | 1 address in a host route |

On a point-to-point IPv4 link, RFC 3021 lets both `/31` addresses identify endpoints. The link has no directed broadcast address. A `/32` names exactly one IPv4 address and is useful for routes to specific hosts or loopback interfaces. [RFC 3021](https://www.rfc-editor.org/rfc/rfc3021)

## Allocate Different Subnet Sizes

*Variable-length subnet masking* (VLSM) lets subnets in the same parent block use different prefix lengths. Start with the largest requirement because larger subnets have fewer valid starting boundaries. Include router interfaces and reserved capacity when sizing each network.

Suppose `192.168.10.0/24` must cover three ordinary IPv4 subnets.

| Subnet | Addresses needed | Allocation | Usable range | Broadcast |
| --- | --- | --- | --- | --- |
| Office | 100 | `192.168.10.0/25` | `192.168.10.1` to `192.168.10.126` | `192.168.10.127` |
| Lab | 50 | `192.168.10.128/26` | `192.168.10.129` to `192.168.10.190` | `192.168.10.191` |
| Guest | 20 | `192.168.10.192/27` | `192.168.10.193` to `192.168.10.222` | `192.168.10.223` |

`192.168.10.224/27` remains free. Every allocation starts at a multiple of its own block size. Starting a `/26` at `.160` would describe part of an existing aligned `/26`, whose network address is `.128`.

## Summarize Routes

Aggregation combines adjacent prefixes into a shorter route when the new prefix covers the same address space and can be forwarded in the same direction. The four `/24` routes starting at `10.1.4.0`, `10.1.5.0`, `10.1.6.0`, and `10.1.7.0` summarize to `10.1.4.0/22`. A `/22` has a third-octet stride of four, so `4` is an aligned start and the summary ends at `10.1.7.255`.

Contiguity alone is insufficient. Four `/24` blocks starting at `10.1.5.0` cross a `/22` boundary and cannot be represented by one exact `/22`. Before announcing a summary, check whether it includes space you cannot forward. A router still chooses the longest matching prefix when both a summary and a more specific route are installed. [RFC 4632](https://www.rfc-editor.org/rfc/rfc4632)

## IPv6 and Cloud Subnets

IPv6 uses the same prefix arithmetic with 128-bit addresses. Plan around the number of networks you need. A `/48` site prefix can provide 65536 `/64` LANs. A `/56` provides 256. Those are common examples of site sizes. Providers choose assignment size according to site needs and their allocation policy. A `/64` is the usual choice for an IPv6 LAN using SLAAC. [RFC 6177](https://www.rfc-editor.org/rfc/rfc6177) · [RFC 4862](https://www.rfc-editor.org/rfc/rfc4862)

IPv6 has no broadcast address, so its LANs have different address-use rules from ordinary IPv4 broadcast subnets. On IPv6 point-to-point links between routers, RFC 6164 specifies use of a `/127` with two addresses. [RFC 6164](https://www.rfc-editor.org/rfc/rfc6164)

> [!NOTE]
> **Implementation-specific:** Amazon VPC normally reserves the first four and the last address in each subnet CIDR block. An AWS IPv4 `/26` therefore has 59 assignable addresses out of 64. For `192.168.10.64/26`, the reserved addresses are `.64` through `.67` and `.127`. AWS documents different behavior for bring-your-own IPv4 ranges. [Amazon VPC subnet sizing](https://docs.aws.amazon.com/vpc/latest/userguide/subnet-sizing.html)

## Check the Calculations with Python

Python's standard library can normalize a host address to its network, split a block, and collapse exact summaries. The default `strict=True` rejects host bits in an `ip_network()` argument. Use `strict=False` when the input is a host address with a prefix and you want its containing network.

```python
from ipaddress import collapse_addresses, ip_network

for address in ("192.168.10.77/26", "172.16.37.200/20"):
    network = ip_network(address, strict=False)
    print(network, network.broadcast_address)

parent = ip_network("192.168.10.0/24")
print(", ".join(str(block) for block in parent.subnets(new_prefix=26)))

routes = [ip_network(f"10.1.{octet}.0/24") for octet in range(4, 8)]
print(", ".join(str(block) for block in collapse_addresses(routes)))
```

Expected output from the Python example. The address ranges, subdivision, and summary were checked independently with Node.js.

```text
192.168.10.64/26 192.168.10.127
172.16.32.0/20 172.16.47.255
192.168.10.0/26, 192.168.10.64/26, 192.168.10.128/26, 192.168.10.192/26
10.1.4.0/22
```

## Important Terminology

| Term | Meaning |
| --- | --- |
| CIDR prefix | Notation that pairs an address with the number of fixed leading bits |
| Subnet mask | Bit mask with ones for the fixed bits and zeros for the variable bits |
| Network address | First address of the aligned block |
| Directed broadcast | Last address of an ordinary IPv4 subnet, used to address all hosts on it |
| VLSM | Use of different prefix lengths inside a larger block |
| Route aggregation | Advertisement of one prefix for multiple smaller prefixes |
| Longest prefix match | Selection of the matching route with the most fixed bits |

## Common Misconceptions

- **Any address can start a subnet.** A network address must align to its prefix boundary. A host address with a prefix identifies the containing subnet.
- **Usable addresses always equal total addresses minus two.** That rule models ordinary IPv4 broadcast subnets. Point-to-point links and cloud providers use their own rules.
- **A summary can cover any set of adjacent routes.** An exact summary must also align to the larger prefix and span a power-of-two-sized block.

## Key Takeaways

- Use the prefix length and the relevant octet boundary to find the first and last addresses.
- Allocate the largest subnet first when assigning several sizes inside the same block.
- Summarize routes only when the aggregate has the right address coverage and forwarding path.
- Use the number of required networks to plan IPv6 site prefixes, and check provider-specific address reservations.

## Related Concepts

- [What Is an IP Address?](../fundamentals/what-is-an-ip-address.md) introduces address structure and routing decisions.
- [Public vs Private IP](public-vs-private-ip.md) explains address allocation and scope.
- [IPv4 vs IPv6](ipv4-vs-ipv6.md) compares configuration and forwarding behavior.
- [DHCP](dhcp.md) covers automatic assignment of addresses from a subnet.

## References and Further Reading

- [RFC 4632](https://www.rfc-editor.org/rfc/rfc4632). CIDR addressing, allocation, and aggregation.
- [RFC 3021](https://www.rfc-editor.org/rfc/rfc3021) and [RFC 6164](https://www.rfc-editor.org/rfc/rfc6164). Point-to-point prefixes for IPv4 and IPv6.
- [RFC 6177](https://www.rfc-editor.org/rfc/rfc6177) and [RFC 4862](https://www.rfc-editor.org/rfc/rfc4862). IPv6 site assignment and SLAAC.
- [Amazon VPC subnet sizing](https://docs.aws.amazon.com/vpc/latest/userguide/subnet-sizing.html). AWS-specific address reservation and subnet sizing rules.
- [Python ipaddress documentation](https://docs.python.org/3/library/ipaddress.html). Network parsing, subdivision, and aggregation APIs.

---

**Previous:** [Public vs Private IP](public-vs-private-ip.md) · **Next:** [DHCP](dhcp.md)
