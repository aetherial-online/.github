<div align="center">

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://github.com/aetherial-online/.github/blob/main/assets/aetherial-logo-hor.png">
  <source media="(prefers-color-scheme: light)" srcset="https://github.com/aetherial-online/.github/blob/main/asets/aetherial-logo-hor-light.png">
  <img alt="ÆTHERIAL" src="https://github.com/aetherial-online/.github/blob/main/assets/aetherial-logo-hor-light.png" width="320">
</picture>

# **ÆTHERIAL**
### **The Invisible Stateless Data Fabric**
**Physical per-tenant isolation · Client-side Zero-Knowledge (`AES-256-GCM`) · `< 2.0 ms` Flash Hydration · `0.0 MB` Idle RAM**

<div align="center">
  <a href="https://aetherial.online" target="_blank" rel="noopener noreferrer"><strong>Website</strong></a>
  &nbsp;&middot;&nbsp;
  <a href="https://aetherial.online" target="_blank" rel="noopener noreferrer"><strong>Documentation</strong></a>
  &nbsp;&middot;&nbsp;
  <a href="https://aetherial.online" target="_blank" rel="noopener noreferrer"><strong>Early Access</strong></a>
</div>

</div>

---

### What We Are Building

**Ætherial** eliminates the legacy database trilemma. Instead of forcing engineering teams to choose between insecure shared-table pools, `300ms–2.5s` serverless cold starts, or paying 24/7 for idle database clusters, Ætherial turns cold object storage (**AWS S3, Cloudflare R2, GCS, or Sovereign On-Premise**) into a **sub-millisecond, 5-in-1 multi-engine data fabric**—cutting cloud infrastructure TCO by up to **80%**.

* **Zero-Knowledge & BYOB/BYOK Custody:** Every tenant or end-user lives in its own `AES-256-GCM` sealed `.aetherial.bin` volume inside *your own* bucket. Clear-text business payloads and keys never touch Ætherial’s servers.
* **Deterministic Memory Hygiene (`mlock` + `zeroize`):** Decrypted pages are pinned in swap-locked RAM and wiped to `0x00` (`0.0 MB` residual) the microsecond execution completes.
* **Unified 5-in-1 Poly-Engine:** Relational SQL, JSON Documents, Nanosecond KV Cache, Embedded Graphs, and Vector RAG / FIFO Queues through one atomic call: `aetherial.execute()`.
* **`1 ms` GDPR Crypto-Shredding & Fractal B2B2B (`Overlord™`):** Instant cryptographic Right-to-be-Forgotten erasure and infinite recursive multi-tier isolation (`D1 -> D2 -> Dn`).

---

### Public Repositories

| Repository | Description | License |
| :--- | :--- | :--- |
| **[`hercules-olap`](https://github.com/aetherial-online/hercules-olap)** |  standalone, single-binary columnar database engine written in 100% safe Rust. Designed for real-time telemetry, log ingestion, observability, and high-concurrency analytical queries,combines lock-free `Apache Arrow` in-memory ingestion buffers, crash-safe Write-Ahead Logging (WAL), background ZSTD-compressed `Apache Parquet` compaction, and vectorized `Apache DataFusion` SQL execution—with `zero C++ dependencies`. | **AGPLv3 / Commercial** |
| **[`aetherial-zero-footprint`](https://github.com/aetherial-online/aetherial-zero-footprint)** | Standalone open-source runtime primitives for swap-locked physical memory (`mlock` / `VirtualLock`), volatile `zeroize()` wiping, and multi-pass `fsync` file shredding. | **AGPLv3 / Commercial** |

---

### Get Started & Early Access

* **Join Developer Beta & Design Partner Program:** [https://aetherial.online](https://aetherial.online)
* **Technical & Security Inquiries:** `info@aetherial.online`
