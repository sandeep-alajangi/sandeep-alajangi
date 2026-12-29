# Sandeep Alajangi

**Tech Lead · AI Infrastructure & Resource Efficiency · Distributed Systems · Low-Latency C++**

Bay Area, CA · [sandeep-alajangi.github.io](https://sandeep-alajangi.github.io) · [LinkedIn](https://www.linkedin.com/in/sandeep-alajangi-8369282b/)

---

I build high-throughput ML and execution systems from bare metal to fleet control planes—spanning exabyte-scale training pipelines and accelerator efficiency at Google, low-latency C++ trading infrastructure at AlphaGrep, online ML scoring at Directi, and financial control platforms at Goldman Sachs. My open-source work applies first-principles hardware physics (roofline bounds, memory hierarchy, paging, collectives, and pipelining) to clean-room C++20 distributed training, LLM inference, disaggregated KV serving, and zero-copy multimodal data infrastructure.

## Full-Stack AI Systems Architecture

```text
                        FULL-STACK AI SYSTEMS ARCHITECTURE
                         https://sandeep-alajangi.github.io

  +----------------------------------------------------------------------------+
  |  [1] DATA & LINEAGE PLANE                                  streamledger    |
  |  Zero-Copy C++20 + Apache Arrow C Data Interface                           |
  |  - Sharded multimodal & Parquet ingestion, warm_start + Linux io_uring     |
  |  - SHA-256 verified DAG operator fusion & GPU/MPS input-stall profiler     |
  |  - 1,000x dedup Merkle lineage, 3-phase combiner & DuckDB SQL provenance   |
  +-------------------------------------+--------------------------------------+
                                        | Zero-copy Arrow batches & lineage IDs
                                        v
  +----------------------------------------------------------------------------+
  |  [2] DISTRIBUTED TRAINING ENGINE                               meshgrad    |
  |  Clean-Room C++20 miniCCL Collectives, 3D Parallelism & Async Checkpoints  |
  |  - Ring-AllReduce, Rabenseifner RHD, Binomial Tree & MoE All-to-All        |
  |  - Raw ZeRO-FSDP overlap, Megatron TP+SP & 1F1B pipeline scheduling        |
  |  - Double-buffered async checkpointer (CRC32/SHA-256 SDC) & ETTR tracking  |
  +-------------------------------------+--------------------------------------+
                                        | Verified weights & sharded checkpoints
                                        v
  +----------------------------------------------------------------------------+
  |  [3] SINGLE-NODE INFERENCE RUNTIME                            infercore    |
  |  From-Scratch C++20 LLM Engine (mmap Safetensors -> Metal / AMX / CUDA)    |
  |  - FlashAttention tiling, batched prefill GEMM & fused QKV / Gate+Up       |
  |  - Live Paged KV continuous serving (CoW, preemption) & Radix prefix cache |
  |  - Exact speculative decoding, Sarathi SLO scheduler & /inferz roofline    |
  +-------------------------------------+--------------------------------------+
                                        | Layer-wise pipelined KV blocks &
                                        | lock-free telemetry/lineage stream
                                        v
  +----------------------------------------------------------------------------+
  |  [4] DISAGGREGATED SERVING FABRIC                                kvmesh    |
  |  Prefill-Decode Fleet Control & Data Plane                                 |
  |  - Prefix-cache-aware locality router & Goodput-per-GPU-$ auto-tuner       |
  |  - Layer-wise POSIX SHM / TCP / RDMA-UCX KV transfer + FP16/BF16/FP8 quant |
  |  - 3-tier VRAM / RAM / NVMe KV store + 2,500x dedup sidecar, chaos & sim   |
  +----------------------------------------------------------------------------+
```

Interactive roofline calculators, memory/paging/pipelining/collective visualizers, and 5 systems monographs (**`ENG-000`–`ENG-004`**, **12 browser-native interactive labs**) are published at **[sandeep-alajangi.github.io](https://sandeep-alajangi.github.io/)**.

## Flagship Open-Source Systems (Clean-Room C++20)

| System | Layer | Core Architecture & Mechanisms | Monograph |
| :--- | :--- | :--- | :--- |
| **[`infercore`](https://github.com/sandeep-alajangi/infercore)** | LLM Inference Runtime | `mmap` Safetensors loader, Metal MSL / Accelerate AMX / AVX2 / CUDA kernels, FlashAttention tiling, batched prefill GEMM, fused QKV + Gate/Up projections, INT4/INT8 GEMV, live continuous serving over `PagedKVCache` (CoW & preemption) + Radix prefix cache, exact speculative decoding, Sarathi chunked prefill SLO scheduler, `/inferz` roofline profiler & Perfetto traces. | [ENG-001: LLM Inference from Scratch](https://sandeep-alajangi.github.io/posts/infercore-llm-inference-from-scratch.html) |
| **[`kvmesh`](https://github.com/sandeep-alajangi/kvmesh)** | Disaggregated Serving Fabric | Prefill–Decode router, layer-wise pipelined POSIX SHM / TCP / RDMA-UCX (`libucp`/`libibverbs` + Verbs loopback) KV transfer with FP16/BF16/FP8 E4M3 wire quantization & saturation fallback, bounded-load prefix locality router, 3-tier VRAM/RAM/NVMe KV store with async prefetch, lock-free out-of-process telemetry/lineage sidecar (`2,500×` dedup), Goodput-per-GPU-$ auto-tuner, chaos harness & 256-GPU simulator. | [ENG-002: Disaggregated Serving Fabric](https://sandeep-alajangi.github.io/posts/kvmesh-disaggregated-serving-fabric.html) |
| **[`streamledger`](https://github.com/sandeep-alajangi/streamledger)** | ML Data & Lineage Engine | Zero-copy C++20 + Apache Arrow C Data Interface sharded & Parquet column-chunk engine, `warm_start` async prefetch + native Linux `io_uring` `O_DIRECT` I/O, deterministic checkpoints, verified SHA-256 DAG operator fusion, `1,000×` iterator-init deduplicated Merkle lineage + 3-phase combiner + DuckDB SQL provenance, and automated GPU/MPS input-stall profiler. | [ENG-003: Zero-Copy Data & Lineage](https://sandeep-alajangi.github.io/posts/streamledger-zero-copy-data-lineage.html) |
| **[`meshgrad`](https://github.com/sandeep-alajangi/meshgrad)** | Distributed Training & Collectives | Clean-room C++20 `miniCCL` collectives (Ring-AllReduce, Rabenseifner Halving–Doubling, Binomial Tree, MoE All-to-All / Zipfian All-to-All-v over POSIX SHM & TCP), raw 3D parallelism (ZeRO-FSDP overlap, Megatron TP+SP, 1F1B pipeline schedule), double-buffered async checkpointer with IEEE CRC32 / SHA-256 SDC verification, ETTR tracker & portable NCCL/CUDA cloud harness. | [ENG-004: Distributed Training & Collectives](https://sandeep-alajangi.github.io/posts/meshgrad-distributed-training-collectives.html) |
| **[`sandeep-alajangi.github.io`](https://sandeep-alajangi.github.io/)** | Personal Website & Engineering Portfolio | Personal website and technical portfolio featuring 5 AI Infrastructure monographs, **12 interactive browser-native systems labs (`ENG-000`–`ENG-004`)**, live benchmark telemetry, full career record, and notes beyond code. | [Visit Site](https://sandeep-alajangi.github.io/) |

## Verified Benchmark Snapshot

Every number below is logged verbatim in each repository's `benchmarks/results/*.json` with explicit hardware provenance:

- **`Apple M5 Pro`**: 18-core CPU · 20-core Metal 4 GPU · 48 GiB unified memory (`273 GB/s` peak) · macOS arm64 (`summary.json`, `qwen7b_summary.json`, `e2e_infercore_disagg.json`, `scale_stress_100m.json`).
- **`Linux x86_64 (Xeon)`**: 4-core Intel Xeon @ 2.30 GHz (AVX2/FMA/F16C) · 15.6 GiB RAM · Linux 6.18 (CPU-only VM; no NVIDIA GPU / no Apple Metal — `meshgrad/benchmarks/results/summary.json` and `*/benchmarks/results/extensions_x86_64.json`).
- Discrete-event and analytical cluster models (256-GPU fleet simulator, Sarathi step sweep, Young–Daly ETTR cluster model) are explicitly tagged *(simulated)* / *(analytical)*.

| System | Hardware Profile | Benchmark & Scope | Verified Result (`benchmarks/results/`) |
| :--- | :--- | :--- | :--- |
| **`infercore`** | **Apple M5 Pro** | `Qwen2.5-1.5B` & `Qwen2.5-7B` Single-CmdBuf Metal + PyTorch Parity | **1.5B (`8.90 ms` mmap):** **`139.0 tok/s`** INT4-g32 (`7.20 ms` TPOT, `9.85×` vs sync) · **`93.9 tok/s`** INT8-g32 · **`55.4 tok/s`** FP16 · PyTorch cos **`1.0000`** F16 / `0.9999` I8. **7B (4-shard `8.69 ms` mmap):** **`49.0 tok/s`** INT4-g32 (`20.4 ms` TPOT, `216.6 GB/s`) · **`30.8 tok/s`** INT8 (`244.9 GB/s`) · **`18.5 tok/s`** FP16 @ **`262.3 GB/s`** (**`96.1%`** of `273 GB/s` roofline). |
| **`infercore`** | **Apple M5 Pro** *(+ Sarathi sim)* | FlashAttention, Paged KV, Radix Cache & Sarathi SLO Sweep | **`13.9×`** tiled Metal FlashAttention (`S=512`) · Paged KV cuts waste **`47.96% → 2.67%`** (`0%` external) & **`83.1%`** 8-way CoW savings · Radix **`83.7%`** hit rate (**`6.15×`** prefill speedup, `2.48 µs/op`) · *Sarathi sim (`chunk=128`)*: p99 ITL **`157.8 → 29.4 ms`** (**`5.36×`**), SLO **`45.8% → 70.8%`**. |
| **`infercore`** | **Linux x86_64 (Xeon)** | Roadmap Extensions: Batched Prefill, Live Paged Serving, Fused Ops & Speculative Decode | Batched Prefill GEMM: **`2.95×`** FP16 kernel (`131.05 GFLOP/s`), **`7.80×`** E2E 64-tok prefill (`1,319.7 tok/s`) · Live Paged Continuous Serving + Radix (16 reqs): **`4.09×`** (`376.4 vs 92.1 out-tok/s`, `75.3%` hit rate) · Fused QKV+Gate/Up: **`1.48×`** FP16 / **`1.40×`** INT4 (`0.00` err) · Exact Speculative Decoding (`K=4`): **`1.97×`** (`164.9 vs 83.7 tok/s`, `100%` greedy parity; Leviathan rejection `max_bin_err=0.0069`). |
| **`kvmesh`** | **Apple M5 Pro** *(+ 256-GPU sim)* | 2-Proc E2E `Qwen2.5-1.5B` Disagg, SHM/NVMe/Sidecar, Chaos & Fleet Sim | **2-Proc E2E Qwen-1.5B P→D:** **`4.32×`** vs colocated FP16 (`1.35×` vs colocated AMX), `16/16` bit-exact tokens (`0.0000` logit diff), **`90.7%`** 28-layer overlap (`0.15 ms` exposed) · **`41.95 GB/s`** POSIX SHM (`16.9 µs` p50), **`96.1%`** 28L overlap (`-37.4%` TTFT) · NVMe prefetch **`48.6×`** (`180.0 → 3.71 µs`) · Sidecar **`15.05M ev/s`** (**`2,500×`** dedup, `0.22%` OH) · Chaos `24/24` migrations (`0` lost) · *256-GPU sim (`96P/160D`)*: **`2.21×`** Goodput-per-GPU-$, **`99.97%`** vs `45.3%` SLO. |
| **`kvmesh`** | **Linux x86_64 (Xeon)** | Roadmap Extensions: RDMA/UCX Transport & FP16/BF16/FP8 Wire KV Quantization | `UcxRdmaTransport` (`libucp`/`libibverbs` + Verbs loopback MR `732.5 ns/op`): **`92.10%`** 28L overlap (**`-58.71%`** TTFT) · Wire KV Quantization cuts bytes **`2.00×`** (FP16/BF16, cos `1.0000`) & **`3.88×`** (FP8 E4M3, cos `0.99973`; 128K `Llama-3-8B` KV `32.0 → 8.25 GiB`) · E2E TCP+CRC32 **`3.86×`** faster with FP8 (`194.4 → 50.3 ms`, `32.0 → 8.25 MiB`) · 1 GB/s RDMA **`2.39×`** (BF16). |
| **`streamledger`** | **Apple M5 Pro** | 8.0 GiB Out-of-Core Arrow, 100M Combiner, DAG Fusion & MPS Stall Profiler | **8.0 GiB Out-of-Core Arrow:** **`86.62 GiB/s`** (16T `mmap`), **`39.94 GiB/s`** fused pipeline (`+79.1 MiB` phys RAM), `54.8 GiB/s` cold NVMe nocache (8T) · **100M Lineage 3-Ph Combiner:** **`545.3M ev/s`** (`183.4 ms` vs `5,144 ms` naive = **`28.0×`**, 2,500-shard Merkle verified in `4.3 ms`) · 5-op fused DAG **`73.69 GB/s`** (**`3.48×`** C++ / **`1,672×`** Python, `0 B` intermediate RAM) · `warm_start` **`1,967×`** first batch (`14.64 ms → 7.4 µs`) · PyTorch MPS **`402.6 steps/s`** (**`3.85×`** vs cold `nw=4`, `82.7%` util, `3/3` stall attribution). |
| **`streamledger`** | **Linux x86_64 (Xeon)** | Roadmap Extensions: Zero-Copy Parquet, Linux `io_uring` `O_DIRECT` & DuckDB Lineage SQL | Parquet Arrow C ABI adapter: **`10.55×`** vs naive copy (verified `PyArrow == C++ == NumPy == Torch` `data_ptr`) · Native Linux 6.18 `io_uring` `O_DIRECT` (QD=32): **`5.65×`** 4 KiB random IOPS (`7,737 vs 1,370 IOPS`) & **`4.55×`** 64 KiB (`308.7 vs 67.8 MB/s`) with **`32.0×`** syscall reduction · DuckDB Merkle Lineage SQL (100 runs / 6,400 proofs): provenance **`15.1 ms`**, blast-radius live UDF **`13.3 ms`**, `100/100` verified + single-bit CRC32 tamper detection. |
| **`meshgrad`** | **Linux x86_64 (Xeon)** *(+ Analytical ETTR)* | `miniCCL` Collectives, Real 3D Parallelism & Double-Buffered Async Checkpointing | **Collectives (`N=4`/`N=8`):** Ring-AllReduce peak **`3.05 GB/s`** (1 MiB, **`1.97×`** vs Tree at 16 MiB); Rabenseifner RHD peak **`3.52 GB/s`** & **`2.29×`** lower 4 KiB latency vs Ring (`43.4 vs 99.6 µs`, `N=8`); SHM vs TCP **`10.3×`** (64 KiB); MoE All-to-All **`5.00 GB/s`** (`3.58 GB/s` Zipfian) · **3D Parallelism:** 4-proc 1F1B cuts Stage-0 activations **`1×–8×`** vs GPipe (`0.00` loss diff); 4-proc FSDP **`4.00×`** sharding & **`2.28×`** prefetch overlap; 2-proc TP+SP **`2.0×`** RMSNorm memory cut · **Async Checkpoint (`fsync=true`):** foreground stall **`84.4×–160.2×`** lower (**`15.49 ms`** vs `1,544.7 ms` at 64 MiB, **`99.7×`**), empirical ETTR **`20.20% → 88.79%`** (*analytical 4,096-GPU Young–Daly model*: `70.13% → 86.03%`). |

## Career Track Record & Production Impact

### Google · Tech Lead, AI Infrastructure & Resource Efficiency (`Nov 2019 – Present`)

| Domain | Architecture & Measured Impact |
| :--- | :--- |
| **TPU Fleet Efficiency & Diagnostics** | Drove TPU-fleet performance diagnostics and GenAI training resource efficiency—lifting **TPU utilization from 31% → 88%** on flagship video/multimodal training workloads and saving **75+ engineer-years**. |
| **Exabyte-Scale ML Data Lineage** | Architected an out-of-process RPC data-lineage platform handling **150K–600K QPS** deduplicated **1,000×** across **>2.5 EB/day** (**>50% of the ML training fleet**); designed a 3-phase batch combiner cutting end-to-end latency from **~24h → <1h (>95% reduction)**. |
| **TensorFlow `tf.data` Core Maintainer** | Authored OSS TF 2.15 `warm_start` async prefetch (**6.5× faster first batch**, **41% shorter LLM fine-tuning**), Grappler `parallel_map_fusion` (**50 GB host RAM** & **51 engineer-years saved**), and the `/tfdataz` live runtime diagnostics page. |
| **GenAI Eval & C++ Serving** | Scaled multimodal GenAI evaluation capacity (**900+ dedicated TPU inference units**, fault-tolerant checkpointed pipelines) and built a Python-to-C++ serving runtime prototype achieving a **10× speedup** via verified DAG execution and Apache Arrow. |

### AlphaGrep Securities · Low-Latency Quantitative Trading Infrastructure (`May 2018 – Nov 2019`)

- Engineered ultra-low-latency C++ cryptocurrency exchange feed handlers, deterministic local limit order book (LOB) reconstruction, and custom RFC 6455 WebSocket clients.
- Co-led core C++ FIX protocol engine features and multi-broker order-routing gateways with deterministic sub-microsecond hot paths.
- Built and optimized a low-overhead Python↔C++ strategy connector bridging quantitative research models to bare-metal C++ execution engines.

### Directi · Online Machine Learning & Real-Time Bidding Systems (`May 2017 – May 2018`)

- Designed and operated production Redis-backed, low-latency ML online scoring APIs powering real-time CTR prediction and RTB floor-price estimation at tight serving latency budgets.
- Built offline ML evaluation and backtesting pipelines to validate feature transformations, calibration, and revenue/CTR lift prior to production rollout.

### Goldman Sachs · Software Engineering Intern, Control Platforms (`May 2016 – Jul 2016`)

- Built automated fee-adjustment reconciliation and regulatory reporting workflows for Control Platforms, improving audit accuracy and eliminating manual reconciliation bottlenecks.

## Education & Competitive Programming

**Birla Institute of Technology (BIT), Mesra** — B.E., Computer Science & Engineering

| Competition / Recognition | Standing |
| :--- | :--- |
| **ACM ICPC India Finals** | National Rank **22** (Kolkata Onsite Rank **16**) |
| **Goldman Sachs All-India Hackathon** | All-India Rank **1** (2016) · All-India Rank **4** (2015) |
| **Snapdeal Hackathon** | All-India Rank **7** |
| **Morgan Stanley World Codeathon** | World Rank **96** |
| **HackerRank World Cup** | World Rank **180** |
| **Meta (Facebook) Hacker Cup** | World Rank **514** |

## Upstream Open-Source Contributions & Technical Monographs

### Upstream TensorFlow `tf.data` (`tensorflow/tensorflow`)

| Contribution | Engineering Scope & Production Impact |
| :--- | :--- |
| **TF 2.15 `warm_start` Async Prefetch** | Shipped asynchronous iterator warm-start overlapping cold storage reads and preprocessing behind model compilation and checkpoint restore — delivering **6.5× faster time-to-first-batch** and **41% shorter LLM fine-tuning**. |
| **Grappler `parallel_map_fusion`** | Authored algebraic DAG rewrite pass fusing adjacent parallel `tf.data` map stages to eliminate redundant intermediate thread pools and host buffers — saving **50 GB host RAM per job** and **51 engineer-years**. |
| **`/tfdataz` Live Runtime Diagnostics** | Built live production observability exposing active `tf.data` iterator graphs, buffer occupancy, and host input-pipeline bottlenecks directly from running training workers. |

### AI Infrastructure Monographs & Interactive Labs (`ENG-000`–`ENG-004`)

| ID | Monograph | Interactive Browser-Native Labs (12 Total) |
| :--- | :--- | :--- |
| **`ENG-000`** | [The AI Systems Roofline Playbook: FLOPs, Bandwidth, KV Math & Goodput](https://sandeep-alajangi.github.io/posts/ai-systems-roofline-playbook.html) | Log-log Roofline Explorer (`M5 Pro` / `H100` / `B200`) + live 200ms in-browser STREAM/SGEMM silicon probe (**1 lab + probe**). |
| **`ENG-001`** | [Building `infercore`: A C++20 LLM Inference Engine from First Principles](https://sandeep-alajangi.github.io/posts/infercore-llm-inference-from-scratch.html) | Paged KV Allocator, Radix Prefix Stepper, and Sarathi Chunked Prefill Gantt & ITL SLO Monitor (**3 labs**). |
| **`ENG-002`** | [Building `kvmesh`: Disaggregated Prefill–Decode Serving & Tiered KV Fabric](https://sandeep-alajangi.github.io/posts/kvmesh-disaggregated-serving-fabric.html) | P→D Layer Pipeline, Locality Router Heatmap, and 3-Tier `L*` Prefetch-vs-Recompute Crossover Plot (**3 labs**). |
| **`ENG-003`** | [Building `streamledger`: Zero-Copy Arrow Data Engines, Fusion & Merkle Lineage](https://sandeep-alajangi.github.io/posts/streamledger-zero-copy-data-lineage.html) | Arrow C ABI vs. Pickle, Verified DAG Fusion RAM, and 1,000× Dedup & Merkle Tamper Lab (**3 labs**). |
| **`ENG-004`** | [Building `meshgrad`: Distributed Training Collectives, 3D Parallelism & Async Checkpointing](https://sandeep-alajangi.github.io/posts/meshgrad-distributed-training-collectives.html) | α–β Collective Crossover Analyzer and 1F1B Pipeline Bubble & FSDP Overlap Timeline (**2 labs**). |
