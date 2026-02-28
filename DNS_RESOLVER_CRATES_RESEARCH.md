# Rust Crates for Building a Lightweight DNS Resolver

Research into the Rust crate ecosystem for building a lightweight DNS resolver.

---

## 1. Full-Featured DNS Resolver Crates

### 1.1 Hickory DNS (formerly Trust-DNS) — The Dominant Player

| Property | Value |
|----------|-------|
| **Crates** | `hickory-proto`, `hickory-resolver`, `hickory-client`, `hickory-server` |
| **License** | Apache-2.0 / MIT |
| **Async** | Tokio (required) |
| **no_std** | No |
| **Weight** | Heavy |

**What it provides:**
- `hickory-proto` — DNS wire format parsing/serialization, record types, transport primitives
- `hickory-resolver` — Full stub resolver with CNAME chasing, dual-stack IPv4/IPv6, nameserver pooling with performance-based priority, negative caching, DNSSEC validation
- `hickory-client` — Bare-bones DNS client (useful for dynamic DNS updates)
- `hickory-server` — Zone authority for hosting DNS zones

**Encrypted DNS:**
- DNS-over-TLS (DoT): `dns-over-rustls`, `dns-over-openssl`, `dns-over-native-tls`
- DNS-over-HTTPS (DoH): `dns-over-https-rustls` (rustls only)
- Crypto provider choice: `aws-lc-rs` or `ring` via suffixed feature flags

**Maintenance:** Very actively maintained. Adopted by **Let's Encrypt** for production. Received first security audit. MSRV: current stable minus 3 versions.

**Links:** [GitHub](https://github.com/hickory-dns/hickory-dns) | [crates.io](https://crates.io/crates/hickory-resolver) | [Website](https://hickory-dns.org/)

---

### 1.2 `domain` (NLnet Labs) — Modular Building Blocks

| Property | Value |
|----------|-------|
| **Crate** | `domain` |
| **License** | BSD-3-Clause |
| **Async** | Optional Tokio (only with `resolv` feature) |
| **no_std** | Yes (with `heapless` or `smallvec` buffer types) |
| **Weight** | Light to medium (feature-dependent) |

**What it provides (behind feature flags):**
- `std` (default) — Core DNS name/record parsing
- `net` — Sending/receiving DNS messages
- `resolv` — Async stub resolver (Tokio-based)
- `unstable-client-transport` — Client-side DNS transports
- `unstable-server-transport` — Server-side DNS transports
- `unstable-zonetree` — Zone tree storage and querying
- Octet sequence flexibility: supports `bytes`, `heapless`, `smallvec`

**Maintenance:** Under heavy active development by NLnet Labs (makers of Unbound and NSD). Dedicated team with long-term organizational backing. Many features are behind `unstable-*` flags (API not yet stabilized).

**Recent overhaul (2025):** New `new-base` module skews away from octets generics, preferring concrete `&[u8]` types. Inspired by `zerocopy` for zero-copy parsing. Derive macros cut boilerplate by 2-3x.

**Links:** [GitHub](https://github.com/NLnetLabs/domain) | [crates.io](https://crates.io/crates/domain) | [Blog](https://blog.nlnetlabs.nl/domain-dns-building-blocks-for-rust-application-developers/)

---

### 1.3 `rsdns` — Lightweight, Multi-Runtime

| Property | Value |
|----------|-------|
| **Crate** | `rsdns` |
| **License** | MIT |
| **Async** | Tokio / async-std / smol / **synchronous** |
| **no_std** | No |
| **Weight** | Light |

**What it provides:**
A DNS client library focused on simplicity and speed with a minimal API. Includes a `ch4` CLI tool (dig substitute).

**Key differentiator:** Four independent client implementations (Tokio, async-std, smol, synchronous). You are **not locked into Tokio**. The synchronous client is notable for lightweight use cases.

**Links:** [lib.rs](https://lib.rs/crates/rsdns) | [docs.rs](https://docs.rs/rsdns/latest/rsdns/)

---

### 1.4 `dns-lookup` — OS libc Wrapper

| Property | Value |
|----------|-------|
| **Crate** | `dns-lookup` |
| **License** | MIT / Apache-2.0 |
| **Async** | Synchronous (blocking libc) |
| **no_std** | No |
| **Weight** | Extremely light (~34 KB, just `libc`) |

A thin wrapper around `libc::getaddrinfo` / `getnameinfo`. Respects `/etc/resolv.conf`, `/etc/hosts`, NSS, etc. **Not** a DNS implementation — delegates entirely to the OS.

**Links:** [crates.io](https://crates.io/crates/dns-lookup) | [GitHub](https://github.com/keeperofdakeys/dns-lookup)

---

## 2. DNS Packet Parsing Crates (Wire Format Only, No I/O)

### 2.1 `simple-dns` — Most Popular Parser

| Property | Value |
|----------|-------|
| **Downloads** | ~445K/month |
| **no_std** | Yes (with `alloc`) |
| **License** | MIT |

Pure Rust DNS packet parser/writer. RFC-compliant. Supports EDNS(0). Can inspect headers without parsing the full packet. Used by 456 downstream crates.

**Links:** [crates.io](https://crates.io/crates/simple-dns) | [docs.rs](https://docs.rs/simple-dns)

---

### 2.2 `dns-protocol` — Best for Embedded / no_std

| Property | Value |
|----------|-------|
| **no_std** | Yes |
| **No allocator** | Yes |
| **unsafe** | `#![forbid(unsafe_code)]` |

The most minimal option. Zero-alloc, no_std, sans I/O. User provides all buffers. Ideal for bare-metal embedded systems.

**Links:** [docs.rs](https://docs.rs/dns-protocol/latest/dns_protocol/)

---

### 2.3 `rustdns` — Simple & Fuzzed

| Property | Value |
|----------|-------|
| **Size** | ~3.7K SLoC |
| **License** | Apache-2.0 |

Full DNS message parsing/generation with EDNS(0) and IDNA support. Fully tested and fuzzed. Includes a dig-style CLI.

**Links:** [crates.io](https://crates.io/crates/rustdns)

---

### 2.4 Other Parsers

| Crate | Notes |
|-------|-------|
| `dns-parser` | Networking-independent, older, less maintained. [GitHub](https://github.com/tailhook/dns-parser) |
| `dns-message-parser` | Encode/decode, ~6.4K SLoC, BSD-3. [crates.io](https://crates.io/crates/dns-message-parser) |

---

## 3. DNS-over-HTTPS (DoH) and DNS-over-TLS (DoT)

| Crate | Protocol | Notes |
|-------|----------|-------|
| **Hickory DNS** (features) | DoT + DoH | Most mature. Multiple TLS backends. |
| `doh-client` | DoH | Local UDP → remote HTTP/2. Defaults to Cloudflare. SOCKS5 proxy. |
| `dns-over-https` | DoH | Lightweight proxy (v0.2.0) |
| `dnsoverhttps` | DoH | A/AAAA only, based on IETF spec |

For DoT, **Hickory DNS is effectively the only maintained option** in Rust.

---

## 4. Supporting / Lower-Level Crates

| Crate | Role |
|-------|------|
| **tokio** | Async runtime, UDP/TCP sockets. Required by hickory-resolver and domain's `resolv` feature. |
| **socket2** | Low-level socket configuration (SO_REUSEADDR, etc.) for fine-grained control. |
| **rustls** | Pure-Rust TLS implementation. Primary backend for DoT/DoH. |
| **webpki-roots** / **rustls-platform-verifier** | Root CA certificates for TLS. |
| **hyper** / **h2** | HTTP/2 client for DNS-over-HTTPS. |
| **bytes** | Efficient byte buffer management (used by tokio and hickory). |
| **futures** | Async combinators for stream/future composition. |
| **lru** / **hashbrown** | Cache data structures for DNS record caching. |

---

## 5. What a Minimal DNS Resolver Needs

### 5.1 DNS Wire Format

A DNS message consists of:
- **Header** (12 bytes): ID, flags (QR, Opcode, AA, TC, RD, RA, RCODE), section counts
- **Question section**: QNAME (label-encoded domain), QTYPE, QCLASS
- **Answer/Authority/Additional sections**: Resource records (NAME, TYPE, CLASS, TTL, RDLENGTH, RDATA)

Name compression (RFC 1035 §4.1.4) uses pointers within the message. EDNS(0) (RFC 6891) extends via OPT pseudo-records.

### 5.2 Transport

- **UDP**: Primary. Messages up to 512 bytes (or ~4096 with EDNS(0)). Single request-response.
- **TCP**: Fallback when response is truncated (TC bit). 2-byte big-endian length prefix.
- A minimal resolver needs UDP at minimum; TCP fallback improves robustness.

### 5.3 Stub vs. Recursive Resolution

- **Stub resolver**: Sends queries to an upstream recursive resolver (e.g., from `/etc/resolv.conf`). Sets the RD flag. The upstream does the heavy lifting. **This is what most applications need.**
- **Recursive resolver**: Starts from root servers, follows referrals (TLD → authoritative). Much more complex (delegation, glue records, bailiwick checks, loop detection).

### 5.4 Caching

- **Positive caching**: Cache successful responses using the TTL from each resource record.
- **Negative caching** (RFC 2308): Cache NxDomain / NoData using SOA minimum TTL.
- **Eviction**: TTL-based expiry + optional LRU for memory bounds.
- **Serve-stale** (RFC 8767): Optionally serve expired records when upstream is unreachable.

A simple `HashMap<(Name, Type), (Instant, Vec<Record>)>` with TTL-based expiry is sufficient for minimal implementations.

---

## 6. Summary Comparison

| Crate | Type | Async | no_std | Weight | DoT/DoH | Active |
|-------|------|-------|--------|--------|---------|--------|
| **hickory-resolver** | Full stub resolver | Tokio | No | Heavy | Yes/Yes | Very active |
| **domain** | Building blocks | Optional | Yes | Light-med | Limited | Very active |
| **rsdns** | DNS client | Multi/sync | No | Light | No | Stable |
| **dns-lookup** | OS wrapper | Sync | No | ~34KB | No | Maintained |
| **simple-dns** | Packet parsing | N/A | Yes (alloc) | Very light | N/A | Active |
| **dns-protocol** | Packet parsing | N/A | Yes (no alloc) | Minimal | N/A | Active |
| **rustdns** | Packet parsing | N/A | No | Light | N/A | Maintained |

---

## 7. Recommendations by Use Case

**Production-ready resolver for a Tokio app:**
→ Use **`hickory-resolver`**. Most mature, battle-tested (Let's Encrypt), DoT/DoH/DNSSEC.

**Modular building blocks with minimal dependencies:**
→ Use **`domain`** from NLnet Labs. Pick only the features you need.

**Lightest possible resolver that actually resolves:**
→ Use **`rsdns`** with its sync client. Minimal API, no Tokio required.

**Just parse/write DNS packets (no networking):**
→ Use **`simple-dns`** (popular, well-maintained) or **`dns-protocol`** (embedded/no_std/no alloc).

**Just need OS-level name resolution:**
→ Use **`dns-lookup`** (~34KB, wraps libc getaddrinfo).

**Build a resolver from scratch with full control:**
→ Combine **`simple-dns`** or **`dns-protocol`** for wire format + **`tokio`** (or `socket2` for sync) for transport + your own stub/recursive logic + an LRU cache.

---

## Note: Arti's Current DNS Usage

The Arti project (this repo) already uses **`hickory-proto`** v0.25.2 as an optional dependency in `crates/arti/Cargo.toml` for its `dns-proxy` feature, and includes a GSoC 2023 example DNS resolver at `examples/gsoc2023/dns-resolver/`.
