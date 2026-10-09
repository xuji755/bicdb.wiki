# bicdb Wiki

bicdb is a single-machine transactional database for AI-agent knowledge, memory,
configuration, topology and managed assets. It isolates private data by
workspace and exposes the shared `public` workspace as read-only to ordinary
users.

The current **v0.2.0 development line** includes a durable relational core,
local clients and authentication, private workspace binding, native property
graphs, a documented Cypher subset, property indexes, SQL `GRAPH_TABLE`, and
native graph full-text search with deferred maintenance.

> The project is usable for development and controlled trials. It does not
> claim Neo4j compatibility or production-scale qualification.

## Start here

- **[Introduction](bicdb-—-Introduction)** — architecture and isolation model
- **[Getting started](Getting-Started)** — build, initialize and run SQL
- **[Graph and full-text](Graph-and-Full-Text)** — graph SQL, Cypher, indexes and batch maintenance
- **[Current status and limits](Current-Status-and-Limits)** — implemented surface and open work
- **[Repository](https://github.com/xuji755/bicdb)** — source, public manual and design documents

## Implemented highlights

| Area | Current capability |
| --- | --- |
| Storage | 16 KiB page heap, buffer pool, B+Tree, WAL/Undo, checkpoints and crash recovery |
| SQL | DDL/DML, filters, aggregates, two-table joins, set operations, named parameters and index access |
| Access | Local protocol, CLI, SQL*Plus-style client, Rust/Python drivers and password authentication |
| Isolation | Users, owner-bound private workspaces, read-only `public`, read-only dictionary queries |
| Templates | Structure and index definitions copied without business rows |
| Graph | Native nodes/relationships/adjacency, bounded Cypher paths, writes and property indexes |
| Search | BM25 graph full text, JSON paths, strict/eventual reads, manual/batch/timer maintenance |

See [Current status and limits](Current-Status-and-Limits) before choosing it for
a production workload.
