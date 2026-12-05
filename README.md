<p align="center">
  <img src="assets/nyx-banner.jpg" alt="Nyx — Sovereign, Post-Quantum, Zero-Bloat Web Browser" width="100%" />
</p>

<p align="center">
  <img src="assets/nyx-logo.jpg" alt="Nyx Logo" width="112" />
</p>

<h1 align="center">Nyx</h1>

<p align="center">
  <strong>Sovereign, lightweight, post-quantum hardened web browser for Linux &amp; macOS (Apple Silicon).</strong><br/>
  Zero bloat. Zero telemetry. Built-in navigation sandboxes. Native CNSA 2.0 password vault.
</p>

---

> [!IMPORTANT]
> **Public Distribution Notice (Docs & Sealed Binaries Only)**  
> This public repository hosts **documentation, architectural specifications, and sealed/PQC-signed binaries**.  
> Source code is intentionally excluded from this public repository.

## Why Nyx Exists

Modern browsers force a bad trade-off: accept 400 MB+ bundles, telemetry, cloud lock-in, and gigabytes of RAM overhead, or give up full compatibility with modern web apps.

**Nyx** solves this with a strict hexagonal split:
- **Browser Brain & Privacy Core (Native Sealed Binary)**: Owns 100% of networking, tracker/fingerprint blocking, DNS-over-HTTPS, per-sandbox Tor/SOCKS5 routing, tab suspension, Nano-Jail isolation, post-quantum credential storage, keyboard-first UI (`Ctrl+K`, Vim/Qutebrowser bindings), and UNIX-socket IPC (`nyxctl`).
- **Sandboxed Rendering Engine (OS-Native WebKit via Thin FFI)**: Handles HTML5/CSS3/JS layout, video decoding, WebGL, and compositing only — using system **WebKitGTK** on Linux and native **`WKWebView`** on macOS Apple Silicon (`arm64`), forced through Nyx's local privacy proxy with no direct access to the vault or host network.

## Core Trust Pillars

| Pillar | What It Delivers |
|---|---|
| **Nano-Jails** | Fail-closed capability isolation and memory/CPU quotas per tab and compartment to stop tab-bombs, cryptominers, and cross-container leaks — eliminating privileged JS extensions. |
| **Post-Quantum Security (CNSA 2.0)** | Native `.nyxvault` password manager encrypted per entry with `ML-KEM-1024` + ChaCha20-Poly1305, TLS origin-verified autofill, TOTP 2FA, and anti-tamper PQC-signed binaries. |
| **Zero-Bloat Low RAM** | `< 15 MB` RSS core overhead with aggressive idle-tab hibernation so dozens of open tabs stay lightweight. |
| **Privacy by Default** | Local intercepting proxy (`127.0.0.1`), EasyList/uBlock blocking, header stripping (`Referer`, `ETag`, `Client-Hints`), DNS-over-HTTPS, and per-sandbox Tor/SOCKS5 routing. |

## Built-In Navigation Sandboxes & Private Views

Nyx separates identities natively — **no third-party container extensions required**:

| Mode | Persistence | Typical Use | Isolation Boundary |
|---|---|---|---|
| **Navigation Sandboxes** | Persistent per profile | *Work*, *Banking*, *Personal*, multi-account sessions without losing logins | Isolated cookies, `localStorage`, IndexedDB, cache, history, proxy/Tor route, and Nano-Jail quotas. |
| **Ephemeral Private Views** | Volatile RAM only | *Anonymous* or sensitive one-off sessions | In-memory ephemeral session, zero disk writes, forced privacy routing, and RAM wipe on close. |

## Roadmap

| Milestone | Scope | Status |
|---|---|---|
| **M0 — Bootstrap & Privacy Proxy Core** | Project layout, sealed build pipeline, local intercepting proxy (blocklist + header stripping + DoH), Nano-Jail manager | Planned |
| **M1 — Embedded WebKit Shell (Linux & macOS)** | Shared C ABI renderer port (`WebKitGTK` on Linux, `WKWebView` on macOS Apple Silicon), minimal window, tab bar, `Ctrl+K` Command Palette, WebView forced through local privacy proxy | Planned |
| **M2 — Native Sandboxes, Private Views & Hibernation** | Persistent Navigation Sandboxes, Ephemeral Private Views, per-sandbox Tor/SOCKS5, idle-tab suspension | Planned |
| **M3 — Nyx Vault (PQC Password Manager)** | `.nyxvault` CNSA 2.0 store, origin-verified autofill, TOTP 2FA, auto-lock, optional KRONOS E2E sync | Planned |
| **M4 — Packaging, Hardening & Releases** | Security audit suite, Arch `PKGBUILD`, macOS `arm64` sealed release, and **Aether** Wayland compositor integration | Planned |

## Documentation

- [FOUNDATION.md](FOUNDATION.md) — Founding architectural directives, hexagonal boundary, Nano-Jail specification, Nyx Vault design, and milestone roadmap.

## Releases

Sealed, PQC-signed binaries for **Linux (`x86_64` / `arm64`)** and **macOS Apple Silicon (`arm64`)** will be published under **GitHub Releases** starting from Milestone 1.
