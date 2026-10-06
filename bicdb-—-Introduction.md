
> A workspace-isolated memory and asset database for AI agents.
>
> **Repository:** <https://github.com/xuji755/bicdb> · **License:** Apache-2.0  
> **Design version:** 1.0 · **Design frozen:** 2026-10 · **Implementation status:** not started (skeleton only)


## 1. Overview

bicdb is a **single-machine, workspace-isolated, multi-threaded transactional database** designed for **AI agents** rather than general-purpose RDBMS workloads.

It unifies five kinds of data under one transactional store:

| Purpose           | Description                                                                        |
| ----------------- | ---------------------------------------------------------------------------------- |
| **Knowledge**     | Documents, chunks, facts, and their provenance and derivation links                |
| **Memory**        | Mid-term task state and long-term facts/preferences, with versions and lifecycle   |
| **Configuration** | Versioned config, prompt templates, tool parameters, model configs                 |
| **Topology**      | Entity relations and dependency structure, queryable by bounded traversal          |
| **Assets**        | Immutable large objects (models, documents, images) kept as managed external files |

Each user gets a private **workspace** — a physically separate, self-contained set of files. Users cannot reach each other's data. A single reserved `public` workspace is shared read-only with everyone.

The engine is a classic **page-heap + Undo + WAL** design (Oracle-style), not an LSM tree and not an in-heap multi-version store. The interesting part is not the storage engine — it is the *data model* layered on top: memory revisions, TTL and deletion propagation, hybrid text/vector retrieval, a bounded property graph, and an external asset protocol, all under one transaction and one isolation boundary.

---

## 2. Status

> **Design frozen (2026-10). Skeleton only — nothing is implemented yet.**

| Area                 | State                                                                   |
| -------------------- | ----------------------------------------------------------------------- |
| Requirement baseline | 221 numbered requirements, prioritised (MUST / SHOULD per RFC 2119)     |
| Overall design       | Design baseline — may still be adjusted before the P0 freeze            |
| Storage design       | **Design frozen (2026-10)** — all 67 pending items closed (2 withdrawn) |
| Platform support     | Finalised                                                               |
| Code                 | All 16 crates are **placeholder skeletons**. No callable API exists.    |

Read this wiki as a *design document*, not as documentation for working software. Every chapter below describes intent and contracts; none of it is implemented.

---

## 3. What bicdb Is Not

The scope document is unusually explicit about negation, because most misreadings of this project come from assuming it is a general-purpose database.

| Not this                                    | Why                                                                                      |
| ------------------------------------------- | ---------------------------------------------------------------------------------------- |
| A general-purpose RDBMS                     | The workload is agent-shaped: read-dominant, short transactions, multi-model             |
| An LSM-tree store                           | Page heap with in-place update + Undo is the primary organisation                        |
| An ASTORE-style in-heap multi-version store | The storage engine keeps **one** version of a row; versioning lives in the data model    |
| A versioned storage engine                  | "Multi-version" is expressed as **extra rows/nodes** by the data model layer             |
| An Oracle-compatible database               | Six scalars are *behaviourally* compatible; the file format and network protocol are not |
| A distributed database                      | Single instance. No RAC, no distributed transactions, no cross-workspace writes          |
| An in-database LLM runtime                  | The database never calls a model and never executes user code                            |
| A cross-user sharing platform               | No GRANT to other users, no ownership transfer, no share links — **permanently**         |

---

## 4. Design Principles

Three principles run through the entire design and explain most of the individual decisions.

**1. One engine plus table options.**  
ROWID, file layout, control files, WAL infrastructure, and the **page header** are identical for everything. Differences between tables collapse into **table-level options**. Page *bodies* are defined per page type, because format should serve access pattern — an index page must keep entries in key order for binary search, while a slot directory is unordered by construction. Forcing one structure onto both trades efficiency for tidiness.

> The line: **page header and everything recovery-related must be shared; page bodies may be optimised per access pattern.** Do not pay efficiency for consistency, and do not pay correctness for efficiency.

**2. The storage layer carries no version or transaction semantics.**  
Rows contain no version number, no timestamp, no transaction ID. Visibility is decided by Undo plus a snapshot. Consequence: rows are compact, and business-level versions (`memory.revision`, `config.revision`) are just ordinary inserts and in-place updates to the storage engine.

> The mistaken derivation to avoid: "memory is versioned, therefore the storage layer must be versioned." That leads to heap version bloat, muddled Undo reclamation, and a far more complex recovery protocol.

**3. Isolation lands at the file layer.**  
Per-workspace files, no sharing, no hard links, no cross-user deduplication. Isolation failure is a **release blocker**.

---

## 5. Workload Profile

Everything downstream is derived from this table.

| Characteristic     | Value                                  | Consequence                                                                     |
| ------------------ | -------------------------------------- | ------------------------------------------------------------------------------- |
| Read : write ratio | Read-dominant                          | The read path is the optimisation focus; the write path prioritises correctness |
| Write concurrency  | Limited; no hot-row contention         | Keep multi-writer correctness; **skip** sophisticated hot-spot machinery        |
| Read concurrency   | High                                   | Reads must be lock-free, concurrent and cacheable                               |
| Transaction shape  | Short; no long transactions            | Snapshot registration and Undo reclamation pressure is bounded                  |
| Single-write size  | Small; occasional large vectors / JSON | Cross-page protocol must exist, but is not the hot path                         |
| Data scale         | Medium per workspace                   | A high proportion of indexes can stay resident                                  |
| Read latency       | Sensitive                              | p99 read latency is the primary performance gate                                |
| Write latency      | Not sensitive                          | Durability wins                                                                 |

**Derived requirement:** the read path takes no row locks, does not block writers, and is not blocked by them.

**Scale envelope (drives two hard constraints):**

| Dimension           | Range                                                |
| ------------------- | ---------------------------------------------------- |
| Nodes per workspace | 10 thousand – 10 million (three orders of magnitude) |
| Edges               | ≤ 10 × nodes (average degree ≤ 10)                   |
| Vectors             | Present on *some* nodes; possibly none at all        |
| Page size           | **16 KiB**, fixed for the life of the instance       |

1. **Vectors must be an optional column** — a workspace with no vectors must allocate no vector files, indexes or memory.
2. **ANN indexes must be disk-based** — in the extreme, vectors reach 60 GB, which does not fit in a 32 GB baseline machine.

> Why 16 KiB and not 8 KiB: mainstream embedding dimensions (1536 / 3072, 6 KB / 12 KB as FLOAT32) would always straddle an 8 KB page. At 16 KiB they fit in a single page, demoting the cross-page protocol from hot path to exception.

---

## 6. Architecture

Deployment has a uniform access/control tier, a separate multi-threaded worker process **per private workspace**, and an independent read-only service for `public`.

| Boundary                    | Main responsibility                                       | Can touch                                           |
| --------------------------- | --------------------------------------------------------- | --------------------------------------------------- |
| Access tier                 | Authentication, request quotas, binding user and routing  | The current request and necessary auth info         |
| Control tier                | Workspace registration, start/stop, quotas, version state | Metadata; **no private-content query interface**    |
| Private worker              | SQL, transactions, private retrieval, assets              | Only its own workspace's files and state            |
| `public` service            | Public read-only queries and asset reads                  | The `public` workspace                              |
| `public` publisher identity | Publishing and maintaining public content                 | The `public` workspace, with no private read rights |


Workers are combined with distinct OS identities or an equivalent file-access sandbox, and **receive permission only for their own workspace directory**. They never inherit another workspace's file handles.

Host root, backup-media holders, and a compromised control plane are listed as separate **infrastructure trust boundaries**. Database-level permissions are not claimed to eliminate those capabilities.

Workers are managed by a supervisor that starts and stops them on demand; the number of live workspaces is budgeted, and idle processes may exit.

---

## 7. Workspace Isolation

### 7.1 The contract

User identity comes from the authentication result. An agent uses credentials held by that user. **A `user_id` in the request body is never trusted as identity.**

| Principal                        | Own private area                   | Other private areas               | `public` area                       |
| -------------------------------- | ---------------------------------- | --------------------------------- | ----------------------------------- |
| User and their agent credentials | Read/write within credential scope | **All access denied**             | Read-only                           |
| `public` publisher identity      | No private read capability         | Denied                            | Publish, delete, version management |
| Operations administrator         | Health, capacity, start/stop       | **No business-content interface** | Manage runtime state                |

Private tables, graphs, vector sets and assets belong to their workspace. **Owner is immutable.** There is no `GRANT` to other users, no share links, no cross-workspace foreign keys, no ownership transfer.

`public` is a **reserved workspace and data owner**, not a `PUBLIC` role composed of all users. Ordinary users cannot write to it, and private data is never automatically copied, promoted or published into it.

Joint retrieval runs against the private area and `public` separately and fuses results while preserving source, revision and score. The two workspaces **have no common commit clock**, so no cross-area atomic transaction or global snapshot is promised.

### 7.2 Five lines of defence — and what each actually blocks

This is the chapter most often misread. The distinction that matters is **"mis" versus "malice"**.

| Layer                        | Blocks                                                                                                                                                              | Does *not* block                           |
| ---------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------ |
| Process / OS isolation       | A workspace process cannot open another's files — **structural**                                                                                                    | Logic errors inside one process            |
| File layer                   | Sharing, hard links, cross-user dedup                                                                                                                               | Deliberate privilege escalation            |
| Page layer                   | **Cross-workspace misreads** — wrong file, wrong block (`workspace_ref`)                                                                                            | Deliberate privilege escalation            |
| Buffer-cache layer           | Buffer-pool key collisions (ROWIDs repeat across workspaces, so the key **must** include a workspace identifier)                                                    | Deliberate privilege escalation            |
| `public` filter + write path | Read: filters rows by session workspace. Write: direct DML is rejected outright; only the standard interface works. **This is access control, not fault tolerance** | Escalation *inside* a user's own workspace |
| Engine-layer authorisation   | Deliberate privilege escalation                                                                                                                                     | —                                          |

> The first four layers guard against **mistakes**, not against **people**. Summarising them as "we already have four layers of isolation" is exactly the wrong conclusion.

### 7.3 `workspace_ref` — depth, not cryptography

```
workspace_ref = H(workspace_id) truncated to 8 bytes
```

Computed **once** when the workspace is opened and then cached, so every page access costs a single 8-byte integer comparison. Zero overhead on the hot path.

| Scenario it protects against                                                                        | Realism                                                                      |
| --------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------- |
| **Bugs** in the isolation implementation (path-check bypass, wrong handle binding, cache-key reuse) | **Most realistic — the primary target**                                      |
| Operator/tool **mistakes** (restoring to the wrong directory, misplaced files)                      | Realistic                                                                    |
| **Deliberate injection** (writing A's page into B's file)                                           | Requires write access to both workspaces; hard to achieve under OS isolation |

**Explicitly not protected against:** a fully compromised process, host root, or backup-media holders — those are infrastructure trust boundaries.

> **Honest positioning:** `workspace_ref` is a **defence-in-depth and consistency check**, **not a cryptographic boundary**. It downgrades "silent cross-workspace data mixing" into "a detectable error". It should not be cited as *the* guarantee of isolation.

**Why not a key:** a key stored in the workspace's own file is also obtainable by anyone who can write that file — no additional defence. Stored at instance level, it must be distributed to every process (one compromise invalidates the whole instance) and would break backup restore onto a different instance. **Why 8 bytes and not 4:** at the target scale, 4 bytes collide (~1.2 % at 10,000 workspaces; guaranteed at 1,000,000).

---

## 8. On-Disk Layout

### 8.1 Hierarchy

```text
Instance
├── Global control file (2 copies)      Registry of managed files + filesystem pool
├── Buffer pool (instance-shared)       Partitioned into working sets, one writer thread each
├── Filesystem pool                     A set of mount points
│
└── Workspace (mutually isolated; failure domain converges here too)
    │
    ├── Primary location (on some filesystem in the pool)
    │   ├── Control file (2 copies)     This workspace's recovery anchor
    │   ├── redo (2 groups × 2 members) Group size fixed at creation
    │   └── data/
    │       ├── file 0   Metadata (the **data dictionary** — ordinary table structures)
    │       ├── file 1   Undo
    │       ├── file 2   Temp (not persisted; reset when the workspace is opened)
    │       └── file 3+  Data segments
    │           └── segment ── extent (8 pages = 128 KiB) ── page (16 KiB)
    │
    └── Parts scattered across the pool (may live on different filesystems)
        ├── Data files (file 3+)     Individually placed; auto-extendable; movable
        ├── assets/<v>/…             External objects, spread over **16 volumes**
        └── staging/                 Upload staging — must share a filesystem with its assets volume
```

> **A workspace is not a physical directory.** It is a **cross-filesystem namespace**, so its capacity ceiling is **the whole pool**, not the largest single disk in it.

### 8.2 Directory and file roles

```text
<workspace root> (primary location)   Root name is a server-generated opaque ID, never user input
├── control/           control01.ctl  control02.ctl
├── wal/               redo_g1_m1  redo_g1_m2  redo_g2_m1  redo_g2_m2
└── data/
      <ws>_meta        file 0   fixed small overhead, does not participate in the pool
      <ws>_undo        file 1
      <ws>_temp        file 2
      <ws>_data_NN     file 3.. data files, distributable across the pool
```

| File no. | Role     | Notes                                                                                                    |
| -------- | -------- | -------------------------------------------------------------------------------------------------------- |
| **0**    | Metadata | Data dictionary (dictionary tables, ordinary structure) + bootstrap pages. **Carries no user data rows** |
| **1**    | Undo     | Created only by tables that record Undo                                                                  |
| **2**    | Temp     | Sort/hash/tokenisation spill; not persisted, not backed up. Allocated per segment                        |
| **3..N** | Data     | Data segments, dynamically added                                                                         |

Three benefits: backup/restore can set policy by role (temp is excluded); user data can only live in file ≥ 3, so the ROWID address space is clean; quotas can be set per role.

The data file's full path is:

```text
<mount point of that filesystem in the pool>/<workspace root ID>/data/<ws>_data_NN
```

Same relative path, different mount point. Only the mount point varies with pool slot; naming and relative paths do not.

### 8.3 Two-level control files

|                 | Workspace control file                                            | Global control file                                                 |
| --------------- | ----------------------------------------------------------------- | ------------------------------------------------------------------- |
| Location        | `<ws>/control/`                                                   | Platform control directory                                          |
| Copies          | 2                                                                 | 2                                                                   |
| Content         | File registry, checkpoint position, redo sequence, format version | **Registry of database-managed files**                              |
| Update trigger  | **On log switch**                                                 | On workspace create/drop, on adding a data file (**low frequency**) |
| Recovery anchor | **Yes**                                                           | No (reconstructible from workspaces)                                |
| Private content | No (structure only)                                               | **No**                                                              |

**The control file must be independent of the tablespace** — recovery needs to know which files to open and where the checkpoint is; hiding that inside file 0 creates a circular dependency.

**The global control file is never on the commit critical path.** A workspace commit must not touch it, or you get cross-workspace coupling and a write hot spot.

**Layout (finalised):** the control file is **20 pages × 16 KiB = 320 KiB**, page-aligned:

```text
Page 0        File header (segment offset table + a fixed-offset single undo record)
Page 1        Fixed segments: workspace entry | checkpoint progress | redo entries | archive record
Pages 2–19    Data file record array: 1024 × 280 B
```

- Per page: **24 B header + body + 4 B trailer checksum**
- Data file record (280 B): `file_id` 2 B | `role` 1 B | `status` 1 B | `flags` 2 B | **size at creation** 6 B (blocks) | created-at 8 B | reserved 4 B | **full path 256 B**
- Checkpoint progress (48 B): checkpoint commit seq | checkpoint LSN | current commit seq | oldest snapshot commit seq | timestamp | reserved

Records fall into two reuse classes, mirroring Oracle's split by *reuse semantics* rather than *content*:

| Class          | Segments                                                                           | On overflow                                                                                |
| -------------- | ---------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------ |
| **Non-cyclic** | File header, workspace entry, checkpoint progress, redo entries, data file records | Refuse to add more (**never rebuild the control file**)                                    |
| **Cyclic**     | Archive records                                                                    | Ring-buffer over the oldest — subject to "an unarchived redo group may not be overwritten" |

**Update protocol** — one contiguous byte range (≤ 512 B) per update:

```text
1. Write the undo record (target offset + old value)     <- copy
2. Write the target byte range                            <- main data (in-place overwrite)
3. Write page 0's seq (+1)                                <- publication of this update
4. Clear the undo record (old_len <- 0)
```

All four crash points are decidable. Copies are made consistent by a monotonically increasing sequence number; copy A is written first, then B; on open, the valid copy with the higher sequence wins. If **both** copies are invalid, the workspace cannot start — an accepted design trade-off.

**Critical path:** control-file updates happen on log switch, checkpoint, archive, and file addition — never on commit. That is the precondition for using "dual copy + fsync" without slowing transactions.


### 8.4 Redo and archiving

- **Per workspace.** Redo records contain user data itself (row-level modification descriptions); sharing would leak.
- **2 groups × 2 members = 4 files.** Groups provide circular reuse; members provide mirror redundancy. Members in a group must be byte-identical in size.
- **Group size is set at workspace creation.** Default **256 KiB per group** (1 MiB across 4 files), range **256 KiB – 256 MiB**. After the workspace exists you may only *add* groups; you cannot resize existing ones.
- A second, independent lower bound: group size ≥ the largest single record. Records are bounded by a page, so this bound is 17 KiB — low and easy to satisfy. The real constraint is "one checkpoint cycle".

**Archiving preserves a continuous log chain**, and is the common precondition for point-in-time recovery, online backup and standby deployment. Without it, circular reuse of the redo groups breaks the chain and all of those capabilities fail at once. Hard rule:

> **A redo group that has not finished archiving may not be overwritten.**

Archiving is **per workspace**, because archived content contains user data just like redo. The archive destination must lie inside that workspace's controlled directory.

Finalised mechanism: a group has **two state axes** (runtime / archive); the switch protocol writes a switch record as the first record of the new group; the only reusability predicate is `INACTIVE ∧ (not archiving ∨ DONE)`. The archive thread is instance-level, and produces a byte-for-byte copy plus a 32-byte header, named by sequence, published atomically.

| Data                           | Archived?              | Consequence                                                                                |
| ------------------------------ | ---------------------- | ------------------------------------------------------------------------------------------ |
| `logging = full` / `redo_only` | Yes                    | Online backup and point-in-time recovery supported                                         |
| `logging = none`               | **No redo to archive** | Does **not** participate in backup/recovery; retention requires the offline migration tool |

### 8.5 Filesystem pool

The database maintains a set of **mount points** where data files may be placed. A workspace's files need not share a filesystem.

- The pool can grow and shrink. **Before removing a filesystem, no data files may remain on it** — otherwise those files escape database control while their recovery anchor stays with the database.
- **Data files can be migrated (MOVE) between filesystems.** The source file serves normally during the copy; only the switch briefly locks that workspace. **Migration does not change ROWID** (`file_id` is a logical file number, not a physical location), so indexes never need rebuilding.
- Before automatically adding a data file, probe the candidate filesystem's available capacity.

Consequence for control files: since filesystem placement became arbitrary, the **full path is stored** in the workspace control file. The earlier "don't store paths" design was possible only because file location was constrained to the workspace root; the pool reintroduced arbitrary placement and brought the design back to Oracle's situation (which does store paths, as `KCCDENAM`).

| Information                            | Stored in              | Nature                                                              |
| -------------------------------------- | ---------------------- | ------------------------------------------------------------------- |
| **The pool** (which filesystems exist) | Global control file    | Authoritative but **reconstructible** (inferred from path prefixes) |
| **Each data file's full path**         | Workspace control file | **Authoritative and self-contained**                                |

Mitigation for the reintroduced path risk: paths are **not user input** but a server-side decision at file creation; on open, the path is validated to fall under one of the pool's filesystems, with traversal and symlink checks. A tampered path therefore fails at open rather than being silently read.

### 8.6 External object (asset) layout

External objects are sharded by asset ID into a directory tree, with an extra **"volume"** level (16 volumes, determined by the first character of the ID). Paths remain fully derivable from the ID, but the **migration unit becomes a volume** rather than the whole tree.

Uploads go through staging → rename for atomic publication. One hard constraint follows:

> **Staging must be on the same filesystem as its assets volume.**

### 8.7 Clone and branch

A workspace is a **self-contained multi-file set**, which makes it a natural fit for **filesystem copy-on-write** (XFS `reflink`, btrfs) — cloning an entire workspace almost instantaneously into a **fully independent workspace** with its own directory, its own redo, evolving independently.

- **Consistency point:** freeze the source workspace → force a checkpoint → clone all files → unfreeze. The window is milliseconds; cloning **moves no data, only creates shared references**.
- **Administrator-only** (it reads another workspace's files), and **must never become a cross-user data-transfer channel**.
- Cloning is not merely "copying files". Three things must be reinterpreted: the data lineage identifier is inherited from the source; the LSN continues from the source's log sequence (otherwise idempotent page-skip decisions would wrongly skip replay); redo starts from zero. The clone is **self-describing about its lineage** (derived from whom, at which point) and needs **no extra recovery** on open.
- **Merging is not supported** — reconciling two workspaces' data and logs and defining conflict semantics would conflict with the "storage layer does not version" boundary. **Chained derivation is allowed**, with length limited by the management plane.

> **Deployment prerequisite:** workspace directories must live on a reflink-capable filesystem (btrfs, XFS with `reflink=1`). This is a **separate** filesystem requirement from "atomic page writes" — **XFS satisfies this one but not that one.**

---

## 9. Storage Engine

### 9.1 Tablespace, segment, extent, page

| Level      | Definition                                                              |
| ---------- | ----------------------------------------------------------------------- |
| Tablespace | One per workspace (1:1)                                                 |
| Segment    | A logical object's storage; has a **segment header page** as its page 0 |
| Extent     | **Fixed at 8 pages = 128 KiB**                                          |
| Page       | **16 KiB**, fixed for the instance lifetime                             |

Segments have two states, **LIVE / DEAD**: dropping a segment first invalidates it, and its space is reclaimed lazily.


### 9.2 Page format

**Only the header and trailer are uniform across all page types; the body belongs to each page type.**

```text
┌──────────────────────────────────────────────────────┐
│ Page header 68 B  (**uniform, immutable**)           │
│   Descriptor 32 B │ Transaction 32 B │ Space 4 B     │
├──────────────────────────────────────────────────────┤
│ Page body (**determined by page_type**)              │
│   Heap page      : slot directory + row area         │
│   Undo page      : slot directory + record area      │
│   Index leaf     : ordered entry array               │
│   Index branch   : ordered entries + leftmost child  │
│   Adjacency page : edges clustered by (src, edge_id) │
│   ANN page       : metapage / element / neighbor     │
├──────────────────────────────────────────────────────┤
│ Page trailer (**size determined by page_type**)      │
│   Ordinary page 4 B (checksum) │ Index leaf 16 B     │
└──────────────────────────────────────────────────────┘
```

**Descriptor (32 B)**

| Offset | Len | Field                                                                             |
| ------ | --- | --------------------------------------------------------------------------------- |
| 0      | 4   | `checksum` — CRC32C over the whole page (computed with this field zeroed)         |
| 4      | 1   | `format_version` — starts at 1                                                    |
| 5      | 1   | `page_type`                                                                       |
| 6      | 1   | `flags` — bit 0: page fully initialised; bit 1: contains cross-page row fragments |
| 7      | 1   | `mod_seq` — modification sequence, compared against the trailer copy              |
| 8      | 8   | `workspace_ref`                                                                   |
| 16     | 2   | `file_id` (10 bits significant)                                                   |
| 18     | 4   | `block_id` (28 bits significant, matching ROWID)                                  |
| 22     | 6   | `page_lsn` — LSN of the most recent modification (48 bits)                        |
| 28     | 4   | reserved                                                                          |

**Transaction area (32 B, containing 1 ITL by default)**

| Offset | Len | Field        | Width rationale                                                                                                                                                                                                                                                  |
| ------ | --- | ------------ | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| 32     | 2   | `itl_count`  |                                                                                                                                                                                                                                                                  |
| 34     | 6   | reserved     | `itl_max` lives in the segment header                                                                                                                                                                                                                            |
| 40     | 6   | `txn_id`     | **Three-part: `usn 8 │ slot 8 │ wrap 32`.** Only required not to repeat within the instance lifetime — it may wrap. Its job is **location**, not ordering. This is why it is encoded in three parts: it lets the transaction-table slot be **computed directly** |
| 46     | 6   | `undo_ptr`   | **Isomorphic with ROWID**: `file_id(10) + block_id(28) + slot(10)`                                                                                                                                                                                               |
| 52     | 6   | `commit_seq` | **Globally monotonic within the workspace, never reused** (the SCN analogue). 48 bits at 1000 commits/s lasts 8,900 years. Its requirement is the **opposite** of `txn_id`'s: the predicate `commit_seq < oldest snapshot` must never wrap                       |
| 58     | 2   | `lock_cnt`   | Rows locked in this block by this transaction — the ITL slot reclamation condition                                                                                                                                                                               |
| 60     | 1   | `flags`      | free / active / committed / rolled back                                                                                                                                                                                                                          |
| 61     | 3   | reserved     |                                                                                                                                                                                                                                                                  |

Two core roles of the ITL:

1. **Visibility determination is self-contained within the block.** `commit_seq` lives in the ITL, so reading one page answers "did the transaction that changed this row commit, and at what sequence?" — **no global transaction status table needed**.
2. **Row locks are carried by the ITL, not a global lock table.** A row's lock state *is* the ITL entry its `itl_slot` points to. No memory overhead, no global contention point, and crash recovery is consistent by construction.

`INITRANS = 1` by default — write concurrency is low and one slot suffices. Slots extend **dynamically** up to `itl_max` (segment-level attribute; default 1, **maximum 32**; 32 slots = 812 B of header = 5.0 % of the page). When `itl_max` is reached with no free slot, the transaction **waits** — it never fails silently.

> **Latch vs lock.** A **latch** protects memory structures (buffer pages and chains, the WAL append position, temporary pools); it is held for a single page access, and **while holding a latch you may not wait for a transaction, perform file I/O, or block on the network**. A **lock** protects business data (rows — including vertex rows, edge entries and dictionary rows); it lives in the page's ITL, is held until transaction end, participates in the deadlock graph, and **defaults to waiting indefinitely** (configurable timeout, plus cancellation and deadlock detection).

**Page types (14)**

| Value | Type                | Body                                               | Located in                  |
| ----- | ------------------- | -------------------------------------------------- | --------------------------- |
| 1     | Heap table page     | Slot directory + row area                          | file 3+                     |
| 2     | Index leaf page     | Ordered entry array + trailer doubly-linked list   | file 3+                     |
| 3     | Index branch page   | Ordered entries + leftmost child pointer           | file 3+                     |
| 4     | Index root page     | Same as branch — separate value only for dispatch  | file 3+                     |
| 5     | Adjacency page      | Edges clustered by `(src, edge_id)`                | file 3+                     |
| 6     | ANN index page      | metapage / element / neighbor                      | file 3+                     |
| 7     | Segment header page | Segment type, table options, extent list, HWM      | Segment's first page        |
| 8     | Bitmap page         | Extent allocation bitmap                           | Head of each file           |
| 9     | Undo page           | Slot directory + undo record area                  | file 1                      |
| 10    | Temp page           | Same as heap page                                  | file 2                      |
| 11    | File header page    | File identity, role, format version, current size  | Block 0 of each file        |
| 12    | Bootstrap page      | **Format permanently fixed**                       | file 0 block 1 (two copies) |
| 13    | REDO page           | Own header + record stream; records may span pages | redo files                  |
| 14    | Control file page   | Own header + own undo                              | Control files               |

**Slot directory (data / undo pages only, 2 bytes per slot)**

```text
Bits 15–2 (14 bits) : row data start offset (0–16383, exactly covering a 16 KiB page)
Bits  1–0 ( 2 bits) : state — 0 free / 1 normal row / 2 forwarding pointer / 3 fragment head
```

Row length is not stored in the slot — it lives in the row header. Storing `(offset, length)` would need 4 bytes, i.e. ~4 KB for 1023 slots (25 % of the page) versus 2 KB (12.5 %). **Slot limit 1024**, coupled with the 10-bit `row_id` in ROWID — both must change together.

**Trailer.** 4 bytes of trailer checksum for ordinary pages; **16 bytes for index leaf pages** (`link_prev` 6 + `link_next` 6 + checksum 4); branch/root pages get only the 4-byte checksum, because range scans follow the leaf chain only and branch pages are always traversed top-down with no sibling relationship.

The trailer checksum stores copies of key header fields (`page_type` + `mod_seq` + low bytes of `page_lsn`). Comparing head against tail detects a **fractured block** — "only half was written". This is stronger than a fixed sentinel, which can only detect a missing tail; head/tail comparison also catches "head is new, tail is old". Boundary condition: head/tail match does **not** prove the data is intact — that is the `checksum`'s job. **The two are complementary, not substitutable.**

**Free space and PCTFREE.** Row data grows upward from the page bottom while the slot directory grows downward, so free space is between them. **Defrag** compacts live rows toward the page end when free space is fragmented; it must update all slot offsets and is WAL-protected. Trigger rule (finalised): **"contiguous free space insufficient but total free space sufficient" — no extra threshold needed**, since the condition itself guarantees that compaction will make room.

### 9.3 Row format

Three encoding principles govern the row layer, and the storage engine carries no versioning:

**Row header** (variable-width fields, NULL bitmap, etc.) plus **row migration** and **cross-page rows**. When a row grows and no longer fits on its page, the original slot becomes a **forwarding pointer** — only 6 bytes holding the new ROWID, no row header and no `itl_slot`. Its transaction information comes from the row it points to.

**Cross-page rows** use a **row fragment chain** with a stable entry point and recoverable links. JSON and high-dimensional vectors can exceed one page and must be part of this protocol.

**Long text: inline fragment chain, no TOAST.** Because redo records are split by page, long text can be stored inline via a fragment chain, so no out-of-line TOAST mechanism is required. Chain limit (finalised): **64 fragments, i.e. a single value up to about 1 MiB**. Anything longer should be an `ASSET_REF` asset, not a database value.

**Deletion and slot reuse:** deletion sets a delete flag in the row header, and index entries are maintained together with the delete/key-update transaction (delete removes, rollback restores). Once committed, the slot is immediately reusable. This is why **ROWID contains no generation number**: there is no window in which an index entry outlives the row it points to.

**Storage-layer non-versioning, restated:** ordinary updates modify the current row in place and push history into Undo. The full old version is *not* kept in the main heap per update. No ASTORE-style version organisation. No LSM tree as primary storage.

### 9.4 ROWID

```text
ROWID = 48 bits = 6 bytes
        file_id   10 bits  -> 1024 files (relative number within the tablespace)
        block_id  28 bits  -> 268,435,456 blocks x 16 KiB = 4 TiB per file
        row_id    10 bits  -> row number 1..1023 (0 reserved for "none")
```

| Item              | Rule                                                                                                                                                                                                                                                                                |
| ----------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Capacity          | 4 TiB per file; 1024 files per tablespace = **4 PiB**                                                                                                                                                                                                                               |
| Generation        | **Not included**                                                                                                                                                                                                                                                                    |
| Scope             | **A relative address within the tablespace** — different workspaces will produce identical ROWIDs                                                                                                                                                                                   |
| Shared structures | Buffer-pool keys, logs, diagnostics and audit **must carry a workspace identifier separately**                                                                                                                                                                                      |
| User-visible      | **No** — must not be used as an external persistent reference or business identifier. The reason is **not** row migration (forwarding pointers keep it stable) but **slot reuse**: after a committed delete the slot is reusable and an old ROWID may point at a different, new row |
| Row locks         | **Located using ROWID** — row migration stays stable via the forwarding pointer, and within a lock's lifetime the row cannot be deleted and the slot reused (deletion also requires the lock)                                                                                       |

**Why `workspace_ref` is described as "data lineage root", not "current workspace identity":** a cloned workspace inherits the source's `workspace_ref`, because its data genuinely originates from the same lineage. This distinction was invisible before cloning existed and is mandatory after it. The question it answers is: "does this page belong to the data lineage I am opening?"

### 9.5 Indexes

**B+Tree** supporting unique keys, composite keys and range access. Candidates fetched from the index **re-check visibility** on the heap. Index entries carry **no transaction state** — only a key and a ROWID — so all visibility determination happens at heap lookup.

**Known and accepted behaviour:** under Read Committed, rows concurrently deleted after a statement begins may be **missed** by an index scan (the index entry is already gone, though the row was visible when the statement started). This is an inherited trade-off of the same model class (Oracle behaves the same way), **not a defect**. It **must be explicitly asserted as "allowed"** in the test baseline, or it will be repeatedly investigated as a random bug.

**Graph edges are clustered by `src`** on adjacency pages, with B+Tree out-edge, in-edge and selected property indexes.

**ANN index pages** hold fixed-length slots for elements and neighbours. Two deliberate differences from pgvector: ANN metadata is merged into the **segment header page's type-extension area** rather than living on index page 0 (so opening a segment dispatches behaviour without consulting a directory); and "fixed-length" means two different things — adjacency edges are **variable-length** (they carry a `label`) while ANN slots are **fixed-length** (determined by dimension and `m`).

### 9.6 Vector storage summary

- Vectors are a **column type**, pgvector-style, not a separate collection: `VECTOR(n)`, with the dimension in the type.
- **Optional column only** — a workspace with no vectors has zero overhead.
- The distance metric is determined by the index's operands (L2 / cosine / inner product).
- Model metadata (`embedding_model`, `model_revision`) is attached at the **column level** to prevent cross-model mixing (pgvector itself does not track models).
- Physical encoding: contiguous **IEEE 754 FLOAT32**, little-endian, no header — **not the same thing as the scalar `FLOAT32` column**.
- Vectors exceeding one page go through the row-fragment chain.
- `halfvec` (half precision) is reserved as a later optimisation, not a V1.0 requirement.
- **The raw vector is authoritative data; indexes are rebuildable.**

---

## 10. Table Types & Storage Options

### 10.1 Options

```text
transactional : bool                     participate in explicit multi-statement transactions
logging       : full | redo_only | none
update_mode   : in_place | append_only
retention     : none | <duration>        TTL
version_keep  : none | <count>           versions kept, auto-evicted beyond
cleanup       : none | segment_drop | row_delete
embed         : none | async             automatic vector derivation
                                         (deterministic derivation, rebuildable)
```

### 10.2 Five table flavours

| Table type          | transactional | logging   | update_mode | Other                                                              |
| ------------------- | ------------- | --------- | ----------- | ------------------------------------------------------------------ |
| Ordinary relational | Yes           | full      | in_place    | —                                                                  |
| Config              | No            | redo_only | append_only | `version_keep`, inline eviction on insert                          |
| Session             | No            | **none**  | append_only | TTL + **whole-segment drop**                                       |
| Graph data          | Yes           | full      | in_place    | Edges clustered by `src`; vertex tables set `table_opts.graph = 1` |
| Memory              | No            | redo_only | append_only | `version_keep`                                                     |

**One page format for both append-only and in-place tables.** `update_mode = append_only` still uses the same heap page format; only the space-management policy differs. Introducing a second page format would violate "one engine".

### 10.3 The logging boundary

| Object                                                            | Produces redo?     | Reason                                                                                                                      |
| ----------------------------------------------------------------- | ------------------ | --------------------------------------------------------------------------------------------------------------------------- |
| **Data pages**                                                    | No                 | For append-only tables, torn pages occur only at the **append frontier**, so loss is limited to the most recent few records |
| **Page allocation bitmap, data dictionary, segment header pages** | **Yes, mandatory** | Damage to this metadata renders the **entire tablespace unusable** — not "a few lost records"                               |

### 10.4 Where session data lives — three tiers

The judgement is three questions asked together: **does it need transactions and visibility? does it need to be searched? how big is it?**

| Content                                         | Stored in                            | Rationale                                                                                                          |
| ----------------------------------------------- | ------------------------------------ | ------------------------------------------------------------------------------------------------------------------ |
| **Conversation messages** (text)                | **Session table**                    | Must be searchable ("how did we solve this last time?") and bounded. Every row carries `agent_id` and `session_id` |
| **References to tool output**                   | **Memory table's `task_checkpoint`** | Small and critical — **recovery depends on it**                                                                    |
| **Tool output itself / intermediate artefacts** | **External asset (`ASSET_REF`)**     | Large, does not need searching                                                                                     |
| **Distilled memories**                          | **Memory table**                     | See the memory model                                                                                               |

The hardest reason is redo: **every byte in a table enters redo.** A 10 MB tool output inside the database means "every commit waits on those 10 MB". `logging = none` saves mainly the commit-time `fsync` wait, not the CPU of writing the log.

Layering closes because **recovery does not depend on session text**: session tables are `logging = none`, so the conversation text may be dropped, while recovery relies on `task_checkpoint` in the memory table (`redo_only`, logged) — which is precisely why the memory model requires a **recovery cursor**.

**Two must-state consequences:**

1. **"Crash before extraction ran" means that stretch of conversation never becomes memory.** Not a defect — it is the concrete shape of that trade-off.
2. **`retention > worst-case extraction latency`** is a hard constraint, and the two values live in different domains (TTL on the storage side, extraction latency on the agent side), so it must be written down explicitly or the two will be tuned into conflict.

Also: **the extraction watermark cannot live in the session table**, or it is lost along with it. **Droppable data must not carry non-droppable progress.**

---

## 11. Transactions & Recovery

### 11.1 Isolation model

The first release provides **Read Committed statement snapshots**, multi-writer transactions, row locks, statement-level rollback, transaction rollback and deadlock detection.

**Snapshot uses a commit sequence; WAL uses LSN. The two must never be mixed** (enforced at the type level).

**The read path takes no row locks, does not block writers, and does not depend on write-path progress.**

### 11.2 WAL rules

1. Write Undo and the log description first, then modify the protected data page.
2. Before a data page is persisted, the log corresponding to its `page_lsn` **must already be durable**.
3. **The success response to a commit must come after durable confirmation of the commit log** (group commit allowed).
4. Snapshot uses the commit sequence, WAL uses LSN — **never mixed**.

**Undo must itself be protected by redo.** This is a precondition of recovery correctness, not an optimisation:

1. When a transaction modifies a row, the before-image is written to an **undo page** — and those pages may still be in the buffer, so they are lost along with data pages in a crash.
2. Recovery's third phase (rollback) relies on exactly those before-images — **if Undo itself is lost, incomplete transactions can never be rolled back**.
3. Therefore redo must be able to rebuild undo pages: modifications to undo pages are redo records too.

"Undo must be persisted before data pages" follows automatically from log ordering: a modification produces two page changes — first "modify undo page" (R1), then "modify data page" (R2) — so `R1.LSN < R2.LSN`. Logs are written in order, so when R2 is durable, R1 already is. No separate write-ahead-undo mechanism is needed; conversely, **if Undo did not enter redo, this guarantee breaks with no remedy**.

**Excluded design:** "Undo exists only in redo, never on undo pages", with rollback scanning the log. Rejected because redo groups are cyclically reused — a long transaction's early Undo would be overwritten before its own rollback completes — and archived logs are an offline recovery path, unusable for online rollback.

### 11.3 Commit protocol

**Deferred block cleanout, and specifically the *deferred-logging* variant.** The standard variant would have `SELECT` write blocks, which violates "the read path must not produce synchronous writes". This is not an optimisation — it is a hard consequence of that principle.

```text
1. Allocate this commit's sequence number; write the commit record into the log stream
2. Update the transaction table slot: mark committed, store that sequence   <- "committed" becomes externally true here
3. Release locks and wake waiters — release and step 2 are the same action; only the wake-up is separate
4. Wait for the log to be flushed, then respond to the client
     --- above is "commit"; below is "cleanup", order-independent and deferrable:
5. Walk the in-memory list of blocks this transaction modified
     block still in the buffer pool     -> write commit_seq into its ITL, **no redo generated**
     block no longer in the buffer pool -> ignore; the first later DML will clean it
     block already modified by someone  -> ignore, same as above
```

**Ordering 1 → 2 → 3 is not arbitrary:**

| Order             | Why                                                                                                                                                                                                                                                                                                                                        |
| ----------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| **1 before 2**    | Once "committed" is visible (2), others may **write and commit based on it**. If its commit record had not yet entered the log stream and the system crashed, roll-forward would not contain it while later transactions' commits might be durable — **a broken dependency chain**. Record entry precedes visibility, and the chain closes |
| **2 before 3**    | A woken waiter's first action is to read the slot and judge "committed". If the wake-up preceded the marking, it would fall back to sleep — waiting for a release that will never come again                                                                                                                                               |
| **4 may be last** | The log is a single ordered stream: a later record's flush necessarily covers an earlier one. Waiters already continue after 3 — this is the payoff of group commit                                                                                                                                                                        |

**Crash between 1 and 2:** the commit record is already in the log stream, so recovery judges the transaction **committed** and repairs the marking — there is **no "half commit"**.

**Why step 5 generates no redo:** cleanout is **re-derivable** — it merely copies an already-determined `commit_seq` from the commit record into the ITL. On roll-forward after a crash, the block is either replayed or its ITL is still "active"; both cases can be completed from the commit record in the log. **A re-derivable idempotent action does not need its own log.**

**Why step 5 generates no undo:** a failed cleanout costs nothing — do it again. Cleanout is not a data modification, so rollback does not need to undo it.

The block list **may be bounded** — overflow entries are simply dropped and those blocks fall back to standard deferred cleanout. **Correctness does not depend on the list being complete.**

### 11.4 Checkpoints and recovery

Cache policy is **steal + no-force**, so recovery must handle both redo and undo. Recovery has three phases:

1. **Analysis** — rebuild the transaction state table and dirty page table from the most recent checkpoint; determine the redo start point.
2. **Redo** — replay from the redo start point; skip changes already contained, judged by `page_lsn` (**idempotent**).
3. **Undo** — apply Undo backwards for incomplete transactions. **The inverse operation itself writes redo**, which is what makes it re-entrant.

**The order may not be reversed: redo first, then undo.**

The redo phase must replay **all** modifications, including transactions that had not committed at the crash point. This is not an oversight — the instant before the crash is the only self-consistent state and the only moment when the undo chain is complete.

- If redo skipped uncommitted transactions' changes, data pages would stop mid-way *and the undo chain itself would be only half written* — rollback walks the chain backwards and would find it broken.
- If undo ran before redo, undo would need to read undo pages that may not have been rebuilt yet.

> Redo protects committed data; undo protects uncommitted data. The modifications of uncommitted transactions must be rebuilt by redo, precisely because **only after rebuilding can they be undone**.

Recovery is complete only after both steps: redo returns the workspace to "the instant before the crash" (physical consistency); undo returns it to "only committed transactions" (logical consistency).

**V1.0 choice: the workspace opens only after undo completes.** Oracle opens the database after cache recovery and lets SMON undo in the background — our consistent-read machinery would support that too, but V1.0 takes the simpler path: a single workspace with low write volume leaves limited uncommitted work, and "open then undo in background" would require recovery and normal read/write activity to operate concurrently on the same undo pages and transaction table, greatly expanding the test surface. Introducing it later is a pure increment with no format change.

**Checkpoint style is incremental** — no "stop everything and flush all". The boundary for redo group sizing derives from this. The buffer pool is instance-shared, partitioned into working sets, with one writer thread bound per partition; a workspace is statically bound to a partition, so advancing one workspace's checkpoint involves exactly one writer thread.

**Recovery is per workspace.** Workspaces are opened **on demand**: one workspace needing recovery, or failing to open, does not impede the instance or the other workspaces.

**Commit sequence scope (finalised):** each workspace has **its own** counter, which is **incomparable across workspaces**. There is no path that compares them, so Oracle's SCN headroom problem simply does not exist here. Residual risk is a single workspace's sequence approaching the 48-bit ceiling through an abnormal growth rate (e.g. a runaway retry loop): the response is a growth-rate sanity check against wall-clock time, then an alert and finally **refusal to allocate** — never a silent continuation. For `public`, alert only, no refusal.

> One exception worth stating: **`public` cannot be rebuilt.** An ordinary workspace whose sequence truly runs out can be rebuilt (export → rebuild → import) to reset it, but `public` holds instance-level management metadata and has no such path. Fortunately `public` carries only low-frequency management operations, so its sequence grows inherently slowly.

### 11.5 Per-table durability guarantee after a crash

| Table type            | Guarantee                                                                                                                   |
| --------------------- | --------------------------------------------------------------------------------------------------------------------------- |
| `logging = full`      | Confirmed commits must survive; uncommitted changes invisible                                                               |
| `logging = redo_only` | Same, but **no rollback capability** (the table itself has no multi-statement transactions)                                 |
| `logging = none`      | **May lose recent writes and may contain torn pages** (detected by checksum + trailer check; that page's data is discarded) |

---

## 12. Consistent Read & Visibility

This chapter assembles the parts — ITL, row header, undo, commit sequence — into one machine answering: *what actually happens when a row is read?*

### 12.1 The snapshot is a single number

|                         |                                                                                                      |
| ----------------------- | ---------------------------------------------------------------------------------------------------- |
| **What it is**          | **A commit sequence S** — the highest commit sequence committed when the statement began             |
| **Where it comes from** | The workspace's **current commit sequence** (an in-memory counter; the control file persists a copy) |
| **Where it lives**      | **In memory only** — in the statement's execution context. Not on disk, not in a page, not in redo   |
| **Registration**        | Registered into the **oldest snapshot set** at statement start, deregistered at statement end        |

"One number is enough" is the cheapest decision in the design: the commit sequence totally orders **all** versions within a workspace, so "visible or not" needs only an integer comparison — no version chain, no transaction status table, no extra index.

It is possible **because there are no cross-workspace transactions**; with them, one number could not hold the global order.

**The snapshot takes no locks and does not block writes** — it is just a string of digits in the reader's hand, and **the writer does not know it exists**.

> **Read-only statements take a snapshot too** — otherwise two reads within one statement could straddle a commit and see self-contradictory results.

### 12.2 Visibility determination — three steps

```text
1. Read the row header -> itl_slot (1 byte)
     0xFF  -> the row is not versioned by any transaction (forwarding pointer class) -> VISIBLE
     i     -> continue

2. Read ITL[i], dispatch on flags
     free                -> the slot is unused                       -> VISIBLE
     committed / rolled  -> the commit sequence is accurate          -> go to 3
     active              -> STATE UNKNOWN - genuinely uncommitted, or
                            committed-but-never-cleaned-up            -> go to 2'

2'. Use the ITL's txn_id to locate the transaction table slot DIRECTLY
     wrap matches + committed  -> take the accurate commit_seq        -> go to 3
     wrap matches + active     -> genuinely uncommitted               -> NOT VISIBLE -> 12.3
     wrap mismatch (slot reused) -> the old transaction must have committed
                                    and its undo reclaimed
                                    => commit_seq < oldest snapshot <= S -> VISIBLE

3. Compare commit_seq with S
     commit_seq <= S  -> VISIBLE, use the version on the page
     commit_seq >  S  -> NOT VISIBLE (it is later than my snapshot)   -> 12.3
```

Step 2' happens only when a block was never cleaned up, and **it does not write the block** — the property bought by choosing the deferred-*logging* cleanout variant.

So "visibility determination is self-contained within the block" needs a qualifier:

| Block state                               | Cost of determination                                                                        |
| ----------------------------------------- | -------------------------------------------------------------------------------------------- |
| **Cleaned** (touched by DML since commit) | **Entirely within the block** — two integer comparisons, no other structure touched          |
| **Not cleaned**                           | **One extra transaction-table access** — a direct addressing, not a search; still very cheap |

The conclusion "no global transaction status table is needed" stands: step 2' uses **that undo segment's own transaction table** (one per workspace per undo segment), and `txn_id` makes it a **direct addressing**. **Nowhere does anything need to "scan all active transactions".**

### 12.3 Reconstruction — applying Undo to a copy

When steps 2/3 say "not visible", the reader needs an **earlier version**. The method is to **apply undo to a copy**, leaving the current block untouched in place (the official PostgreSQL term is a CR clone).

The crucial point is that it walks back **segment by segment, not in one jump**:

```text
Current block -> ITL[i] belongs to T2, commit_seq > S
   Undo T2's changes to this block
     |- Row before-image            : rows changed by T2 are restored
     \- **ITL overlay**              : ITL[i] is restored to what it held before T2 took it
          -> that recovers T1 and its UBA
   Judge T1 -> still > S -> continue undoing
        \- obtain the version as of S
```

This single picture explains four things that look dubious but hold:

|                                                       |                                                                                                                                                                                               |
| ----------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Why the row header holds only a 1-byte `itl_slot`** | Reading a "new occupant" **is not an error signal but the correct starting point** — history is covered by undo, not by marks on the row                                                      |
| **Why ITL slots can be reused at any time**           | **The action of overwriting an ITL has its own undo**, so reuse need not make way for a reader's history                                                                                      |
| **Why an "ITL overlay" operation must exist**         | Without it, the walk back **breaks at the moment the slot was reused**                                                                                                                        |
| **Why row header bytes also enter undo**              | The starting point must be reversible too — otherwise after rollback the byte points to a released slot and an earlier committed version would be treated as "unversioned" and shown directly |

Even if T2 never modified *this* row (it modified only another row in the same block), its changes to the **block's transaction information** must still be undone. So **"each row has its own independent old-version pointer" is a wrong mental model.**

**Row migration and cross-page rows on this path.** A forwarding pointer has only a 6-byte new ROWID and no row header or `itl_slot`; its transaction information comes from the row it points at. Both records are written by the same transaction (migration = delete at the old location + insert at the new one), so the new row's ITL is the chain's transaction information. When the forwarding pointer itself is later updated, the `forwarding pointer update` undo operation restores the old pointer and the walk continues to the previous version's location. **The chain can therefore be arbitrarily long, with every segment protected by undo.** For cross-page rows, each fragment is its own undo record and `op` is recorded per fragment, while the `rowid` field always records the **head fragment's** ROWID, so "which fragments to undo" follows from chain order.

> **Meaning of `itl_slot = 0xFF`:** this row is not versioned by any transaction. Its domain is exactly two cases, and neither needs an ITL lookup:
>
> | Case                                   | Why `0xFF`                                                                                                                    |
> | -------------------------------------- | ----------------------------------------------------------------------------------------------------------------------------- |
> | **Forwarding pointer**                 | It has **no row header** — the body is just a 6-byte new ROWID. Its transaction information comes from the row it points at   |
> | **An undo record inside an undo page** | Transaction information is at **page level** (`ITL[0]`), **not row level**. Storing a copy in every record would duplicate it |
>
> `0xFF` does **not** mean "already cleaned" — this design has **no row-level cleanout** (no commit sequence is written into rows). Every inserted, deleted or updated data row points to some ITL slot, **with no exceptions**. That "no exceptions" rule is the basis of determination: a reader seeing `0xFF` knows this row **needs no transaction judgement**, rather than "needs it but the information is gone". **The two are worlds apart** — the latter must raise an error, the former is directly usable.

### 12.4 Current reads — the write path takes no snapshot

The `WHERE` evaluation of `UPDATE` / `DELETE` **must not take a snapshot** — it wants the **latest committed version**. Judging by an old snapshot would mean modifying a row someone else already changed.

|           | Snapshot read (12.1)                 | **Current read (this section)**                        |
| --------- | ------------------------------------ | ------------------------------------------------------ |
| Basis     | Commit sequence S at statement start | **Current page content** + ITL commit state            |
| Used by   | `SELECT`                             | `UPDATE` / `DELETE` targeting                          |
| Lock wait | Never waits                          | **Does wait**, and consequently restarts the statement |

Having found a row, it must be locked — implemented simply by **occupying an ITL slot**, with no global lock table.

**After a lock wait, the predicate must be re-checked:** the row that was waited on may already have been changed by someone else, so a condition that used to hold may no longer. Re-check failure restarts the statement — **Halloween protection** (a statement's own inserts must not be seen twice by its own scan) is covered by the same rule.

**Deadlock** is determined from conflict counts and the wait graph; the resolution is to **roll back and restart the statement that triggered the deadlock** — statement-level, following Oracle's `ORA-00060` approach, with the rest of the transaction preserved. Detection follows Oracle's method: triggered when the wait exceeds a threshold (default 3 s) plus cycle detection; the victim is the transaction that has modified the fewest rows. The detector **reads the wait structure lock-free**, tolerating momentary imprecision and catching it next round, rather than introducing a new global lock — which would turn "detecting deadlock" into a contention point itself.

**Object locks (DDL)** are just row locks on dictionary rows (`obj$` / `tab$`) — no new lock type. Serialisation against concurrent DML uses in-memory registration per object, so the hot path never touches a page. The registration and the "DDL in progress" flag are mutually excluded by the **same per-object latch**.

### 12.5 Oldest snapshot set

It is the **only input to undo reclamation**, so at runtime it must be able to answer "what is the minimum?" at any moment.

|                  |                                                                                                                                                                      |
| ---------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Where**        | **One per workspace, in memory** — same domain as the commit sequence                                                                                                |
| **Structure**    | Small and ordered by S (min-heap or sorted list), taking the minimum in O(1); statement counts are low                                                               |
| **Registration** | Statement start / statement end — **only these two places modify it**                                                                                                |
| **Persistence**  | Its minimum is written into the control file's checkpoint progress at checkpoint time, used during recovery to decide whether an undo chain can be walked to the end |

When the set is empty the minimum is "the current commit sequence" — no active snapshots means nobody needs an old version, so undo can be reclaimed all the way up. It **must be per workspace**, because undo is per workspace (file 1) and so is the commit sequence.

### 12.6 Detecting "snapshot too old"

Undo reclamation has two sources; **only the first actually happens** (undo already reclaimed). The second — transaction table slot reuse — cannot occur under our stricter reuse condition; readers can instead reach a definite conclusion (step 2' above).

So this guards exactly one thing: **undo is gone**. And it will happen — the canonical case is a query running for ten minutes during which the row was repeatedly modified and then deleted.

| Detection point                  | Criterion                                                                                                                                                 | Cost                                     |
| -------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------- | ---------------------------------------- |
| **When acquiring the snapshot**  | Compare against the undo reclamation watermark; if the S I want is outside the effective range, fail now                                                  | **One comparison** — the preferred point |
| **While walking the undo chain** | The next record needed no longer belongs to this transaction's chain (the position `prev_undo` points at has been reused, detected by the `txn_id` check) | One check                                |

The first row is new: rather than letting a statement run halfway before discovering that history is broken, judge upfront whether it can still be satisfied. **One comparison's cost buys moving the error from "halfway through" to "statement start".**

Handling: when space is exhausted, declare **the oldest snapshot** expired; its holder errors on the next determination, and the reclamation watermark advances. **Sacrifice the reader, preserve the writer.**

> **Never degrade silently.** Every detection returns an explicit error. **Better to fail than to return a wrong historical version — failure is recoverable, silent corruption is not.**

---

## 13. Data Types

Six scalars retain **semantic compatibility constraints** (CHAR, VARCHAR2, NUMBER, INTEGER, DATE, TIMESTAMP). Type compatibility is a **behavioural contract** across declaration, value range, assignment, conversion, comparison and client round-tripping — internal byte encoding is not required to match.

Key points:

- **NUMBER is not carried as `double`**; a bare NUMBER is not normalised to NUMBER(38,0); the internal integer fast path is only an optimisation.
- **INTEGER means NUMBER(38,0)** and must not degrade to a 32/64-bit machine integer.
- SQL empty strings follow character rules, but **a JSON empty string keeps its document semantics**.
- Comparison, hashing, index keys, constant folding and client encoding **must all agree** — compatibility cannot be applied only at input time.

Extension types add BOOLEAN, UUID, FLOAT32, FLOAT64, TIMESTAMP_TZ, JSON, VECTOR and ASSET_REF, each with its own range and conversions. **Full compatibility is not claimed.** Time events are stored as UTC instants, preserving the original time zone where needed; DATE/TIMESTAMP remain timezone-less.

---

## 14. JSON & Configuration Versioning

JSON uses a **verifiable internal document representation** supporting objects, arrays, strings, exact numbers, booleans and null, and **explicitly distinguishes field absence, JSON null and SQL NULL**.

**Numbers must not be silently converted to lossy floating point during SDK round-trips.**

The P0 phase freezes the duplicate-key policy and defines Unicode, numeric range, maximum depth, node count and document byte limits. Path extraction, existence tests, scalar comparison, bounded array access, full replacement and controlled partial modification are provided. Partial modification happens inside the database transaction; re-encoding the JSON and using cross-page rows is allowed.

Configuration records contain `config_id`, `revision`, `schema_id`, `payload`, `content_hash`, `created_at` and an active flag.

- **Config revisions are immutable**; switching is conditional on an expected revision; old versions are retained and rollback only switches the active reference.
- **Secrets in configuration use secret references** and are never stored in ordinary JSON bodies or logs.
- Workflows, tool parameters, prompt templates and model configs are **stored as data only** — the database never loads code or executes instructions based on them.

---

## 15. Memory Model

**Mid-term memory** centres on tasks and sessions: task goals, checkpoints, phase conclusions, tool-result references, to-dos and a recovery cursor, grouped by `task_id` and `session_id`, with a retention period.

**Long-term memory** holds confirmed facts, preferences, experience, knowledge fragments and entity relations, emphasising **provenance, validity time, versioning and forgettability**.

| Object            | Key fields                                       | Purpose                                            |
| ----------------- | ------------------------------------------------ | -------------------------------------------------- |
| `memory`          | memory_id, kind, state, revision, body, metadata | The memory and its active version                  |
| `memory_version`  | revision, source, valid_from, valid_to, hash     | History and validity intervals                     |
| `task_checkpoint` | task_id, step, revision, payload, asset_refs     | Interruption recovery and conditional update       |
| `source_record`   | source_id, source_kind, trace_id, model_version  | Provenance and evidence tracking                   |
| `derived_link`    | source_id, derived_id, relation, revision        | Dependencies for summaries, chunks, vectors, graph |

Memory states include at least candidate, confirmed, superseded, expired and deleted; transitions retain the operator and reason.

**Key rules:**

- A memory update **creates a new business revision**; old revisions are retained per policy. **This is an application version, not an Undo snapshot.**
- Generated memory and user-confirmed facts must be distinguished. **`confidence` is data only and never automatically implies correctness.**
- Event time, record time and fact-validity interval are stored separately.
- Two **conflicting memories may coexist**, linked by a `conflicts_with` relation. The latest write must not overwrite all history.
- Promotion from mid-term to long-term is an explicit call from the layer above, supplying provenance. **The database does not run an LLM to judge value.**
- Retrieval excludes expired and deleted states by default. TTL takes effect as a **query-time visibility rule**; background physical cleanup may lag.
- Revoking a memory synchronously prevents its derivatives from being returned, then asynchronously cleans entity files and indexes.
- `public` content is shareable but not automatically trustworthy, and **retrieval content cannot change authentication, execution permissions or system instructions**.

---

## 16. External Assets

`ASSET_REF` references a managed file inside the workspace, covering models, algorithm packages, documents, images and other large objects. **No in-database BLOB/CLOB and no in-place file update.**

- Committed files may only be read, range-read or deleted. Modifying content means uploading a new object and switching the business reference transactionally.
- Asset metadata includes `asset_id`, workspace identity, size, checksum, media type, storage version, creation time, state and reference information.
- **Users never pass arbitrary server paths**; object locations are server-generated.
- Creation uses an `idempotency_key` to recognise retries; uploads support bounded buffering and interruption recovery and **never load a whole file into memory**.
- Upload flow: reserve quota → write staging file → verify size and checksum → fsync content → atomic rename to final location → fsync necessary directories → commit visible metadata.
- After a process interruption, uncommitted files may become orphans; a background job cleans them up based on state and a grace period. **A successfully committed reference must never point at a non-durable file.**
- Deletion first marks the asset invisible inside a transaction; deletion is refused by default while business references exist. File reclamation waits for old snapshots and active read leases to finish. Files needed by a pre-deletion backup snapshot are retained until the manifest completes.
- **Storing an algorithm package grants no execution permission.** The database does not invoke models, does not load user shared libraries, and does not execute uploaded scripts.
- **No cross-user file deduplication**: identical checksums still mean independent ownership, quota, existence checks and deletion.

---

## 17. Full-Text & Hybrid Retrieval

Full-text retrieval targets document chunks, parameter names, error codes, SQL identifiers, model names and entity names. Chinese tokenisation and exact-term fields are supported, with a **fixed analyser version**; identifiers must not rely solely on natural-language tokenisation.

Index files **belong to the workspace** — **no global dictionary or body cache may be built across users**.

Hybrid retrieval input includes query text, an optional vector, type and time filters, source scope, `top_k` and a resource budget. Term and vector candidates are produced separately, deduplicated and fused **after** visibility checks. The recommendation is an explainable rank fusion such as **RRF**, recording each channel's raw scores and ranks — **incomparable scores must never be added directly**. Graph expansion runs after candidate generation, bounded by hop count and node budget.

Results return `memory_id`, `revision`, `source`, retrieval method, score and the necessary evidence fragments. **`public` and private must be executed separately and fused explicitly** — never a global index with a `user_id` filter applied afterwards.

Derived indexes are built via an in-workspace transactional **outbox**, recording the target revision and commit watermark. Duplicate tasks are idempotent, and **an old task must never overwrite a newer revision**.

Queries may declare a **freshness mode**:

- **Strict** — within budget, look up committed data not yet indexed, or report not-ready.
- **Eventually consistent** — return the index watermark.

> **Eventually consistent retrieval must never be described as real-time consistent retrieval without qualification.**

State, TTL, source revocation and current-workspace validation must precede result return; **the approximate nature of ANN is never an excuse to skip checks**.

---

## 18. Vectors & ANN Indexes

**VECTOR is a fixed-dimension FLOAT32 array in the first release** (a column type, not a separate collection). Metadata records `embedding_model`, `model_revision`, `dimension`, `metric` and `normalization`.

- **Mixing different models at the same dimension is forbidden by default.** A model upgrade creates a new vector space and switches the active reference.
- L2, cosine and inner product are supported; zero vectors, NaN, infinity and floating-point error are defined.

| Route                          | Order | Main deliverables                                         |
| ------------------------------ | ----- | --------------------------------------------------------- |
| Exact scan                     | P7    | Distance functions, filtering, TopK, recall baseline      |
| HNSW                           | P8    | Incremental build, query parameters, deletion and rebuild |
| IVFFlat                        | P9    | Training, lists, probe parameters, retraining             |
| Quantisation or disk-based ANN | Later | Project started once capacity needs are clear             |

**ANN indexes are rebuildable derived indexes**, activated under the control of a workspace generation, source commit watermark and completeness manifest. **Indexes must use on-disk page structures** — vectors must not be assumed resident in memory. Every candidate is checked back against source revision, transaction visibility, state and filter conditions; high-selectivity filters use filter-first exact search, candidate expansion, or an explainable fallback.

> **Approximate results may under-recall, but may never over-authorise, dirty-read, or return a revoked source.**

Acceptance computes Recall@K against exact scan and reports parameters, p95/p99, build time, memory and index size.

Explicitly scoped: **REQ-PERF-008 (near-linear read scaling) does not hold on the ANN vector path** — that path is I/O-bound and the disk is a shared bottleneck. Vector scenarios need their own metrics.

---

## 19. Property Graph

Each workspace supports multiple **named graphs**. Vertices store `vertex_id`, `label` and JSON properties; edges store `edge_id`, `label`, `src`, `dst` and JSON properties. The underlying representation is heap tables plus B+Tree out-edge, in-edge and selected-property indexes, with endpoint existence validated inside the same transaction.

- **Deleting a vertex is refused by default while associated edges exist**; explicit detach is bounded by transaction and resource budgets.
- **Language scope:** `CREATE`, `MATCH`, `WHERE`, `RETURN`, `LIMIT` and controlled `SET` / `DELETE` subsets; one-hop and specified finite-hop directional traversal. A policy for repeated vertices or edges in a path is defined.
- **Not supported:** unbounded variable-length paths, full Cypher, whole-graph centrality, complex distributed graph algorithms.
- Limits apply to maximum hops, expanded edges, result count, memory and time. **Edge expansion is the primary constraint; hop count is secondary.** **A truncated result must never be returned as a complete answer.**
- Graph updates, properties, endpoint constraints and indexes share the workspace transaction; after a failure there are no dangling edges.
- Cross-private-workspace edges, foreign keys and writable joins are forbidden; `public` graphs are read-only.
- When a graph property references a memory or asset, it must use a **managed dependency registration** — **deletion propagation must not work by scanning JSON and guessing at references.**
- Query parsing must not treat a graph name as an entry point for switching workspaces.

---

## 20. SQL Engine

The SQL layer follows PostgreSQL's separation of raw parsing from semantic analysis.

**Raw AST → Binder → logical representation → physical plan → execution.**

- **The Raw AST records only syntax and source positions and must not query the Catalog.**
- The Binder resolves objects and parameters into a typed **Bound Query**.
- Then come the logical representation, candidate access paths, the physical plan and execution state.
- **Stage objects are separated and shared plans are immutable**; parameters, cursors, hash tables and cancellation state belong to a single execution.

The first release covers table/index creation and dropping, CRUD, transaction control, expressions, parameter binding, INNER and LEFT JOIN, aggregation, sorting, LIMIT, and JSON path plus vector distance interfaces. The graph language is parsed through a separate entry point and converted into controlled plan nodes; asset writes go through a streaming API. Complex rewriting, window functions, JIT and intra-query parallelism are deferred.

**Module interfaces**

| Module           | Core interface                           | Constraint                                                                      |
| ---------------- | ---------------------------------------- | ------------------------------------------------------------------------------- |
| WorkspaceContext | identity, quota, root_handle             | Generated by authentication and the supervisor; not modifiable by business code |
| Catalog          | resolve, type_descriptor, object_version | Resolves only own objects plus explicit read-only `public` entries              |
| Transaction      | begin, snapshot, commit, abort           | Never crosses workspaces                                                        |
| TableAccess      | scan, fetch, insert, update, delete      | Owns visibility; the executor never writes pages directly                       |
| AssetStore       | upload, read_range, delete, status       | Does not accept arbitrary local paths                                           |
| Retrieval        | text, vector, hybrid, index_watermark    | Every result is checked back against a valid revision                           |
| GraphAccess      | create, match, expand, delete            | Same transaction, bounded traversal                                             |

Optimisation transformations must preserve NULL, exception, outer-join and type semantics. Graph and ANN paths must not bypass workspace or transaction checks. The plan cache includes workspace, object version, type version, index generation and relevant config versions.

**Concurrency:** each worker process has a bounded execution pool, a WAL flush thread, maintenance threads and an index task pool; **network I/O never executes heavy SQL**. A session executes one command at a time and never shares mutable transaction objects across sessions. Threads follow an explicit lock order. The parser is re-entrant, and error handling never longjmps across threads. Every request has a deadline, cancellation checks and a memory budget; cancellation must release locks, page references, files and queue state.

---

## 21. Protocol & SDK

- The protocol uses **versioned structured requests**.
- Deliver a **Python SDK and CLI first**, then an optional HTTP/MCP adaptation layer.
- SQL uses bound parameters; asset streams transfer separately.
- Responses include `request_id`, transaction state, stable error codes, retry advice and the retrieval watermark. **NUMBER uses lossless decimal encoding**; vectors use an explicit binary format or a restricted array.
- Write APIs provide an `idempotency_key` whose result record is **committed in the same transaction** as the business change; the same key with different content is rejected.
- Memory, configuration and checkpoints use `expected_revision` for CAS.
- Batch transactions are limited by row count, bytes and duration.
- **Pagination cursors are bound to the workspace, the query and a validity period and must not be reused by anyone else.**
- **No database write transaction is held during long tool execution.**
- If task scheduling offers leases, they must include `expires_at` and a monotonic `fencing_token`; an expired worker must not overwrite a newer checkpoint.
- The SDK distinguishes **retryable conflict, resource refusal, aborted transaction and unknown commit outcome**; automatic retry applies only to idempotent operations.
- **MCP parameters must never override workspace identity**, and the tool list must not expose cross-user management functions.

**Commit-outcome ambiguity.** On network disconnection the "unknown outcome" state is preserved; the client resolves it via an idempotent request or a commit-result query, and **must not blindly retry in a way that duplicates business effects**.

---

## 22. Modules

| Crate             | Responsibility                                                                      | Design ref  | Phase  |
| ----------------- | ----------------------------------------------------------------------------------- | ----------- | ------ |
| `bicdb-common`    | Error codes, LSN/SCN types, RAII, page checksum primitives                          | §2, §8      | P2     |
| `bicdb-workspace` | Workspace context, identity and routing, root handles, quotas, fair scheduling      | §3, §4      | P1     |
| `bicdb-storage`   | Page format, slotted heap tables, cross-page row fragments, BufferPool, PageGuard   | §7          | P2     |
| `bicdb-wal`       | WAL records, redo/undo, checkpoints, recovery re-entrancy                           | §8          | P3     |
| `bicdb-txn`       | Transaction state machine, statement snapshots, row locks, Undo, deadlock detection | §8          | P3–P4  |
| `bicdb-index`     | B+Tree: unique keys, composite keys, range access, concurrent splits                | §7          | P4     |
| `bicdb-types`     | Oracle-compatible scalars, JSON document model, vector type                         | §5, §6, §12 | P2, P5 |
| `bicdb-catalog`   | Catalog resolution, type descriptors, object versions                               | §14         | P5     |
| `bicdb-sql`       | Raw AST, Binder, logical/physical plans, executor                                   | §14         | P5     |
| `bicdb-asset`     | `ASSET_REF`, streaming read/write, reference registration and reclamation           | §9          | P6     |
| `bicdb-memory`    | Memory revisions, checkpoints, TTL, derivation dependencies and delete propagation  | §10         | P6     |
| `bicdb-retrieval` | Inverted index and tokenisation, exact vectors, RRF fusion, HNSW/IVFFlat            | §11, §12    | P7–P9  |
| `bicdb-graph`     | Named graphs, vertex/edge storage, Cypher subset, bounded traversal                 | §13         | P10    |
| `bicdb-net`       | Versioned request protocol, idempotency and CAS, SDK/CLI plumbing                   | §15         | P5     |
| `bicdb-daemon`    | Worker process entry, bounded execution pool, maintenance threads, supervisor       | §15         | P1     |
| `bicdb-tools`     | Diagnostics: `page_dump`, `db_check`                                                | §17         | P2     |

**`bicdb-tools` may not be empty before P2** — the design requires that page encoding, the checker and corruption handling be delivered **before** the full SQL executor. `db_check` has a finalised 12-item logical consistency checklist; changing its scope is not permitted during implementation, only refinement.

---

## 23. Resource Management

Both workspace-level and instance-level ceilings are set, covering the buffer pool, query memory, connections, task queues, CPU budget, I/O bandwidth, file count, asset bytes, vector count, graph traversal and temporary space.

- On reaching a quota, return a **stable resource-limit error** that states the retry condition.
- Log flushing, rollback, deadlock detection, asset cleanup and critical recovery tasks **hold reserved capacity** and must not be starved by ordinary requests.
- **Fair scheduling** is an acceptance focus: one agent looping on queries must not bring down other users.
- Sorting, hash joins and tokenisation spills use the owning user's `tmp` directory.

---

## 24. Operations

### 24.1 Backup and recovery by data class

**The capability comes from REDO's existence** — archived logs preserve a continuous log chain, the shared foundation of point-in-time recovery, online backup and standby deployment.

| Data                                                               | REDO-protected? | Recovery capability                                    |
| ------------------------------------------------------------------ | --------------- | ------------------------------------------------------ |
| Tables, graphs, config, memory with `logging = full` / `redo_only` | **Yes**         | **Online backup and point-in-time recovery supported** |
| Tables with `logging = none` (e.g. session tables)                 | No              | **Does not participate**; treated as **expendable**    |

> **This must be declared explicitly:** point-in-time recovery **does not cover** non-logged tables — they return to an arbitrary state inconsistent with the target point in time. This is the necessary cost of choosing not to log, **not a defect**. Users must not assume PITR restores the whole database to a single instant.

**Archiving must be per workspace**, because archived content contains user data just like redo; sharing would leak. The archive destination must lie inside that workspace's controlled directory. **Archiving is a precondition, not an option**: without it, the log chain breaks once a redo group is overwritten and every capability above fails.

### 24.2 Three recovery paths that must not be confused

| Path                  | Logs used                  | Trigger                                                                                |
| --------------------- | -------------------------- | -------------------------------------------------------------------------------------- |
| **Instance recovery** | **Online redo only**       | Automatic after a crash; needs only recent logs                                        |
| **Media recovery**    | **Requires archived logs** | Restoring data from a backup; needs all logs from the backup point to the target point |

The implemented crash recovery is **instance recovery**; online backup and point-in-time recovery are **media recovery**. They are different mechanisms.

**PITR (finalised):** target point expressed as a **commit sequence (authoritative)** or wall-clock time (sampled with interpolation; error if out of window), defaulting to the end of the archive chain. **Termination = the last commit record with `commit_seq ≤ S*`**, after which uncommitted work is rolled back.

### 24.3 Online backup — snapshot freeze

**Pause-write window plus filesystem snapshot freeze**, with three frozen items (reject new writes while waiting for in-flight work; pause control-file updates; skip checkpointing) — a shorter window than cloning, with the restore side converging through replay. A snapshot is equivalent to a legal crash image. The backup set is the snapshot plus the archive chain from the snapshot point. Where snapshot capability is unavailable, fall back to offline consistent backup.

### 24.4 Offline consistent backup

Pause writes to the target workspace → complete the prescribed checkpoint and asset publication → freeze the file manifest → copy data, control, log and asset files → verify sizes and hashes. The backup belongs to the original workspace and controls media permissions; restore validates owner, workspace identity, version and complete references.

Backup of `public` versions and of private data are stored separately; cross-area restore does not promise a single global instant.

### 24.5 Offline migration tool

For **cross-machine migration and version upgrades**, covering **all data** — including non-logged tables that do not participate in online replication.

This is the **only** retention path for non-logged data. **If the new software format does not support the data, the tool refuses to start**; the first release performs upgrades through this tool. Restore goes to a new directory while **preserving the same identity** — restore must not be used as a means of data transfer.

### 24.6 Observability and admin boundaries

- Administrators get workspace status, quotas, process health and aggregate performance only. **There is no SQL or file interface for reading private business content.**
- By default, full SQL parameters, JSON bodies, document fragments and vectors are **not logged**. Audit records identity, agent, request, object IDs, action, result, version and error codes.
- Users can see only their own audit; `public` publishing audit is stored separately.
- Metrics cover commits and recovery, oldest Undo snapshot, lock waits, query memory, temp files, asset orphans and reclamation, outbox backlog, full-text and ANN watermarks, recall evaluation, graph expansion volume, workspace start latency and `public` service state.
- Diagnostic dumps are generated per user and exported with that user's authorisation. **Operations accounts must not bypass read policy.**

### 24.7 Performance baseline

Performance **does not pre-commit to any TPS figure**. P0 freezes the baseline machine specification, total instance cache budget, active-workspace tier, asset scale and index scale; P50/P95/P99, throughput, cold start, build, recovery and backup times are recorded. A baseline is formed at P7, after which the same conditions must show **no unexplained regression above 10 %**.

---

## 25. Platform Support

### 25.1 What determines the glibc floor

**Not the build machine's glibc version, but the highest versioned symbol the binary actually references.**

glibc uses symbol versioning for backward compatibility: a binary demands symbols such as `GLIBC_2.34` at load time, and the dynamic linker can resolve them only if the target system provides at least that version. What a binary needs depends on which functions it calls, not on which machine compiled it.

Measured on this project's skeleton binaries (aarch64, build machine glibc 2.39):

| Symbol version                                   | Count  | Notes                                                                                                                                        |
| ------------------------------------------------ | ------ | -------------------------------------------------------------------------------------------------------------------------------------------- |
| `GLIBC_2.17`                                     | 41     | Rust std baseline symbols                                                                                                                    |
| `GLIBC_2.18` / `2.28` / `2.30` / `2.32` / `2.33` | 1 each | Newer functions used by std                                                                                                                  |
| **`GLIBC_2.34`**                                 | **6**  | `pthread_key_create`, `pthread_key_delete`, `pthread_setspecific`, `pthread_attr_getstack`, `pthread_attr_getguardsize`, `__libc_start_main` |

**Conclusion: the measured floor is 2.34, independent of the build machine's glibc (2.39).** The reason is that **glibc 2.34 merged libpthread into libc**, giving the pthread symbols `GLIBC_2.34` versions. Rust's std depends on pthread, so **any threaded Rust binary reaches 2.34**.

The build environment still matters, because these raise the floor to the build machine's glibc: crates containing C/C++ code (whose build scripts link the local glibc); linking third-party binaries precompiled against a newer glibc; calling newer libc interfaces directly (`statx`, `getrandom`, new `pthread_*`).

### 25.2 Runtime baseline

| Item              | Baseline                        | Basis                                                         |
| ----------------- | ------------------------------- | ------------------------------------------------------------- |
| Architecture      | x86_64, aarch64                 | Both are supported targets                                    |
| glibc             | **≥ 2.34**                      | Measured floor; exactly covers RHEL 9                         |
| Kernel            | **≥ 5.14**                      | The lowest among supported distributions (RHEL 9)             |
| Build environment | Debian 12 (glibc 2.36)          | Below this is unnecessary; above this risks raising the floor |
| Filesystem        | **btrfs preferred, XFS second** | See below                                                     |

Covered distributions (no upper bound — newer releases should work):

| Distribution                   | glibc    | Kernel | Covered             |
| ------------------------------ | -------- | ------ | ------------------- |
| RHEL 9 / AlmaLinux 9 / Rocky 9 | **2.34** | 5.14   | Exactly on the line |
| Ubuntu 22.04                   | 2.35     | 5.15   | Yes                 |
| Debian 12                      | 2.36     | 6.1    | Yes                 |
| openEuler 24.03 LTS            | 2.38     | 6.6    | Yes                 |
| Ubuntu 24.04                   | 2.39     | 6.8    | Yes                 |
| RHEL 10                        | 2.39     | 6.12   | Yes                 |
| Debian 13                      | 2.41     | 6.12   | Yes                 |

> RHEL 9 sits exactly on the floor with **zero margin**. Any change raising the floor to 2.35+ immediately loses RHEL 9, and CI's symbol check will catch it.

### 25.3 Filesystem requirements — two independent properties

| Filesystem            | Atomic page write | reflink clone                                                                       | Position                                                                                  |
| --------------------- | ----------------- | ----------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------- |
| **btrfs**             | Yes               | Yes                                                                                 | **Preferred** — satisfies both                                                            |
| **XFS** (`reflink=1`) | **No**            | Yes                                                                                 | **Second choice** — cloning works; torn-page risk is an **explicitly accepted trade-off** |
| ZFS                   | Yes               | Depends on version; has its own snapshot/clone, and OpenZFS 2.2+ provides `FICLONE` | —                                                                                         |
| ext4 default          | No                | No                                                                                  | Usable, but no cloning                                                                    |

**Atomic page writes — an explicitly accepted trade-off.** bicdb does **not** do full-page writes (FPW) and does **not** use a doublewrite buffer. In exchange, WAL does not double because of full-page images, and there is no separate write path and recovery branch. On **btrfs / ZFS** the trade holds perfectly: a 16 KiB overwrite is equivalent to **swapping a pointer**, the old data block stays put, and a "half-new half-old page" cannot occur.

**On XFS it does not hold, and that is the accepted cost.** XFS's `reflink` only makes **shared extents** copy-on-write; once a range becomes **private**, later writes are ordinary in-place writes. The filesystem journal protects **metadata**, not file data, so a 16 KiB `pwrite` losing power can still land only partially.

> **Do not infer "XFS will not tear pages" from "XFS supports COW"** — `reflink` and "atomic page write" are two different things.

**Why it is acceptable:** torn pages are a low-probability event at the instant of power loss, **and the page checksum detects them**. On detection the page is handled as corrupt (error, alert, restore from backup); **wrong data is never returned silently**. Note the standard framing: a block checksum helps detect inconsistent blocks but cannot replace FPW.

**Therefore atomic page write is not a startup gate** — deployment on XFS or ext4 is allowed to start. Tools should however **report** the capabilities of the filesystem hosting a workspace directory, so the operator knows which tier they are on.

**reflink — the precondition of cloning.** Fast workspace clone and branch rest on filesystem copy-on-write and require **reflink** support (btrfs, XFS with `reflink=1`; the call interface is `FICLONE`). **Its absence merely disables a feature** — disable cloning and report a clear error; the data itself is unharmed.

### 25.4 Hard constraints

1. **The glibc symbol floor must not be raised.** CI has a mechanical check (baseline 2.34) that fails on violation. Introducing a dependency that raises it requires an impact assessment, an update to this page and the supported list, and lowering the build environment accordingly (e.g. AlmaLinux 9).
2. **No syscalls or features newer than the kernel baseline (5.14).** For io_uring, new `fallocate`/`fadvise` flags, new `statx` fields and similar, confirm availability on 5.14 or provide runtime probing and fallback.
3. **No dependence on a specific distribution's packages, paths or identifiers** — e.g. deciding behaviour from `/etc/redhat-release`, depending on a particular systemd version API, or assuming a package manager.
4. **Filesystem capabilities are not a startup gate.** The tool must report them, and must not let anyone believe a guarantee exists when it does not.
5. **Architecture-specific code must not depend on a single architecture.** Byte order, pointer width and SIMD must be handled explicitly; x86_64 and aarch64 are both verified by the CI matrix.

---

## 26. Build & CI

**Requirements:** a recent Rust stable toolchain. The toolchain is intentionally **not pinned to an exact version**, to keep builds portable. MSRV is declared as `rust-version` in `Cargo.toml`.

```bash
cargo build --workspace
cargo test  --workspace
cargo fmt   --all -- --check
cargo clippy --workspace --all-targets -- -D warnings
```

**CI gates run inside a `debian:12` container (glibc 2.36) on both architectures** — deliberately not on the runner's own Ubuntu 24.04, because the build environment determines the glibc version the binaries link against; a binary built on 24.04 (glibc 2.39) cannot run on the baseline. Running the gate inside the baseline is what makes "the gate passed" mean "the artefact is genuinely compatible".

The dual-architecture matrix uses the **same OS version** on purpose, so the matrix isolates exactly one variable: architecture. Development is primarily on ARM64, but both architectures are gated from the commit level — no after-the-fact testing.

Gate steps: print baseline environment info (for traceability) → `cargo fmt --check` → Clippy with warnings as errors → build → unit and integration tests → **mechanically verify that no produced binary requires a GLIBC symbol above 2.34**.

> The glibc check is the **mechanical evidence** behind the supported-range claim; it does not rely on human judgement.

Test layering (`tests/`):

| Directory      | Content                                                                                                            | From phase |
| -------------- | ------------------------------------------------------------------------------------------------------------------ | ---------- |
| `integration/` | Cross-module integration tests                                                                                     | P2         |
| `model/`       | **Independent reference model** comparison (page operations, RC histories, graph adjacency, exact vector baseline) | P2         |
| `crash/`       | Crash injection and recovery verification (P3 requires ≥ 10,000 random crashes)                                    | P3         |
| `isolation/`   | User isolation and privilege-escalation attack cases (isolation failure is a release blocker)                      | P1         |

**Principle:** test expectations must come from an **independent reference model** and must not copy the same mistake as the implementation. Unordered result sets are compared as **multisets**; ANN is scored **separately** for recall and filter correctness.

---

## 27. Roadmap

Every phase's release requires runnable code, a specification, tests and reproducible evidence. **A calendar date does not substitute for a gate.**

| Phase | Goal                                   | Requires    | Core deliverables                                                            |
| ----- | -------------------------------------- | ----------- | ---------------------------------------------------------------------------- |
| P0    | Freeze contracts and threat boundaries | —           | Scope, protocol, acceptance set, resource budgets                            |
| P1    | Workspace and test foundation          | P0          | Identity routing, process isolation, build and fault tooling                 |
| P2    | Scalar types and page storage          | P1          | Codecs, heap tables, cross-page rows, checker                                |
| P3    | WAL, Undo and recovery                 | P2          | Single-writer transactions, redo/undo, **log archiving**, crash closure      |
| P4    | Concurrency and B+Tree                 | P3          | RC, multi-writer, unique constraints, transactional indexes                  |
| P5    | SQL, JSON and SDK basics               | P4          | Layered SQL, config versioning, parameter binding                            |
| P6    | External assets and memory lifecycle   | P5          | Asset protocol, memory, TTL, dependency deletion                             |
| P7    | Full-text and exact hybrid retrieval   | P6          | Tokenisation, inverted index, exact vectors, outbox                          |
| P8    | HNSW                                   | P7          | Query, incremental build, rebuild, recall report                             |
| P9    | IVFFlat                                | P7          | Training, probing, generation switching                                      |
| P10   | Bounded property graph                 | P6, P4      | Graph tables, language subset, traversal operators                           |
| P11   | Isolation and full-stack reliability   | P8, P9, P10 | Mixed faults, quotas, backup, **workspace clone & branch**, security testing |
| P12   | Controlled trial release               | P11         | Installer, manual, rollback, independent acceptance                          |

**Milestones:** **M1** = recoverable storage (P3); **M2** = usable private memory and assets (P6); **M3** = usable retrieval (P7); **M4** = multi-model data (P8–P10); **M5** = controlled trial (P12).

**Development priority:** isolation and recovery → JSON and assets → usable memory retrieval → ANN acceleration → bounded graph → comprehensive release.

**Phase acceptance highlights**

- **P1** — validate independent root directories, process file permissions, startup recovery and resource refusal with two users plus `public`. The access tier **must not route by a request-supplied `user_id`**. At least 1,000,000 seeded page operations compared against a reference model; 10,000 random crashes with verification of interruption *during* recovery.
- **P4** — cover 2, 8 and 32 interleaved read/write clients, hot spots, long snapshots and lock waits; at least 10,000 random histories conforming to the RC model. At least 1,000,000 index keys; TSan clean with no unexplained races.
- **P7** — at least 10,000 deterministic and generated filtered-retrieval and visibility tests; a fixed business set producing keyword and hybrid quality reports. The full path from document upload to chunking, index task and deletion propagation must be traceable.
- **P11** — combine faults across relational, JSON, memory, full-text, ANN, graph and assets; at least 72 hours of mixed soak and at least 10,000 full-stack random interruptions. Additionally cover user-process crashes, `public` service failure, access-routing failure, disk full, slow fsync, slow clients, quota exhaustion, lease expiry and duplicate tasks.
- **P12** — personnel **not involved in implementation** complete installation, user creation, `public` publishing, an agent task, recovery, backup, restore verification and rollback in a clean environment. **Isolation failure, wrong results, loss of a successful commit, unrecoverable corruption and premature file reclamation are all blocking defects.**

---

## 28. Acceptance & Testing

All gates rest on **decidable invariants and independent reference models**. **Repetition counts are execution floors, not proof of correctness.** Unordered result sets are compared as **multisets**; ANN is scored **separately** for recall and filter correctness.

| Dimension            | Basis                                           | Required evidence                                  |
| -------------------- | ----------------------------------------------- | -------------------------------------------------- |
| User isolation       | Authorisation matrix, OS file boundaries        | Attack input, identity, access and refusal results |
| Transaction recovery | Durability model, external confirmation history | Fault location, WAL, recovery comparison           |
| Types and SQL        | Differential and independent models             | Version, NLS, query, parameters, results           |
| Asset consistency    | File state machine and reference manifest       | File checksums, commit history, reclamation record |
| Retrieval and ANN    | Exact baseline, business ground truth           | Recall, latency, filtering, watermark              |
| Graph                | Adjacency model and transaction history         | Paths, endpoints, budget and interruption results  |
| Lifecycle            | State machine and dependency model              | Revisions, revocation, derived-deletion evidence   |
| Resource fairness    | Frozen quotas and load                          | Per-user p99, RSS, queueing and refusals           |

**Agent scenario set** (at minimum): multi-turn task interruption and recovery; two agents competing over a checkpoint; tool retry; long-term fact correction; mutually contradictory memories; TTL expiry; source-document revocation; embedding-model upgrade; `public` knowledge version switch; malicious retrieved content; user de-registration.

> **Database failures and model answer quality are counted separately** — a correct model answer does not prove that indexing or permissions are correct.

**Known behaviour to assert explicitly:** under Read Committed, an index scan may miss rows concurrently deleted after the statement began. The test baseline asserts that this is **allowed**, not that such rows must be visible.

---

## 29. Out of Scope

| Not built                                                               | Note                                                                                                                                                                                                     |
| ----------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Full Oracle SQL compatibility, PL/SQL                                   | Only behavioural compatibility for six scalars                                                                                                                                                           |
| RAC, distributed transactions, cross-workspace write transactions       | Single machine; no cross-area atomicity                                                                                                                                                                  |
| In-database model execution / LLM calls                                 | Memory distillation and inference belong to the layer above                                                                                                                                              |
| Complex LSM primary storage                                             | Explicitly not adopted                                                                                                                                                                                   |
| **ASTORE-style in-heap multi-version, storage-layer versioning**        | Explicitly not adopted; versioning lives in the data model                                                                                                                                               |
| In-database LOB (BLOB/CLOB)                                             | Assets use the external file protocol                                                                                                                                                                    |
| **Branch merging** (merging a clone/branch back into the mainline)      | Clone and branch **are supported**, but merge is not — it would require reconciling two workspaces' data and logs and defining conflict semantics, conflicting with "the storage layer does not version" |
| Standby deployment (high availability)                                  | REDO-protected data is already replicable, but the standby process, log transport and switchover protocol are a separate project                                                                         |
| Complex query rewriting, window functions, JIT, intra-query parallelism | Deferred                                                                                                                                                                                                 |
| Unbounded variable-length paths, full Cypher, graph algorithms          | Only a finite subset and bounded traversal                                                                                                                                                               |
| Quantised vectors, disk-based ANN                                       | Separate project once capacity needs are clear                                                                                                                                                           |
| **Cross-user authorisation, ownership transfer, share links**           | **Permanently excluded** — a product constraint, not a version constraint                                                                                                                                |
| Sophisticated concurrency optimisation for hot spots                    | Determined by the workload profile                                                                                                                                                                       |

---

## 30. Glossary

| Term                           | Meaning                                                                                                                                                    |
| ------------------------------ | ---------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Workspace**                  | The isolation unit. One per user, plus the reserved `public` workspace. A cross-filesystem namespace, not a directory                                      |
| **`public`**                   | The reserved workspace shared read-only with all users. A data owner, not a `PUBLIC` role                                                                  |
| **`workspace_ref`**            | 8-byte truncated hash of the workspace ID, stored in every page header. A consistency check, not a cryptographic boundary                                  |
| **ROWID**                      | 48-bit record identity: `file_id 10 │ block_id 28 │ row_id 10`. Workspace-relative; not user-visible                                                       |
| **ITL**                        | Interested Transaction List. 24-byte entries in the page header carrying lock state, `txn_id`, `undo_ptr`, `commit_seq`                                    |
| **`commit_seq`**               | Workspace-local, monotonically increasing commit sequence. The SCN analogue. Incomparable across workspaces                                                |
| **LSN**                        | Log sequence number. Used by WAL. Must never be mixed with `commit_seq`                                                                                    |
| **Latch**                      | Short-lived memory-structure protection (buffer pages, WAL append position). Never held while waiting for a transaction                                    |
| **Lock**                       | Business-data (row) protection carried by the ITL. Held to transaction end; participates in deadlock detection                                             |
| **Undo**                       | Before-images in file 1. Serves both rollback and consistent read                                                                                          |
| **Redo / WAL**                 | Write-ahead log in `wal/`. 2 groups × 2 members                                                                                                            |
| **Extent**                     | 8 pages = 128 KiB                                                                                                                                          |
| **HWM**                        | High water mark of a segment                                                                                                                               |
| **Deferred block cleanout**    | Writing the commit sequence into an ITL later (at the first subsequent DML), not during commit. The *deferred-logging* variant means `SELECT` never writes |
| **Consistent read / CR clone** | Applying Undo to a copy of the block to reconstruct a version visible to the reader's snapshot                                                             |
| **Snapshot too old**           | The requested snapshot's Undo has already been reclaimed; an explicit error, never a silent downgrade                                                      |
| **Outbox**                     | In-workspace transactional queue producing index-building tasks with a target revision and commit watermark                                                |
| **RRF**                        | Reciprocal Rank Fusion — an explainable rank-fusion method used instead of adding incomparable scores                                                      |
| **Freshness mode**             | `strict` (top up unindexed committed data or report not-ready) or `eventually consistent` (return the index watermark)                                     |
| **Generation**                 | A version marker controlling activation of a rebuildable derived index (e.g. ANN)                                                                          |
| **Fencing token**              | A monotonic token accompanying a lease; stops an expired worker from overwriting newer state                                                               |
| **Filesystem pool**            | The set of mount points where data files may be placed; a workspace may span several                                                                       |
| **Volume**                     | One of 16 asset shards, selected by the first character of the asset ID. The **migration unit** for external objects                                       |

---

## 31. References

Public material used to fix the reference scope. None of it replaces this project's own protocol design.

- **Oracle Database 19c SQL Language Reference** — Data Types / Data Type Comparison Rules / Nulls: type and comparison semantics
- **Oracle Database Concepts** — Logical Storage Structures / Data Concurrency and Consistency: blocks, extents, segments and consistent read
- **PostgreSQL 16** — The Parser Stage / The Path of a Query / Executor: separation of parsing from semantic analysis, plan and pull-based execution
- **PostgreSQL 16** — Reliability / Write-Ahead Logging: partial pages, log-before-data
- **pgvector** — exact search, HNSW, IVFFlat and filtering reference
- **Apache AGE** — property graphs combined with relational data, openCypher capability reference

---

## Appendix A — Repository layout

```text
bicdb/
├── .github/workflows/ci.yml     CI: dual-architecture gates inside debian:12
├── Cargo.toml                   Workspace manifest, rust-version, licence
├── Cargo.lock
├── rust-toolchain.toml          Toolchain channel (not pinned to an exact version)
├── rustfmt.toml
├── LICENSE                      Apache License 2.0
├── README.md                    Project positioning and core constraints
├── crates/                      16 crates (all placeholder skeletons)
│   ├── common/  workspace/  storage/  wal/  txn/  index/  types/
│   └── catalog/ sql/  asset/  memory/  retrieval/  graph/  net/  daemon/  tools/
├── docs/
│   ├── README.md                Documentation index and reading order
│   ├── requirements.md          221 numbered requirements
│   ├── design.md                Overall design, 20 sections
│   ├── storage.md               Storage design index (frozen)
│   ├── platform-support.md      Architectures, baselines, filesystems
│   └── storage/                 14 chapters (split because 349 KiB exceeded the host's render limit)
└── tests/
    ├── integration/  model/  crash/  isolation/
    └── README.md                Test layering
```

## Appendix B — Documentation map

```text
requirements.md   answers "what must be done, and how is it judged"
      ↕ on conflict, requirements win
design.md         answers "how is it done overall"
      ↓
storage.md        answers "how is it done physically"
```

These are three granulations of **one design**, not three independent documents. A requirement change must update both the requirements and the design.

## Appendix C — Five easy misreadings

These are deliberate design choices, not oversights.

1. **The storage layer does not version.** Memory revisions and config revisions are expressed by the **data model layer** as extra rows or nodes. The storage layer only does in-place update plus Undo.
2. **Row locks are not carried by a global lock table.** Lock state lives in the page's **ITL**. This makes visibility determination self-contained within the block.
3. **Index scans may miss rows, and that is known behaviour.** Under RC, rows concurrently deleted after a statement began may be unreadable by an index scan. The test baseline asserts that this is *allowed*.
4. **`public`'s read-only property cannot rely on file permissions alone.** Only a DDL that modifies the data dictionary is enough to break it, so read-only must be enforced at the **engine layer** together with the authorisation layer.
5. **Two filesystem capabilities must be considered separately.** `reflink` (needed for workspace cloning) is **not** the same as "atomic page write". XFS supports reflink cloning but **not** atomic page writes. btrfs satisfies both. Missing atomic page write is an explicitly accepted trade-off: torn pages are caught by the checksum and handled as corruption.

## Appendix D — Open items and known inconsistencies

The storage design's pending-item list is **fully closed** (67/67, including 2 withdrawn, as of 2026-10). What remains open sits in other areas:

| Item                                           | State                                                                                                                                                                                                                                                                                                                         |
| ---------------------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **MSRV**                                       | `Cargo.toml` declares `rust-version = "1.80"` with a P0 freeze note, but `docs/platform-support.md` still lists `1.75` as an unverified placeholder. The two documents disagree; **treat 1.80 as current and expect the platform page to be updated**, with the value to be confirmed empirically by CI once real code exists |
| **Target distribution list**                   | To be frozen at P0 and added to the verification matrix. The table above is derived from symbol versions, not from runs on real distributions                                                                                                                                                                                 |
| **Performance baseline by architecture**       | On which architecture performance figures are measured, and whether both are recorded separately                                                                                                                                                                                                                              |
| **Mechanical filesystem capability detection** | How to decide at startup whether atomic page write and reflink are available (an fstype allow-list is only an approximation — mount options and `reflink=1` matter too). The answer is used to **report the tier honestly**, never to refuse startup                                                                          |
| **Redo group size lower bound**                | The "must hold one checkpoint cycle" bound is still to be frozen; the independent 17 KiB bound (largest single record) is already established                                                                                                                                                                                 |
| **Backup metadata location**                   | Where backup-set metadata is stored, and the cleanup rules                                                                                                                                                                                                                                                                    |

---

*This wiki is an English-language rendering of the repository's Chinese design documentation (`README.md`, `docs/requirements.md`, `docs/design.md`, `docs/storage.md`, `docs/platform-support.md`, `docs/storage/*.md`). Where this page and the repository conflict, the repository wins. Generated 2026-10.*
