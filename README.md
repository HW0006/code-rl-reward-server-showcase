# code-rl-reward-server: fast, safe grading for Code RL

**English** | [繁體中文](README.zh-TW.md)

In Code RL, a model writes code and every sample must be run against tests to get its reward. With thousands of samples per training step, this grading step can leave the GPUs idle. This project is a reward server built with **Trio** that does it with low latency and high throughput.

- **Warm worker pool:** long-lived workers `fork()` a fresh sandboxed child for each sample, so Python start-up is paid once instead of per sample.
- **Sandbox:** CPU, process, file-size and memory limits, a wall-clock timeout, an empty environment, a private temp folder per sample, and a Python audit hook that blocks sockets, subprocesses, ctypes and files outside the temp folder. Infinite loops, crashes, `sys.exit`, fork bombs and memory hogs all get a reward of 0 without affecting other samples.
- **Scores can't be faked:** the sandbox only gets the code and the test calls. The expected answers stay in the server, which does the comparison itself.
- **Cache and de-duplication:** identical samples (common in GRPO groups) run once; the rest reuse the result.
- **Backpressure:** past a set queue size, the server answers `busy` right away instead of letting the queue (and everyone's latency) grow.
- **Trio TCP server and client**, with many requests in flight on one connection.

[![Live dashboard: normal load, then a 2× overload where extra requests are turned away and waits stay low](images/live-dashboard.gif)](https://drive.google.com/file/d/1ECNVgyxZT0ykt5j-YNCaEQap3xUKNPer/view)

**[▶ Watch the live dashboard video (0:13)](https://drive.google.com/file/d/1ECNVgyxZT0ykt5j-YNCaEQap3xUKNPer/view)**: normal load, then twice the server's capacity; extra requests are turned away right away and accepted ones still finish fast. Recorded December 2026.

This page is a summary. The code is in a private repository. **I'm happy to walk through it live.**

Kid-friendly explainer: [The Speedy Homework Checker](images/explainer.jpeg)

## Results

Measured on an Apple-silicon Mac (10 CPUs), Python 3.15, Trio 0.35, on 2026-12-06.

| One sample | p50 | p99 |
|---|---|---|
| New Python process per sample | 47.2 ms | 99.7 ms |
| Warm worker (fork) | 2.5 ms | 4.3 ms |

GRPO-style batch: 40 groups × 8 samples = 320 samples, all arriving at once, including duplicates, wrong answers, crashes and about 3% infinite loops (1 s timeout).

| Method | Samples/s | Group latency p50 | p99 |
|---|---|---|---|
| New process, one at a time | 10.8 | – | – |
| New process, 10 at once | 56.3 | 3.25 s | 5.69 s |
| Warm pool | 168.0 | 0.54 s | 1.89 s |
| Warm pool + cache/dedup | 286.3 | 0.12 s | 1.12 s |
| Full server over TCP | 282.2 | 0.16 s | 1.13 s |

Load test (groups arriving at a fixed rate, about 1.8× the estimated capacity): with no limit, group latency p50 was 0.83 s and p99 2.05 s; with `max_pending=64`, p50 was 0.07 s and p99 1.25 s, while 33% of groups were told `busy`.

Live dashboard demo (web app on Trio + Hypercorn, 4 workers, same laptop): under normal load about 240 samples/s with p50 13 ms and nothing turned away. Under a 2× overload it peaked at 584 samples/s, never let more than 64 samples wait, and turned away 325 of 928 groups, while p50 stayed around 70 ms and p99 around 200 ms.

27 automated tests pass on macOS and Linux, covering every bad-sample type, isolation between samples, 4 score-faking attempts (each passes at most 1 of 4 tests, by luck), 6 sandbox-escape attempts (all blocked), the cache, backpressure and the TCP path.

## Limits

- Not a security boundary: no seccomp, namespaces, container or network block. Real untrusted code needs something like gVisor or Firecracker around it.
- The audit hook is defence in depth: Python's docs say audit hooks are not a security boundary on their own.
- On macOS the memory limit is a watchdog thread, which a single huge allocation can get past (Linux uses `RLIMIT_AS`).
- The problems are tiny, so process start-up is the biggest cost. With heavy test suites the gap between warm and cold shrinks.
- One laptop, CPU only.

**Built with:** Python, Trio.
