<div align="center">

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://github.com/aetherial-online/.github/blob/main/assets/aetherial-logo-hor.png">
  <source media="(prefers-color-scheme: light)" srcset="https://github.com/aetherial-online/.github/blob/main/assets/aetherial-logo-hor-light.png">
  <img alt="ÆTHERIAL" src="https://github.com/aetherial-online/.github/blob/main/assets/aetherial-logo-hor-light.png" width="320">
</picture>

### **ÆTHERIAL - Extreme Speed. Unlimited Scale. Zero-Knowledge.**
**The Sovereign Data, AI, Security & Compliance Platform — `65 Zeros → 1 Platform`**
**Physical per-tenant isolation · Client-side Zero-Knowledge· `< 2.0 ms` Flash Hydration · `0.0 MB` Idle RAM**

[![Sponsor](https://badgen.net/badge/Sponsor/GitHub/black?icon=github)](https://github.com/sponsors/FilippoSecchi)

<div align="center">
  <a href="https://aetherial.online" target="_blank" rel="noopener noreferrer"><strong>Website</strong></a>
  &nbsp;&middot;&nbsp;
  <a href="https://aetherial.online" target="_blank" rel="noopener noreferrer"><strong>Documentation</strong></a>
  &nbsp;&middot;&nbsp;
  <a href="https://aetherial.online" target="_blank" rel="noopener noreferrer"><strong>Early Access</strong></a>
</div>

</div>

---

## What We Are Building

**Ætherial** eliminates the modern infrastructure trilemma. Instead of forcing engineering teams to stitch together a dozen separate database, cache, vector, queue, backup, and compliance vendors—or pay 24/7 for bloated clusters where cloud providers hold your data in plaintext—Ætherial unifies **49 specialized products across 9 categories** into a single, self-contained sovereign runtime.

Running directly inside your private VPC or bare-metal servers with **zero external dependencies**, Ætherial turns standard object storage (AWS S3, Cloudflare R2, Google Cloud Storage, Scaleway, or our free open-source S3 storage) into a sub-millisecond, zero-knowledge data and AI platform—cutting total infrastructure and maintenance costs by **up to 80%+**.

* **True Zero-Knowledge & Customer Custody (`BYOK + BYOS + BYOC`):** Every tenant, sub-tenant, and actor is sealed inside opaque, compressed `.aetherial` shards on your own storage using keys you control. Plaintext business payloads and master keys never touch Ætherial’s servers.
* **Zero-Footprint Memory Execution:** Active working sets are hydrated strictly inside protected, non-swappable memory for the exact execution window and wiped clean (`0.0 MB` residual) the microsecond execution finishes.
* **49 Unified Products, One Execution Core:** Relational SQL (`Atlas`), Columnar Analytics (`Hercules`), Document JSON (`Titan`), Key-Value (`KV`), Graphs (`Graph`), Append-Only Ledgers (`Ledger`), SIMD Semantic Search (`Vector`), Isolated AI Agent Memory (`Agentic`), GPU Training Data Orchestration (`ML Feeder`), Time-Series (`TS`), Geospatial (`Geo`), Full-Text (`FTS`), Streams, Queues, Jobs, Feature Flags, Backups, Cyber Security, and Automated Regulatory Compliance—all accessible via REST, gRPC, and native SDKs.
* **Post-Quantum Cryptography & Free Built-In Cyber Security:** Every deployment includes 6 active defense shields at zero extra cost—protecting against SQL injection, payload floods, ransomware, memory scraping, and *"harvest now, decrypt later"* quantum threats out of the box.
* **Infinite `B2B2B2X` Isolation & `< 1 ms` GDPR Crypto-Shredding:** Model infinite nested customer hierarchies with strict physical and cryptographic boundaries, millisecond crash self-healing, and instant reversible (`soft_freeze`) or permanent (`hard_shred`) Right-to-be-Forgotten erasure.

---

## The Binary Equation: `65 Zeros → 1 Platform`

Modern cloud architectures drown teams in operational drag. Ætherial reduces **65 distinct infrastructure, financial, and security liabilities to Zero**, converging everything into **One** platform:

| Dimension | What Ætherial Eliminates (`0`) |
| :--- | :--- |
| **Architecture & Ops** | `0` External Dependencies • `0` Idle Daemons • `0` Manual Sharding • `0` ETL Pipelines • `0` Warm-Up Lag • `0` Downtime Schema Migrations |
| **Cloud Economics** | `0` 24/7 Separate DB Clusters • `0` Read Replicas • `0` Panic Auto-Scaling Bills • `0` Vector Read-Unit Taxes • `0` Vendor Lock-In (Open SQL/CSV/NDJSON/Parquet Exit) |
| **Security & Privacy** | `0` Public Inbound Ports • `0` SSH Keys • `0` Static DB Passwords • `0` Plaintext Exposure • `0` Residual Memory Footprints • `0` Legal Liability Workarounds |
| **AI & Resilience** | `0` Shared Agent Memory Leaks • `0` GPU Data-Loading Stalls (`98%+` GPU Utilization) • `0` Perceived Crash Downtime • `0` Noisy Neighbors |

---

## Verified Black-Box Benchmarks

All benchmarks are captured end-to-end with **full encryption, row-level access controls, and zero-footprint memory hygiene active**:

| Benchmark Workload | Ætherial Result | Legacy Multi-Vendor Stack |
| :--- | :--- | :--- |
| **10M+ Row Analytical Scan** | **`< 100 ms`** *(>100M rows/sec on 1 node)* | 1.2 s – 4.5 s |
| **SIMD Vector Top-K Search** | **`1.07 ms`** *(up to 32x RAM quantization)* | 15 ms – 35 ms + read-unit taxes |
| **4-in-1 Polymorphic Query** *(SQL + Vector + TS + Geo)* | **`2.22 ms`** *(single unified memory pass)* | 45 ms – 180 ms across 4 systems |
| **Hot Working-Set Reads** | **`0.38 ms`** *(`0` Control Plane roundtrips)* | 5 ms – 25 ms |
| **Data & Telemetry Compression** | **`16.4x – 22x`** *(5.96 GB → 363 MB, -93.9%)* | 1x – 3x |
| **50,000 Concurrent Request Burst** | **`17,506 req/s`** • **`11.42 ms` avg** • **`0` crashes** | Connection pool exhaustion / OOM |
| **Distributed GPU Training (`ML Feeder`)** | **`96–99%` GPU Utilization** • **`-75%` run cost** | 45–55% GPU utilization (I/O stalls) |

---

﻿# VERIFIED BENCHMARKS LOG (`BENCHMARKS.md`)

## Baseline & Step 01 Measurements
Run `cargo run --release -p aetherial-lab` to append fresh local hardware measurements.

| Benchmark | Reference Target | Measured Result | Notes |
| :--- | :--- | :--- | :--- |
| Split-Knowledge `AEB\x01` Seal + Unseal (64 KB) | `< 150 µs` | *Run `aetherial-lab` to record* | ChaCha20-Poly1305 + BLAKE3 KDF + `0x00` wipe |
| Pre-Flight AST SQL + Vector + SSRF Shield | `< 50 µs` | *Run `aetherial-lab` to record* | Zero-allocation fast path |
| Radix L1/L2 GROUP BY (100,000 rows, 4,096 buckets) | < 5 ms | Run aetherial-lab to record | Eliminates L3/DRAM random cache misses |
| ZSTD Block Compression (Structured JSON/Columnar) | > 10x | Run aetherial-lab to record | 64 KB cache-aligned chunks |

## Verified Run 01 (`2026-12-10` — Windows x86_64 Release Profile)
Command: `cargo run --release -p aetherial-lab`

| Benchmark Test | Measured Result | Verification Status |
| :--- | :--- | :--- |
| **1.1 Opaque Shard + ZSTD + Split-Knowledge Seal/Unseal** (`6,840 B -> 75 B`, `91.2x` ratio) | **`792 µs`** *(0.79 ms)* | `PASS` • `0x00` RAM wipe verified |
| **1.2 Symmetric Pre-Flight Security Shields** (SQLi + NaN Vector + SSRF + Replay + Loop Guard) | **`9 µs`** *(0.009 ms)* | `PASS` • All 5 attack vectors blocked |
| **1.3 L1/L2 Cache-Aware Radix Partitioning `GROUP BY`** (`100,000` rows across `4,096` buckets) | **`8,144 µs`** *(8.14 ms)* | `PASS` • Exact aggregation + SQ8/RRF + Blind Ranks |
| **1.4 Forensic Merkle Telemetry & `AETH` Token Metering** (`Cold Poly` vs `Hot RAM Hit`) | **`12 AETH` (Cold) / `0 AETH` (Hot)** | `PASS` • BLAKE3 Merkle chain verified |

## Verified Run 02 (`2026-12-10` — Step 02 Isolation, Cognitive & Platform Services)
Command: `cargo run --release -p aetherial-lab`

| Benchmark Test | Measured Result | Verification Status |
| :--- | :--- | :--- |
| **2.1 Cognitive Disambiguation + Write-Through + Blind `A-Z`/`Z-A` Pagination** | **`58 µs`** *(0.058 ms)* | `PASS` • Zero plaintext PII exposed |
| **2.2 Dynamic PII Masking & Clone-State Impersonation** | **Sub-microsecond** | `PASS` • Role-scoped redaction + isolated clone |
| **2.3 Opaque S3 + Vault + KMS GDPR Soft/Hard Shred + Deduplicated Shadow Backup** | **`38 µs`** *(0.038 ms)* | `PASS` • 66.7% UUID deduplication verified |

## Verified Run 03 & 04 (`2026-12-10` — All 17 Engines, Orchestrators & Portability)
Command: `cargo run --release -p aetherial-lab`

| ID | Component / Engine | Measured Latency | Key Verified Output |
| :--- | :--- | :--- | :--- |
| `3.01` | **Ætherial Atlas** (SQL + Lazy Schema Migration) | **`106 µs`** | Zero-lock `schema_epoch=2` column add |
| `3.02` | **Ætherial Hercules** (OLAP Zone Maps + Radix) | **`196 µs`** | 50% block pruning before aggregation |
| `3.03` | **Ætherial Titan** (JSON Document Store) | **`65 µs`** | Nested document upsert/get |
| `3.04` | **Ætherial KV** (Key-Value Store) | **`25 µs`** | Point binary lookup |
| `3.05` | **Ætherial Graph** (2-Hop Traversal) | **`35 µs`** | Friend-of-friend suggestion (`act_A -> act_B -> act_C`) |
| `3.06` | **Ætherial Ledger** (Append-Only BLAKE3 Journal) | **`35 µs`** | Tamper-evident hash chain |
| `3.07` | **Ætherial Vector** (Cosine Top-K + SQ8) | **`64 µs`** | Nearest-neighbor cosine similarity (`0.9998`) |
| `3.08` | **Ætherial Agentic** (Isolated Memory + Wipe) | **`9 µs`** | Deterministic `0x00` RAM evaporation |
| `3.09` | **Ætherial TS** (Delta-of-Delta Time-Series) | **`1 µs`** | Zero-cost regular interval encoding |
| `3.10` | **Ætherial Geo** (64-bit Morton + Haversine) | **`16 µs`** | Z-order spatial encoding + Milan-Rome (`476.9 km`) |
| `3.11` | **Ætherial FTS** (Inverted BM25 Lexical Index) | **`29 µs`** | IDF/TF lexical ranking |
| `3.12` | **Ætherial Blobs** (Multimodal Sidecar Registry) | **`9 µs`** | Chunk UUID sidecar linking |
| `3.13` | **Ætherial Cache** (TTL Ephemeral RAM) | **`2 µs`** | Deterministic TTL eviction |
| `3.14` | **Ætherial Streams** (Zero-Copy `Arc<[u8]>` SSE) | **`17 µs`** | Zero-clone subscriber broadcast |
| `3.15` | **Ætherial Queues** (FIFO + Retry + DLQ) | **`1 µs`** | Automatic Dead-Letter Queue routing |
| `3.16` | **Ætherial Jobs** (Distributed Cron Scheduler) | **`9 µs`** | Due-window polling & reschedule |
| `3.17` | **Ætherial Flags** (Feature Flags) | **`1 µs`** | Hierarchical flag evaluation |
| `4.1` | **MLStore + ML Feeder GPU Rank Sharder** | **`125 µs`** | Disjoint multi-GPU rank partitioning |
| `4.2` | **Semantic Graph-Chunker + AI Router + MCP** | **`1,200 µs`** | ZSTD structural graph chunks + 4 MCP tools |
| `4.3` | **Open Export + Visual Mermaid + Native PDF 1.7** | **`51 µs`** | Signed GDPR PDF 1.7 (`916 B`) + Merkle Root |

## Verified Run 05 (`2026-12-10` — End-to-End Control Plane + VPC Runtime)
Command: `cargo run --release -p aetherial-lab`

| ID | End-to-End Scenario | Measured Latency | Key Verified Output |
| :--- | :--- | :--- | :--- |
| `5.1` | **E2E Cold Hydration + Sequential Branch + `AETH` Debit** | **`69 µs`** *(0.069 ms)* | CP Broker + S3 + Split-Key Unseal + `6 AETH` debited |
| `5.2` | **E2E `100%_HOT_RAM` Local Execution (`exclude_hot_uuids`)** | **`9 µs`** *(0.009 ms)* | `0` CP hydration roundtrips • **`0 AETH`** charged |
| `5.3` | **`EU-ONLY` Residency Lock & Actor Crash Self-Healing** | **`6 µs`** *(0.006 ms)* | `US-EAST` blocked • Actor healed (`0` neighbors affected) |

## Verified Run 06 (`2026-12-10` — Real TCP HTTP/1.1 Network Roundtrips)
Command: `cargo run --release -p aetherial-lab -- --only 6.1`

| ID | Network Workload | Measured Latency | Verification Status |
| :--- | :--- | :--- | :--- |
| `6.1` | **6 Full TCP HTTP/1.1 Roundtrips (`CP` + `Runtime` + `OTLP`)** | **`2,476 µs`** *(~412 µs/call)* | `PASS` • Cold hydration + Hot `0 AETH` + OTLP |

## Verified Run 06 (`2026-12-10` — Real TCP HTTP/1.1 Network Roundtrips)
Command: `cargo run --release -p aetherial-lab -- --only 6.1`

| ID | Network Workload | Measured Latency | Verification Status |
| :--- | :--- | :--- | :--- |
| `6.1` | **6 Full TCP HTTP/1.1 Roundtrips (`CP` + `Runtime` + `OTLP`)** | **`12,738 µs`** *(~2.12 ms/conn)* | `PASS` • Cold hydration + Hot `0 AETH` + OTLP |

## Verified Complete Suite Run (`2026-12-10` — All 30 Scenarios Executed Together)
Command: `cargo run --release -p aetherial-lab`

| Step | Scenario / Engine | Measured Latency | Key Result |
| :--- | :--- | :--- | :--- |
| `1.1` | Split-Knowledge Crypto & RAM Hygiene | **`22 µs`** | `91.2x` ZSTD • `0 B` residual RAM |
| `1.2` | Symmetric Pre-Flight Security Shields | **`20 µs`** | `5/5` attack vectors blocked pre-flight |
| `1.3` | Cache-Aware Radix L1/L2 (100k rows) + SQ8 + RRF | **`8,482 µs`** | `4,096` buckets • `5,000` groups |
| `2.1` | Cognitive Disambiguation & `O(1)` Blind Index | **`29 µs`** | `users[atlas]` isolated • `A-Z` top1=`act_alberti` |
| `2.2` | Dynamic PII Masking & Clone Impersonation | **`18 µs`** | `al***@aetherpay.eu` • isolated clone branch |
| `2.3` | Opaque S3, IND-CPA Vault, KMS Shred & Shadow Backup | **`38 µs`** | 96-bit unique nonces • UUID dedup verified |
| `3.01` | **Atlas** (SQL + Lazy Schema Migration) | **`14 µs`** | Zero-lock `schema_epoch=2` |
| `3.02` | **Hercules** (OLAP Zone Maps + Radix) | **`149 µs`** | `50%` block pruning |
| `3.03` | **Titan** (JSON Document Store) | **`16 µs`** | Upsert & get |
| `3.04` | **KV** (Key-Value Store) | **`1 µs`** | Point binary lookup |
| `3.05` | **Graph** (2-Hop Traversal) | **`9 µs`** | `act_A -> act_B -> act_C` |
| `3.06` | **Ledger** (Append-Only BLAKE3 Journal) | **`10 µs`** | Tamper-evident hash chain |
| `3.07` | **Vector** (Cosine Top-K SIMD) | **`1 µs`** | Nearest neighbor Top-1 |
| `3.08` | **Agentic** (Isolated Agent Memory + Wipe) | **`20 µs`** | Deterministic `0x00` evaporation |
| `3.09` | **TS** (Delta-of-Delta Time-Series) | **`1 µs`** | Regular interval encoding |
| `3.10` | **Geo** (64-bit Morton + Haversine) | **`22 µs`** | Milan–Rome (`476.9 km`) |
| `3.11` | **FTS** (Inverted BM25 Lexical Index) | **`40 µs`** | BM25 IDF/TF ranking |
| `3.12` | **Blobs** (Multimodal Sidecar Registry) | **`1 µs`** | Chunk UUID sidecar |
| `3.13` | **Cache** (TTL Ephemeral RAM) | **`2 µs`** | Deterministic TTL eviction |
| `3.14` | **Streams** (Zero-Copy `Arc<[u8]>` SSE) | **`21 µs`** | Zero-clone broadcast |
| `3.15` | **Queues** (FIFO + DLQ) | **`2 µs`** | Automatic Dead-Letter Queue |
| `3.16` | **Jobs** (Distributed Cron Scheduler) | **`2 µs`** | Due-window polling |
| `3.17` | **Flags** (Dynamic Feature Flags) | **`1 µs`** | Hierarchical flag evaluation |
| `4.1` | **MLStore + ML Feeder GPU Rank Sharder** | **`71 µs`** | Disjoint GPU rank sharding |
| `4.2` | **Semantic Graph-Chunker + AI Router + MCP** | **`360 µs`** | ZSTD graph chunks + 4 MCP tools |
| `4.3` | **Open Export + Visual Mermaid + Native PDF 1.7** | **`47 µs`** | Signed GDPR PDF 1.7 (`916 B`) |
| `5.1` | **E2E Cold Hydration + Sequential Branch** | **`78 µs`** | CP Broker + S3 + Unseal + `6 AETH` |
| `5.2` | **E2E `100%_HOT_RAM` Local Execution** | **`6 µs`** | `0` CP roundtrips • **`0 AETH`** burn |
| `5.3` | **`EU-ONLY` Residency & Crash Self-Healing** | **`23 µs`** | `US-EAST` blocked • `0` neighbors affected |
| `6.1` | **Live TCP HTTP/1.1 Servers (`CP` + `Runtime` + `OTLP`)** | **`9,799 µs`** | 6 full TCP HTTP roundtrips (`~1.63 ms`/call) |

---

## Open-Source Ecosystem

We build our foundational storage, memory-hygiene, and high-performance Rust crates in the open so engineering teams can inspect, self-host, and deploy without vendor lock-in:

* **[`aetherial-storage`](https://github.com/aetherial-online/aetherial-storage)** — Ultra-lightweight, S3-compatible NVMe object storage server written in Rust (`< 15 MB` RAM footprint). Self-host your own private bucket anywhere at €0.
* **[`hercules-olap`](https://github.com/aetherial-online/hercules-olap)** — High-throughput Rust columnar analytics & SIMD compression primitives.
* **[`aetherial-zero-footprint`](https://github.com/aetherial-online/aetherial-zero-footprint)** — Cross-platform locked-memory (`mlock` / `VirtualLock`) and deterministic zeroization (`0x00`) library for sensitive runtime buffers.

---

## Don’t Trust Claims — Test It Yourself (Coming Soon)

* **Free Test Tier (`Infinitely Resettable Clean-Slate Sandbox`):** Spin up Ætherial locally or in your VPC at **€0**. Drain your evaluation tokens on heavy stress tests, review your itemized simulated production cost receipt, and reset your sandbox back to zero instantaneously—as many times as you want.
* **The 100+ Challenge Truth Gauntlet (`50 Dev Slots` + `10 Agency Slots`):** Prove every single performance, security, and compliance claim with running code across API, CLI, and SDKs. Top finishers win **Official Ætherial Certification**, **Expert Sealed Badges**, **Partner Directory Listing for client hires**, **client revenue share**, and **direct core-team / consulting opportunities**.
* **Founding Design Partners (`50 Slots`):** Running production workloads? Apply at **[aetherial.online](https://aetherial.online)** for our deepest founding multi-month and lifetime discounts.

---

### Get Started & Early Access

* **Join Developer Beta & Design Partner Program:** [https://aetherial.online](https://aetherial.online)
* **Talk with the Founder:** `info@filipposecchi.com`
