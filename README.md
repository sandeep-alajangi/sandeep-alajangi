# Sandeep Alajangi

**Tech Lead · AI Infrastructure & Resource Efficiency · Distributed Systems · Low-Latency C++**

Bay Area, CA · [sandeep-alajangi.github.io](https://sandeep-alajangi.github.io) · [LinkedIn](https://www.linkedin.com/in/sandeep-alajangi-8369282b/) · [Email](mailto:alajangi.sandeep@gmail.com)

---

I build high-throughput ML systems from bare metal to fleet control planes—spanning exabyte-scale training input pipelines, accelerator efficiency diagnostics, and low-latency C++ execution engines. My open-source work applies first-principles hardware physics (roofline bounds, memory hierarchy, paging, and pipelining) to clean-room C++20 inference, disaggregated KV serving, and zero-copy multimodal data infrastructure.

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
  |  - FlashAttention tiling & INT4/INT8 quantized GEMV decode kernels         |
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
| **[`kvmesh`](https://github.com/sandeep-alajangi/kvmesh)** | Disaggregated Serving Fabric | Prefill–Decode router, layer-wise pipelined POSIX SHM/TCP KV transfer with saturation fallback, prefix-cache-aware locality router, 3-tier VRAM/RAM/NVMe KV store with async prefetch, lock-free out-of-process telemetry/lineage sidecar (`1,000×` dedup), Goodput-per-GPU-$ auto-tuner, chaos harness & 256-GPU simulator. | [Disaggregated Serving Fabric](https://sandeep-alajangi.github.io/posts/kvmesh-disaggregated-serving-fabric.html) |
| **[`streamledger`](https://github.com/sandeep-alajangi/streamledger)** | ML Data & Lineage Engine | Zero-copy C++20 + Apache Arrow C Data Interface sharded data engine, `warm_start` async prefetch & deterministic checkpoints, verified SHA-256 DAG operator fusion, `1,000×` iterator-init deduplicated Merkle dataset lineage + 3-phase combiner, automated GPU/MPS input-stall profiler. | [Zero-Copy Data & Lineage](https://sandeep-alajangi.github.io/posts/streamledger-zero-copy-data-lineage.html) |
| **[`sandeep-alajangi.github.io`](https://sandeep-alajangi.github.io/)** | Interactive Monographs | First-principles engineering monographs and browser-native systems instruments covering roofline & KV physics (`ENG-000`), paged attention, disaggregated pipelining, and zero-copy data lineage. | [Monograph Index](https://sandeep-alajangi.github.io/) |

## Production Impact Ledger

### Google · Tech Lead, AI Infrastructure & Resource Efficiency (`Nov 2019 – Present`)

| Domain | Architecture & Measured Impact |
| :--- | :--- |
| **TPU Fleet Efficiency & Diagnostics** | Drove TPU-fleet performance diagnostics and GenAI training resource efficiency—lifting **TPU utilization from 31% → 88%** on flagship video/multimodal training workloads and saving **75+ engineer-years**. |
| **Exabyte-Scale ML Data Lineage** | Architected an out-of-process RPC data-lineage platform handling **150K–600K QPS** deduplicated **1,000×** across **>2.5 EB/day** (**>50% of the ML training fleet**); designed a 3-phase batch combiner cutting end-to-end latency from **~24h → <1h (>95% reduction)**. |
| **TensorFlow `tf.data` Core Maintainer** | Authored OSS TF 2.15 `warm_start` async prefetch (**6.5× faster first batch**, **41% shorter LLM fine-tuning**), Grappler `parallel_map_fusion` (**50 GB host RAM** & **51 engineer-years saved**), and the `/tfdataz` live runtime diagnostics page. |
| **GenAI Eval & C++ Serving** | Scaled multimodal GenAI evaluation capacity (**900+ dedicated TPU inference units**, fault-tolerant checkpointed pipelines) and built a Python-to-C++ serving runtime prototype achieving a **10× speedup** via verified DAG execution and Apache Arrow. |

### Prior Engineering (`2017 – 2019`)

- **AlphaGrep Securities (`2018 – 2019`)** — Built ultra-low-latency C++ crypto feed handlers and local limit order book (LOB) reconstruction, RFC 6455 WebSocket clients, core C++ FIX engine and multi-broker order-routing gateways, and a low-overhead Python↔C++ quantitative strategy connector.
- **Directi (`2017 – 2018`)** — Engineered Redis-backed low-latency ML online scoring APIs powering real-time CTR prediction and RTB bidding pipelines.

## Selected Archive

| Repository | Description |
| :--- | :--- |
| [`attention-is-all-you-need-build-the-transformer-from-scratch`](https://github.com/sandeep-alajangi/attention-is-all-you-need-build-the-transformer-from-scratch) | End-to-end first-principles PyTorch implementation of the original encoder–decoder Transformer (sinusoidal positional encodings, multi-head attention, label smoothing, Noam scheduler, beam search). |
| [`TensorTonic-Solutions`](https://github.com/sandeep-alajangi/TensorTonic-Solutions) | Reference numerical solutions for TensorTonic tensor-operation and ML-systems problem sets. |

---

**Credentials** — B.E. CS, BIT Mesra · ACM ICPC India Finals Rank 22 (Kolkata #16) · Goldman Sachs India Hackathon #1 · Meta Hacker Cup #514
