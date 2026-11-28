<div align="center">
<h3>SX SMS B0MB3R v2.0 — BY XSERGOD &amp; SX TEAM</h3>

![Rust](https://img.shields.io/badge/Rust-1.75%2B-orange?style=flat-square&logo=rust)
![License](https://img.shields.io/badge/License-MIT-blue?style=flat-square)
![Platform](https://img.shields.io/badge/Platform-Linux%20%7C%20Windows%20%7C%20macOS-lightgrey?style=flat-square)
![Build](https://img.shields.io/badge/Build-Passing-brightgreen?style=flat-square)
![Version](https://img.shields.io/badge/Version-0.2.0-red?style=flat-square)
![Region](https://img.shields.io/badge/Region-IR%20%2B98-green?style=flat-square)

> **High-performance, async, proxy-aware SMS flood toolkit built in Rust.**  
> Engineered for authorized red-team engagements, OTP gateway load-testing, and SMS endpoint resilience research.  
> **Iranian (`+98`) number handling is baked in.**

</div>

---

# SX SMS B0MB3R

> **A high-performance, proxy-aware SMS fl00ding toolkit.**
>
> Built for **Iranian (IR) numbers** — `+98` / `0` prefix handling is baked in.
>
> **Author:** XSERGOD  
> **Team:** SX Team  
> **Version:** 0.2.0  
> **Language:** Rust (2021 edition)

---

## Table of Contents

- [Overview](#overview)
- [Features](#features)
- [Architecture](#architecture)
- [Requirements](#requirements)
- [Installation](#installation)
  - [Linux](#linux)
  - [Windows](#windows)
  - [macOS](#macos)
  - [Docker](#docker)
- [Configuration Files](#configuration-files)
  - [`apis.json`](#apisjson)
  - [`useragents.txt`](#useragentstxt)
  - [`proxies.txt`](#proxiestxt)
- [Usage](#usage)
  - [Interactive Mode](#interactive-mode)
  - [Walkthrough](#walkthrough)
- [Proxy System](#proxy-system)
  - [Supported Protocols](#supported-protocols)
  - [Format](#format)
  - [Health Check](#health-check)
  - [Rotation Strategy](#rotation-strategy)
- [Performance Tuning](#performance-tuning)
- [Build Profiles](#build-profiles)
- [Troubleshooting](#troubleshooting)
- [FAQ](#faq)
- [Legal Disclaimer](#legal-disclaimer)
- [Credits](#credits)

---

## Overview

**SX SMS B0MB3R** is a Rust-based SMS flooding tool designed for red-team simulation, load-testing of OTP/SMS endpoints, and educational reverse-engineering of SMS gateways.

It is a **proxy-first** tool: you can run it direct, but it's built to hammer endpoints through a rotating proxy pool so that rate-limits and IP bans don't stop the simulation. The tool is IR-aware — it automatically handles the Iranian phone format (`9123456789`, `09123456789`, `+989123456789`).

It reads endpoints from a `apis.json` file (attacker-controlled), user agents from `useragents.txt`, and proxies from an optional `proxies.txt`. Every request is dispatched asynchronously via `tokio`, so throughput scales with worker count rather than CPU.

> **SX Team** releases this for **authorized testing only**. See [Legal Disclaimer](#legal-disclaimer).

---

## Features

| Feature | Description |
|---|---|
| **Multi-protocol proxy support** | `http`, `https`, `socks4`, `socks4a`, `socks5`, `socks5h` |
| **Proxy authentication** | `user:pass@host:port` supported inline |
| **Auto-format proxy parser** | Handles `host:port`, `scheme://host:port`, `user:pass@host:port` |
| **Optional proxy usage** | Toggle proxy use interactively at runtime |
| **Proxy health check** | Pre-flight validation with configurable concurrency |
| **Proxy rotation** | Round-robin and random selection per request |
| **Multi-method HTTP** | `GET`, `POST`, `PUT`, `PATCH`, `DELETE` |
| **Per-request UA override** | Every request gets a fresh `User-Agent` from `useragents.txt` |
| **Template substitution** | `{phone}`, `0{phone}`, `+98{phone}`, `{ua}` in URL, headers, params, payload |
| **JSON / form-data bodies** | Content-Type-aware body dispatch |
| **Async worker pool** | `tokio::task::JoinSet` with configurable concurrency |
| **Live stats** | Real-time `Sent / OK / Fail` counter |
| **Zero-allocation hot path** | Pre-built clients, `Arc` sharing, `parking_lot` locks |
| **Fully static-friendly build** | LTO fat, `panic = "abort"`, strip, opt-level 3 |

---

## Architecture

```
┌──────────────────────────────┐
│  main.rs (tokio runtime)     │
│  ┌────────────────────────┐  │
│  │  CLI prompts           │  │
│  │  → phone, secs, wks    │  │
│  │  → use_proxy? (y/n)    │  │
│  └───────────┬────────────┘  │
│              ▼               │
│  ┌────────────────────────┐  │
│  │  Load apis.json        │  │
│  │  Load useragents.txt   │  │
│  │  Load proxies.txt (?)  │  │
│  └───────────┬────────────┘  │
│              ▼               │
│  ┌────────────────────────┐  │
│  │  ProxyPool (RwLock)    │  │
│  │  - health-check        │  │
│  │  - rotate: RR / random │  │
│  └───────────┬────────────┘  │
│              ▼               │
│  ┌────────────────────────┐  │
│  │  JoinSet<workers>      │  │
│  │  spawn → fire()        │  │
│  │  join → sent/ok/fail++ │  │
│  └───────────┬────────────┘  │
│              ▼               │
│  ┌────────────────────────┐  │
│  │  Stats printer (task)  │  │
│  └────────────────────────┘  │
└──────────────────────────────┘
```

---

## Requirements

- **Rust** ≥ 1.75 (stable)
- **Cargo** (bundled with Rust)
- Network access to your test targets
- (Optional) A proxy pool with `http`/`socks` support

---

## Installation

### Linux

```bash
# Install Rust (if you don't have it)
curl --proto '=https' --tlsv1.2 -sSf https://sh.rustup.rs | sh
source "$HOME/.cargo/env"

# Clone or extract the project
git clone <your-repo-url> sx-sms-bomber
cd sx-sms-bomber

# Build
cargo build --release

# Run
./target/release/sms_bomber
```

Binary location: `target/release/sms_bomber`

For a fully portable static binary (musl):

```bash
rustup target add x86_64-unknown-linux-musl
cargo build --release --target x86_64-unknown-linux-musl
# → target/x86_64-unknown-linux-musl/release/sms_bomber
```

### Windows

**Option A — MSVC toolchain (recommended):**

1. Install [Rustup](https://rustup.rs/) — pick the MSVC target.
2. Install [Visual Studio Build Tools](https://visualstudio.microsoft.com/visual-cpp-build-tools/) with the "Desktop development with C++" workload.
3. In PowerShell:

```powershell
cd C:\path\to\sx-sms-bomber
cargo build --release
.\target\release\sms_bomber.exe
```

**Option B — GNU toolchain:**

1. Install Rustup with `x86_64-pc-windows-gnu`.
2. Install [MSYS2](https://www.msys2.org/) and run:
   ```bash
   pacman -S mingw-w64-x86_64-gcc
   ```
3. Add MSYS2 `mingw64/bin` to `PATH`.
4. Build:
   ```bash
   cargo build --release --target x86_64-pc-windows-gnu
   ```

Binary: `target\release\sms_bomber.exe`

### macOS

```bash
curl --proto '=https' --tlsv1.2 -sSf https://sh.rustup.rs | sh
source "$HOME/.cargo/env"

git clone <your-repo-url> sx-sms-bomber
cd sx-sms-bomber
cargo build --release
./target/release/sms_bomber
```

For Apple Silicon: `cargo build --release --target aarch64-apple-darwin`

### Docker

```dockerfile
# Dockerfile
FROM rust:1.75-slim AS builder
WORKDIR /app
COPY . .
RUN cargo build --release

FROM debian:bookworm-slim
RUN apt-get update && apt-get install -y ca-certificates && rm -rf /var/lib/apt/lists/*
WORKDIR /app
COPY --from=builder /app/target/release/sms_bomber .
COPY apis.json useragents.txt ./
ENTRYPOINT ["./sms_bomber"]
```

```bash
docker build -t sx-sms-bomber .
docker run -it --rm -v "$(pwd)/proxies.txt:/app/proxies.txt" sx-sms-bomber
```

---

## Configuration Files

SX SMS B0MB3R expects three files in the working directory.

### `apis.json`

An array of API endpoint definitions. Each entry maps to one HTTP request template.

**Schema:**

```json
[
  {
    "method": "POST",
    "enabled": true,
    "url": "https://api.example.com/sms/send",
    "headers": {
      "Content-Type": "application/json",
      "X-Forwarded-For": "{phone}",
      "User-Agent": "{ua}"
    },
    "params": null,
    "payload": {
      "phone": "{phone}",
      "message": "Hello"
    },
    "data": null
  }
]
```

**Fields:**

| Field | Type | Required | Description |
|---|---|---|---|
| `method` | string | yes | `GET`, `POST`, `PUT`, `PATCH`, `DELETE` |
| `enabled` | bool | no (default `true`) | Skip entry if `false` |
| `url` | string | yes | Target URL (supports placeholders) |
| `headers` | object | no | Key/value headers (supports placeholders) |
| `params` | object | no | URL query string params |
| `payload` | object | no | JSON body (for `application/json`) |
| `data` | object | no | Form body (for `x-www-form-urlencoded`) |

**Placeholders:**

| Token | Replaced with |
|---|---|
| `{phone}` | `9123456789` |
| `0{phone}` | `09123456789` |
| `+98{phone}` | `+989123456789` |
| `{ua}` | A random user-agent from `useragents.txt` |

**Example — mixed GET / POST:**

```json
[
  {
    "method": "GET",
    "enabled": true,
    "url": "https://api1.example.com/otp?to=0{phone}",
    "headers": { "User-Agent": "{ua}" },
    "params": null,
    "payload": null,
    "data": null
  },
  {
    "method": "POST",
    "enabled": true,
    "url": "https://api2.example.com/auth/register",
    "headers": { "Content-Type": "application/json" },
    "params": null,
    "payload": { "phone": "+98{phone}", "type": "sms" },
    "data": null
  },
  {
    "method": "POST",
    "enabled": false,
    "url": "https://api3.example.com/disabled",
    "headers": {},
    "params": null,
    "payload": { "phone": "{phone}" },
    "data": null
  }
]
```

### `useragents.txt`

One user-agent per line. Blank lines and comments (`#`) are ignored.

```
Mozilla/5.0 (Windows NT 10.0; Win64; x64) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/120.0.0.0 Safari/537.36
Mozilla/5.0 (Macintosh; Intel Mac OS X 10_15_7) AppleWebKit/605.1.15 (KHTML, like Gecko) Version/17.0 Safari/605.1.15
Mozilla/5.0 (X11; Linux x86_64; rv:122.0) Gecko/20100101 Firefox/122.0
```

### `proxies.txt`

Optional. One proxy per line. Auto-detects scheme if missing (defaults to `http`).

```
# HTTP
127.0.0.1:8080
192.168.1.10:3128
user:pass@proxy.example.com:8080

# HTTPS
https://proxy.example.com:8443

# SOCKS4
socks4://1.2.3.4:1080
socks4a://5.6.7.8:1080

# SOCKS5
socks5://9.9.9.9:1080
socks5h://user:pass@10.0.0.1:1080
```

---

## Usage

### Interactive Mode

The tool is fully interactive. No CLI flags — just answer the prompts.

```bash
$ ./sms_bomber
Phone number (e.g. 9123456789): 9123456789
Duration in seconds: 60
Thread count: 200
Use proxies? (y/n): y
Proxy list path (http/socks4/socks5, one per line): proxies.txt
Loaded 47 proxies.
Run health check before start? (y/n): y
Checking proxies...
Alive: 31/47

Starting | Phone: 9123456789 | Duration: 60s | Workers: 200 | APIs: 3 | Proxies: 31
Sent: 18234    | OK: 12043    | Fail: 6191
...
Done | Sent: 20411 | OK: 13722 | Fail: 6689
```

**Without proxies:**

```bash
$ ./sms_bomber
Phone number (e.g. 9123456789): 9123456789
Duration in seconds: 30
Thread count: 100
Use proxies? (y/n): n

Starting | Phone: 9123456789 | Duration: 30s | Workers: 100 | APIs: 3 | Proxies: 0
...
```

### Walkthrough

**Step 1 — Phone number.** Enter the IR number without the leading `0` or `+98`. E.g. `9123456789`. The tool will derive `09123456789` and `+989123456789` automatically when placeholders are used.

**Step 2 — Duration.** How many seconds to run the simulation.

**Step 3 — Thread count.** Concurrent HTTP workers. Higher = more throughput = more CPU/network. Start at 100, tune from there.

**Step 4 — Proxy toggle.** Answer `y` to enable the proxy layer. Answer `n` to skip it entirely (no file, no health check, no rotation).

**Step 5 — Proxy file path.** Only asked if Step 4 = `y`.

**Step 6 — Health check.** Optional pre-flight. Filters out dead proxies so you don't waste throughput. Recommended for large pools.

**Step 7 — Run.** Watch `Sent / OK / Fail` tick in real time.

---

## Proxy System

The proxy subsystem is the sharpest part of the tool. Here's how it works.

### Supported Protocols

| Scheme | Library support | DNS resolution | Notes |
|---|---|---|---|
| `http` | ✅ | local | Standard HTTP CONNECT proxy |
| `https` | ✅ | local | TLS-wrapped HTTP proxy |
| `socks4` | ✅ | local | SOCKS4 |
| `socks4a` | ✅ | proxy | SOCKS4 with proxy-side DNS |
| `socks5` | ✅ | local | SOCKS5 |
| `socks5h` | ✅ | proxy | SOCKS5 with proxy-side DNS |

### Format

The parser is flexible. Any of these work:

```
1.2.3.4:8080
1.2.3.4:8080
http://1.2.3.4:8080
https://1.2.3.4:8443
socks4://1.2.3.4:1080
socks4a://1.2.3.4:1080
socks5://1.2.3.4:1080
socks5h://1.2.3.4:1080
user:pass@1.2.3.4:8080
socks5://user:pass@1.2.3.4:1080
```

Missing scheme defaults to `http`. Missing port uses the scheme's default (`80` for `http`, `443` for `https`, `1080` for SOCKS).

### Health Check

When you answer `y` to "Run health check?", the tool:

1. Spawns `min(workers, 64)` concurrent health-check tasks.
2. Each task sends a `HEAD` to `https://httpbin.org/get` through the proxy.
3. Proxies returning `< 500` are kept; the rest are dropped.
4. The pool is rebuilt with only alive proxies.
5. If zero proxies survive, the tool aborts.

This prevents a dead proxy pool from zeroing out your throughput.

### Rotation Strategy

- **Round-robin** on API and UA indices.
- **Random** proxy selection per request via `SliceRandom::choose`.

There is no sticky-session per worker. If you need stickiness (e.g. session-bound endpoints), fork the proxy selection logic in `ProxyPool::next()`.

---

## Performance Tuning

| Knob | Where | Effect |
|---|---|---|
| `workers` | Prompt | Concurrent requests. 200–500 typical. Above ~1000 you're network-bound. |
| `pool_max_idle_per_host` | `Client::builder` | Connection reuse per host. Raise for higher RPS. |
| `timeout` | `Client::builder` | Per-request timeout. 8s is generous; 3–5s is snappy. |
| `connect_timeout` | `Client::builder` | Slow proxies die faster with a shorter value. |
| `opt-level` | `Cargo.toml` | Leave at `3`. |
| `lto = "fat"` | `Cargo.toml` | Link-time optimization across crates. Slower build, faster runtime. |
| `panic = "abort"` | `Cargo.toml` | Smaller binary, no unwinding. |
| Health-check concurrency | `health_check(workers.min(64).max(4))` | Higher = faster filter, more load on proxy pool. |

**Rule of thumb:** start at `workers = 200`, `timeout = 5s`. If `Fail` climbs, your proxies are dying — rerun health check or shrink `pool_max_idle_per_host`.

---

## Build Profiles

The `Cargo.toml` ships with a tuned release profile:

```toml
[profile.release]
opt-level     = 3
lto           = "fat"
codegen-units = 1
panic         = "abort"
strip         = true
```

Result: small, fast binary. Build takes ~2–3 min the first time (LTO), then incremental.

For a debug build:

```bash
cargo build
./target/debug/sms_bomber
```

For cross-compilation:

```bash
# Linux → Windows
rustup target add x86_64-pc-windows-gnu
cargo build --release --target x86_64-pc-windows-gnu

# Linux → macOS
rustup target add x86_64-apple-darwin
cargo build --release --target x86_64-apple-darwin

# Linux → Linux musl (static)
rustup target add x86_64-unknown-linux-musl
cargo build --release --target x86_64-unknown-linux-musl
```

---

## Troubleshooting

**`apis.json not found`**  
Run the binary from the directory containing `apis.json`. Or pass an absolute path.

**`No enabled APIs found`**  
Every entry in `apis.json` has `"enabled": false`. Flip at least one to `true`.

**`No user agents found`**  
`useragents.txt` is empty or all lines are comments. Add at least one UA.

**`no valid proxies parsed`**  
Every line in `proxies.txt` failed parsing. Check for BOM, trailing whitespace, or bad schemes.

**`no alive proxies`**  
Health check killed all proxies. Your proxy pool is dead — refresh it.

**`Sent` climbs but `OK` stays 0**  
Endpoints returning 4xx/5xx. Check `apis.json` — the phone placeholder might be wrong, or the endpoint changed.

**Build fails on Windows with "linker not found"**  
Install the C++ build tools workload (see [Windows](#windows)).

**High `Fail` count with proxies**  
Your proxies are rate-limited or dead. Shrink `pool_max_idle_per_host`, rerun health check, or increase the pool size.

**Binary too large**  
Release profile is already stripped. Check you're running `--release`. musl static builds are bigger than glibc.

---

## FAQ

**Does this work for non-IR numbers?**  
Yes, but the IR-specific `0{phone}` / `+98{phone}` placeholders won't apply. Use `{phone}` directly.

**Can I use it without `apis.json`?**  
No. It's the source of truth for targets.

**Does it support HTTP/2?**  
`reqwest` negotiates h2 automatically when the server offers it.

**Does it persist logs?**  
No. Stats are in-memory and printed to stdout. Redirect stdout if you want a log: `./sms_bomber > run.log`.

**Can I run multiple instances?**  
Yes, but they'll fight for CPU/network. Use distinct `proxies.txt` pools to avoid proxy-side bans.

**Why is `panics = "abort"` set?**  
Smaller binary, fewer unwinding artifacts. Panics kill the process — which is fine for a CLI tool.

**How do I add a new placeholder?**  
Edit `subst()` in `main.rs`. Add a `.replace("{new}", value)` chain. Rebuild.

**Is there a proxy auto-refresh?**  
Not in this version. Reload the tool to re-read `proxies.txt`.

---

## Legal Disclaimer

**SX SMS B0MB3R is designed and released strictly for educational and non-destructive purposes only.**

- This tool is intended for learning, research, and understanding how SMS endpoints behave.
- Any misuse of this code is the sole responsibility of the person using it.
- Misuse has consequences — legal, ethical, and otherwise.
- **XSERGOD** and **SX Team** accept **no responsibility or liability** for any misuse of this code.
- By using this software, you agree that you alone are accountable for your actions.
---

## Credits

- **Author:** XSERGOD
- **Team:** SX Team
- **Language:** Rust 2021
- **Async runtime:** `tokio`
- **HTTP client:** `reqwest`
- **Serialization:** `serde` / `serde_json`
- **Proxy support:** `reqwest` + `socks` feature
- **Locking:** `parking_lot`
- **CLI:** `std` (no `clap` in this build — prompts are enough)

> We recommend using this Telegram bot for SMS B0mB3r if you don't meet the requirements: @VoidConfig0_Bot

> Built for the IR community. Handled with care. Tested in the dark.

---

## Support

If you run into any issues with the code, you can open a ticket in  
**[StarX Official Discord Channel](https://discord.gg/7xFkMg6apF)**.
