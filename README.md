<p align="center">
  <img src="assets/nyx-hero.png" alt="Nyx — Sovereign, Post-Quantum Hardened Browser" width="100%" />
</p>

<p align="center">
  <img src="https://img.shields.io/badge/release-v0.4.5-6366f1?style=flat-square" alt="v0.4.5" />
  <img src="https://img.shields.io/badge/core_RSS-~4.2_MB-10b981?style=flat-square" alt="4.2 MB RSS" />
  <img src="https://img.shields.io/badge/10_tabs_PSS-296.6_MB-0ea5e9?style=flat-square" alt="296.6 MB PSS" />
  <img src="https://img.shields.io/badge/PQC-CNSA_2.0_(ML--KEM--1024)-8b5cf6?style=flat-square" alt="CNSA 2.0" />
  <img src="https://img.shields.io/badge/audit-14%2F14_PASS-16a34a?style=flat-square" alt="14/14 PASS" />
  <img src="https://img.shields.io/badge/platform-Linux_%7C_macOS_arm64-334155?style=flat-square" alt="Linux and macOS arm64" />
</p>

<p align="center">
  <a href="#core-trust-pillars">Trust Pillars</a> ·
  <a href="#shield-20--privacy-that-doesnt-look-like-a-wall">Shield 2.0</a> ·
  <a href="#measured-benchmarks-v040-linux-x86_64">Benchmarks</a> ·
  <a href="#built-in-navigation-sandboxes--private-views">Sandboxes</a> ·
  <a href="#roadmap">Roadmap</a>
</p>

---

## ✨ Key Features

<table>
<tr>
<td width="33%" valign="top">

**Nano-Jails &amp; Cookie Vaulting**
Persistent per-box encrypted cookie jars (`cookies.nyxjar`, `0600`) and ephemeral RAM-only private views.

</td>
<td width="33%" valign="top">

**Post-Quantum CNSA 2.0**
Native `.nyxvault` password manager encrypted per entry with `ML-KEM-1024` + `X25519` + ChaCha20-Poly1305.

</td>
<td width="33%" valign="top">

**Shield 2.0 &amp; Low RAM**
`100k+` blocklist (`~8 µs/lookup`), stealth local surrogates, Bob decoy persona, and `296.6 MB` PSS across 10 tabs.

</td>
</tr>
</table>

---

## Architecture &amp; Terminal Preview

<table>
<tr>
<td width="50%" valign="top">

```text
Nyx Hexagonal Split
────────────────────────────────────
[Privacy Core (Sealed Binary)]
  ├─ 100k+ O(labels) Blocklist
  ├─ DoH (AAAA-first) + Tor/SOCKS5
  ├─ Bob Ephemeral Decoy Persona
  ├─ cookies.nyxjar (0600)
  └─ .nyxvault (ML-KEM-1024)
        │
        ▼  Local Proxy + Thin C ABI
[OS-Native WebKit Renderer]
  ├─ Linux: WebKitGTK (PR_SET_DUMPABLE=0)
  └─ macOS: WKWebView (arm64)
```

</td>
<td width="50%" valign="middle" align="center">
  <img src="assets/terminal-preview.svg" alt="Nyx Terminal Preview" width="100%" />
</td>
</tr>
</table>

---

## Architecture Flow

```mermaid
flowchart LR
    A["WebKitGTK / WKWebView<br/>(OS-Hardened Renderer)"] --> B["127.0.0.1 Privacy Proxy<br/>(Shield 2.0 + Surrogates)"]
    B --> C["Nano-Jail Box<br/>(cookies.nyxjar 0600)"]
    C --> D["DoH / Tor / SOCKS5<br/>(Fail-Closed Egress)"]
```

---

> [!IMPORTANT]
> **Public Distribution Notice (Docs & Sealed Binaries Only)**  
> This public repository hosts **documentation, architectural specifications, and sealed/PQC-signed binaries**.  
> Source code is intentionally excluded from this public repository.

## Why Nyx Exists

Modern browsers force a bad trade-off: accept 400 MB+ bundles, telemetry, cloud lock-in, plaintext cookie databases on disk, and gigabytes of RAM overhead, or give up full compatibility with modern web apps.

**Nyx** solves this with a strict hexagonal split:
- **Browser Brain & Privacy Core (Native Sealed Binary)**: Owns 100% of networking, O(labels) 100k+ tracker/ad/cosmetic blocking, DNS-over-HTTPS, per-sandbox Tor/SOCKS5 fail-closed routing, aggressive idle-tab hibernation, Nano-Jail isolation, encrypted per-sandbox cookie vaulting (`cookies.nyxjar`), post-quantum credential storage (`.nyxvault`), keyboard-first UI (`Ctrl+K`, DevTools `F12`, visual Boxes `Ctrl+Shift+B`), and UNIX-socket IPC (`nyxctl`).
- **Sandboxed Rendering Engine (OS-Native WebKit via Thin C ABI Port)**: Handles HTML5/CSS3/JS layout, video decoding, WebGL, and compositing only — using system **WebKitGTK** on Linux (hardened with `PR_SET_DUMPABLE=0`, `PR_SET_NO_NEW_PRIVS=1`, `RLIMIT_CORE=0`) and native **`WKWebView`** on macOS Apple Silicon (`arm64`), forced through Nyx's local privacy proxy with no direct access to the vault or host network.

## Core Trust Pillars

| Pillar | What It Delivers |
|---|---|
| **Nano-Jails & Cookie Vaulting** | Fail-closed capability isolation, per-box resource quotas, and encrypted per-sandbox cookie jars (`0600`, zero plaintext `cookies.sqlite` on disk) to defeat infostealers, tab-bombs, and cross-container leaks. |
| **Post-Quantum Security (CNSA 2.0)** | Native `.nyxvault` password manager encrypted per entry with `ML-KEM-1024` + `X25519` + ChaCha20-Poly1305, strict canonical TLS origin-verified autofill, RFC 6238 TOTP 2FA, auto-clearing clipboard, and anti-tamper PQC-signed binaries. |
| **OS-Hardened Low RAM** | `~4.1 MB` core RSS, `~60 ms` startup, `3.0 MB` sealed binary suite, and `< 300 MB` PSS across 10 active tabs with automatic idle-tab hibernation. |
| **Privacy by Default (Shield 2.0)** | Local intercepting proxy (`127.0.0.1`), 100k+ indexed blocklist (`~8 µs/lookup`), header stripping (`Referer`, `ETag`, `Sec-CH-UA*`, `Client-Hints`), stealth local surrogates (zero TLS MITM, zero outbound bytes), **Bob** synthetic decoy persona, per-box Canvas/Audio/WebGL/Hardware anti-fingerprinting, DNS-over-HTTPS (`AAAA`-first), WebRTC/3P-cookie/HTTPS-only controls, and per-sandbox Tor/SOCKS5 fail-closed routing. |

## Shield 2.0 — Privacy That Doesn't Look Like a Wall

Traditional ad-blockers slam the door shut (`403` / connection reset), which anti-adblock scripts detect in milliseconds. **Nyx Shield 2.0** protects you without breaking the modern web or weakening TLS:

- **Stealth Local Surrogates (*"The Doorman"*)**: Instead of letting trackers phone home or breaking page scripts, Nyx serves realistic, deterministic local no-op stubs (`adsbygoogle`, `googletag`, `gtag`/`dataLayer`, `fbq`, `1×1` transparent pixels) directly inside the browser — **0 bytes leave your machine, and 0 TLS certificates are ever MITM'd**.
- **Meet Bob (Isolated Decoy Persona)**: **Bob** is an ephemeral, RAM-only synthetic persona (ON by default, rotatable in one click from the Shield Inspector). When third-party tracking scripts try to store or read tracking IDs (`_ga`, `_fbp`, `_gcl_au`, etc.) or fire analytics via `navigator.sendBeacon()`, Bob absorbs them with rotating synthetic tokens and drops the telemetry locally — while leaving your real first-party logins untouched and writing **0 bytes to disk**.
- **Opt-In Active Chaffing (Fail-Closed via Tor / SOCKS5)**: For users who want to actively poison statistical tracker profiles, Bob can emit bounded background decoy requests — **strictly opt-in** and **fail-closed** through your configured SOCKS5/Tor proxy (never touching your residential IP, and auto-pausing under memory pressure).
- **Zero-Trust Disk & Process Hardening**: Every box stores cookies in an encrypted `0600` jar (`cookies.nyxjar`, zero plaintext SQLite), credentials live in a post-quantum `.nyxvault` (`ML-KEM-1024 + X25519 + ChaCha20-Poly1305`), and renderer processes run with `PR_SET_DUMPABLE=0`, `PR_SET_NO_NEW_PRIVS=1`, and `RLIMIT_CORE=0`.

## Measured Benchmarks (`v0.8.2`, Linux `x86_64`)

Measured on clean temporary profiles against an identical local HTTP workload (`1` tab and `10` tabs, full recursive process-tree PSS from `/proc/<pid>/smaps_rollup`, zero extensions installed):

| Metric | **Nyx `v0.8.2` (Sealed)** | Google Chrome | Opera |
|---|---:|---:|---:|
| **Install / Package Footprint** | **2.8 MB** `.tar.gz` *(6.2 MB unpacked, includes `nyx-mcp`)* | 457 MB | 418 MB |
| **1 Tab Open (PSS)** | **134.4 MB** *(7 procs)* | 325.8 MB *(17 procs)* | 243.7 MB *(17 procs)* |
| **10 Active Tabs (PSS)** | **186.1 MB** *(7 procs)* | 409.8 MB *(26 procs)* | 254.0 MB *(28 procs)* |
| **WebRTC IP Leak (`RTCPeerConnection`)** | **Blocked (`0`)** | Exposed | Exposed |
| **Fingerprinting Headers Sent (`Referer`, `Sec-CH-UA*`)** | **0** | 4 | 4 |
| **Canvas / Hardware Fingerprinting** | **Per-Box Noise + `4/4` Clamped** | Unprotected | Unprotected |
| **Plaintext Cookies on Disk** | **None (`0600` encrypted jar)** | SQLite on disk | SQLite on disk |

> **Why aren't core daemon metrics compared with Chrome/Opera?** Chrome and Opera do not run a separate PQC core daemon or UNIX IPC socket, nor can they run Nyx's own `security_audit.py` suite. Those Nyx-specific gates are tracked below:

| Nyx Core & Hardening Gate | Result |
|---|---:|
| **Core Startup / First IPC Answer** | **14 ms** / **22 ms** |
| **Core RSS (after 200 requests)** | **5.1 MB** *(5,248 kB; audit peak 7.6 MB)* |
| **Benchmark Gate (`benchmark.sh`)** | **5 / 5 PASS** |
| **Security & Privacy Audit (`security_audit.py`)** | **13 / 13 Functional PASS** *(14th check is local repo cleanliness)* |

> *10-tab PSS dropped from **530.8 MB (15 procs)** to **186.1 MB (7 procs)** after replacing the deprecated `WEBKIT_PROCESS_MODEL_SHARED_SECONDARY_PROCESS` no-op with per-Box `related-view` sharing (strict isolation across Boxes and Private Views preserved).*

## Built-In Navigation Sandboxes & Private Views

Nyx separates identities natively — **no third-party container extensions required**:

| Mode | Persistence | Typical Use | Isolation Boundary |
|---|---|---|---|
| **Navigation Sandboxes (Boxes)** | Persistent per profile (encrypted cookies) | *Work*, *Banking*, *Personal*, multi-account sessions without losing logins | Isolated cookies (`cookies.nyxjar`), `localStorage`, IndexedDB, cache, bookmarks, history, permissions, proxy/Tor route, and Nano-Jail quotas. |
| **Ephemeral Private Views** | Volatile RAM only | *Anonymous* or sensitive one-off sessions | In-memory ephemeral session, zero disk writes (zero cookies, history, bookmarks, permissions, or session restore), forced privacy routing, and immediate RAM wipe on close. |

## Roadmap

| Milestone | Scope | Status |
|---|---|---|
| **M0 — Bootstrap & Privacy Proxy Core** | Core daemon, local intercepting proxy (blocklist + header stripping + DoH), Nano-Jail manager, `nyxctl` IPC | Completed (`v0.1.0`) |
| **M1 — Embedded WebKit Shell (Linux & macOS)** | Shared C ABI renderer port (`WebKitGTK` on Linux, `WKWebView` on macOS Apple Silicon), tab bar, `Ctrl+K` Command Palette, WebView proxy lock | Completed (`v0.1.0`) |
| **M2 — Native Sandboxes, Private Views & Hibernation** | Persistent Navigation Sandboxes, Ephemeral Private Views, per-sandbox SOCKS5/Tor fail-closed routing, automatic idle-tab suspension | Completed (`v0.1.0`) |
| **M3 — Nyx Vault (PQC Password Manager)** | `.nyxvault` CNSA 2.0 store (`ML-KEM-1024` + `X25519` + ChaCha20-Poly1305), origin-verified autofill, TOTP 2FA, auto-lock | Completed (`v0.1.0`) |
| **M4 — Daily-Driver UX, DevTools & Intuitive Boxes** | Web Inspector DevTools (`F12`), tab `×` / middle-click / `Ctrl+Shift+T`, visual Boxes panel, Settings (`Ctrl+,`), Site Shield, `Ctrl+F`, Zoom, Downloads, Bookmarks & History | Completed (`v0.1.0`) |
| **M5 — Hardening, Security Audit & Sealed Releases** | Adversarial security audit suite, sealed PQC-signed release pipeline, Arch `PKGBUILD`, macOS `arm64` parity, reproducible benchmarks | Completed (`v0.1.0`) |
| **M6–M7 — Filter Engine (100k+), Permissions & UX Polish** | O(labels) 100k+ indexed blocklist (`~8 µs/lookup`), Web Permissions UI + persistence, Visual Vault Manager + multi-login, Session Restore, Bookmarks Bar, Cosmetic Ad-Blocking | Completed (`v0.2.0`) |
| **M8 — Sub-300 MB RAM, Cookie Vaulting & 1-Click Migration** | 10-tab PSS `< 300 MB`, Nano-Jail encrypted `cookies.nyxjar` (zero plaintext cookies), `PR_SET_DUMPABLE=0` / `PR_SET_NO_NEW_PRIVS=1` OS hardening, Chrome/Firefox/Opera HTML Bookmarks & CSV Vault import (`12/12` audit) | Completed (`v0.3.0`) |
| **M9 — Anti-Fingerprinting Shield & Release Packaging** | Per-box seeded Canvas/Audio/Hardware anti-fingerprinting shield, `13/13` security audit, self-contained `1.8 MB` Linux `x86_64` sealed tarball + `install.sh` + pinned Arch `PKGBUILD` | Completed (`v0.4.0`) |
| **M10 — Public Multi-OS Releases & Optional Sync** | GitHub Releases (`v0.4.0` Linux `x86_64` + signed macOS Apple Silicon `Nyx.app`), optional KRONOS E2E vault sync | Next |
| **M11 — Bookmarks Bar with Folders & Box-Bound Bookmarks** | One unified bookmark store for every box (folders + the box of each bookmark), a Bookmarks Bar with folder menus, a bookmarks dropdown that opens downward, a `★` save dialog with a folder and a box, and DuckDuckGo as the page of a new tab | Completed (`v0.4.2`) |
| **M12 — Custom Box Colours & Popovers That Show** | Every box takes a colour of its own from the Boxes popover (kept in `box_colors.tsv`, `0600`), the dot of the box takes it at once everywhere, and the popovers of the window show their content instead of an empty grey box | Completed (`v0.4.3`) |
| **M13 — Scrollable Tab Strip & Tabs List** | The strip of the tabs scrolls instead of widening the window (thirty tabs keep the window at its size), a `Tabs (N) ▾` list shows every open tab with a filter, a tab that comes back asleep is born without a web process, and `nyx-launch` finds the installed binaries from any directory | Completed (`v0.4.4`) |
| **M14 — Tab Buttons, Bookmark Folders & Live Shield Inspector** | The buttons of the new tabs and of the private view stay pinned at the right of the bar, however many tabs are open, a folder of bookmarks is written by the user and kept on the disk, and the `shield: N blocked` button opens an inspector that shows every request the shield stopped, with the rule it matched and a button to allow it | Completed (`v0.4.5`) |
| **M15 — Production-Grade Privacy Shield** | A bundled list of hundreds of real trackers and ads (`share/nyx/blocklist.txt`, in four families), a strong anti-fingerprinting shield (user agent, languages, plugins, graphics card, canvas, sound, battery), a Shield Inspector that shows the host, the family, the rule and the hit count of every stopped request, a proxy that waits five seconds for a slow upstream and says why it failed, and a resolver that asks the resolver of DoH when the machine does not know a name (a name that stops resolving mid-video no longer stops the video) | Completed (`v0.5.0`) |
| **M16 — Daily-Driver Stability & UI Polish** | Zero-leak half-closed proxy tunnel handling (flat `< 9 MB` core RSS on long video playback), Web Inspector `×` close fix, click-to-jump in `Tabs (N) ▾`, reliable `F5` / `Shift+F5` / `Ctrl+R` / `↻` page reload regardless of focus, and live color-coded per-site `Shield ON` / `Shield OFF` toggle | Completed (`v0.5.1`) |
| **M17 — Dual-Stack DNS64 Dialer & Stealth Anti-Fingerprinting** | IPv6-first dual-stack proxy dialer (DNS64/NAT64-native with IPv4 fallback), DoH `AAAA`-first resolution, fast `NXDOMAIN` negative cache, and native-prototype `PluginArray`/`MimeTypeArray` anti-fingerprinting shield (`ON` by default, zero site exceptions, continuous YouTube playback with full shield active) | Completed (`v0.5.2`) |
| **M18 — Shield 2.0: Stealth Surrogates & "Bob" Decoy Persona** | Engine-level local `200 OK` no-op surrogates & scriptlets for ad/tracker domains (zero outbound packets, zero TLS MITM, invisible to anti-adblockers) plus **Bob** — an isolated Nano-Jail decoy persona providing ephemeral synthetic third-party cookie/storage jars by default and optional Tor/SOCKS5-routed active chaffing. **M18.1 — El Portero**: real no-op stubs for Google Ads / AdSense / GPT, Google Analytics / GTM (`dataLayer` runs `eventCallback` at once), Meta Pixel and the common anti-adblock bait, injected at document start; blocked trackers of plain HTTP are answered **by the machine itself** (`X-Nyx-Surrogate`, transparent 1×1 GIF, `{}` for JSON) with **zero bytes to the network** and **zero TLS MITM** (no certificate of Nyx ever reaches a page). **M18.2 — Bob Pasivo**: a rotating synthetic person that hands the tracking cookies and the telemetry of the page to the trackers without ever sending a byte, with **zero writes to disk** (the identity of the person lives in RAM and never touches the cookie jar, the bookmark store, the session file or the vault) and **zero breakage of first-party logins** (session, CSRF and auth cookies pass to the native engine untouched). **M18.3 — Bob Activo**: opt-in noise that leaves **only** through the SOCKS5/Tor proxy of the user, fail-closed with no proxy at all, paused by itself under memory pressure, with a strict read budget and **zero bytes written to disk**. **M18.4 — Shield 2.0 observability**: the Shield Inspector shows the whole line of the shield (rules, blocked, headers, surrogates, the person of Bob, its decoys and the state of the noise) with `Rotate Bob` and `Chaff ON/OFF` | Completed (`v0.6.0`) |
| **M19 — Crowd-Blending Anti-Fingerprinting & Brighter UI** | A real and massively common user agent (the Safari crowd of macOS, with `MacIntel` and `Apple Computer, Inc.`), a normalized 1920×1080×24 screen, a common WebGL vendor/renderer, and a real deterministic noise on the WebGL read-back and on the audio buffer (dense enough to move the hashes that the anti-fingerprinting tests read) — the machine of the user disappears into the crowd instead of standing out alone; and the window of Nyx gets a **bright active tab** (luminous top border, halo and bright bold text) and a **thin loading bar** under the address bar with a spinner on the tab that loads | Completed (`v0.6.1`) |
| **M20 — Network Engine 2.0: Real Load Speed** | The engine of a box keeps its cache (**web browser** model) inside the directory of that box and nowhere else, so the second visit of a heavy page is fast without the cache of one box ever touching another; the **private view keeps an ephemeral session and writes zero bytes on disk**. The engine never prefetches a name the user did not ask for (**DNS prefetching off**), draws the video and the WebGL with the GPU **on demand**, and scrolls smoothly. The proxy of the core reads its tunnels in **128 KB pieces** with **TCP_NODELAY**, dials each candidate in **1500 ms**, remembers the **family that answered** so a dead address never waits again, and keeps a working address for **300 s**. The quotas of the boxes are read by a human (`30.9 MB / 8.0 GB`). The core and its client are also hardened **in the kernel**: a **seccomp-bpf filter installed before the first line of the program, with no root at all**, stops every system call the daemon has no business to make, and the whole core is compiled with the **optimised archive of the runtime** (level 3, whole-program link) | Completed (`v0.7.0`) |
| **M21 — Native Agent Runtime, Background Automation & Hardened Local Apps** | A new sealed **`nyx-mcp`** server (stdio **MCP JSON-RPC 2.0** and tagged **JSON Lines v2 `--session`**) exposes **38 strictly validated tools** over Nyx's existing UNIX control socket while blocking vault secret retrieval (`vault_*`) outright. The renderer port gains minimal **C ABI automation hooks** (`open_hidden`, `handoff_show`/`hide`, `capture`, `snapshot`, `act`, `upload`, `wait_for`, `trace`) with in-page canonical **origin locks** inside an isolated content world, **vault-unlocked fail-closed gating**, pending-order purge on lock/unlock/auto-lock, bounded `0600` exclusive PNG capture, and zero cookie-injection API. A hardened **`nyx://app/` local scheme handler** pins its granted root FD with `O_NOFOLLOW`, walks every component via `openat(..., O_NOFOLLOW)`, serves static assets with **RFC 9110 `206` byte-range streaming** in bounded 64 KB chunks with zero localhost ports, and restricts its bidirectional JS↔native bridge strictly to the trusted `nyx://app/` main frame | Completed (`v0.8.0`) |
| **M22 — Unified Obsidian UI, Startpage & Opera-Style Sidebar** | Built-in zero-network **`nyx://app/` startpage** (with a magenta-accented ephemeral **Private View** variant on `nyx://app/?private=1`, DuckDuckGo search pill, live Shield/Box/Bob bridge telemetry, quick links, and subtle Helios footer); **Opera-style 52 px left icon rail** with crisp `18×18` monochrome SVG icons and a **Nyx SVG logo menu** (New Tab, New Private View, Isolated Boxes, Bookmarks, Vault, Shield & Bob Inspector, Command Palette, Settings, About, Quit); **macOS-style traffic-light window controls** (frameless CSD shell); themed SVG bookmark folder pills; unified obsidian styling across **all GTK dialogs and popovers** (`Settings`, `Vault`, `About Nyx`, `Edit Bookmark`, `Bookmarks`, `Shield`); high-contrast **Shield ON/OFF** toolbar and popover badges; updated `88×88` SVG logo in `About Nyx`; and fix for a `SIGSEGV` double-free in `nyx_app_answer()` when returning `nyx://app/` response headers | Completed (`v0.8.1`) |
| **M23 — Per-Box Shared WebProcess (`-65%` 10-Tab RAM)** | Replaced the deprecated `WEBKIT_PROCESS_MODEL_SHARED_SECONDARY_PROCESS` no-op in WebKitGTK 4.1 with per-Box `related-view` sharing inside `nyx_view_with_content_manager()` (strict cross-Box and Private View isolation preserved). Cut 10-tab full process-tree PSS from **530.8 MB (15 procs)** to **186.1 MB (7 procs)** — beating Google Chrome (**409.8 MB**) and Opera (**254.0 MB**) — and updated benchmark tables to separate apples-to-apples comparisons from Nyx-only core gates | Completed (`v0.8.2`) |

## Native Agent Runtime (`nyx-mcp`, `v0.8.0`)

Nyx ships a sealed, sandboxed **`nyx-mcp`** binary alongside `nyx`, `nyxctl`, `nyx-launch`, and `nyx-renderer`:

- **Stdio MCP (JSON-RPC 2.0)** and **JSON Lines v2 (`--session`)** over Nyx's existing `0600` UNIX control socket (`$XDG_RUNTIME_DIR`, or `NYX_IPC_PATH`).
- **38 strictly validated tools** covering `status`, `sandbox_*`, `tab_*`, `shield_*`, `blocklist_*`, `bookmark_*`, `history_*`, and `config_*` — unknown keys, duplicate keys, control bytes, and oversize lines are rejected, and **vault secret commands (`vault_*`) are blocked outright**.
- **Background Browser-Use & Human Handoff**: persistent Boxes support hidden views without stealing focus, same-live-view handoff for login/2FA, isolated-world DOM/ARIA snapshots (optional non-mutating Set-of-Mark boxes), exclusive `0600` PNG capture, bounded `trace` rings, `wait_for`, and trusted actions with canonical **origin locking** — all gated fail-closed when the vault is unlocked and purged automatically on lock/unlock/auto-lock.
- **Hardened `nyx://app/` Local Scheme**: pinned root descriptor (`O_RDONLY | O_DIRECTORY | O_CLOEXEC | O_NOFOLLOW`), per-component `openat(..., O_NOFOLLOW)` traversal/symlink defense, RFC 9110 `206` byte-range streaming in bounded 64 KB chunks with zero localhost ports, and a bidirectional JS↔native bridge restricted strictly to the trusted `nyx://app/` main frame.

## Documentation

- [BENCHMARKS.md](BENCHMARKS.md) — Measured Performance, Privacy, Stress and Adversarial Security audit of `v0.7.0`, with the real captures of every site.
- [FOUNDATION.md](FOUNDATION.md) — Founding architectural directives, hexagonal boundary, Nano-Jail specification, Nyx Vault design, and milestone roadmap.

## Releases

Sealed, PQC-signed binaries for **Linux (`x86_64`)** are published under **GitHub Releases** (with `arm64` and macOS Apple Silicon `arm64` planned).

## Security Disclaimer & Threat Model

> [!WARNING]
> **Early Public Preview ("AS IS")**: Nyx (`v0.x`) is under active development and is provided **"AS IS"** without warranty of any kind. While Nyx passes an automated internal security and privacy audit (`14/14`), it has **not yet undergone an independent third-party cryptographic audit**. Always keep an independent backup of critical credentials and data.

- **In scope**: third-party tracker/ad blocking, stealth local surrogates (zero TLS MITM), crowd-blending anti-fingerprinting, cross-box cookie/storage isolation, encrypted `0600` cookie jars (`cookies.nyxjar`), post-quantum `.nyxvault` storage with strict canonical TLS origin matching, fail-closed Tor/SOCKS5 routing, and non-root OS/kernel process hardening (`PR_SET_DUMPABLE=0`, `PR_SET_NO_NEW_PRIVS=1`, `RLIMIT_CORE=0`, `seccomp-bpf`).
- **Out of scope**: a host operating system already compromised with `root` privileges or system-level keyloggers, hardware side-channel attacks, or credentials voluntarily entered by the user on phishing sites.
- **Responsible disclosure**: please report security issues privately or via GitHub Issues/Security Advisories on this repository.

## License

Nyx is distributed under the **Nyx Software License (Freeware Binary Distribution)** — free for personal, research, and evaluation use; source code excluded. See [LICENSE](LICENSE) for full terms.
