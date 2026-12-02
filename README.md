# EdgeGate

[![ci](https://github.com/ThaiG2Pro/edge-gate/actions/workflows/ci.yml/badge.svg)](https://github.com/ThaiG2Pro/edge-gate/actions/workflows/ci.yml)
![Go](https://img.shields.io/badge/go-1.26-00ADD8)
![deps](https://img.shields.io/badge/dependencies-0-brightgreen)
[![License: MIT](https://img.shields.io/badge/license-MIT-blue)](./LICENSE)

**A from-scratch L7 Reverse Proxy, Load Balancer, and Edge Security Engine in Go** — built directly on raw `net` sockets (zero `net/http` on the data path, zero third-party modules) to engineer, stress-test, and empirically prove edge-layer correctness, protocol security, and tail-latency behavior on Linux.

> This is not a production proxy. It is an **engineering proof-of-work and lab notebook**. Each phase states hypotheses up front, then confirms or refutes them with a reproducible measurement, a fuzzer, or a counter-proof test that must go red when the defense is compiled out.
>
> 🇻🇳 The lab notes (`diary/`, `docs/`, `blog/`, code comments) are written in Vietnamese.
> Vietnamese README: [`README.vi.md`](./README.vi.md).

---

## Highlights & Engineering Breakdown

### 1. Protocol Security & Adversarial Verification
Every key defense ships with a build-tag counter-proof (11 `*-nodefense` targets in the `Makefile`) to prove the attack succeeds when the guard is compiled out and is blocked when enabled:
- **HTTP Request Smuggling Defense:** Hardened HTTP/1.1 parser ([`internal/httpx/`](./internal/httpx/)) verified against **66 attack payloads** (`testdata/smuggle/`) and differential-fuzzed against Go's `net/http` (0 divergences during fuzzing + 2 real edge-case divergences caught by manual audit; `nginx` and `h2o` used as extra oracles). Go's `net/http` oracle agrees with EdgeGate's rejections only **46%** of the time.
- **HTTP/2 & CVE Mitigation:** Custom HTTP/2 + HPACK engine ([`internal/h2/`](./internal/h2/)) passing **145/145 `h2spec`** over TLS+ALPN and `h2c_only` (144/145 on default shared port by design). Includes verified mitigations with red counter-proofs for **Rapid Reset** (100 vs 5,000 handlers), **CONTINUATION flood** (64 KiB vs 4 MiB cap), and **H2.CL smuggling**.
- **TLS/SNI & Domain Fronting Protection:** Multi-vhost TLS termination ([`internal/proxy/tls.go`](./internal/proxy/tls.go)) enforcing SNI/`Host` alignment with **`421 Misdirected Request`** (blocks domain fronting), plus zero-error live certificate reload (**96 reloads across 64 concurrent connections, 0 errors**).
- **Slow-Rate & DoS Resistance:** Bounded connection/header/frame limits and slow-client isolation ([`cmd/slowlab/`](./cmd/slowlab/)). Proved empirically that connection caps—not Slowloris header trickling alone—exhaust Go's runtime under attack.

### 2. Resiliency, Load Balancing & Failure-Mode Engineering
- **Open-Loop Load Shedding:** Under 2× overload, bounded inflight + fast-fail shedding ([`internal/proxy/resilience.go`](./internal/proxy/resilience.go)) cuts **p99 latency 352× (`11.6 s -> 33 ms`)** on WSL2 while preserving goodput.
- **Zero-Drop Graceful Drain & Chaos Invariants:** Lazy connection draining drops **0 in-flight/queued requests** (vs ~99% loss on naive idle close). `make chaoslab` (60s ×2 fault injection) passes **4/4 resource invariants** (goroutines `1=1`, file descriptors `7=7`, 0 hung connections).
- **Upstream Pool & Stale-Connection Probing:** LIFO upstream connection pool ([`internal/proxy/pool.go`](./internal/proxy/pool.go)) using **`MSG_PEEK` non-blocking probes** (catches **50/50** silent upstream FINs) + single safe idempotent retry (`nodefense` counter-proof fails **20/20** dirty connections).
- **Load Balancing Trade-offs:** Implemented `RR`, `least-conn`, `P2C+EWMA`, and consistent hashing ([`internal/lb/`](./internal/lb/)). Demonstrated `P2C+EWMA` reduces slow-node traffic to `0.6%` (**3.4× p99 improvement**), while also exposing and measuring its recovery blind spot (`tau=30s`: `0.0%` vs `least-conn` `25%`).

### 3. Linux Network Internals, Performance Tuning & Diagnostic Rigor
- **Kernel-Level Optimization (`epoll` & `splice`):**
  - Custom Linux `epoll` server ([`internal/epollsrv/`](./internal/epollsrv/)) achieving **55× lower idle RAM per connection** than goroutine-per-connection at equivalent RPS (WSL2).
  - Zero-copy **`splice(2)`** for large HTTP bodies ([`internal/proxy/splice.go`](./internal/proxy/splice.go)) recovering L7 copy overhead down to **`0.92–1.01×` L4 `splice`**.
- **Memory & GC Profiling:** `sync.Pool` buffer/header reuse cuts `B/op` by **43×** and CPU/request from `169 µs` to `116 µs`—proving via `pprof` that the real bottleneck was **GC frequency**, not `malloc` latency.
- **Benchmark Parity:** On par with Nginx (~50 µs/req on WSL2) and **3.1× faster** than Go's standard `httputil.ReverseProxy` (WSL2).
- **Measured, Not Claimed:** **168 tests** and **5 fuzzers**. **66 tracked technical debts are all closed**, each with the command that closed it, in [`docs/debts.md`](./docs/debts.md).

---

## Quick start

```bash
go build -o bin/upstream ./cmd/upstream
go build -o bin/edgegate ./cmd/edgegate

bin/upstream -addr 127.0.0.1:8081 &
bin/edgegate -listen 127.0.0.1:8080 -upstream 127.0.0.1:8081 &

curl -i http://127.0.0.1:8080/hello
# HTTP/1.1 200 OK ... hello from upstream
```

A CL.TE smuggling attempt is rejected before it reaches the upstream:

```bash
printf 'POST / HTTP/1.1\r\nHost: x\r\nContent-Length: 4\r\nTransfer-Encoding: chunked\r\n\r\n0\r\n\r\n' \
  | nc 127.0.0.1 8080
# HTTP/1.1 400 Bad Request
```

More configs live in `config/`: load balancing, resilience, TLS, and HTTP/2.

---

## Findings that surprised me

These are measured results. WSL2 numbers come from the original phase runs. Bare-Linux numbers
come from a re-run on CachyOS, 15 threads, on 2026-10-04, with raw output in
[`bench/baseline/thai-computer-20261004/`](./bench/baseline/thai-computer-20261004/).

| Finding | WSL2 | Bare Linux | Source |
|---|---|---|---|
| Closed-loop load generators hide overload. Same system, two tools, different p99. | **370×** | **276–476×** | [phase 0](./diary/phase0.md) |
| Nagle + delayed ACK is a constant floor, not a tail effect. p50 ≈ p99. | **44 ms** | **41 ms** | [phase 0](./diary/phase0.md) |
| L7 proxy overhead vs direct connection, p50, new upstream dial per request. Hypothesis was 3-5×. | 3.39× | | [phase 3](./diary/phase3.md) |
| Extra latency through the proxy with the connection pool on. | +101 µs | +51–78 µs | [phase 5](./diary/phase5.md) |
| P2C+EWMA only helps when the slow node takes under 1% of traffic. It loses when a node recovers. | 3.4× vs 0.98× | | [phase 6](./diary/phase6.md) |
| Load shedding under overload. | p99 **352×** better | | [phase 7](./diary/phase7.md) |
| epoll vs goroutine-per-connection: same throughput, far less memory. | **55×** less RAM | | [phase 9](./diary/phase9.md) |

Two numbers were withdrawn. The first published coordinated-omission ratio, **1787×**, was
measured with an open-loop generator that had a race. After the fix it is 370× on WSL2
([errata in phase 0](./diary/phase0.md)).

The second is a claim about ephemeral port exhaustion. On WSL2 it showed **0 errors**, only
falling throughput (1502 → 455 conn/s). On bare Linux the same test ended in `EADDRNOTAVAIL`
after falling from 1089 to 386 conn/s. The two runs never reached the same TIME_WAIT level, so it
is still open whether WSL2 really stays quiet. See [blog post 4](./blog/04-het-port.md).

The wrong hypotheses are recorded too. Phase 0 got 5 of 8 wrong.

---

## Layout

```text
internal/
  frame/      length-prefixed framing over TCP
  httpx/      HTTP/1.1 request/response parser, chunked codec, smuggling guards, Limits
  proxy/      forwarding, LIFO pool, retry, smuggling defense, splice(2), TLS/SNI, shedding, drain
  lb/         load-balancing algorithms (RR, least-conn, P2C+EWMA, consistent hash), health & outlier checks
  limit/      token bucket, retry budget, concurrency limits
  h2/         HTTP/2 frames, HPACK, flow control, CVE-2023-44487 defenses
  tlsx/       certificate store and SNI selection
  epollsrv/   hand-written epoll event loop (phase 9 comparison)
  loadgen/    open-loop load generator (avoids coordinated omission)
cmd/
  edgegate/   the proxy
  upstream/   a test backend
  *lab/       one measurement harness per phase (netlab, proxylab, lblab, chaoslab, epolllab, ...)
```

## Phases

| # | Topic | Result |
|---|---|---|
| 0 | TCP physics: RTT, Nagle, port exhaustion | 5/8 hypotheses wrong |
| 1 | Framing | 4/7 wrong; fuzzed 1.58M execs clean |
| 2 | HTTP/1.1 engine | differential fuzz: 0 diffs; manual table found 2 real diffs |
| 3 | Vertical slice: first end-to-end `curl` | L7 overhead 3.39× on WSL2 with a new dial per request |
| 4 | RFC 9112 compliance and smuggling | 66 cases; counter-proof red 20/52 |
| 5 | Upstream connection pool | dirty-connection counter-proof red 20/20 |
| 6 | Load balancing and health | 4/7 wrong |
| 7 | Resiliency | Slowloris did not kill Go; the connection cap did |
| 8 | TLS + SNI | 421 blocks domain fronting; reload with 0 errors |
| 9 | Performance, splice, epoll | on par with nginx; `httputil.ReverseProxy` 3.1× slower (WSL2) |
| 10 | HTTP/2 | h2spec 145/145; Rapid Reset and CONTINUATION flood defended |

Full write-ups: [`diary/`](./diary/). Roadmap and architecture: [`ROADMAP.md`](./ROADMAP.md).
Tracked technical debts (66/66 closed): [`docs/debts.md`](./docs/debts.md).
A 17-post blog series in Vietnamese, one experiment per post: [`blog/`](./blog/).

## Running the tests & reproduction

```bash
make test        # go test ./... -race
make phase0      # run the phase 0 experiments, results in bench/
```

Latency numbers from WSL2 are only indicative. [`docs/REPRODUCE-LINUX.md`](./docs/REPRODUCE-LINUX.md)
lists the commands and pass criteria for bare-metal Linux (`ulimit -n 65536`, `make envcap`, `./scripts/linux-baseline.sh`, `./scripts/linux-measure.sh`).

## License

[MIT](./LICENSE)
