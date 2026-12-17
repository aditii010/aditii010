<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/hero-dark.svg">
  <img alt="Aditi Sikarwar, GPU and LLM systems engineer. I write the kernels, memory allocators and schedulers that make language models cheaper to run." src="assets/hero-light.svg" width="100%">
</picture>

<p>
<a href="https://medium.com/@aditi.sikarwar25">Medium</a>&nbsp;&nbsp;&nbsp;&nbsp;
<a href="https://www.linkedin.com/in/aditi-sikarwar/">LinkedIn</a>&nbsp;&nbsp;&nbsp;&nbsp;
<a href="https://www.kaggle.com/aditisikarwar">Kaggle</a>&nbsp;&nbsp;&nbsp;&nbsp;
<a href="https://leetcode.com/aditii_01">LeetCode</a>&nbsp;&nbsp;&nbsp;&nbsp;
<a href="mailto:aditi.sikarwar25@gmail.com">aditi.sikarwar25@gmail.com</a>
</p>

I work at the bottom of the AI stack: CUDA and Triton kernels, KV-cache memory, and the serving and training
systems built on top of them. Every result below links to code you can rerun, and the experiments that did not go
my way are reported next to the ones that did.

## Selected work

<p>
<a href="https://github.com/aditii010/Custom_int8_kernel-benchmark-fp16-cuBLAS-int8-tensor-core-path"><picture><source media="(prefers-color-scheme: dark)" srcset="assets/card-int8-dark.svg"><img alt="INT8 GEMM from scratch: 1.49x faster than FP16 cuBLAS at batch 8 on a Llama-3-8B layer" src="assets/card-int8-light.svg" width="49%"></picture></a>
<a href="https://github.com/aditii010/WAPT-Workload-Adaptive-Page-Tiering-for-LLM-KV-Cache"><picture><source media="(prefers-color-scheme: dark)" srcset="assets/card-wapt-dark.svg"><img alt="WAPT++ KV-cache tiering: 56 percent lower peak fragmentation than 16-token pages on mixed traffic" src="assets/card-wapt-light.svg" width="49%"></picture></a>
</p>
<p>
<a href="https://github.com/aditii010/cuda-md-performance-and-precision"><picture><source media="(prefers-color-scheme: dark)" srcset="assets/card-md-dark.svg"><img alt="Molecular dynamics in CUDA: force step from 1514 ms down to 0.18 ms, validated against OpenMM" src="assets/card-md-light.svg" width="49%"></picture></a>
<a href="https://github.com/aditii010/orbit-rl-orchestration"><picture><source media="(prefers-color-scheme: dark)" srcset="assets/card-orbit-dark.svg"><img alt="ORBIT: Double DQN orchestrator for multi-agent LLMs, 9.3 percent higher return than the best hand-written rule" src="assets/card-orbit-light.svg" width="49%"></picture></a>
</p>
<p>
<a href="https://github.com/aditii010/GPU-Accelerated-Swarm-Intelligence"><picture><source media="(prefers-color-scheme: dark)" srcset="assets/card-swarm-dark.svg"><img alt="GPU swarm simulator: Numba 8.7x faster than NumPy at 1,000 drones" src="assets/card-swarm-light.svg" width="49%"></picture></a>
<a href="https://medium.com/@aditi.sikarwar25"><picture><source media="(prefers-color-scheme: dark)" srcset="assets/card-writing-dark.svg"><img alt="Writing: long-form GPU deep-dives on Medium" src="assets/card-writing-light.svg" width="49%"></picture></a>
</p>

## Experience

**Visteon**, EdgeAI and research intern, CognitoAI team, Bengaluru. Jul to Sep 2026, returning Jan 2027.<br>
Inference optimization across DGX, Jetson Orin and Jetson AGX Thor with TensorRT quantization and distillation,
CARLA-based data generation for autonomous driving, and LLM evaluation pipelines.

**AIForJob**, an NVIDIA-funded platform, software developer and AI intern. Apr to Jun 2026.<br>
Sole builder of a real-time, multi-round AI interview platform (NestJS, WebSockets, MongoDB). Fine-tuned an
interviewer and an evaluator model from Llama 3.1 8B with QLoRA on 8× A100 80GB, and served the LoRA adapters
through FastAPI.

**Cywarden Global Services**, AI/ML intern, Mohali. Feb to Mar 2026.<br>
Layout-aware PDF and DOCX ingestion that cut LLM calls by 70%, and a deterministic MITRE ATT&CK gap analysis with
a full audit trail.

## Research

**WAPT++**, workload-adaptive KV-cache page tiering for LLM serving, with a closed-form bound on internal
fragmentation. First author. [Code](https://github.com/aditii010/WAPT-Workload-Adaptive-Page-Tiering-for-LLM-KV-Cache)

**Multi-agent reinforcement learning for building demand response**, on what learned controllers actually buy
and how evaluation protocols can mislead. First author, manuscript.

**smarthomeXAI**, an LLM-driven smart-home framework with an intent firewall and habit-aware reasoning. Companion
code for the paper. [Code](https://github.com/aditii010/smarthomeXAI)

## More projects

- [moe_from_scratch](https://github.com/aditii010/moe_from_scratch): Mixtral-style top-2 mixture-of-experts GPT with Switch load balancing, ST-MoE router z-loss, grouped dispatch and a Triton grouped-GEMM kernel
- [multi_agent_debate](https://github.com/aditii010/multi_agent_debate): four LLM agents argue a decision out in a LangGraph state machine before a judge rules
- [TensorTonic-Solutions](https://github.com/aditii010/TensorTonic-Solutions): Verified from-scratch solutions, including 1D and 2D convolution kernels in CUDA
- [PodTutor](https://github.com/aditii010/PodTutor): Turns a PDF textbook into a two-voice tutoring podcast with RAG question answering, on local models
- [NeuroStream](https://github.com/aditii010/NeuroStream--Real-Time-EEG-Signal-Attention-Visualizer-with-Flash-Attention): Patch transformer for streaming multichannel signals with fused SDPA attention on a T4
- [EDR alert triage](https://github.com/aditii010/ai-in-cybersecurity-edr-log-segregation): Separates true from false positives in SentinelOne EDR alerts with a leakage-aware ML pipeline
- [AdobeHackathon](https://github.com/aditii010/AdobeHackathon): Heading and outline extraction from PDFs, packaged in Docker

## Toolbox

**GPU:** CUDA C++, Triton, tensor cores (WMMA, dp4a), CuPy, Numba, INT8, INT4 and FP8 quantization<br>
**LLM systems:** PyTorch, TensorRT, KV-cache paging, QLoRA and LoRA, RAG, multi-agent orchestration<br>
**Engineering:** Python, C++, FastAPI, NestJS, Docker, Streamlit, pytest<br>
**Hardware I have run on:** Tesla T4, A100 80GB, DGX, Jetson Orin, Jetson AGX Thor

B.E. Electronics and Computer Engineering, Thapar Institute of Engineering and Technology, 2027.
