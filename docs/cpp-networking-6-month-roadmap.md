# C++ Networking Engineer: 6-Month Roadmap for Top Firms (Free Resources Only)

**Who hires this profile:** HFT/prop trading firms (Citadel Securities, Jump, HRT, Optiver, IMC, DRW), networking/infra companies (Arista, NVIDIA networking, Cloudflare, Cisco), and big-tech infra teams. The trading firms pay the most and have the highest bar — this roadmap is calibrated to that bar, which makes you competitive everywhere else too.

**What that bar actually is:** deep modern C++ (not "C with classes"), Linux internals fluency, TCP/IP at the packet level, and the ability to reason about *nanoseconds* — cache lines, syscall costs, branch prediction. Interviews probe language trivia hard (vtables, move semantics, memory model) plus systems questions plus DSA.

**Parallel threads (all 6 months):**
- **DSA in C++:** 4–6 problems/week, NeetCode 150 (free). Solve in C++ exclusively — STL fluency under pressure is part of the interview.
- **CppCon habit:** 1–2 talks/week from the free CppCon YouTube archive (start with the "Back to Basics" series).

---

## Month 1 — Modern C++ Mastery + Tooling

You need C++17/20 idioms, not 2005-era C++.

**Core language:**
- learncpp.com — the best free structured course; move fast through what you know, slow down at: move semantics, rvalue references, RAII, smart pointers, templates, lambdas
- C++ Core Guidelines (isocpp.github.io) — read the sections on resource management, classes, and performance
- cppreference.com as your permanent reference — learn to read it fluently
- Key CppCon talks: Herb Sutter "Leak-Freedom by Default," Klaus Iglberger "Back to Basics: Move Semantics" (parts 1–2), Jason Turner's C++ Weekly channel

**Interview-critical internals (know cold by month 6, start now):**
- What a vtable actually is; object layout; padding/alignment
- Rule of 0/3/5; copy elision and RVO
- `const`/`constexpr`/`consteval`; references vs pointers; when moves happen and when they don't

**Tooling (top firms expect fluency):**
- CMake (official tutorial), gdb, valgrind
- Sanitizers: ASan, UBSan, TSan — run everything you write under them
- Compiler Explorer (godbolt.org) — start reading the assembly your code generates; this habit compounds enormously

**Milestone:** Implement `unique_ptr`, `vector`, and a small `string` from scratch with correct move semantics, passing ASan/UBSan clean. These are literal interview questions at trading firms.

---

## Month 2 — Linux Systems Programming + TCP/IP Internals

**Sockets and the network stack:**
- Beej's Guide to Network Programming (free) — front to back, all exercises in C/C++
- High Performance Browser Networking (hpbn.co, free) — TCP chapters: handshake, slow start, congestion control, Nagle, delayed ACK
- man7.org — Michael Kerrisk's man pages and free TLPI-adjacent material: `socket(7)`, `tcp(7)`, `epoll(7)`, `select(2)` vs `poll(2)` vs `epoll`
- Use Wireshark (free) on your own traffic — watch handshakes, retransmits, window scaling live. Firms ask "walk me through what happens on the wire when..."

**Linux internals:**
- Processes vs threads, syscall mechanics and their cost, virtual memory, page cache, file descriptors
- Julia Evans (jvns.ca) + LWN.net free articles for approachable depth

**Concurrency foundations:**
- `std::thread`, mutexes, condition variables, `std::atomic`
- Begin the C++ memory model: Herb Sutter's "atomic<> Weapons" talk (CppCon, free) — watch twice, it's the canonical treatment

**Milestone:** Multi-threaded TCP chat server + client with epoll (level vs edge triggered — know the difference and why), graceful shutdown, clean under TSan.

---

## Month 3 — Build a High-Performance Network Server (Capstone Begins)

This project grows for the rest of the roadmap and anchors your resume.

**Event-driven architecture:**
- Build an epoll-based event loop from scratch: non-blocking sockets, timer wheels, buffer management
- Then learn **io_uring** — the modern Linux async I/O interface: "Lord of the io_uring" (unixism.net/loti, free) is the definitive free guide
- Study how real systems do it: skim Redis's `ae.c` event loop and NGINX's event module (both open source and readable)

**Protocol work:**
- Implement HTTP/1.1 parsing by hand (RFC 9112 is free); handle pipelining, chunked encoding
- Design a simple binary protocol with framing — length-prefixed messages, versioning, serialization without copies

**Capstone (recommended, plays to your quant goals):** a **market data feed handler + order book**. NASDAQ publishes the ITCH 5.0 spec and free sample data files. Parse the binary feed, maintain a limit order book, publish top-of-book over your own binary protocol. This is *the* portfolio project for HFT networking roles — it's literally the job.

**Milestone:** Feed handler parsing real ITCH sample data end-to-end with a correct order book, benchmarked messages/second.

---

## Month 4 — Performance Engineering

Where top-firm candidates separate from everyone else.

**Core course:**
- **MIT 6.172 Performance Engineering of Software Systems** (OpenCourseWare, all lectures free) — the single best free resource here: caches, vectorization, branch prediction, profiling methodology

**The hardware reality:**
- "What Every Programmer Should Know About Memory" by Ulrich Drepper (free PDF) — at least parts 1–4: cache hierarchy, cache lines, false sharing, NUMA
- Agner Fog's optimization manuals (agner.org, free) — C++ optimization manual first
- Key talks: Chandler Carruth "Efficiency with Algorithms, Performance with Data Structures," Mike Acton "Data-Oriented Design," Carl Cook "When a Microsecond Is an Eternity" (the canonical HFT C++ talk — free on YouTube)

**Measurement (never optimize blind):**
- `perf` (Brendan Gregg's site, brendangregg.com, free — flame graphs, perf one-liners)
- Google Benchmark (open source) for microbenchmarks; quick-bench.com for fast experiments

**Lock-free programming:**
- Implement an SPSC ring buffer with atomics, then a bounded MPMC queue; understand acquire/release ordering, false sharing, cache-line padding
- Fedor Pikus's CppCon lock-free talks (free)

**Milestone:** Profile your feed handler with perf, produce flame graphs, and cut end-to-end latency measurably — document before/after numbers and *why* each change worked. Add an SPSC queue between network and book-building threads.

---

## Month 5 — Low-Latency Specialization + Kernel Bypass

**Kernel bypass (know the landscape, get hands-on where free):**
- DPDK official docs + sample apps (free, runs on commodity NICs and even in a VM for learning)
- AF_XDP — the in-kernel fast path; LWN articles + kernel docs
- Understand conceptually: Solarflare/Onload, RDMA, why firms bypass the kernel at all (syscall + stack overhead numbers — you should be able to quote them)

**Low-latency systems patterns:**
- Busy-polling vs interrupts, CPU pinning and isolation (`isolcpus`, `taskset`), huge pages, avoiding allocation on the hot path (pool allocators, arenas), branchless techniques
- kernel.org docs on real-time and CPU isolation are free and canonical

**Networking beyond TCP:**
- UDP multicast — how market data is actually distributed; implement a multicast publisher/subscriber
- Reliable-over-UDP concepts: sequence numbers, gap detection, retransmission requests (this is how exchange feeds work — your ITCH handler should already do gap detection)

**Milestone:** Your capstone now: multicast market data in (or simulated), kernel-bypass-aware architecture documented, hot path allocation-free, pinned threads, with a latency histogram (p50/p99/p99.9) — not just averages. Write the README like a design doc with measured tradeoffs.

---

## Month 6 — Interview Mode

**C++ language deep-drill (trading firm interviews are brutal on this):**
- Re-derive from memory: memory model orderings, when temporaries are created, virtual dispatch mechanics, template instantiation, exception safety guarantees
- C++ quizzes: cppquiz.org (free) — do 5/day
- Mock question sets: search "HFT C++ interview questions" threads on r/cpp and Blind for real reported questions; practice answering out loud

**DSA sprint:** finish NeetCode 150 in C++; timed sets; emphasize heaps, hash maps, two-pointers, and problems with performance-tradeoff follow-ups ("now do it with O(1) memory").

**Systems/design questions:** "Design a feed handler," "design an order gateway," "how would you measure and reduce tail latency" — you'll answer these from lived experience because you built one. Rehearse the narrative.

**Behavioral + story:** 8–10 STAR stories, most anchored in the capstone: the nastiest bug (TSan will hand you one), a measurement that surprised you, a tradeoff you reversed.

**Targets:** HFT firms interview year-round and value demonstrated low-latency work over credentials more than almost any other employer type — genuinely good news for a self-taught path. Also apply to Arista, Cloudflare, NVIDIA networking, and infra teams at big tech; same skills, slightly different emphasis.

---

## Honest Caveats

- This is a *harder* 6 months than the backend roadmap — C++ depth plus hardware-level thinking is a heavier lift. The capstone-continuity rule matters even more here: one feed handler grown for 4 months beats everything else you could do.
- You won't have production HFT experience, and firms know that. What gets self-taught candidates through the door is measured, documented, honest performance work — real histograms, real perf traces — not claims.
- If something must slip, protect months 2 and 4 (systems + performance). Kernel bypass depth in month 5 can compress to conceptual fluency; cache-line fluency cannot.

## Weekly Rhythm
- 4 days: main track + capstone
- 1 day: DSA in C++ (plus 30 min/day maintenance)
- 1 day: reading/talks + assembly-reading practice on godbolt
- 1 day: rest or catch-up
