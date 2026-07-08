# Phase 1 Guided Breakdown: The Systems Spine (Weeks 1–13)

This expands months 1–3 of the combined roadmap into week-level guidance, with a full debugging/sanitizer bootcamp woven in since that's new territory. Pacing assumes ~30–35 hrs/week and your existing C++ graphics background — month 1 is "review + deepen," not "learn from zero," so move fast where it's familiar and slow down hard at the flagged topics.

**The standing rule, every week, no exceptions:** something ships publicly — a commit, a README update, a short writeup of a bug you caught. A repo per project, pushed at least twice a week. Week 1 includes creating the GitHub repo before you write any code. Understanding that never ships doesn't count.

---

# MONTH 1 — Modern C++ + The Debugging Toolkit

## Week 1 — Setup, Sanitizer Bootcamp, learncpp begins

**Environment (day 1–2):**
- Linux environment (native, WSL2, or a VM — you want Linux for everything in this roadmap)
- g++ or clang++ (clang has slightly nicer sanitizer output), CMake, gdb, git
- Create the repo: `cpp-systems-lab` or similar. Every exercise from all 13 weeks lives here, organized by week. First commit today.

**Sanitizer bootcamp (day 2–4) — since this is new to you, do it as a deliberate lab, not in passing.**

The core idea: sanitizers are compiler instrumentation that catches memory and threading bugs *at runtime* with exact stack traces. They're how modern C++ teams actually work — valgrind's spiritual successor, ~10x faster.

The three you'll live with:
| Sanitizer | Flag | Catches |
|---|---|---|
| AddressSanitizer (ASan) | `-fsanitize=address` | use-after-free, buffer overflows, leaks, double-free, stack-use-after-return |
| UndefinedBehaviorSanitizer (UBSan) | `-fsanitize=undefined` | signed overflow, null deref, misaligned access, bad casts, shifts out of range |
| ThreadSanitizer (TSan) | `-fsanitize=thread` | data races, some deadlocks |

Rules of use:
- Always compile with `-g -fno-omit-frame-pointer` alongside the sanitizer flag so stack traces are readable
- ASan + UBSan combine fine (`-fsanitize=address,undefined`); **TSan cannot combine with ASan** — separate build
- Sanitized builds are for testing, not benchmarking (2–15x slowdown)
- Useful env vars: `ASAN_OPTIONS=detect_leaks=1` (leak check), `halt_on_error=0` (keep going past first UBSan hit)

**The lab — write each of these bugs on purpose, then catch it:**
1. Heap buffer overflow: write one past the end of a `new[]` array → ASan
2. Use-after-free: delete, then read → ASan (study the trace: it shows allocation site, free site, AND use site)
3. Memory leak: allocate, never free, let the program exit → ASan leak report
4. Stack-use-after-return: return a pointer to a local → ASan with `ASAN_OPTIONS=detect_stack_use_after_return=1`
5. Signed integer overflow: `INT_MAX + 1` → UBSan
6. Null deref through a function boundary → UBSan
7. Data race: two threads incrementing an unsynchronized `int` in a loop → TSan (separate build). Then fix it three ways — mutex, `std::atomic`, and thread-local + join-time sum — and confirm TSan goes quiet each time.

Write a short `SANITIZERS.md` in your repo documenting each bug, the exact report, and how you read it. That's this week's shipped artifact, and it becomes your own reference doc.

**From this week forward:** every program you write in Phase 1 gets a sanitized build target in its CMake and must run clean before you call it done. That single habit is the whole lesson.

**learncpp (day 4–7):** blast through the fundamentals chapters (basics, functions, scope, control flow) at review speed. You know this material — the goal is calibrating to their idioms and filling gaps, not re-learning loops.

## Week 2 — Pointers, References, Memory (slow down here)
- learncpp: compound types, references, pointers, dynamic allocation chapters — full attention now, since this is where modern C++ diverges most from graphics-era habits
- Key mental upgrades: when to pass by value vs const-ref vs ref; `std::string_view`; why raw `new`/`delete` is now a code smell
- **gdb ramp begins (1 hr/day):** `break`, `run`, `next` vs `step`, `print`, `bt`, `frame`, `info locals`. Use gdb's TUI mode (`Ctrl-X A`). Debug your own week-1 lab bugs *without* sanitizers first, then compare how much faster the sanitizer found it.
- Exercise: a dynamic array class with intentional off-by-one bugs; find them with gdb, confirm with ASan.

## Week 3 — Classes, RAII, Rule of 0/3/5 (the heart of the month)
- learncpp: classes, constructors/destructors, operator overloading chapters
- **RAII is the single most important C++ idea** — every resource (memory, file, socket, lock) owned by an object whose destructor releases it. Everything else in modern C++ is a footnote to this.
- Rule of 0/3/5: when you need copy ctor / copy assign / dtor / move ctor / move assign, and why the answer is usually "define none of them"
- Watch: Klaus Iglberger, "Back to Basics: Move Semantics" part 1 (CppCon, free)
- Exercise: a RAII file-handle class and a RAII socket-wrapper stub; deliberately leak in a non-RAII version, catch with ASan, fix with RAII.

## Week 4 — Move Semantics, Smart Pointers, Templates + MILESTONE
- learncpp: move semantics, smart pointers, template chapters; Iglberger part 2
- `std::unique_ptr`/`shared_ptr`/`weak_ptr` — ownership semantics, why `unique_ptr` is free and `shared_ptr` isn't
- Copy elision/RVO — use Compiler Explorer (godbolt.org) to *watch* moves appear and disappear in the assembly; start the weekly godbolt habit here
- **MILESTONE (the whole back half of the week):** implement from scratch, sanitizer-clean:
  1. `my_unique_ptr<T>` — move-only, custom deleter optional
  2. `my_vector<T>` — growth policy, placement new, correct move-vs-copy on reallocation (this is where ASan will earn your respect: get the destruction-during-reallocation path wrong and it tells you instantly)
  3. `my_string` — small-string optimization if you're feeling strong
- Write tests that exercise the ugly paths: self-assignment, moved-from state, exception during grow. Ship with a README explaining your design choices.

---

# MONTH 2 — Linux, Networking, Concurrency

## Week 5 — Sockets from First Principles
- Beej's Guide: read through the client/server sections, build every example in C++ with your RAII socket wrapper from week 3
- `getaddrinfo`, TCP vs UDP sockets, `bind`/`listen`/`accept`, partial reads/writes (the bug every beginner ships: assuming `recv` returns a full message — write the loop correctly from day one)
- **Wireshark habit begins:** capture your own client-server traffic; identify the handshake, your payload bytes, the FIN sequence. Narrate it out loud once — interview prep starts now.
- Ship: echo server + client, ASan/UBSan clean.

## Week 6 — Multiplexing: from `poll` to epoll
- Beej's sections on blocking and `poll`; then man7.org: `epoll(7)` carefully
- Build the same concurrent echo server three ways: thread-per-connection → `poll` → `epoll`. Feel *why* epoll wins at scale.
- Level-triggered vs edge-triggered: build both; with ET, deliberately trigger the "forgot to drain the socket" hang, then fix it. You now understand ET viscerally, which is exactly the depth interviews probe.
- Non-blocking sockets, `EAGAIN`, connection state machines
- Read HPBN's TCP chapters this week (handshake, slow start, Nagle/delayed-ACK interaction)

## Week 7 — Concurrency + TSan for Real
- learncpp won't carry you here; use cppreference + practice: `std::thread`, `std::mutex`, `std::lock_guard`/`unique_lock`, `condition_variable` (spurious wakeups — always wait in a predicate loop), `std::atomic`
- Build: a thread-safe bounded queue (mutex + CV), then a thread-pool that consumes from it
- **TSan discipline:** every concurrent exercise runs under TSan. Deliberately write: a race on a flag, a CV wait without a predicate, a lock-order inversion. Catch each, document each in `SANITIZERS.md`.
- Watch Herb Sutter's "atomic<> Weapons" (first watch — you'll rewatch in month 3)

## Week 8 — MILESTONE: Multi-threaded Chat Server
- epoll event loop on the main thread, worker pool for message processing, your bounded queue in between
- Multiple clients, broadcast, clean disconnect handling, graceful shutdown on SIGINT (signal → shutdown pipe → drain → join — doing this correctly teaches more than any tutorial)
- Definition of done: TSan-clean under a stress client you also write (dozens of connections, rapid connect/disconnect), ASan/UBSan-clean, README with architecture sketch
- Ship it with a short writeup of the worst bug (there will be one; TSan will find it).

---

# MONTH 3 — Performance Engineering + Capstone Seed

## Week 9 — Measurement First
- MIT 6.172: lectures 1 (intro/matrix multiply) and 2 (Bentley rules) — the methodology lectures
- perf: `perf stat` (IPC, cache misses, branch misses), `perf record`/`report`, flame graphs via Brendan Gregg's scripts
- Google Benchmark: set it up, learn the traps (dead-code elimination, `DoNotOptimize`)
- Lab: profile your chat server under load. Where does time actually go? (Prediction first, then measure — being wrong here is the lesson.)
- Non-sanitized optimized builds (`-O2 -g`) for all measurement from now on; sanitized builds remain your correctness gate

## Week 10 — The Memory Hierarchy
- Drepper's "What Every Programmer Should Know About Memory," parts 1–4 (dense; take two passes)
- MIT 6.172 cache lectures; Mike Acton's "Data-Oriented Design" talk
- Labs (Google Benchmark for each): row-major vs column-major traversal; array-of-structs vs struct-of-arrays; measure your cache-line size empirically via strided access; **false sharing** — two threads writing adjacent ints vs padded ints (this one will shock you and sets up week 11)
- Ship: benchmark repo with plots and a writeup

## Week 11 — Atomics and Lock-Free
- Rewatch "atomic<> Weapons" — it lands differently now
- Memory orderings: focus on acquire/release as the workhorse pair; `seq_cst` as the safe default; know *of* relaxed without abusing it
- **Build the SPSC ring buffer:** single producer, single consumer, power-of-two capacity, acquire/release on head/tail, cache-line-padded indices. Benchmark against your mutex queue from week 7 — the gap is the point.
- Stress it under TSan for hours, not minutes. Fedor Pikus's CppCon lock-free talks as companions.
- Then a bounded MPMC queue (or study moodycamel's design and write a simplified version — implementing MPMC fully correctly is genuinely hard; understanding *why* is the goal)

## Weeks 12–13 — CAPSTONE SEED: The Binary-Protocol RPC Server
Everything converges here. This server becomes your inference engine's front-end in month 8.

**Week 12 — protocol + io_uring:**
- Design a length-prefixed binary protocol: magic bytes, version, message type, payload length, payload. Write the framing codec first, with unit tests covering partial reads, garbage input, and oversized lengths (fuzz it crudely: pipe /dev/urandom at it under ASan)
- Work through "Lord of the io_uring" (unixism.net/loti) chapters 1–5; port your echo server to io_uring to learn the submission/completion model
- Choose: io_uring if it clicked, epoll if you'd rather bank the depth you have — either is defensible; document the choice like an engineer

**Week 13 — assembly and measurement:**
- Architecture: I/O thread(s) running the event loop → SPSC queues → worker threads → response path back
- Hot path discipline: no allocation per message (pre-allocated buffer pool), no locks on the data path
- Instrument: latency histogram (p50/p99/p99.9 — implement HdrHistogram-style bucketing or keep it simple with sorted samples), throughput counter
- Load-test client, measured numbers in the README, perf flame graph included
- Definition of done: ASan/UBSan/TSan clean under stress, benchmarked in an optimized build, pushed, with a design-doc README

---

# Standing Habits Recap (the actual curriculum)
1. **Sanitized build target on everything; clean before "done."** This is your new muscle — by week 13 it should feel like wearing a seatbelt.
2. **gdb when a sanitizer isn't enough** — watchpoints for "who changed this value," `bt` fluency; try `rr` (record-and-replay) the first time a race won't reproduce.
3. **Godbolt weekly** — one snippet, read the assembly, note one surprise.
4. **Ship twice a week.** The repo is the witness. Silent weeks are the failure mode; a commit that says "stuck on ET epoll hang, here's what I've ruled out" counts *more* than silence, not less.
5. **DSA:** 4/week in C++, NeetCode order, from week 1.
