# bot-human-self-project
BOT-HUMAN SELF (PROJECT) — Enterprise Asynchronous Self-Engine, Local AI Pipeline &amp; Infrastructure Security Showcase
# ⚡ BOT-HUMAN SELF (PROJECT)
### Enterprise Asynchronous Self-Engine, Local AI Orchestration & System Security

A high-performance, event-driven self-engine built with Python. Designed to run seamlessly on resource-constrained architecture ($4GB\ RAM / 2\ vCPU$) while orchestrating 40+ concurrent Telegram sessions, self-hosted local AI interfaces, real-time ledger accounting, and multi-layered infrastructure defense.

---

## 🛠 Key Engineering & Architectural Features

### 🤖 1. Local AI Orchestration (Ollama Engine)
* **Zero-External Dependency:** Integrated with a local Ollama model (`bot-human-ai`) running via REST API (`127.0.0.1:11434`).
* **Non-Blocking Execution:** Uses `asyncio.Semaphore` and lock queues to limit concurrent heavy AI inference requests, preventing CPU/RAM spikes.
* **Persistent Conversation Memory:** SQLite-backed context management storing custom user memories, identity locks, and conversational history within strict token limits.

### 🛡️ 2. Cybersecurity & Infrastructure Hardening
* **Rate Limiting & Spam Protection:** Automated heuristic filters for incoming private/group messages to detect spam attack patterns and automatically mute/isolate malicious actors.
* **Anti-Injection & Query Safety:** Strict sanitization layers preventing SQL Injection (SQLi) vectors across data queries.
* **Ephemeral Upload Security:** Embedded `aiohttp` web server delivering temporary media links with direct binary signature checks (`magic bytes`) and restriction of dangerous MIME types to protect the host OS.

### 💳 3. Atomic Financial Ledger
* **Concurrency-Safe Transfers:** Uses `asyncio.Lock` wrappers during coin transactions, bets, and balance top-ups to prevent double-spending and race conditions.
* **Transaction Audit Logging:** Every balance movement (referrals, hourly hosting deductions, admin adjustments) is permanently recorded with complete actor/target metadata.

### 📊 4. Database & Memory Optimization
* **SQLite Write-Ahead Logging (WAL):** Database configured with WAL mode and normalized single-record loading pipelines for high concurrency.
* **Smart Memory Cleanup:** TTL-based in-memory caching for auto-click events, temporary media snapshots, and anti-spam locks to maintain a minimal RAM footprint.

---

## 🏗 System Flow Architecture

```mermaid
graph TD
    User[Telegram Event Stream] --> Router[Async Event Router]
    Router --> Security{Security & Rate Limit Check}
    Security -->|Malicious / Spam| Mute[Auto-Mute & Log Event]
    Security -->|Valid Request| Core[Core Process Logic]
    
    Core --> Lock[Async Transaction Lock] --> DB[(SQLite3 WAL Database)]
    Core --> AIQueue[Ollama Task Queue] --> LocalAI[Local AI Engine 127.0.0.1]
    Core --> WebServer[Embedded aiohttp Server] --> FileLink[Ephemeral Safe HTTP Link]
