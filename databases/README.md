# Databases

[Engineering Notes](../README.md) › Databases

How data is stored, queried, kept consistent, and scaled, from the data model you choose down to how the storage engine lays bytes on disk.

Almost every application depends on a database, and many production problems, from slow pages to lost updates, trace back to how it is used. Understanding indexes, transactions, and isolation levels lets you predict how a database will behave instead of guessing.

## Status

**Planned.** No documents have been written yet. The topics below show the intended scope; contributions are welcome. See [CONTRIBUTING.md](../CONTRIBUTING.md).

## Planned Topics

### Fundamentals

- Relational vs non-relational databases
- Data modeling and normalization
- SQL query execution

### Performance

- Database indexing
- B-trees and LSM trees
- Query planning and `EXPLAIN`
- Connection pooling

### Correctness

- Transactions and ACID
- Isolation levels
- Locking and multi-version concurrency control (MVCC)

### Scaling and availability

- Replication
- Partitioning and sharding
- Backups and point-in-time recovery

## Recommended Background

- [Programming Concepts](../programming-concepts/README.md) for data structures used by storage engines
- [System Design](../system-design/README.md) for how databases fit into larger systems
