# Nyx — Measured Benchmarks & Adversarial Audit (`v0.7.0`)

Every number and every capture on this page was measured on a **clean temporary profile**
(isolated `XDG_DATA_HOME`, isolated IPC socket, isolated vault, isolated proxy port) with the
**sealed `v0.7.0` binaries**, on Linux `x86_64`, with **Shield 2.0 ON by default**
(surrogates + Bob Pasivo + crowd-blending anti-fingerprinting).

The screenshots are real captures of the Nyx window, taken from the running browser.

---

## 1. Performance

| Benchmark | Nyx `v0.7.0` | Capture |
|---|---:|---|
| **Speedometer 3.1** | **20.5** (± 1.3) | [`assets/benchmarks/speedometer-3.1.png`](assets/benchmarks/speedometer-3.1.png) |
| **JetStream 3** | **248.89** | [`assets/benchmarks/jetstream.png`](assets/benchmarks/jetstream.png) |
| Core startup latency | **121 ms** | — |
| First answer of the core on its control socket | **225 ms** | — |
| Core RSS after 200 proxied requests | **4.2 MB** | — |
| Process-tree PSS, **10 open tabs** | **215.2 MB** | — |
| Core PSS / RSS with 10 tabs | **12.1 MB / 15.4 MB** | — |
| Release tarball (`linux-x86_64`, sealed + PQC-signed) | **2.0 MB** | — |

Both browser benchmarks were run with the site's own auto-start parameter, so the score shown in
the capture is the score of the completed run. Speedometer 3.1 ran its full **580**-iteration suite
and JetStream 3 ran its full **8**-workload suite.

---

## 2. Privacy & Security

| Site | Result | Capture |
|---|---|---|
| **EFF — Cover Your Tracks** | **"Our tests indicate that you have strong protection against Web tracking."** (12 tracker requests blocked by the Shield) | [`assets/benchmarks/eff-cover-your-tracks.png`](assets/benchmarks/eff-cover-your-tracks.png) |
| **BrowserAudit** | **391 Passed · 39 Warning · 0 Critical · 1 Skipped** | [`assets/benchmarks/browseraudit.png`](assets/benchmarks/browseraudit.png) |
| **Qualys SSL Labs — client test** | **TLS 1.2 and TLS 1.3 supported; not vulnerable** to CurveBall, Logjam, FREAK or POODLE | [`assets/benchmarks/ssllabs.png`](assets/benchmarks/ssllabs.png) |
| **detectIncognito** (Private View, zero-disk) | **"No. Estás usando Safari en una ventana normal."** — the private view is **not detectable** as incognito | [`assets/benchmarks/detectincognito-private.png`](assets/benchmarks/detectincognito-private.png) |

> **Note on automation.** These sites are behind anti-bot infrastructure and are not always
> reachable from a scripted run: `coveryourtracks.eff.org` and `browseraudit.com` answered
> `500` / `404` to some automated requests, and `clienttest.ssllabs.com` returns `404` for
> requests that look scripted. The captures above are the runs that completed; no attempt was
> made to evade any CAPTCHA or anti-bot challenge.

---

## 3. Stress

| Scenario | Result |
|---|---|
| `tests/e2e_extreme_stress.sh` (proxy megabyte flood, control-socket latency, 10-box start, window audit) | **5 passed · 0 failed** — p95 control-socket latency **0.60 ms**, core RSS **5.68 MB** |
| **30 tabs opened in a burst** | Core RSS peak **12.8 MB** |
| **50 MB transferred through the tunnel** | Core RSS peak **14.8 MB** |
| **100 concurrent IPC commands** | **p95 latency 22 ms** |
| Zombie processes left behind by Nyx | **0** (the 820 zombies visible on the host belong to the shell harness of the session, not to the browser) |
| `tests/e2e_network_perf.sh` | **PASS** — warm load of a 20-sub-resource page is far faster than the cold one, and the private view writes **0 bytes** on disk |
| `tests/benchmark.sh` | **PASS** — core under 15 MB of resident memory |

---

## 4. Adversarial Vault Audit

Fictitious secrets only (`alice-canary`, `NyxCanarySecret!2026#9942`, TOTP `JBSWY3DPEHPK3PXP`).

| Check | Result |
|---|---|
| `.nyxvault` and `cookies.nyxjar` permissions | **`0600`** |
| Plaintext secret in the vault, the whole profile, the core log, the renderer log or `/proc/<pid>/environ` | **0 matches** |
| Origin spoofing — subdomain, HTTP downgrade, `user@host` userinfo, different port, lookalike host | **all 5 rejected**; only the exact `https://bank.test` answers |
| Tamper — one byte flipped in the ciphertext, one byte flipped in the verification tag | **rejected, fail-closed**, no crash and no partial data |
| Auto-lock | after the configured timeout, `vault list` and `vault get` are refused until the next unlock; the entry survives |
| Isolation | a private view keeps **no** cookie on disk; another box cannot read the cookies of the first |
| `PR_SET_NO_NEW_PRIVS` / `Seccomp` / `RLIMIT_CORE` / `PR_SET_DUMPABLE` | **1 / 2 (seccomp-bpf) / 0 / 0** on both the core and the renderer |
| `PTRACE_ATTACH` against the renderer | **EPERM**; `/proc/<pid>/mem` denied |

---

## 5. Defensive Fuzzing of the IPC Socket and the Proxy

| Input | Result |
|---|---|
| IPC line of 70 KB | rejected (`the command is too long, or carries a control character`) |
| IPC line with control bytes | rejected |
| Truncated UTF-8 on the IPC line | rejected, no crash |
| `import bookmarks ../../etc/passwd` and `..\evil` | rejected (the path cannot be read) |
| `shield allow ../../etc/passwd` | rejected (not a host of the web) |
| Proxy header with NUL bytes, 200 KB header, 100 KB URI, raw TLS bytes, invalid HTTP version, non-numeric `Content-Length`, traversal in the path, unknown method | no crash; `502` with a clear reason |
| `CONNECT` closed halfway, `CONNECT` truncated, connection closed immediately | no crash, the core stays `running` |
| Proxy route through a **dead SOCKS5 upstream** | **`502 Bad Gateway`** and **0 direct connections** (fail-closed) |
| Files created outside the sandbox | **0** |

---

## 6. Automated Security & Privacy Audit

`tests/security_audit.py` — **14 / 14 PASS** on the sealed `v0.7.0` binaries:

sealed binary · no plaintext secret · vault permissions · tracker blocked · fingerprint headers
stripped · SOCKS5 fail-closed · origin isolation · private view zero-disk · download traversal
rejected · cookies sealed on disk · OS process hardening · fingerprint shield and release tarball ·
Shield 2.0 (surrogates, Bob, fail-closed noise) · RAM and repository.

---

## 7. Bugs Found by This Audit (and Fixed)

The audit did **not** come back clean. Two real defects were found, reproduced, fixed and
re-measured:

1. **Unbounded memory growth of the proxy with a slow client.** The core buffered the whole
   response body of the client in RAM: with a client that reads slowly, a 20 MB response drove
   the core from **3.8 MB to 12.4 GB** of resident memory. The outbox of a connection is now
   capped at **1 MB**; when the client cannot keep up, the tunnel is cut instead of growing.
   Same workload after the fix: **10.8 MB** (≈ **1100×** less), and the connection is closed
   cleanly.
2. **A proxy tunnel of a dead renderer was never reaped.** When the renderer process died, the
   client socket of the tunnel stayed in `CLOSE-WAIT` and the upstream stayed `ESTAB` forever.
   Every dead renderer left **one open upstream connection + 200 KB** behind, and the counter of
   renderers only ever grew. The core now reaps the tunnels whose client side is done and whose
   upstream has been idle, and the count of renderers reports the live ones.

Two hardening gaps were closed at the same time: the browsing history was written with the
default `0664` permissions (now `0600`, like the vault and the cookie jar), and the control
socket of the core was created with the mode `0775` in a world-writable directory (now `0600`,
so only the owner of the machine can drive the daemon).

---

## 8. How to Reproduce

```sh
# the gates
make check                                     # static checks: 0 diagnostics
make test                                      # unit tests: 0 failures
sh tests/e2e_extreme_stress.sh
sh tests/e2e_network_perf.sh
sh build/packaging/benchmark.sh
python3 tests/security_audit.py                # 14/14

# the browser benchmarks (the window is captured while they run)
https://browserbench.org/Speedometer3.1/?startAutomatically=true
https://browserbench.org/JetStream/?startAutomatically=true
```

All of it runs in an isolated temporary profile; the real profile of the user and the real
proxy port are never touched.
