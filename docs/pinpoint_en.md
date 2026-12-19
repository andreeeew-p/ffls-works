# pinpoint

> **Superfast On-Demand NAS Search Indexer**
> 
> Pinpoint is a standalone, portable file search engine for Windows, specifically engineered to eliminate server lag and disk bottleneck on shared network drives (NAS) using **on-demand indexing**. It delivers instant search results within 0.1 seconds, completely free of tracker codes and bloat.

---

## ■ Why Pinpoint?

Conventional file search tools continuously monitor the file system (MFT) in real-time or send constant queries to shared drives, causing recurring overhead on Document Management Systems (DMS) and NAS servers.

Instead of real-time active tracking, Pinpoint introduces a **server-friendly, on-demand indexing structure** that securely preserves your shared server's CPU utilization and network bandwidth.

---

## ■ Key Features

*   **Shared Server Load Prevention (Zero MFT overhead)**
    Pinpoint does not actively monitor or trace the entire file system in the background. This completely prevents unnecessary network traffic and disk I/O from overloading your shared drives and document servers.
*   **Server-Friendly On-Demand & Range-Based Indexing**
    Updates index databases only on demand with low-overhead throttling, supporting incremental sync as well as 3-day/7-day targeted range sync. Pre-scan drive verification and cancellation rollback prevent both server congestion and index loss.
*   **Smart Background Memory Optimization**
    A memory trimmer automatically engages the moment the application is minimized. It constricts physical RAM usage to a bare minimum, ensuring the background app does not monopolize resources.
*   **Targeted Folder Indexing**
    Selectively specify local folders or network drive paths to scan, keeping index databases lightweight while automatically filtering out hidden/system items and Office temporary files (`~$*`).
*   **Snappy Korean Choseung & Multi-Pattern Search**
    Instantly matches filenames by typing only initial Korean consonants (e.g., `'ㅂㄱㅅ'` matches `'보고서'`), alongside extension (`*.pdf`), wildcard (`*`, `?`), exact special-character (`_`, `%`) queries, and instant cancellation of in-flight queries as you type.
*   **Strict Enterprise Information Security (Zero Telemetry)**
    A 100% offline, standalone unified build with zero telemetry. Toggle SQLCipher AES-256 local DB encryption backed by a Windows DPAPI random 256-bit master key anytime in Settings, reinforced with executable/macro file warnings and UNC/URI launch blocking.

---

## ■ System Requirements

*   **OS**: Windows 10 Version 17763.0 or higher (64-bit)
*   **Platforms**: Windows PC (x64 / ARM64)

---

## ■ FAQ

*   **Q. How is pinpoint different from Everything or Windows Search?**
    Instead of continuously polling file systems (MFT) or network shares in the background, pinpoint uses throttled on-demand indexing—keeping shared NAS and document servers completely free of background load.
*   **Q. Is it free, portable, and safe for corporate environments?**
    Yes. It is a 100% free, offline, standalone portable build with zero telemetry, optional SQLCipher AES-256 local DB encryption powered by Windows DPAPI random 256-bit keys, and executable/UNC safety guards.
*   **Q. Does it support Korean initial consonant (Choseung) and wildcard search?**
    Yes. It matches Korean Choseung queries (`ㅂㄱㅅ` → `보고서`), file extensions (`*.pdf`), wildcards (`*`, `?`), and exact special characters (`_`, `%`) instantaneously.

---

## ■ Changelog

### v1.2.0 *(2026-12-15)*
*   **Unified Single Build**: Merged the separate Standard and Secure builds into one unified package; toggle AES-256 encryption mode anytime in Settings with 100% plain SQLite compatibility.
*   **Security Hardening**: Migrated to a Windows DPAPI (`CurrentUser`) random 256-bit master key with seamless automatic migration for existing `v1.1.x` encrypted DBs, added DLL hijacking defense, expanded dangerous executable/macro file warnings, blocked UNC/URI execution, and switched "Open File Location" to Win32 Shell API.
*   **Stability & Reliability**: Fixed a critical 3-day/7-day range scan bug when zero modified folders were found, added symlink/junction cycle guards and cancellation rollback, isolated the single-instance mutex per user session (`Local\`), and resolved restart mutex conflicts.
*   **Search & Resource Optimization**: Added instant cancellation for in-flight search queries, isolated SQLCipher connection pools, added DB indexes, fixed SQL `LIKE` escaping for `%` and `_`, and introduced a lightweight diagnostic logger with automatic path/query/key masking.

### v1.1.26 *(2026-06-19)*
*   Optimized search performance and UI virtualization to view large query results seamlessly without lag.
*   Enhanced database transaction processing efficiency and indexing synchronization stability.
*   Optimized taskbar icon assets for Windows design guidelines to render naturally across dark and light system themes.
*   Refined default exclusion filters to significantly expand the searchable file scope.
*   Added real-time query result counts in the status bar for intuitive status tracking.
*   Resolved potential race conditions in background multi-threaded indexing to bolster stability.
