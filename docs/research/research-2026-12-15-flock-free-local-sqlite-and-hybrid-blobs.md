# Research: Flock-Free Local SQLite and Hybrid Blob Storage for Concurrent Multi-Process Apps

**Date:** 2026-12-15

**Author:** Engineering Research (with LLM assistance)

**Status:** Complete

## Overview

Modern local-first developer tools routinely run several cooperative processes against
one shared working directory or cache: multiple local web or RPC servers, a desktop
shell, short-lived CLI invocations, background refresh workers, and coding-agent skills.
These applications want four properties at the same time:

1. **Fast indexed queries** (sub-millisecond pagination, multi-filter listing, and
   full-text search across tens of thousands of records).
2. **Low-contention concurrent writes** when two or more servers or CLI processes update
   the same store without a central database daemon.
3. **No dependency on BSD `flock`**, which fails or behaves inconsistently on network
   and virtualized filesystems (NFS, SMB, 9p, FUSE) commonly encountered in cloud-agent
   sandboxes.
4. **Simplicity and crash safety** under abrupt process termination (`os._exit()` on
   Ctrl-C, `SIGKILL` from a supervisor) using standard-library SQLite bindings
   (`sqlite3` in Python, `node:sqlite` in Node, `rusqlite` in Rust).

Two common approaches break down under these requirements.
Wrapping rollback-journal (`DELETE`) SQLite in `flock` with short timeouts causes
readers to block writers and hard-fails on NFS-like mounts where `flock` is unsupported
or emulated with fragile POSIX record locks.
Conversely, immutable full-snapshot protocols such as `fsqlite` `f1.0` eliminate
live-file locks but pay $O(\text{database size})$ full-file copies on every write,
forbid triggers/FTS5/in-place DDL, require SQLite’s optional Session extension for
multi-writer capture, and wedge on non-expirable locks after `SIGKILL`.

This research distills empirical benchmarks across 1,000 to 50,000 structured records,
production observations from local agent and developer tools, and SQLite’s documented
concurrency mechanics into a **reusable architecture for flock-free local SQLite paired
with plain-file blob storage**.

## Questions to Answer

1. Without `flock`, can plain SQLite WAL safely serve multiple concurrent servers and
   CLI processes sharing one cache or store without write contention?
2. Does removing application-level `flock` make SQLite WAL safe on NFS, 9p, or
   cloud-agent mounts, or does SQLite WAL still fail there for deeper reasons?
3. Where do coarse `mkdir`-style locks (as used in `tbd` and Git) genuinely help, where
   do they fail, and how can they recover cleanly after `os._exit()` / `SIGKILL`?
4. What is the empirical boundary between flat atomic JSON, compact SQLite tables, and
   per-entity plain blob files on disk?
5. How should two-store consistency (plain files on disk + compact SQLite index) be
   structured so crashes never leave corrupt or dangling references?
6. When should an application choose this local WAL + hybrid-blob pattern versus an
   immutable-snapshot protocol like `fsqlite`?

## Scope

**Included:**

- Single-user, multi-process applications on macOS, Linux, and cloud-agent containers
  using standard SQLite bindings (`sqlite3`, `node:sqlite`, `rusqlite`) without a
  central database server.
- Disposable or derived caches (such as repository, API, or build caches) as well as
  authoritative local-first hybrid stores combining plain files on disk with a compact
  SQLite index.
- Concrete SQLite PRAGMA profiles, connection-lifecycle rules, coarse `mkdir`-lock
  protocols, automatic local-cache placement for NFS-backed `$HOME` environments, and
  pure-NFS degraded fallbacks.

**Excluded:**

- Multi-host, high-throughput, authoritative OLTP databases shared concurrently across
  distinct machines (use a client/server database such as Postgres or a dedicated
  HTTP/UDS service).
- Consumer cloud-sync folders (Dropbox, iCloud Drive, OneDrive, Google Drive), which
  cannot safely host live SQLite files under any locking strategy.

## Findings

### 1. Physics of `flock`, SQLite WAL, and Network Filesystems

Removing application-level `flock()` does **not** make live SQLite safe on NFS or
network mounts, because SQLite relies on two kernel guarantees internally:

- **SQLite WAL (`journal_mode = WAL`)** requires both POSIX `fcntl(F_SETLK)` byte-range
  locks and coherent cross-process `mmap(MAP_SHARED)` shared memory on the `-shm`
  WAL-index file. On NFS, SMB, 9p, or virtualized FUSE mounts, `fcntl()` locks can fail
  (`ENOLCK` -> `SQLITE_BUSY`) or fail to exclude remote hosts, and `-shm` mappings are
  not coherent across hosts or some virtualized mounts.
  Two processes touching `-shm` over a network mount risk silent corruption regardless
  of whether the application uses `flock()`.
- **SQLite Rollback Journal (`DELETE` mode) + `mkdir` lock (`unix-dotfile` VFS)**
  removes `-shm`, but stays safe on NFS only if **every reader and every writer**
  acquires the `mkdir` lock and closes and reopens the database on every transaction
  (forcing NFS close-to-open cache invalidation).
  That makes readers block writers, destroying concurrency, and breaking a stale `mkdir`
  lock after a crash risks two writers mutating the **sole live SQLite file**
  simultaneously.
- **SQLite WAL on verified local disk (SQLite >= 3.51.3)** needs **zero external
  `flock()`**. Local kernels (APFS, ext4, XFS, NTFS, local container overlayfs) provide
  coherent `fcntl()` locks, coherent `mmap()` `-shm`, and instant kernel lock release on
  `os._exit()` / `SIGKILL`. SQLite `3.51.3` fixed the rare 3.7.0 to 3.51.2 WAL-reset
  race when two connections open and checkpoint concurrently.

**The practical cloud-agent insight:** In most cloud-agent sandboxes where `$HOME` is
backed by NFS, 9p, or FUSE, a node-local filesystem (`/tmp`, `$TMPDIR`, or
`$XDG_RUNTIME_DIR`) is still available locally.
A **disposable derived cache** never belongs on an NFS `$HOME`: automatically placing it
on a verified local `0700` directory solves cloud-agent NFS fragility without
sacrificing SQLite WAL speed or requiring `flock()`.

### 2. Empirical Benchmarks: The Three-Tier Data Placement Boundary

Head-to-head benchmarks on real structured catalog rows (mean 530 B/row, tested from
1,043 to 50,000 rows, with high-churn per-record status isolated from the main catalog)
alongside per-entity JSON blobs (median 14 KiB, max 289 KiB) establish sharp,
reproducible tipping points:

| Workload Metric | 1,100 Rows | 5,000 Rows | 25,000 Rows | 50,000 Rows |
| --- | --- | --- | --- | --- |
| **Disk: Flat JSON vs. SQLite (DESC inserts)** | **0.58 MiB** vs. 1.41 MiB | **2.59 MiB** vs. 6.23 MiB | **12.77 MiB** vs. 30.84 MiB | **25.49 MiB** vs. 61.84 MiB |
| **Cold top-50 page (CPU / RAM): JSON vs. SQLite** | 3.2 ms (2 MiB) vs. **1.0 ms (0.1 MiB)** | 15.3 ms (9 MiB) vs. **1.0 ms (0.1 MiB)** | 92 ms (45 MiB; 0.8 s wall under load) vs. **0.8 ms (0.1 MiB)** | 180 ms (90 MiB; 1.8 s wall under load) vs. **0.8 ms (0.1 MiB)** |
| **Warm RAM top-50 page: JSON vs. SQLite** | **0.003 ms** vs. 0.75 to 1.4 ms | **0.003 ms** vs. 1.0 to 1.1 ms | **0.003 ms** vs. 1.0 to 1.2 ms | **0.003 ms** vs. 0.9 to 1.4 ms |
| **10-page backfill (1,000 rows): Flat JSON vs. SQLite** | **2.80 MiB (5.5x) / 24 ms** vs. 2.96 MiB / 34 ms | N/A | 130 MiB (256x) / 817 ms vs. **4.15 MiB (5.9x) / 34 ms** | 257 MiB (506x) / 1.60 s vs. **4.23 MiB (6.2x) / 35 ms** |
| **50-page backfill (5,000 rows): Flat JSON vs. SQLite** | N/A | 64.7 MiB (25.5x) vs. **14.3 MiB (5.6x)** | ~703 MiB (276x) vs. **15.4 MiB (6.0x)** | ~1.34 GiB (525x) vs. **15.6 MiB (6.1x)** |
| **1-row write (monolithic JSON vs. SQLite)** | 7.3 ms vs. **1.2 ms** | 148.5 ms vs. **1.1 ms** | 1,185 ms vs. **7.3 ms** | 582 ms vs. **2.2 ms** |

Four additional quantitative behaviors govern where each byte belongs:

1. **Medium and large blobs (>= 4 to 16 KiB) are faster and simpler as plain files on
   disk:** Across 410 measured JSON blobs (p50 14 KiB, max 289 KiB), raw file reads are
   **4.1x to 5.6x faster** than SQLite (0.04 to 0.06 ms vs.
   0.23 to 0.28 ms), write **1.04x vs.
   1.58x to 2.05x** disk I/O, support zero-migration lazy schema coexistence (mixed `v2`
   and `v3` files on disk simultaneously), compress trivially (`.zst`), and keep SQLite
   free of overflow pages that evict hot B-tree index pages from the OS page cache.
2. **The Tiny Sidecar Trap (< 2 to 4 KiB per-entity files):** APFS and ext4 allocate
   minimum 4 KiB filesystem blocks plus inode metadata.
   In one measured repository cache, 4,479 tiny ~100 B per-entity refresh sidecars
   consumed **17.5 MiB allocated on disk for 0.44 MiB of payload (~40x space
   amplification)**. Tiny per-entity operational metadata belongs in a separate SQLite
   table (packing 10 to 30 rows per 4 KiB leaf page), never as thousands of tiny files.
3. **Descending-insert B-tree bloat:** API backfills often arrive newest-first
   (`id DESC`), hitting left-side SQLite B-tree splits that settle at ~50% leaf
   occupancy (~1,300 B/row = 2.4x flat JSON vs.
   ~680 B/row after `VACUUM`). A single post-backfill `VACUUM` reclaims ~48% of file
   size and halves cold scan I/O.
4. **Warm-RAM `(epoch, revision)` overlay:** Keeping a 1-row monotonic
   `(epoch, revision)` table updated by structural writes (and untouched by high-churn
   operational status tables) lets long-lived servers hold a compact RAM index for
   **0.003 ms** warm reads and sub-5 ms full-text/substring search at 50,000 rows while
   cold CLI invocations hit SQLite in **0.8 ms** using 0.1 MiB RAM.

### 3. Empirical Case Studies Across Local-First Systems

Four production systems illustrate how this pattern behaves in practice:

- **Multi-server GitHub repository & PR cache (`jlevy/metabrowser`):** Combines a
  compact SQLite catalog (`catalog.sqlite3`, 1.25 MiB at 1k PRs to 59.5 MiB at 46k PRs)
  with per-PR `<n>.json` blobs on disk and a bare Git mirror.
  Its real pain points were reader-blocks-writer lock errors under rollback (`DELETE`)
  mode with a 250 ms timeout, a POSIX `fcntl` close-drops-lock hazard when opening raw
  admission FDs in another thread, 40x APFS block waste on tiny `<n>.refresh.json`
  sidecars, and startup failure when `$HOME` cannot pass an `flock` probe.
- **High-volume coding-agent runtime (Codex, `~/.codex`):** Uses a 3-layer hybrid: 16
  GiB of canonical per-thread `.jsonl`/`.jsonl.zst` rollout blobs on disk, 6
  domain-sharded SQLite WAL databases (`state_5.sqlite` 1.0 GiB, `logs_2.sqlite` 75 MiB
  / 383M lifetime rows, small `queue`/`goals`/`memories` DBs), and a local Unix-socket
  daemon. It demonstrates both the rule and its violation: keeping raw transcripts on
  disk worked well, while copying large turn payloads back into
  `thread_history_1.sqlite` bloated a single SQLite file to **13.3 GiB**. Active WALs
  also stayed pinned near `wal_autocheckpoint = 1000` (~4 to 5 MiB), and freelist bloat
  reached 20% to 88% when `VACUUM` never ran.
- **Session-scoped coding agent (Claude Code, `~/.claude`):** Uses zero application
  SQLite databases across 10.2 GiB, relying exclusively on lock-free per-session UUID
  `.jsonl`/`.jsonl.zst` files, PID-named session descriptors, and atomic-rename JSON
  configs. Zero locking complexity, trading away fast indexed cross-session relational
  queries.
- **File-tree indexer (`jlevy/fdu`) and git-native issue tracker (`tbd`):** `fdu` avoids
  SQLite and advisory locks entirely by writing immutable per-root binary snapshots
  (`tmp -> sync_all -> rename`) with CRC-32C validation; `tbd` stores one ULID-named
  Markdown+YAML file per entity on a git branch with coarse lockfiles, avoiding live
  SQLite on network mounts while trading away indexed SQL queries over 10k+ rows.

### 4. Where Coarse `mkdir`-Style Locks Help (and Where They Fail)

A coarse `mkdir` lock directory (mirroring `tbd` and Git’s `O_CREAT | O_EXCL` lockfiles)
is a strong replacement for `flock` on **coarse, directory-level coordination**
(repository mirror fetches, staging publication, `VACUUM`, schema rebuilds, and cache
GC), with two essential rules:

1. **Make `mkdir` locks resilient to `os._exit()` and `SIGKILL`:**
   - Because the OS does not remove directories when a process dies, every lock
     directory must contain an atomically written `owner.json` recording
     `{ host, boot_id, pid, pid_start, created_at, heartbeat_at }`.
   - On the **same host** (`owner.host == local_host`), if `os.kill(pid, 0)` raises
     `ESRCH` (or `pid_start` no longer matches), the holder is provably dead.
     Reclaim **immediately** by atomically renaming `<name>.lock` ->
     `<name>.lock.reclaim-<rand>` (ensuring only one waiter wins and never removes a
     peer’s fresh lock), deleting the renamed directory, and retrying `mkdir`.
   - Across **different hosts**, reclaim only after heartbeat expiry (e.g., 60 s).
2. **Never rely on an expirable `mkdir` lock to guard in-place mutation of a live SQLite
   file on NFS:**
   - On **local disk**, SQLite WAL itself enforces safety on the database; normal reads
     and writes take **no `mkdir` lock at all**.
   - On a **pure-NFS fallback**, if a coarse `mkdir` writer lock is used for a compact
     SQLite file, writers must mutate a **private temp copy** and publish via atomic
     `os.replace()`, while readers open `immutable=1` completely lock-free.
     That guarantees even a stale-lock break after a crash can never corrupt the
     published database.

### 5. Two-Store Consistency: Three Explicit Authority Models

Plain files plus SQLite have **no cross-store ACID transaction**. Every application
using the hybrid pattern must explicitly commit to one of three authority models so
every crash interleaving is harmless by construction:

| Authority Model | Write & Sync Contract | Crash & GC Semantics | Best Fit |
| --- | --- | --- | --- |
| **Model 1: Files Canonical -> Rebuildable SQLite Projection** | Producers write/append plain files lock-free (`tmp -> fsync -> rename`, or framed JSONL). SQLite tracks `source_manifest(relpath, dev, ino, size, mtime_ns, content_sha256, byte_offset)` and caches expensive parsing/validation by `(content_sha256, schema_hash)`. | Eventual index lag; rebuild into `.tmp` + atomic swap on corruption or `user_version` bump. | Agent logs, markdown/YAML knowledge bases, local file indexes. |
| **Model 2: Upstream API / Git Canonical -> Dual Disposable Cache** | Blobs write lock-free (`tmp -> fsync -> os.replace`) with observation freshness guards (`updated_at` / ETag / SHA CAS). SQLite commits catalog pages with `(epoch, revision)` OCC. Reads join `(checkpoint, row)` then verify blob freshness/version. | Missing, stale, or corrupt blobs or DB downgrade cleanly to a cache miss and refetch; independent LRU eviction. | GitHub/API caches, repository browsers, derived dashboards. |
| **Model 3: SQLite Pointer Authority -> Immutable CAS Blobs (`blobs/ab/<sha256>`)** | **Write-Ahead Blob, Pointer-Last:** (1) write + hash + `fsync` to `blobs/.tmp/<uuid>`, (2) no-replace `link` to `blobs/<h[0:2]>/<h>` + dir `fsync` + unlink temp (**ABA Dedup Guard:** on `EEXIST`, refresh `mtime` via `utimensat` and re-`stat` so concurrent GC cannot unlink a resurrected hash before step 3), (3) commit DB row storing `h`. | Crash before step 3 leaves at worst a harmless orphan blob; **a committed DB row can never point to a missing or partial blob.** Deferred mark-and-sweep GC skips blobs newer than `now - grace_period` and sweeps via `blobs/.trash/`. | Authoritative local apps with large user-authored attachments, logs, diffs, or artifacts. |

### 6. When to Use This Pattern vs. `fsqlite`

Even when blobs are externalized, an immutable full-snapshot protocol like `fsqlite`
(`f1.0`) pays $O(\text{head size } H)$ per commit.
On a 59.5 MiB catalog backfilled in 464 sequential 100-row pages, `DirectStore` copies
**~13.5 GiB** (**93x plain SQLite**) and a single 200 B status update incurs **~310,000x
write amplification**; on a 1.85 GiB relational KB, single-record durable writes take
2.8 to 3.6 s vs. **0.7 to 1.8 ms** in plain SQLite WAL. Additionally, `fsqlite` `f1.0`
excludes FTS5, bans triggers/DDL in `SnapshotStore`, requires SQLite’s Session extension
(absent from `uv` / `python-build-standalone` CPython stdlib `sqlite3`), and wedges on
`publish.lock` after `SIGKILL`.

- **Use Local SQLite WAL + Hybrid Blobs (this blueprint)** whenever the store can live
  on a local disk (including cloud agents with local `/tmp`), needs fast incremental
  writes, FTS5, triggers, in-place schema migrations, `os._exit()`/`SIGKILL` resilience,
  or zero-dependency Python/Node/Rust bindings.
- **Use an immutable-snapshot protocol (`fsqlite`)** only when **authoritative**
  relational data must stay compact (single-digit MiB, keeping larger artifacts in
  external CAS blobs), must live directly on a validated shared/network mount without a
  server, or requires immutable, sidecar-free portable SQLite snapshots (`seal()`) as a
  primary product artifact.

## Key Insights

1. **Zero `flock` and fast concurrent SQLite are fully compatible.** On verified local
   disk with SQLite `>= 3.51.3`, SQLite WAL handles multi-server reads and writes
   internally with zero external `flock`, per-entity blobs publish lock-free via unique
   temp + `os.replace()`, and coarse directory ops use `mkdir` locks with instant
   same-host dead-PID reclaim.
2. **Never host a disposable cache on an NFS `$HOME`.** Detecting non-local mounts via
   fast OS mount inspection (no subprocess `flock` fork) and relocating disposable
   caches automatically to an owner-only local `/tmp` or `$XDG_RUNTIME_DIR` directory
   eliminates the #1 cloud-agent failure mode.
3. **Most “SQLite locking contention” is self-inflicted.** Switching from `DELETE` mode
   \+ short timeout + `BEGIN DEFERRED` to **WAL + `BEGIN IMMEDIATE` +
   `busy_timeout = 5000` + short non-network write transactions** eliminates
   reader-blocks-writer failures and write-upgrade deadlocks between concurrent servers.
4. **Enforce both ends of the blob boundary.** Put payloads `>= 4 to 16 KiB` on disk as
   plain/CAS files (4x to 5.6x faster reads, zero overflow pages), and put tiny
   per-entity metadata (`< 2 to 4 KiB`) inside SQLite tables (avoiding 40x filesystem
   block waste).
5. **Know the Unix `fcntl` close-drops-lock trap.** Closing *any* raw file descriptor
   opened on an active SQLite file in one thread drops another thread’s POSIX SQLite
   lock in the same process.
   Keep one long-lived connection (or read/write pair) per store per process and never
   open-and-close ad-hoc raw FDs on active SQLite files.

## Comparison Matrix

| Criterion | (A) Recommended: Local WAL (Zero `flock`) + Blobs + Local Auto-Fallback + `mkdir` Coarse Locks | (B) Rollback (`DELETE`) + `flock` | (C) Live SQLite (`DELETE`) + `mkdir` Lock on Every Op | (D) `fsqlite` `f1.0` (`DirectStore` / `SnapshotStore`) | (E) Flat / Sharded JSON or Snapshot+JSONL |
| --- | --- | --- | --- | --- | --- |
| **Uses `flock`?** | **No** | Yes (breaks on NFS) | No | No | No |
| **Multi-server read/write contention** | **None** (lock-free reads, 1 to 5 ms `BEGIN IMMEDIATE` writes) | High (reads block writes) | High (all reads block writes) | High (`DirectStore` serializes full copies; `SnapshotStore` delays visibility) | Lost updates / full rewrites |
| **Cloud-agent NFS `$HOME`** | **Automatic** (relocates disposable cache to local `/tmp`; clean `:memory:` / snapshot fallback if no local disk) | Fails startup | Slow; stale-lock break risks live-DB corruption | Unproven 2-host NFS gate; manual crash wedge | Works for blobs; fails for catalog |
| **50k-row cold page / full backfill** | **0.8 ms / ~1.6 s (~145 MiB I/O)** | 0.8 ms / ~1.6 s (with stalls) | Slow under contention | **~13.5 to 26.9 GiB copied** (93x to 185x SQLite) | 180 ms to 1.8 s / **~6 GiB+ rewritten** |
| **FTS5, triggers, in-place DDL** | **Full native support** | Full (with contention) | Full | **Restricted / excluded** | None |
| **`os._exit()` / `SIGKILL` recovery** | **Instant & automatic** (WAL + same-host `ESRCH` `mkdir` reclaim) | Instant (`flock`) | Stale-lock wedge or live corruption | **Manual offline recovery** | Orphan `.tmp` files only |
| **Dependencies (Python / Node / Rust)** | **Zero** (stdlib `sqlite3` / `node:sqlite` / `rusqlite`) | Zero | Zero | Node >= 24 (`node:sqlite`) or Rust/APSW | Zero |

## Options Considered

### Option A (Recommended): Local SQLite WAL (Zero `flock`) + Hybrid Blobs + Local Auto-Fallback + Coarse `mkdir` Locks

**Description:** Combine verified local-disk SQLite WAL (with zero external `flock`,
`BEGIN IMMEDIATE`, `busy_timeout`, and long-lived connections), lock-free atomic plain
files for payloads `>= 4 to 16 KiB`, compact SQLite tables for indexed rows and tiny
`< 2 to 4 KiB` metadata, coarse `mkdir` locks with instant same-host dead-PID reclaim
for directory-level maintenance, automatic relocation of disposable caches off NFS
`$HOME` onto local temp/runtime storage, and a clean pure-NFS degraded fallback.

**Pros:**
- Sub-millisecond cold reads, microsecond warm RAM reads, and 1 to 5 ms multi-server
  writes up to 50,000+ rows.
- Zero `flock` anywhere; handles cloud-agent containers automatically.
- Full SQLite feature set (FTS5, triggers, transactions, in-place migrations) with zero
  third-party dependencies.
- Safe and instant recovery after `os._exit()` or `SIGKILL`.

**Cons:**
- On an NFS `$HOME` mounted across multiple distinct physical hosts, each host warms its
  own local disposable cache instead of sharing one live cache over the network.
- Requires one explicit authority model (Model 1, 2, or 3) to keep plain files and
  SQLite rows consistent.

### Eliminated Options

- **Rollback (`DELETE`) SQLite + `flock`:** Eliminated because readers block writers,
  short timeouts fail under concurrent servers, and `flock` fails on NFS/cloud-agent
  mounts.
- **Live SQLite (`DELETE`) + `mkdir` lock on all reads and writes:** Eliminated because
  readers block writers and stale-lock reclamation risks corrupting the sole live
  database file.
- **`fsqlite` `f1.0` for local multi-server caches:** Eliminated due to $O(H)$ copy
  amplification (93x to 310,000x on active catalogs), permanent `publish.lock` wedging
  under `SIGKILL`, FTS5/trigger/DDL restrictions, and CPython stdlib lacking SQLite’s
  Session extension.
- **Sharded JSON or Snapshot+JSONL:** Eliminated because sharded JSON breaks cross-file
  atomicity and sorted multi-filter pagination, while Snapshot+JSONL reinvents SQLite
  WAL with $O(N)$ cold reads and compaction spikes.

## Recommendations: Reusable Engineering Blueprint

### 1. Three-Tier Data Placement Rules

| Tier | Format | Decision Boundary | Operational Rule |
| --- | --- | --- | --- |
| **Tier 0: Single Flat Atomic JSON** | `tmp -> fsync -> os.replace` | **Total size <= 512 KiB to 1 MiB** (<= ~1,000 small rows), whole-set reads | Use for bounded configs, small metadata snapshots, and tiny isolated status maps. Stop using flat JSON once cardinality can exceed ~2,000 rows. |
| **Tier 1: Compact SQLite Tables** | Indexed WAL tables | **Unbounded / > 1,000 rows**, multi-filter/range pagination, FTS5 search, atomic multi-row updates, OR **tiny per-entity metadata (< 2 to 4 KiB)** | Separate high-churn operational tables (status, refresh timestamps, timing) from structural rows so they do not bump `checkpoint.revision` or churn main B-tree pages. |
| **Tier 2: Plain Per-Entity / CAS Files** | `<id>.json`, `.jsonl.zst`, `blobs/ab/<sha256>` | **Payloads >= 4 to 16 KiB**, append-only logs, heterogeneous / lazy-versioned records | Write lock-free via `<name>.<pid>.<rand>.tmp -> fsync -> os.replace`. Shard directories (e.g., 2-char hex prefix or numeric buckets) before exceeding ~5,000 to 10,000 files per directory. |

### 2. Local-Filesystem Detection and Cache Placement (Zero `flock`)

1. **Detect filesystem locality with a fast read-only OS mount check (< 1 ms, no
   child-process `flock` fork):**
   - **Linux:** Parse `/proc/self/mountinfo` selecting the **last** matching mount
     prefix (`mount.length >= best.mount.length`, never strict `>`, so over-mounts like
     `overlay` or `nfs4` shadow underlying `rootfs`/`ext4`). Treat `nfs`, `nfs4`,
     `cifs`, `smb3`, `9p`, `fuse.sshfs`, `fuse.gcsfuse`, `fuse.s3fs`, `autofs`, and
     unverified FUSE mounts as non-local.
   - **macOS:** Check `statfs()` `f_flags & MNT_LOCAL` and verify `f_fstypename` is not
     a network/FUSE type (`nfs`, `smbfs`, `afpfs`, `webdav`, `osxfuse`, `macfuse`).
2. **Place disposable caches automatically on local disk:**
   - If the default cache root (e.g., `~/.cache/<app>`) is **local**, run **Local WAL
     Mode** there.
   - If the default cache root is **non-local** and the user did not force an explicit
     `APP_CACHE_DIR`, automatically relocate the disposable cache to an owner-only
     (`0700`, `O_NOFOLLOW`, verified `st_uid == os.getuid()`) local directory under
     `$XDG_RUNTIME_DIR/<app>-cache` or `/tmp/<app>-cache-<uid>` and log a single
     diagnostic note.
   - If **no local writable directory exists** (or an explicit `APP_CACHE_DIR` points to
     NFS), automatically enter **Non-Local Degraded Mode** (Section 5 below) rather than
     corrupting WAL.

### 3. Hardened Local SQLite WAL Profile

Apply these settings uniformly across every process opening `catalog.sqlite3`:

```sql
PRAGMA journal_mode = WAL;
PRAGMA synchronous = NORMAL;      -- use FULL for authoritative non-cache data
PRAGMA busy_timeout = 5000;       -- 5 s wait on brief peer commits
PRAGMA foreign_keys = ON;
PRAGMA temp_store = MEMORY;
PRAGMA cache_size = -4096;        -- 4 MiB page cache per connection
PRAGMA wal_autocheckpoint = 1000; -- caps steady-state WAL near ~4 MiB
```

**Five non-negotiable rules for contention-free multi-server operation:**

1. **Always write with `BEGIN IMMEDIATE`:** Open connections with `isolation_level=None`
   (Python `sqlite3`) or explicit transaction helpers so every write starts with
   `BEGIN IMMEDIATE`, eliminating `BEGIN DEFERRED` read-to-write lock upgrade deadlocks
   that bypass `busy_timeout`. Wrap write transactions in bounded jittered retries on
   `SQLITE_BUSY` / `SQLITE_BUSY_SNAPSHOT` (e.g., 5 ms -> 20 ms -> 50 ms -> 100 ms,
   capped at 5 s).
2. **Never hold transactions across network, API, or subprocess I/O:** Fetch external
   data first, then open `BEGIN IMMEDIATE`, apply rows in ~1 to 5 ms, and `COMMIT`.
3. **Require SQLite `>= 3.51.3` (or gate checkpointing):** On SQLite `>= 3.51.3`, native
   WAL autocheckpointing is safe across concurrent processes with zero external locks.
   On older system SQLite (`< 3.51.3`), set `PRAGMA wal_autocheckpoint = 0` and run
   `PRAGMA wal_checkpoint(PASSIVE)` under the coarse `mkdir` maintenance lock.
4. **Prevent the Unix `fcntl` close-drops-lock bug:** Keep one long-lived connection (or
   a read + write pair) per database per server process rather than opening and closing
   raw admission FDs on every request.
   If raw FDs must ever inspect the DB or `-wal`/`-shm` sidecars in-process, defer
   closing them while any SQLite connection in the process holds that `(st_dev, st_ino)`
   open.
5. **Maintain B-tree health & warm reads:**
   - Check `PRAGMA application_id` and `PRAGMA user_version` on open; refuse newer
     unknown versions fail-closed (`NewerSchemaError`), upgrade older versions
     transactionally, and run `PRAGMA optimize` on close.
   - Run a one-shot `VACUUM` under the coarse `mkdir` maintenance lock after a bulk
     descending-key backfill completes (`> 5,000` rows) to reclaim ~48% B-tree split
     bloat.
   - Export portable single-file copies safely via `VACUUM INTO <tmp>` -> `F_FULLFSYNC`
     (on macOS) -> atomic `os.replace()` (never raw `cp` of a live WAL file).
   - Attach a process-local warm RAM cache keyed on `(epoch, revision)` from a 1-row
     `checkpoint` table for sub-millisecond UI rendering and search.

### 4. Coarse `mkdir` Lock Protocol (`DirLock`, Replacing `flock`)

Reserve `DirLock` strictly for **coarse operations** (repository mirror clone/fetch,
directory staging, `VACUUM`, schema rebuilds, cache GC), never for normal SQLite WAL
reads or writes:

1. **Acquire (`locks/<name>.lock`):** `os.mkdir(lock_dir, 0o700)`. Immediately write
   `owner.json` (`{ host, boot_id, pid, pid_start, token, created_at, heartbeat_at }`)
   via atomic sibling temp + `os.replace()` inside `lock_dir`. Refresh `heartbeat_at`
   every ~5 s during long tasks.
2. **Contend & Reclaim on `FileExistsError`:**
   - Read `owner.json` (allowing ~200 ms grace if `mkdir` just occurred and `owner.json`
     is being written).
   - **Same-host instant dead-PID reclaim:** If `owner.host == local_host` (and
     `boot_id` matches when present) and either `os.kill(owner.pid, 0)` raises
     `ProcessLookupError` (`ESRCH`) or the OS process start time differs from
     `owner.pid_start`, atomically rename `lock_dir` -> `lock_dir + f".reclaim-{rand}"`
     (ignoring `FileNotFoundError` if a peer won the reclaim), `rmtree` the renamed
     directory, and immediately retry `os.mkdir()`.
   - **Cross-host / stale-heartbeat reclaim:** If `now - heartbeat_at > stale_seconds`
     (e.g., 60 s) or `owner.json` is still missing after 5 s, reclaim via the same
     atomic rename-then-remove sequence.
   - Otherwise sleep with short jitter (25 to 100 ms), checking a cancellation event on
     every tick so shutdowns and cancelled requests never block indefinitely.
3. **Release:** Verify `owner.json` still matches our `token` before renaming `lock_dir`
   aside and deleting it, ensuring a paused holder never removes a lock legitimately
   reclaimed by another process.

### 5. Non-Local Degraded Mode (Pure-NFS Fallback Without `flock` or WAL)

When no local writable directory is available and the store must sit on a
network/NFS-like mount:

- **Primary fallback (recommended for disposable caches at any scale):** Run the SQLite
  index in **process-local `:memory:`** mode (full speed, FTS5, zero disk locking, zero
  cross-server contention) while reading and writing per-entity `<id>.json` blobs
  lock-free on disk via unique temp + `os.replace()`.
- **Optional persistent fallback (only for compact stores `<= 10 MiB` needing cross-run
  persistence on pure NFS):** Keep the SQLite file in rollback (`DELETE`) mode on disk.
  Readers open `file:<path>?mode=ro&immutable=1` completely **lock-free**. Writers
  acquire the coarse `DirLock`, copy to a private temp DB, apply a coalesced batch of
  updates, `fsync`, and publish via atomic `os.replace()`. Because the live published
  file is never mutated in place, readers never block writers and even a stale `DirLock`
  break after `os._exit()` cannot corrupt the on-disk database.

## Next Steps

For any local-first multi-process application adopting this blueprint:

- [ ] Replace any startup `flock` probe with a read-only OS mount-locality check (Linux
  `/proc/self/mountinfo` with `>=`, macOS `statfs` `MNT_LOCAL`) and automatic local-temp
  fallback when `$HOME` is non-local.
- [ ] Configure SQLite stores with WAL + `BEGIN IMMEDIATE` (`isolation_level=None`) +
  `busy_timeout = 5000` + jittered `SQLITE_BUSY` retry + SQLite `>= 3.51.3` guard,
  removing application-level `flock` from SQLite read/write paths.
- [ ] Keep one long-lived connection (or read/write pair) per store per process to
  prevent `fcntl` close-drops-lock bugs, and add a multi-process concurrent read+write
  stress test verifying zero `database is locked` failures.
- [ ] Move payloads `>= 4 to 16 KiB` into lock-free atomic plain/CAS files (under an
  explicit Model 1, 2, or 3 authority contract) and fold tiny `< 2 to 4 KiB` sidecar
  files into dedicated SQLite tables; add post-backfill `VACUUM`, FTS5, and
  `(epoch, revision)` warm-RAM caching where needed.
- [ ] Replace remaining directory-level `flock` calls (mirror refreshes, staging,
  `VACUUM`, GC) with `DirLock` (`mkdir` + `owner.json` + instant same-host `ESRCH`
  dead-PID reclaim), and wire `:memory:` (or atomic-replace `immutable=1`) as the
  pure-NFS fallback.

## References

- [fsqlite Architecture and Design](../fsqlite-design.md) (design constraints, operating
  envelope, and when immutable snapshot protocols are justified over local SQLite WAL)
- [fsqlite Schema Evolution and Workload Fit](research-2026-08-01-schema-evolution-and-workload-fit.md)
  (workload-fit measurements and copy-on-write scaling floor)
- [SQLite Write-Ahead Logging (WAL)](https://sqlite.org/wal.html) (shared-memory `-shm`
  architecture and the SQLite 3.51.3 WAL-reset race fix)
- [SQLite Over a Network Filesystem](https://sqlite.org/useovernet.html) (official
  analysis of POSIX locks and NFS/SMB hazards)
- [SQLite Transactions (`BEGIN IMMEDIATE`)](https://sqlite.org/lang_transaction.html)
  (preventing deferred read-to-write lock upgrade deadlocks)

<!-- This document follows common-doc-guidelines.md.
See github.com/jlevy/practical-prose and review guidelines before editing.
-->
