# Sandeep Alajangi

**Tech Lead · AI Infrastructure & Resource Efficiency · Distributed Systems · Low-Latency C++**

Bay Area, CA · [sandeep-alajangi.github.io](https://sandeep-alajangi.github.io) · [LinkedIn](https://www.linkedin.com/in/sandeep-alajangi-8369282b/) · [Email](mailto:alajangi.sandeep@gmail.com)

---

I build high-throughput ML and execution systems from bare metal to fleet control planes—spanning exabyte-scale training pipelines and accelerator efficiency at Google, low-latency C++ trading infrastructure at AlphaGrep, online ML scoring at Directi, and financial control platforms at Goldman Sachs. My open-source work applies first-principles hardware physics (roofline bounds, memory hierarchy, paging, and pipelining) to clean-room C++20 inference, disaggregated KV serving, and zero-copy multimodal data infrastructure.

## Full-Stack AI Systems Architecture

```text
                        FULL-STACK AI SYSTEMS ARCHITECTURE
                         https://sandeep-alajangi.github.io

  +----------------------------------------------------------------------------+
  |  [1] DATA & LINEAGE PLANE                                  streamledger    |
  |  Zero-Copy C++20 + Apache Arrow C Data Interface                           |
  |  - Sharded multimodal ingestion, warm_start async prefetch & checkpoints   |
  |  - SHA-256 verified DAG operator fusion & GPU/MPS input-stall profiler     |
  |  - 1,000x iterator-init dedup Merkle dataset lineage & 3-phase combiner    |
  +-------------------------------------+--------------------------------------+
                                        | Zero-copy Arrow batches & lineage IDs
                                        v
  +----------------------------------------------------------------------------+
  |  [2] SINGLE-NODE INFERENCE RUNTIME                            infercore    |
  |  From-Scratch C++20 LLM Engine (mmap Safetensors -> Metal / AMX / CUDA)    |
  |  - FlashAttention tiling & INT4/INT8 GEMV decode kernels                   |
  |  - Paged KV allocator (CoW, preemption) & Radix prefix cache               |
  |  - Sarathi chunked prefill SLO scheduler, /inferz roofline & Perfetto      |
  +-------------------------------------+--------------------------------------+
                                        | Layer-wise pipelined KV blocks &
                                        | lock-free telemetry/lineage stream
                                        v
  +----------------------------------------------------------------------------+
  |  [3] DISAGGREGATED SERVING FABRIC                                kvmesh    |
  |  Prefill-Decode Fleet Control & Data Plane                                 |
  |  - Prefix-cache-aware locality router & Goodput-per-GPU-$ auto-tuner       |
  |  - Layer-wise POSIX SHM / TCP KV transfer with saturation fallback         |
  |  - 3-tier VRAM / RAM / NVMe KV store (async prefetch) + out-of-process     |
  |    lineage sidecar (1,000x dedup), chaos harness & 256-GPU simulator       |
  +----------------------------------------------------------------------------+
```

Interactive roofline calculators, memory/paging/pipelining visualizers, and systems essays—starting with **`ENG-000`: Roofline & KV Physics Playbook**—are published at **[sandeep-alajangi.github.io](https://sandeep-alajangi.github.io/)**.

## Flagship Open-Source Systems (Clean-Room C++20)

| System | Layer | Core Architecture & Mechanisms | Monograph |
| :--- | :--- | :--- | :--- |
| **[`infercore`](https://github.com/sandeep-alajangi/infercore)** | LLM Inference Runtime | `mmap` Safetensors loader, Metal MSL / Accelerate AMX / CUDA kernels, FlashAttention tiling, INT4/INT8 GEMV, Paged KV allocator with CoW & preemption, Radix prefix cache, Sarathi chunked prefill SLO scheduler, `/inferz` roofline profiler & Perfetto traces. | [LLM Inference from Scratch](https://sandeep-alajangi.github.io/posts/infercore-llm-inference-from-scratch.html) |
| **[`kvmesh`](https://github.com/sandeep-alajangi/kvmesh)** | Disaggregated Serving Fabric | Prefill–Decode router, layer-wise pipelined POSIX SHM/TCP KV transfer with saturation fallback, prefix-cache-aware locality router, 3-tier VRAM/RAM/NVMe KV store with async prefetch, lock-free out-of-process telemetry/lineage sidecar (`1,000×`+ dedup), Goodput-per-GPU-$ auto-tuner, chaos harness & 256-GPU simulator. | [Disaggregated Serving Fabric](https://sandeep-alajangi.github.io/posts/kvmesh-disaggregated-serving-fabric.html) |
| **[`streamledger`](https://github.com/sandeep-alajangi/streamledger)** | ML Data & Lineage Engine | Zero-copy C++20 + Apache Arrow C Data Interface sharded data engine, `warm_start` async prefetch & deterministic checkpoints, verified SHA-256 DAG operator fusion, `1,000×` iterator-init deduplicated Merkle dataset lineage + 3-phase combiner, automated GPU/MPS input-stall profiler. | [Zero-Copy Data & Lineage](https://sandeep-alajangi.github.io/posts/streamledger-zero-copy-data-lineage.html) |
| **[`sandeep-alajangi.github.io`](https://sandeep-alajangi.github.io/)** | Personal Website & Engineering Portfolio | Personal website and technical portfolio featuring AI Infrastructure monographs, 10 interactive browser-native systems labs (`ENG-000`–`ENG-003`), full career record, and notes beyond code. | [Visit Site](https://sandeep-alajangi.github.io/) |

## Verified Apple M5 Pro Benchmark Snapshot

All measurements logged directly in each repository's `benchmarks/results/summary.json` on **Apple M5 Pro (18-core CPU, 48 GB unified memory, macOS arm64)**; 256-GPU fleet scaling numbers are explicitly marked as roofline-calibrated discrete-event simulation.

| System | Benchmark & Scope | Verified Result (`benchmarks/results/`) |
| :--- | :--- | :--- |
| **`infercore`** | `Qwen2.5-1.5B-Instruct` real weights & PyTorch parity (M5 Pro) | **`5.47 ms`** zero-copy `mmap` load · **`43.7 tok/s`** INT8-g32 / **`40.0 tok/s`** INT4-g32 / **`38.0 tok/s`** FP16 decode (`203.0 tok/s` AMX prefill) · **`1.0000` cosine similarity** vs PyTorch FP32 reference (`max err 2.5e-4`, 5/5 top-5 match). |
| **`infercore`** | Kernels, Paged KV, Radix Cache & Sarathi SLO Sweep (M5 Pro) | **`213.7 GB/s`** NEON FP16 GEMV · **`17.4×`** CPU / **`13.7×`** Metal FlashAttention (`S=512`) · Paged KV cuts waste **`48.0% → 2.7%`** (`0%` external) & **`83.1%`** 8-way CoW savings · Radix **`83.7%`** hit rate (**`6.15×`** prefill speedup, `3.1 µs` op) · Sarathi (`chunk=128`) cuts p99 ITL **`157.8 → 29.4 ms`** (**`5.36×`**), SLO **`45.8% → 70.8%`**. |
| **`kvmesh`** | Transport, Layer-Pipelined KV, Tiered Store & Sidecar (M5 Pro) | **`41.95 GB/s`** POSIX SHM (`16.9 µs` p50) · **`6.69 GB/s`** 4-stream `kqueue` TCP · **`96.1%`** layer-wise KV overlap cuts exposed transfer **`39.7 → 1.55 ms`** (**`25.6×`**) & TTFT **`-37.4%`** · Async NVMe prefetch **`48.6×`** (`180.0 → 3.71 µs`) · Lock-free sidecar **`15.05M events/s`** (`1.80 ns` push/pop, **`2,500×`** event dedup, `0.22%` overhead). |
| **`kvmesh`** | Chaos Harness (M5 Pro) & 256-GPU Fleet Simulator *(simulated)* | Chaos: **`24/24`** worker-kill migrations with **`0` lost responses** (`0.027 ms` avg) & **`4.93×`** straggler p99 reduction (`92.8 → 18.8 ms`) · *256-GPU sim (`96P/160D` prefix-locality vs colocated)*: **`2.21×`** Goodput-per-GPU-$ (`3,221 vs 1,458 req/s`), **`99.97%`** vs `45.3%` SLO, p99 TPOT **`58.7 → 8.65 ms`** (**`6.79×`**). |
| **`streamledger`** | Zero-Copy Arrow, `warm_start` & SHA-256 DAG Fusion (M5 Pro) | **`15.07 GB/s`** C++ `mmap` Arrow (**`2.20×`** vs buffered) · **`29.75 GB/s`** Python Arrow (**`3.94×`**, zero-copy PyTorch pointer verified) · `warm_start` cuts first batch **`14.64 ms → 7.4 µs`** (**`1,967×`**, `128/128` bit-exact crash resume) · 5-op fused DAG **`73.69 GB/s`** (**`3.48×`** C++ / **`1,672×`** Python `map`, **`0 B`** intermediate alloc). |
| **`streamledger`** | Merkle Lineage Combiner & PyTorch MPS Stall Profiler (M5 Pro) | `10M` events → `10K` edges: **`1,000×`** iterator-init UDS dedup & **`25.0×`** 3-phase combiner (`418.0 → 16.7 ms`, Merkle + tamper verified) · PyTorch MPS training **`402.6 steps/s`** (**`3.85×`** vs cold `DataLoader(nw=4)`, `82.7%` MPS util) · **`3/3` (100%)** automated stall attribution (`DEVICE_COMPUTE` / `STORAGE_IO` / `CPU_PREPROC`). |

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

## Selected Archive

| Repository | Description |
| :--- | :--- |
| [`attention-is-all-you-need-build-the-transformer-from-scratch`](https://github.com/sandeep-alajangi/attention-is-all-you-need-build-the-transformer-from-scratch) | End-to-end first-principles PyTorch implementation of the original encoder–decoder Transformer (sinusoidal positional encodings, multi-head attention, label smoothing, Noam scheduler, beam search). |
| [`TensorTonic-Solutions`](https://github.com/sandeep-alajangi/TensorTonic-Solutions) | Reference numerical solutions for TensorTonic tensor-operation and ML-systems problem sets. |
