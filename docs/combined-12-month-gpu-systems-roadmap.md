# The Combined 12-Month Roadmap: C++ Systems → GPU Inference Engineer (Free Resources Only)

**The thesis:** these two paths aren't parallel tracks you have to split time between — they *converge*. Modern large-scale inference IS a networking problem: multi-node serving runs on RDMA/InfiniBand, disaggregated prefill/decode means moving KV caches across the network at microsecond budgets, and NCCL is fundamentally networking code. NVIDIA bought Mellanox because GPUs without fast networks don't scale. The engineer who understands both the wire and the SM is the rarest and most valuable profile in AI infrastructure.

So this is not a 50/50 compromise. It's an **inference-primary roadmap with the C++/networking depth built in as the foundation** — sequenced so every phase feeds the next, with ONE capstone that grows all year.

**What gets cut vs. the dedicated networking roadmap:** the HFT-specific layer — ITCH feed handlers, market data multicast, DPDK-depth kernel bypass. That's the honest tradeoff (see the decision note at the end).

**Weekly constants, all 12 months:**
- DSA: 3–5 problems/week, NeetCode 150 then rotation, in C++
- 1–2 CppCon or GPU MODE talks/week
- From month 4: 1 paper/week

---

# PHASE 1 (Months 1–3): The Systems Spine

*Everything here is load-bearing for both fields. No throwaway work.*

## Month 1 — Modern C++ Mastery
- learncpp.com (fast where you're strong; slow at move semantics, RAII, templates, lambdas)
- C++ Core Guidelines: resource management, classes, performance sections
- CppCon "Back to Basics" series; Klaus Iglberger on move semantics; Jason Turner's C++ Weekly
- Tooling: CMake, gdb, ASan/UBSan/TSan on everything, Compiler Explorer habit (read your assembly weekly)

**Milestone:** `unique_ptr`, `vector`, small `string` from scratch, sanitizer-clean, with correct move semantics. (Direct interview questions at trading firms AND NVIDIA.)

## Month 2 — Linux + Networking Internals
- Beej's Guide to Network Programming, front to back, exercises in C++
- HPBN (hpbn.co): TCP chapters — handshake, congestion control, Nagle
- man7.org: epoll(7), socket(7), tcp(7); level vs edge triggering
- Wireshark on your own traffic — narrate what happens on the wire, out loud
- Concurrency: std::thread → atomics → Herb Sutter's "atomic<> Weapons" (watch twice)
- jvns.ca + LWN for Linux internals: syscalls and their cost, virtual memory, page cache

**Milestone:** Multi-threaded epoll TCP server, TSan-clean, graceful shutdown.

## Month 3 — Performance Engineering
- **MIT 6.172** (OCW, free): caches, vectorization, branch prediction, profiling methodology
- Drepper's "What Every Programmer Should Know About Memory," parts 1–4
- Agner Fog's C++ optimization manual (agner.org)
- Talks: Chandler Carruth "Efficiency with Algorithms," Mike Acton "Data-Oriented Design," Carl Cook "When a Microsecond Is an Eternity"
- perf + flame graphs (brendangregg.com); Google Benchmark for microbenchmarks
- Lock-free: implement an SPSC ring buffer, then bounded MPMC; acquire/release ordering, false sharing, cache-line padding

**Milestone (capstone seed):** Evolve your month-2 server into a high-performance **binary-protocol RPC server** — io_uring or epoll, length-prefixed framing, zero-allocation hot path, SPSC queues between I/O and worker threads, latency histogram (p50/p99/p99.9). Study "Lord of the io_uring" (unixism.net/loti). **This server becomes the serving front-end of your inference engine in Phase 3.**

---

# PHASE 2 (Months 4–6): GPU + Model Foundations

## Month 4 — Transformers From Scratch
- Karpathy's Zero to Hero, complete, typed by hand; then nanoGPT trained end-to-end and fully read
- 3Blue1Brown transformer videos for intuition
- Horace He's "Making Deep Learning Go Brrrr" — the roofline/arithmetic-intensity worldview (your month-3 cache thinking transfers directly here; same discipline, different hardware)
- PyTorch: autograd mechanics, CUDA semantics docs, torch.compile intro
- Set up free GPU access: Kaggle (~30 hrs/wk), Colab, Lightning AI free tier

**Milestone:** nanoGPT trained; every shape and FLOP in one forward pass accounted for on paper.

## Month 5 — CUDA
- **GPU MODE** lecture series (YouTube + Discord) — your main curriculum and, later, your hiring network
- CUDA C++ Programming Guide: programming model, memory hierarchy, occupancy
- Kernel ladder: vector add → reduction (warp shuffle) → fused softmax/LayerNorm → **tiled matmul**, then reproduce Simon Boehm's SGEMM optimization walkthrough (siboehm.com) step by step
- Nsight Compute/Systems from day one: achieved occupancy, memory throughput vs peak, stall reasons

**Milestone:** Matmul at a respectable fraction of cuBLAS with an Nsight-documented optimization narrative.

## Month 6 — Inference Fundamentals + Triton
- Prefill vs decode; why decode is bandwidth-bound; KV cache math by hand; kipply's "Transformer Inference Arithmetic"
- FlashAttention 1→2→3 papers — whiteboard-explainable: IO-awareness, tiling, recomputation
- Triton official tutorials; rewrite your month-5 kernels in Triton, benchmark against your CUDA versions
- vLLM's PagedAttention blog post + paper

**Milestone:** Fused attention kernel in Triton beating naive PyTorch attention, with roofline placement.

---

# PHASE 3 (Months 7–9): Serving Systems + The Capstone

## Month 7 — The Serving Layer
- **vLLM**: scheduler + block manager source; continuous batching, chunked prefill, prefix caching
- **SGLang**: RadixAttention paper
- **llama.cpp/GGML**: read deeply — as a C++ systems person this codebase is your natural habitat; GGUF quantization formats, compute graph
- Quantization: GPTQ, AWQ, SmoothQuant papers; hands-on quantize + measure perplexity vs speed vs memory yourself
- Speculative decoding paper + Medusa/EAGLE; CUDA graphs

**Milestone:** Same model served via vLLM and llama.cpp; benchmark tokens/sec + TTFT across batch sizes and quant levels; written analysis of the curves.

## Months 8–9 — Capstone: Your Inference Engine, Served Over Your Network Stack
This is where the whole year fuses into one artifact:

**A minimal LLM inference engine in C++/CUDA** (GPT-2 or tiny Llama; llm.c as the skeleton):
- Weight loading, KV cache, batched decode loop, at least one fused kernel of your own, INT8 weight quantization
- **Front it with your Phase-1 RPC server**: your own binary protocol, io_uring/epoll I/O, request batching queue feeding the GPU — a genuinely end-to-end system where you wrote the wire format, the event loop, the scheduler, AND the kernels
- Continuous-batching-style scheduler (simplified vLLM semantics)
- Benchmark honestly vs llama.cpp and vLLM; losing is expected — the *explanation* of why is the senior-level artifact
- README as a design doc: architecture, tradeoffs, latency histograms end-to-end (network in → first token out)

Almost no candidate at any level has built this whole stack alone. This is the resume.

---

# PHASE 4 (Months 10–12): The Convergence + Market Entry

## Month 10 — Distributed Inference: Where Networking and ML Merge
- Tensor vs pipeline vs expert parallelism; NCCL fundamentals (allreduce, ring vs tree) — read the NCCL docs as *networking* code, because it is
- **RDMA/InfiniBand and GPUDirect** — conceptual depth via NVIDIA docs and free technical blogs; why kernel bypass exists here too (your month-3 instincts apply verbatim)
- Disaggregated prefill/decode: DistServe paper; KV-cache transfer over the network — the literal intersection of your two interests
- HuggingFace Ultra-Scale Playbook (parallelism chapters); Stanford CS336 systems lectures (YouTube)

## Month 11 — Open Source + Polish
- One target: vLLM, SGLang, or llama.cpp; land at least one merged PR (good-first-issue → real issue). This is your accountability structure and your recruiting channel — these projects' contributors get hired directly.
- Capstone final polish: load-test numbers, ablation table (each optimization's measured contribution), architecture diagram

## Month 12 — Interview Mode
- **C++ drill:** memory model orderings, vtables/object layout, move semantics edge cases; cppquiz.org 5/day
- **GPU/perf drill:** decode-is-memory-bound derivation, FlashAttention on a whiteboard, KV-cache napkin math, "profile a slow kernel" methodology
- **Systems design:** design an inference service (batching policy, quant tiers, SLOs) AND classic low-latency questions — you can answer both, which is the whole point
- DSA timed sprint: close out NeetCode 150 + redo failures
- 8–10 STAR stories, mostly from the capstone
- Targets, in order of funnel-friendliness: inference providers (Together, Fireworks, Baseten) → NVIDIA/AMD → frontier lab inference teams → quant firms' GPU/ML infra groups (the side door to finance)

---

# The Decision Note: Combined vs. Two Deep Dives

**Recommendation: this combined path — but understand what it is and isn't.**

**Why combined wins for you:**
1. **The overlap is real, not forced.** Months 1–3 are byte-identical to the networking roadmap's foundation. Phase 4 month 10 *is* networking — at the exact frontier (RDMA for KV transfer) where the industry is hiring hardest. You lose far less networking depth than a naive "split the difference" would.
2. **Twelve months, one capstone.** Both 6-month plans were tight; this gives the depth you're worried about without splitting focus. The capstone rule holds: the RPC server and the inference engine are the *same project* at different stages, not two projects.
3. **Employability compounds instead of averaging.** You're not "half a networking engineer and half an inference engineer" — you're a full GPU systems engineer, which is a real and scarce job title. The combined profile is worth more than either half, not less.
4. **Every door stays open**, including quant — through the ML-infra side entrance, which is wider than the classic HFT C++ front door for self-taught candidates.

**When you'd choose a dedicated 1-year dive instead:**
- **Networking/HFT year:** only if low-latency trading is the *specific* dream and you accept the narrower, more pedigree-filtered funnel. A dedicated year would add DPDK hands-on depth, feed handlers, multicast, and exchange-protocol work — genuinely valuable *only* to that niche. It's the higher-variance bet.
- **Pure inference year:** the marginal gains over this combined plan are small — you'd trade the networking depth (which the market rewards) for more framework-layer time (which churns). I wouldn't.

**The one warning:** the combined path's risk isn't shallowness — the sequencing above protects depth — it's *duration*. Twelve months is long enough for the abandonment pattern to get multiple chances. The mitigations are structural and already embedded: one continuously-grown capstone, public benchmarks from month 7, OSS deadlines in month 11, and the GPU MODE community watching from month 5. Use them.
