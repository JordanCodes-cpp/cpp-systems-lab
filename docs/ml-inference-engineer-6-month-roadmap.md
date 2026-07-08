# ML Performance / GenAI Inference Engineer: 6-Month Roadmap (Free Resources Only)

**Who hires this profile:** NVIDIA, AMD, the inference teams at frontier labs (Anthropic, OpenAI, Google DeepMind), inference providers (Together AI, Fireworks, Baseten, Groq, Cerebras), Modular, and every big-tech ML infra org. It's currently one of the most supply-constrained roles in the industry — far fewer qualified candidates than backend or even quant dev.

**What the role actually is:** making models run fast and cheap. The skill stack is GPU architecture + CUDA/Triton kernels + transformer internals + serving systems (vLLM-class engines). Your C++/graphics background is a genuine head start — this is the role where it converts most directly.

**GPU access (solve this week 1):** Kaggle gives ~30 free GPU hrs/week (T4/P100), Colab free tier has T4s, Lightning AI has a free tier. A T4 is enough for everything in months 1–4. If you have any local NVIDIA card, even better.

**Parallel threads (all 6 months):**
- **DSA maintenance:** 3–4 problems/week (NeetCode, in C++ or Python). Lighter than the other roadmaps — this role's interviews weight systems/GPU knowledge more — but big-tech loops still include coding rounds.
- **Paper habit:** 1 paper/week from the reading list embedded below. All free on arXiv.

---

## Month 1 — Transformers From Scratch + PyTorch Fluency

You cannot optimize what you can't build. This month makes the model itself transparent.

**Core (the canonical free path):**
- Karpathy's **Neural Networks: Zero to Hero** (YouTube, free) — full series through "Let's build GPT" and the tokenizer video. Type every line yourself.
- Build and train **nanoGPT** (github.com/karpathy/nanoGPT) on a small dataset; read the whole codebase — it's ~600 lines
- 3Blue1Brown's neural network + transformer videos for visual intuition (free)

**PyTorch beyond the basics:**
- Official docs: autograd mechanics, `torch.compile` intro, CUDA semantics page (streams, async execution, pinned memory)
- Understand what actually happens on `model(x)`: kernel launches, graph capture, eager vs compiled

**Performance framing (read early, reread often):**
- Horace He, **"Making Deep Learning Go Brrrr From First Principles"** (horace.io, free) — the single most important blog post in this field: compute-bound vs memory-bound vs overhead-bound
- Learn the **roofline model** and arithmetic intensity — this vocabulary appears in every interview

**Milestone:** nanoGPT trained end-to-end, plus a written explanation (for yourself) of every tensor shape through one forward pass, and where the FLOPs and bytes go.

---## Month 2 — CUDA Programming

**Core resources:**
- **GPU MODE** (formerly CUDA MODE) — free YouTube lecture series + Discord community; the best modern free CUDA curriculum, taught by practitioners from the exact teams you want to join. Work through lectures 1–15ish alongside their PMPP-based track.
- NVIDIA's CUDA C++ Programming Guide (free, official) — chapters on the programming model, memory hierarchy, and occupancy
- An Even Easier Introduction to CUDA (NVIDIA dev blog, free) to get moving day one

**GPU architecture you must internalize:**
- SMs, warps, warp divergence; global vs shared memory vs registers; memory coalescing; occupancy; tensor cores (what they are, why matmuls hit different roofs)

**Kernel progression (write each yourself, benchmark each):**
1. Vector add → elementwise ops
2. Parallel reduction (naive → warp shuffle)
3. Softmax and LayerNorm (fused)
4. Tiled matrix multiply with shared memory — then read **Simon Boehm's "How to Optimize a CUDA Matmul Kernel"** (siboehm.com, free), the canonical walkthrough from naive to ~cuBLAS-class SGEMM, and reproduce as many steps as you can

**Profiling from day one:**
- Nsight Compute + Nsight Systems (both free) — learn to read achieved occupancy, memory throughput vs peak, and stall reasons. "What did the profiler say?" is the interview follow-up to everything.

**Milestone:** Your tiled matmul within a respectable fraction of cuBLAS on your hardware, with an Nsight-backed writeup of each optimization step and its measured effect.

---

## Month 3 — LLM Inference Fundamentals + Triton

Now connect kernels to the actual inference problem.

**How LLM inference really works:**
- Prefill vs decode; why decode is memory-bandwidth-bound; KV cache size math (do it by hand for Llama-class models); batching economics; latency vs throughput tradeoffs
- Free deep dives: the vLLM blog's PagedAttention post, Anthropic/PyTorch and NVIDIA technical blogs on inference optimization, kipply's "Transformer Inference Arithmetic" blog post (free — the classic napkin-math treatment)

**Triton (the modern kernel language):**
- Official OpenAI Triton tutorials (free) — vector add, fused softmax, matmul
- Rewrite your month-2 kernels in Triton; compare against your CUDA versions
- Understand where Triton sits: why PyTorch (`torch.compile`) generates it, when you'd drop to CUDA/CUTLASS anyway

**The attention lineage (paper thread this month):**
- FlashAttention 1 → 2 → 3 (arXiv, free). You should be able to explain *why* it's faster (IO-awareness, tiling, recomputation) on a whiteboard — a top-3 interview question for this role.

**Milestone:** A fused attention kernel in Triton (even a simplified FlashAttention-style one) that beats naive PyTorch attention on your GPU, with roofline analysis of where it lands.

---

## Month 4 — Serving Systems + Quantization

The systems layer — where "inference engineer" job descriptions actually live.

**Study the real engines (all open source):**
- **vLLM** — read the PagedAttention paper, then the scheduler and block manager source; understand continuous batching, chunked prefill, prefix caching
- **SGLang** — RadixAttention paper + docs; understand why it wins on shared-prefix workloads
- **llama.cpp / GGML** — the best codebase for a C++ person to read: clean, self-contained, CPU+GPU quantized inference. Study how GGUF quantization formats and the compute graph work.
- Skim TensorRT-LLM docs to know the NVIDIA-stack answer to the same problems

**Quantization:**
- Concepts: INT8/FP8/INT4, weights-only vs weights+activations, calibration
- Papers (free): GPTQ, AWQ, SmoothQuant; HuggingFace quantization docs for the practical layer
- Hands-on: quantize a small model with llama.cpp and with bitsandbytes; measure quality (perplexity) vs speed vs memory yourself

**Decode acceleration:**
- Speculative decoding (paper free on arXiv) + its production variants (Medusa, EAGLE); CUDA graphs for launch-overhead elimination; where `torch.compile` fits

**Milestone:** Serve the same model through vLLM and llama.cpp; benchmark tokens/sec and time-to-first-token across batch sizes and quantization levels; write up *why* the curves look the way they do (this writeup is portfolio material).

---

## Month 5 — Capstone: Build Your Own Inference Engine + Go Distributed

**Capstone (the resume centerpiece):** a **minimal LLM inference engine in C++/CUDA** for a small open model (GPT-2 or a tiny Llama):
- Start by studying Karpathy's **llm.c** (you know it) — it's the ideal skeleton
- Implement: weight loading, KV cache, batched decode, at least one fused kernel, INT8 weight quantization
- Benchmark honestly against llama.cpp and vLLM on the same model/hardware; report tokens/sec and TTFT with methodology. Losing to vLLM is expected — *explaining precisely why* is what demonstrates senior-level understanding.

**Multi-GPU / distributed inference (conceptual fluency + what you can reach):**
- Tensor parallelism vs pipeline parallelism vs expert parallelism for MoE; NCCL and allreduce basics; disaggregated prefill/decode serving (read the DistServe paper, free)
- HuggingFace's **Ultra-Scale Playbook** (free) — training-focused but the parallelism chapters transfer directly
- Stanford **CS336: Language Modeling from Scratch** — lectures free on YouTube; the systems/inference lectures are directly on-target

**Open source (your accountability mechanism):**
- Pick one: vLLM, SGLang, or llama.cpp — all have `good first issue` labels and active communities. Even a small merged PR in one of these is a strong interview signal and forces the build-in-public habit you've been wanting.

**Milestone:** Working engine on GitHub with a design-doc README, benchmark tables, and at least one PR opened against a major inference project.

---

## Month 6 — Interview Mode

**The interview shape for this role:** (1) coding round (standard DSA, sometimes "implement attention/softmax in PyTorch or CUDA"), (2) GPU/performance deep-dive, (3) ML systems design ("design a serving system for X QPS at Y latency"), (4) behavioral.

**GPU/performance drill — be able to answer cold:**
- Why is LLM decode memory-bound? Compute the arithmetic intensity.
- How does FlashAttention work and why is it faster?
- What is PagedAttention solving? What's continuous batching?
- Walk through optimizing a slow kernel: what do you measure first?
- KV cache memory for a given model/context/batch — napkin math, out loud.

**Practice implementations (timed):** attention from scratch in PyTorch, softmax/layernorm kernels, KV-cache decode loop. These are the actual asked questions.

**Systems design reps:** design an inference service — model replicas, batching policy, autoscaling, quantization tier, SLO tradeoffs. Your month-4/5 benchmarks give you real numbers to cite; almost no other candidate has them.

**Targets and sequencing:** inference providers (Together, Fireworks, Baseten) and NVIDIA/AMD often move faster than frontier labs — good first interviews. GPU MODE's Discord has a jobs channel where these exact teams recruit.

---

## Honest Caveats

- Of your three roadmaps, this one has the best ratio of demand to qualified supply, and the most direct reuse of your graphics/C++ background. It's also the one where a public GitHub artifact matters most — the capstone is non-negotiable.
- Hardware limits are real: you can't do multi-GPU hands-on for free. Conceptual fluency + single-GPU mastery is genuinely enough for entry; be upfront about it.
- Protect months 2–3 (CUDA + inference fundamentals) above all. The serving-system layer changes fast; the GPU fundamentals underneath it haven't changed in a decade and won't.

## Weekly Rhythm
- 4 days: main track + capstone
- 1 day: paper + GPU MODE lecture + profiling practice
- 0.5 day: DSA maintenance
- Rest or catch-up — GPU debugging will eat any slack you don't schedule
