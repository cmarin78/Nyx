# Nyx — Founding Architectural Directives

## 1. Mission & Identity
**Nyx** is a sovereign, lightweight, anonymous, and security-hardened **web browser** targeting **Linux (Arch Linux first)** and **macOS Apple Silicon (M-series, `arm64`)** as a zero-bloat replacement for Chrome, Firefox, Opera, and Brave.

Nyx renders the full modern web (video, banking portals, SPAs, WebGL, WebRTC) without reinventing an HTML/CSS/JS engine from scratch — while keeping **100% of networking, privacy enforcement, tab isolation, credential management, and UI chrome under Nyx's native core control**.

---

## 2. Core Architectural Split (Hexagonal Boundary)

| Layer | Runtime | Ownership |
|---|---|---|
| **Browser Brain & Privacy Core** | **Native Core (Sealed Binary)** | Local intercepting proxy, tracker/ad/fingerprint blocker, DNS-over-HTTPS, per-tab Tor/SOCKS5 routing, tab lifecycle & aggressive idle suspension, Nano-Jail policy/quota enforcement, Post-Quantum Password Vault (CNSA 2.0), TOTP 2FA, keyboard-first UI chrome (`Ctrl+K` Command Palette, Vim/Qutebrowser bindings), and UNIX-socket IPC (`nyxctl`). |
| **Rendering Engine (Sandboxed, OS-Native)** | **Linux: WebKitGTK (`libnyx_webkitgtk.so`)**<br>**macOS Apple Silicon: `WKWebView` (`libnyx_wkwebview.dylib`)**<br>via Thin C ABI FFI | HTML5/CSS3/JS layout, video decoding, and GPU compositing ONLY behind a single C ABI renderer port. Forced to route 100% of network traffic through Nyx's local privacy proxy (`127.0.0.1`), with direct OS network and vault storage access strictly denied. |

### Non-Negotiable Principles
1. **Zero bloat, zero telemetry**: No forced cloud accounts, no crypto wallets, no ad networks, no background news feeds, no Electron/Chromium 400 MB bundle.
2. **Low RAM by design**: Core overhead `< 15 MB` RSS; aggressive idle-tab suspension reclaims WebView processes automatically so 30+ open tabs never turn into an 8 GB RAM vampire.
3. **Privacy & Anonymity by default**: Every outbound request passes through Nyx's local privacy proxy — stripping fingerprinting headers (`Referer`, `ETag`, `Client-Hints`), blocking EasyList/uBlock tracker domains in nanoseconds, enforcing DNS-over-HTTPS, and supporting per-tab/per-container Tor or SOCKS5 proxies.
4. **Sealed & Quantum-Resistant**: Distributed as a stripped, anti-tamper, CNSA 2.0 PQC-signed binary.

---

## 3. Nano-Jails & Native Navigation Sandboxes
Nyx provides **first-class, zero-plugin browsing isolation** backed by **Nano-Jails** and OS-level process boundaries. Users do not need third-party extensions (such as Multi-Account Containers) or incognito workarounds to isolate identities:

### Two Native Isolation Modes (Built-In)
| Mode | Persistence | Use Case | Isolation Guarantees |
|---|---|---|---|
| **Navigation Sandboxes (Persistent Profiles)** | Persistent on disk (isolated per sandbox) | Separate accounts, *Work*, *Banking*, *Personal*, *Dev* without losing sessions | Isolated storage (cookies, `localStorage`, IndexedDB, cache, history) via `WebKitNetworkSession` (Linux) or `WKWebsiteDataStore(forIdentifier:)` (macOS 14+), independent per-sandbox proxy/Tor routing, and dedicated Nano-Jail capability & resource quotas. |
| **Ephemeral Private Views** | Volatile in-memory only | Sensitive or one-off *Anonymous* browsing | Ephemeral network session (`webkit_network_session_new_ephemeral` on Linux / `WKWebsiteDataStore.nonPersistent()` on macOS), zero disk writes, forced privacy routing, and immediate RAM cleanup/zeroization on tab or window close. |

### Nano-Jail Enforcement
- **Strict Capability Isolation**: Each compartment and tab enforces fail-closed capabilities so untrusted tabs, filter rules, and user scripts cannot cross sandbox boundaries, read local files, or bypass the privacy proxy.
- **Anti-Tab-Bomb & Anti-Cryptominer Quotas**: Per-jail memory and step metering paired with OS resource limits (`cgroups v2` / `rlimits`) bounds memory and CPU budgets per tab; exceeding the quota triggers `QUOTA_EXCEEDED` and suspends/terminates only the offending tab without affecting the rest of the browser.
- **Safe Extensions / User Filters**: Blocking rules and automation hooks execute inside pure, memory-capped 64 KiB Nano-Jails — eliminating the attack surface of privileged third-party JavaScript browser extensions.

---

## 4. Integrated Post-Quantum Password Vault (Bitwarden-Class, Zero-Knowledge)
Nyx includes a native, zero-cloud-required password & secrets manager (**Nyx Vault**) built directly on audited **CNSA 2.0** cryptographic primitives:
- **Per-Entry Post-Quantum Encryption**: Master Password → strong KDF + hybrid **`ML-KEM-1024` + ChaCha20-Poly1305 AEAD** encrypting each credential individually inside a local `.nyxvault` store (with optional end-to-end encrypted sync to self-hosted **KRONOS** or an encrypted file).
- **Renderer Isolation (Anti-Exfiltration)**: The WebView renderer **never** has access to the vault file, master key, or unrequested credentials.
- **Anti-Phishing Autofill**: The native core verifies the exact TLS origin (`https://` host match) before decrypting **only** the single matching entry, injects credentials only upon explicit user confirmation, and **immediately wipes plaintext from RAM via explicit memory zeroization**.
- **Built-In Security Features**: Configurable idle auto-lock, native **TOTP (2FA)** generator, strong password generator, and future Passkeys/WebAuthn bridge.

---

## 5. Initial Milestone Roadmap

- **Milestone 0 — Bootstrap & Privacy Proxy Core**: Project layout (`src/`, `ffi/`, `cli/nyxctl`), sealed build pipeline, local intercepting proxy with tracker blocklist + header stripping + DoH, and Nano-Jail compartment manager.
- **Milestone 1 — Embedded WebKit Shell (Linux & macOS M-series)**: Single C ABI renderer port backed by WebKitGTK on Linux and native `WKWebView` on macOS Apple Silicon; minimal window + tab bar + `Ctrl+K` Command Palette + WebView forced through Nyx's local privacy proxy; verify live YouTube/HTTPS/SPA rendering with zero direct network leakage.
- **Milestone 2 — Native Navigation Sandboxes, Private Views, Tor/SOCKS5 & Tab Suspension**: Built-in zero-plugin persistent Navigation Sandboxes (*Banking*, *Work*, custom profiles) alongside Ephemeral Private Views with volatile RAM zeroization on close, per-sandbox SOCKS5/Tor routing, and automatic idle-tab hibernation.
- **Milestone 3 — Nyx Vault (Bitwarden-Class PQC Password Manager)**: `.nyxvault` CNSA 2.0 encrypted store, origin-verified autofill with immediate RAM zeroization, TOTP 2FA, auto-lock, and optional KRONOS E2E sync.
- **Milestone 4 — Packaging, Hardening & Multi-OS Releases**: Full security audit suite, `PKGBUILD` for Arch Linux, signed macOS Apple Silicon (`.app` / `arm64`) sealed binary release, and seamless integration with the **Aether** Wayland compositor.

---

## 6. Distribution & Repository Policy
- **Public Repository Policy**: The public GitHub repository hosts **documentation, architectural specifications, visual assets, and sealed/PQC-signed binaries ONLY**. Source code is intentionally kept private.
- **Commit Policy**: Conventional commits only; never include `Co-Authored-By` or AI attribution.
