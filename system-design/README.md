# System Design

[Engineering Notes](../README.md) › System Design

How to design systems that serve many users reliably: choosing components, deciding how they communicate, and reasoning about the trade-offs between performance, consistency, availability, and cost.

System design combines ideas from every other category. Networking sets the latency budget, databases set the consistency guarantees, and DevOps determines how the system is deployed and observed. The documents here focus on reusable building blocks and the reasoning behind them, rather than memorized interview answers.

## Status

**Planned.** No documents have been written yet. The topics below show the intended scope; contributions are welcome. See [CONTRIBUTING.md](../CONTRIBUTING.md).

## Planned Topics

### Foundations

- Scalability: vertical vs horizontal scaling
- Latency and throughput
- Availability and reliability
- Back-of-the-envelope estimation

### Building blocks

- Load balancing
- Caching strategies
- Content delivery networks (CDNs)
- Message queues and event streaming
- Database replication and sharding in system design

### Distributed systems

- CAP theorem and PACELC
- Consistency models
- Consistent hashing
- Consensus and leader election

### Case studies

- Designing a URL shortener
- Designing a rate limiter
- Designing a notification system

## Recommended Background

- [Networking](../networking/README.md)
- [Databases](../databases/README.md)
- [Software Architecture](../software-architecture/README.md)
