# Hi, I'm Rebin Silva Valan Arasu <img src="wave.gif" width="30px" height="30px" />

**PhD Researcher @ UC Riverside** — large-scale graph algorithms and parallel systems,
with CUDA performance optimization and ML compiler work in industry.

[![Email](https://img.shields.io/badge/Email-rebinsilva%40gmail.com-blue?style=flat-square&logo=gmail)](mailto:rebinsilva@gmail.com)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-Connect-0A66C2?style=flat-square&logo=linkedin)](https://linkedin.com/in/rebinsilva)
[![Location](https://img.shields.io/badge/Riverside%2C%20CA-USA-lightgrey?style=flat-square&logo=googlemaps)](https://en.wikipedia.org/wiki/Riverside,_California)

---

## Research

- **ΔSearch — Solving Subgraph Extraction Problems.** Anytime exact and approximate solver
  for NP subgraph problems. Matches or surpasses state-of-the-art heuristics on **MPS,
  UFLP and PCVC** at similar runtime; reaches **~89% of SOTA solution quality** on the
  remaining problems with no problem-specific tuning; search-space pruning for exact
  solvers gives **~2.6x median speedup** (on MPS). *Under submission.*
- **ΔPath — A General Framework for Solving Path Planning Problems.** General framework for
  discrete, graph-based path planning, inspired by Delta Debugging from program testing:
  the user supplies a set to reduce, an evaluation function and a constraint/resolve
  function, and the search strategy is reused unchanged. Instantiated on **MCR**, **TOP**
  and **MAPF**. *Submitted to ICRA 2027.* [Repo →](https://github.com/rebinsilva/DeltaPath)
- **K-core decomposition using GPU.** First GPU algorithm for batch-dynamic k-core
  maintenance, with the same correctness guarantees as CPU algorithms — updates core
  numbers incrementally instead of re-running static decomposition on graph changes.
  Applied to k-core edge minimization for large-scale graph mining, giving **~1.5x
  speedup** over prior work. *B.Tech + M.Tech thesis, IIT Madras, 2022 — advised by Prof.
  Rupesh Nasre.* [Repo →](https://github.com/rebinsilva/K-core)
- **Low-precision LLM inference (MX / Microscaling).** Quantized **Llama-3.2-1B** linear
  layers and KV cache to **MXFP4 / MXFP6**, and added **E5M3 shared-scale support to the MX
  CUDA kernels**, raising 4-bit accuracy from **26.4% to 33.2%** (FP32 baseline 57.27%;
  `lm_eval` on `lambada_openai`).

---

## Selected Code

| Repo | Lang | What it backs |
|---|---|---|
| [DeltaPath](https://github.com/rebinsilva/DeltaPath) | Python | the ΔPath paper above |
| [K-core](https://github.com/rebinsilva/K-core) | CUDA | GPU batch-dynamic K-core maintenance, IITM research — **1.5x** over prior work |
| [Dithering](https://github.com/rebinsilva/Dithering) | CUDA | hybrid CPU-GPU Floyd–Steinberg error-diffusion dithering, IITM GPU Programming |
| [MultiGPUMatMul](https://github.com/hoyathali/MultiGPUMatMul) | CUDA + MPI | UCR CS277 multi-GPU matrix multiplication — led the MPI communication layer and designed the block-distribution strategy across GPUs |
| [MAF_DS](https://github.com/rebinsilva/MAF_DS) | C++ | heuristic solver for the Maximum Agreement Forest problem |
| [MySQL-connector-assignment](https://github.com/rebinsilva/MySQL-connector-assignment) | C++ | the SQL / MySQL skill; IITM CS3700, grade A |

---

## Experience & Education

- **General Motors – Cruise**, Machine Learning Engineer Intern, AI Compilers — Jun 2026 –
  Sep 2026, Sunnyvale, CA. PyTorch compilation pipeline work: **1.5x** pipeline speedup,
  **3.51x** FxGraph/ONNX export tracing via submodule-level caching, plus stable graph
  partitioning.
- **KLA Corporation**, HPC Engineer — Jun 2022 – Sep 2023
- **Adobe**, Research Intern — May 2021 – Jul 2021
- **Maximl**, SDE Intern — May 2019 – Jul 2019
- **PhD, Computer Science**, UC Riverside — Sep 2023 – Jun 2028 (expected), GPA 4.0/4.0,
  advised by Prof. Rajiv Gupta
- **B.Tech + M.Tech**, IIT Madras — GPA 8.86/10, advised by Prof. Rupesh Nasre
- Teaching Assistant: UCR **CS201 Compiler Construction**; IITM **CS6700 Reinforcement Learning**

---

## Honors

- **Dean's Distinguished Fellowship Award**, University of California Riverside, 2022
- **KVPY Scholar** — All India Rank **417 of 10,000**, Department of Science and
  Technology, Government of India, 2016
- **JEE Advanced** — All India Rank **857 of 220,000**; **JEE Main** — **1,286 of
  1,200,000**, 2017
- **[Submissions Chair, ACM PPoPP 2027](https://ppopp27.sigplan.org/committee/PPoPP-2027-organizing-committee)**

---

## Tech Stack

<!-- stack:begin -->
**Languages** · C · C++ · Python · Java · SQL · Bash · Lua · OCaml · LaTeX
**GPU & parallel** · CUDA · Thrust/CUB · OpenMP · MPI · OpenCL · SYCL
**ML & compilers** · PyTorch · ONNX · TensorFlow · LLVM · AutoTVM
**Systems & tooling** · Linux (Arch) · Git · Docker · Make · gdb · Nsight Compute/Systems · GTIRB · Neovim · Coq · F*
<!-- stack:end -->

---

## Personal Stuffs

- 🌱 I love gardening and have multiple indoor plants
- ♟️ I spend my idle time playing chess
- 🏯 Learning Japanese and Spanish on Duolingo — 693 days streak (as of 2026-09-23)
- 🫙 Fermenting Miso, Gochujang, soy sauce etc (6 month+ ferments)
- 🎮 Hobby repos: [mpcvim](https://github.com/rebinsilva/mpcvim) (an mpc interface as a Vim
  plugin) · [VimFStar](https://github.com/rebinsilva/VimFStar) (a Vim mode for F*, a fork)
  · [neovim_init](https://github.com/rebinsilva/neovim_init) /
  [vimrc](https://github.com/rebinsilva/vimrc) (configs) ·
  [CS50itgd](https://github.com/rebinsilva/CS50itgd) (CS50 Game Development, Lua) ·
  [alien_invasion](https://github.com/rebinsilva/alien_invasion) (a Python game)
- 💬 If you have any questions on my hobbies, just ask me.
