# Hi, I'm Berkay

**AI Engineer and Researcher | LLMOps @ Quantios | Founder @ [TensorSphere](https://tensorsphere.com)**

![CUDA](https://img.shields.io/badge/-CUDA-76B900?style=flat&logo=nvidia&logoColor=white)
![Triton](https://img.shields.io/badge/-Triton-000000?style=flat)
![PyTorch](https://img.shields.io/badge/-PyTorch-EE4C2C?style=flat&logo=pytorch&logoColor=white)
![Python](https://img.shields.io/badge/-Python-3776AB?style=flat&logo=python&logoColor=white)
![Kubernetes](https://img.shields.io/badge/-Kubernetes-326CE5?style=flat&logo=kubernetes&logoColor=white)
![Terraform](https://img.shields.io/badge/-Terraform-7B42BC?style=flat&logo=terraform&logoColor=white)
![AWS](https://img.shields.io/badge/-AWS-232F3E?style=flat&logo=amazon-aws&logoColor=white)
![Google Cloud](https://img.shields.io/badge/-Google_Cloud-4285F4?style=flat&logo=googlecloud&logoColor=white)
![Azure](https://img.shields.io/badge/-Azure-0078D4?style=flat&logo=microsoft-azure&logoColor=white)
![Bicep](https://img.shields.io/badge/-Bicep-0078D4?style=flat&logo=microsoft-azure&logoColor=white)
![Go](https://img.shields.io/badge/-Go-00ADD8?style=flat&logo=go&logoColor=white)
![TypeScript](https://img.shields.io/badge/-TypeScript-3178C6?style=flat&logo=typescript&logoColor=white)

I work on AI that people can trust in finance, healthcare and public services. I build GPU kernels, ML infrastructure and AI tooling. My research is on sovereign and explainable AI.

## Open Source

- ⚡ **[tiny-kernels](https://github.com/berkayildi/tiny-kernels)** — GPU kernels for transformer ops in Triton and CUDA: softmax, LayerNorm, tiled matmul with tensor cores, and flash-attention forward. Each kernel is tested against PyTorch, benchmarked and profiled with Nsight Compute on a T4. Triton LayerNorm is up to 1.87x faster than PyTorch, and an MLIR pass fuses matmul and ReLU.
  <br>[![CI](https://github.com/berkayildi/tiny-kernels/actions/workflows/ci.yml/badge.svg)](https://github.com/berkayildi/tiny-kernels/actions/workflows/ci.yml)

- 🔩 **[tiny-eda](https://github.com/berkayildi/tiny-eda)** — Open-source chip design flow on a Slurm test cluster in containers. Bazel rules for Verilator, Yosys and OpenROAD take a RISC-V CPU (PicoRV32) from Verilog to a routed 130 nm layout. Ansible sets up the cluster, and a Python CLI runs regressions and layouts on it. 12,000 random programs pass in 17.7 seconds, and a shared cache cuts a repeat build from 208 to 1.6 seconds.
  <br>[![CI](https://github.com/berkayildi/tiny-eda/actions/workflows/ci.yml/badge.svg)](https://github.com/berkayildi/tiny-eda/actions/workflows/ci.yml)

- 🧠 **[tiny-train](https://github.com/berkayildi/tiny-train)** — GPT-2 style training on 1 and 2 H100 GPUs with DDP, FSDP2, BF16 and FP8 (torchao). Each setup is benchmarked for tokens/s, MFU and memory, and profiled with the PyTorch profiler. DDP scales at 96-97% on 2 GPUs, FSDP2 cuts memory per GPU by 30% on a 1.3B model, and FP8 is up to 1.18x faster than BF16 at 58.8% MFU.

- 🚢 **[tiny-platform](https://github.com/berkayildi/tiny-platform)** — Single-node k3s platform on Google Cloud that runs infer-kit, used for live tests. Terraform, Argo CD GitOps, 2 SLOs with burn rate alerts, runbooks, and an Argo Workflows retrain pipeline with a quality gate. All 7 alerts fired in live drills, and a git revert fixed a bad image in 8 seconds with 0 failed requests.
  <br>[![CI](https://github.com/berkayildi/tiny-platform/actions/workflows/ci.yml/badge.svg)](https://github.com/berkayildi/tiny-platform/actions/workflows/ci.yml)

- ☸️ **[infer-kit](https://github.com/berkayildi/infer-kit)** — Reference platform that serves a PyTorch forged ID detection model on a local Kubernetes cluster. FastAPI and Ray Serve on KubeRay, HPA, Prometheus and Grafana, Terraform, one `make up`. Each PR runs a k6 A/B performance gate on one runner. 21.4 req/s on 3 pods with 0 errors; a C++ custom op is 3.9x faster than torchvision.
  <br>[![Benchmarks](https://img.shields.io/badge/benchmarks-GitHub_Pages-2ea44f)](https://berkayildi.github.io/infer-kit/) [![CI](https://github.com/berkayildi/infer-kit/actions/workflows/ci.yml/badge.svg)](https://github.com/berkayildi/infer-kit/actions/workflows/ci.yml)

- 🧪 **[mcp-llm-eval](https://github.com/berkayildi/mcp-llm-eval)** — LLM evaluation engine powering CI/CD quality gates and benchmark runs. Run datasets against multiple models, score with LLM-as-judge, enforce quality thresholds.
  <br>[![PyPI](https://img.shields.io/pypi/v/mcp-llm-eval)](https://pypi.org/project/mcp-llm-eval/) [![Downloads](https://img.shields.io/pypi/dm/mcp-llm-eval)](https://pypi.org/project/mcp-llm-eval/)

- 📊 **[LLMShot](https://github.com/berkayildi/llmshot)** — Multi-domain LLM benchmark dashboard. Real-time inference, text generation, and retrieval/RAG across 8 generation models, 4 retrievers, ~790 runs.
  <br>[![Live](https://img.shields.io/badge/live-llmshot.vercel.app-7c3aed)](https://llmshot.vercel.app) [![GitHub](https://img.shields.io/github/v/release/berkayildi/llmshot)](https://github.com/berkayildi/llmshot/releases)

- 📈 **[llm-benchmarks](https://github.com/berkayildi/llm-benchmarks)** — Benchmark datasets and results evaluating LLMs across providers on quality, latency, and cost. Static snapshot served via GitHub Pages.

- 🎬 **[mcp-content-pipeline](https://github.com/berkayildi/mcp-content-pipeline)** — YouTube and X feed analysis pipeline with GitHub sync. 3 tools, 122 tests.
  <br>[![PyPI](https://img.shields.io/pypi/v/mcp-content-pipeline)](https://pypi.org/project/mcp-content-pipeline/) [![Downloads](https://img.shields.io/pypi/dm/mcp-content-pipeline)](https://pypi.org/project/mcp-content-pipeline/)

- ☁️ **[rag-on-azure](https://github.com/berkayildi/rag-on-azure)** — Production-shaped RAG application on Microsoft Azure. Bicep IaC + FastAPI + LangGraph over UK regulatory corpus (FCA Handbook + HMRC). Multi-tenant via JWT-driven OData filters, OIDC-federated CI, p95 retrieval 8.3ms, citation faithfulness 0.99.
  <br>[![GitHub](https://img.shields.io/github/v/release/berkayildi/rag-on-azure)](https://github.com/berkayildi/rag-on-azure/releases)

## Industry

- 🏦 **[Quantios](https://www.quantios.com/)** — LLM evaluation framework, WAF security, LangSmith observability (Fintech)
- ☁️ **[MindWalk](https://www.biostrand.be/)** — Lead frontend, Auth@Edge, AI agents (Biotech)
- 📡 **[Turkcell](https://www.turkcell.com.tr/)** — 5M+ user messaging platform (Telecom)
- 🔬 **[Huawei](https://www.huawei.com/)** — AI Database Query Platform, Sparkling Star Award (5G and R&D)
- 🏗️ **[Ronesans](https://ronesans.com/)** — Enterprise project management platform (Construction)

## Publications

- 📄 **[Say it in Plain English: LLM-Enhanced Interpretability of XAI for Dermatological Cancer Classification](https://doi.org/10.1109/IDICAIHEI70421.2026.11820407)**
  _2026 4th DMIHER International Conference on Artificial Intelligence in Healthcare, Education and Industry (IDICAIHEI)_
  Based on my MSc thesis. Authors: Avishek Dangol, Lukasz Iskierka, Berkay Yildirim, Suman Kunwar, Nathan Duran
  → [IEEE Xplore](https://ieeexplore.ieee.org/document/11820407) · [DOI: 10.1109/IDICAIHEI70421.2026.11820407](https://doi.org/10.1109/IDICAIHEI70421.2026.11820407)

- 📄 **[Architecting for Autonomy: A Federated and Explainable AI Blueprint for UK Public Services](https://doi.org/10.1049/icp.2026.1123)**
  _IET Conference Proceedings, Vol. 2025, Issue 50, pp. 13–31_
  Presented at the International Conference on Trustworthy Digital Infrastructure 2025 (Alan Turing Institute / Royal Institution of Great Britain)
  → [IET Digital Library](https://digital-library.theiet.org/doi/10.1049/icp.2026.1123) · [IEEE Xplore](https://ieeexplore.ieee.org/document/11514733) · [DOI: 10.1049/icp.2026.1123](https://doi.org/10.1049/icp.2026.1123)

## Recognition

- 🎙️ **[Alan Turing Institute](https://youtu.be/H0jlpiNTdo8?si=tZRLqk5IW5g-bZos)** — Invited speaker at the International Conference on Trustworthy Digital Infrastructure 2025 (Royal Institution of Great Britain).
- 🏛️ **[IET](https://theiet.org)** — Member (MIET). Selected as a foundational Career Mentor.
- 📜 **UK Government (DSIT)** — Submitted expert feedback on the Code of Practice for Enterprise Connected Device Security.
- 🏅 **AWS Certified Solutions Architect — Associate**

## Research

- **MSc Artificial Intelligence** (UWE Bristol) — Thesis on Medical XAI achieving 92.42% accuracy using ResNet34, Grad-CAM, SHAP, and GPT-4.
- **Multi-Agent Systems** — UK Economic Strategy paper using LangGraph and Llama 3 for zombie company detection.
- **Sovereign AI** — Federated AI blueprint for UK public services, presented at the Alan Turing Institute.

## Connect

[![X](https://img.shields.io/badge/@berkayildi-000000?style=flat&logo=x&logoColor=white)](https://twitter.com/berkayildi)
[![LinkedIn](https://img.shields.io/badge/-LinkedIn-0A66C2?style=flat&logo=linkedin&logoColor=white)](https://linkedin.com/in/berkayildi)
[![Google Scholar](https://img.shields.io/badge/-Google_Scholar-4285F4?style=flat&logo=google-scholar&logoColor=white)](https://scholar.google.com/citations?user=Ez5RfDgAAAAJ)
[![ORCID](https://img.shields.io/badge/-ORCID-A6CE39?style=flat&logo=orcid&logoColor=white)](https://orcid.org/0009-0004-1373-3585)
