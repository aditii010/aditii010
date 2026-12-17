<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/hero-dark.svg">
  <img alt="Aditi Sikarwar, GPU and LLM systems engineer. I write the kernels, memory allocators and schedulers that make language models cheaper to run." src="assets/hero-light.svg" width="100%">
</picture>

<p>
<a href="https://medium.com/@aditi.sikarwar25">Medium</a>&nbsp;&nbsp;&nbsp;&nbsp;
<a href="https://www.linkedin.com/in/aditi-sikarwar/">LinkedIn</a>&nbsp;&nbsp;&nbsp;&nbsp;
<a href="https://www.kaggle.com/aditisikarwar">Kaggle</a>&nbsp;&nbsp;&nbsp;&nbsp;
<a href="mailto:aditi.sikarwar25@gmail.com">aditi.sikarwar25@gmail.com</a>
</p>

I work at the bottom of the AI stack: CUDA and Triton kernels, KV-cache memory, and the serving and training
systems built on top of them. Every result below links to code you can rerun, and the experiments that did not go
my way are reported next to the ones that did.

## Selected work

<a href="https://github.com/aditii010/Custom_int8_kernel-benchmark-fp16-cuBLAS-int8-tensor-core-path"><picture><source media="(prefers-color-scheme: dark)" srcset="assets/card-int8-dark.svg"><img alt="INT8 GEMM from scratch: four hand-written CUDA kernels on a Llama-3-8B layer; v4 runs at 1.49 times FP16 cuBLAS speed at batch 8" src="assets/card-int8-light.svg" width="100%"></picture></a>

<a href="https://github.com/aditii010/WAPT-Workload-Adaptive-Page-Tiering-for-LLM-KV-Cache"><picture><source media="(prefers-color-scheme: dark)" srcset="assets/card-wapt-dark.svg"><img alt="WAPT++ KV-cache tiering: peak fragmentation 5.6 vs 11.5 percent on short requests and 2.4 vs 5.5 on mixed traffic, against vLLM 16-token pages" src="assets/card-wapt-light.svg" width="100%"></picture></a>

<a href="https://github.com/aditii010/cuda-md-performance-and-precision"><picture><source media="(prefers-color-scheme: dark)" srcset="assets/card-md-dark.svg"><img alt="Molecular dynamics in CUDA: force step 1514 ms naive, 886 ms tiled, 0.18 ms with cell lists at 65,536 particles" src="assets/card-md-light.svg" width="100%"></picture></a>

<a href="https://github.com/aditii010/orbit-rl-orchestration"><picture><source media="(prefers-color-scheme: dark)" srcset="assets/card-orbit-dark.svg"><img alt="ORBIT: Double DQN mean return 0.189 vs 0.173 for the best hand-written rule, 9.3 percent higher" src="assets/card-orbit-light.svg" width="100%"></picture></a>

<a href="https://github.com/aditii010/GPU-Accelerated-Swarm-Intelligence"><picture><source media="(prefers-color-scheme: dark)" srcset="assets/card-swarm-dark.svg"><img alt="GPU swarm simulator at 1,000 drones: NumPy 33.59 ms, CuPy 4.43 ms, Numba JIT 3.84 ms per tick" src="assets/card-swarm-light.svg" width="100%"></picture></a>

<a href="https://medium.com/@aditi.sikarwar25"><picture><source media="(prefers-color-scheme: dark)" srcset="assets/card-writing-dark.svg"><img alt="Writing: six GPU deep-dives on Medium, August to November 2026" src="assets/card-writing-light.svg" width="100%"></picture></a>

## Research

**WAPT++**, workload-adaptive KV-cache page tiering for LLM serving, with a closed-form bound on internal
fragmentation. First author. [Code](https://github.com/aditii010/WAPT-Workload-Adaptive-Page-Tiering-for-LLM-KV-Cache)

**Multi-agent reinforcement learning for building demand response**, on what learned controllers actually buy
and how evaluation protocols can mislead. First author, manuscript.

**smarthomeXAI**, an LLM-driven smart-home framework with an intent firewall and habit-aware reasoning. Companion
code for the paper. [Code](https://github.com/aditii010/smarthomeXAI)

## More projects

- [LoRA-PEFT-on-distilgpt2](https://github.com/aditii010/LoRA-PEFT-on-distilgpt2): LoRA fine-tune of distilgpt2 that rewrites blunt support replies politely, training 0.18% of the weights
- [Fine-tuning-distilbert-with-LoRA-PEFT-](https://github.com/aditii010/Fine-tuning-distilbert-with-LoRA-PEFT-): LoRA on DistilBERT that ranks security alerts by severity, with a 0.7 MB adapter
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
