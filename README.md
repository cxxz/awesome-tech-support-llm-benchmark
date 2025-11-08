# Tech-Support LLM Benchmarks (post-2023)

A curated list of **benchmarks & datasets** released **after 2023** for evaluating LLMs on **technical support, IT operations, customer service, and network troubleshooting**. Each entry points to runnable code and/or downloadable data.

> 🎯 Scope: Realistic support workflows — not generic NLP — including KB-grounded troubleshooting, contact-center operations, IT/SRE agent tasks, and network operations.

## 🔖 Shortlist

### Core technical-support

- **TechSupportEval (IJCNN 2025)**  
  Automated evaluation for technical-support QA with two checks: **ClozeFact** (fact integrity) and **StepRestore** (step order/completeness). Includes a TechQA-based benchmark subset and expert labels.  
  Repo/Paper: [GitHub](https://github.com/NetManAIOps/TechSupportEval) • [Paper/Slides](https://netman.aiops.org/wp-content/uploads/2025/05/TechSupportEval.pdf)

- **TelBench (EMNLP Industry 2024)**  
  Domain-specific **telecom customer-service** benchmark covering telco support knowledge, tool selection, and dialog management.  
  Paper: [ACL Anthology](https://aclanthology.org/2024.emnlp-industry.45/)

- **CXMArena (2025)**  
  Contact-center dataset/benchmark across **KB refinement**, **intent discovery/prediction**, **agent QA adherence**, **article search**, and **multi-turn RAG with tool use**.  
  Links: [arXiv](https://arxiv.org/abs/2505.09436) • [Eval framework](https://github.com/kapilsprinklr/cxmarena)

- **SelfScore (2024)**  
  Multi-domain eval with explicit **help-desk & professional consultation** tasks; supports structured self-judging.  
  Paper: [arXiv](https://arxiv.org/abs/2410.16285)

### IT Ops / AIOps agent benchmarks

- **AIOpsLab (Microsoft, 2024–25)**  
  Open-source framework **and live benchmark suite** for cloud operations agents — deploys microservice apps, injects faults, generates workloads, streams telemetry, and provides **agent–cloud interfaces** for interactive evaluation.  
  Links: [GitHub](https://github.com/microsoft/AIOpsLab) • [MSR blog](https://www.microsoft.com/en-us/research/blog/aiopslab-building-ai-agents-for-autonomous-clouds/) • [Paper](https://arxiv.org/abs/2501.06706)

- **ITBench (2025)**  
  **Agent** benchmark for real-world IT automation spanning **SRE, CISO, FinOps**; task kits & metrics for success/failure and safety.  
  Links: [GitHub](https://github.com/itbench-hub/ITBench) • [Overview](https://research.ibm.com/blog/it-agent-benchmark)

- **OpsEval (2023 → FSE 2025 update)**  
  Comprehensive **IT-Ops QA** suite (EN/ZH) with **7,334 MCQ + 1,736 QA**, partial public release + ongoing leaderboard.  
  Links: [arXiv](https://arxiv.org/abs/2310.07637) • [FSE’25 paper](https://netman.aiops.org/wp-content/uploads/2025/04/OpsEval_FSE_0421.pdf) • [Datasets (public subset)](https://github.com/NetManAIOps/OpsEval-Datasets)

- **OpenCompass – OpsQA (2025)**  
  Ops-style QA task integrated into the **OpenCompass** evaluation harness (plug-and-play if you run sweeps with OpenCompass).  
  Links: [OpsQA config](https://github.com/NetManAIOps/OpenCompass-OpsQA) • [OpenCompass](https://github.com/open-compass/opencompass)

### Networking / troubleshooting

- **LLM4NetLab (SIGCOMM NGNO 2025)**  
  Reproducible playground to **benchmark agent workflows for network troubleshooting** (fault injection, tools, automated scoring).  
  Links: [GitHub](https://github.com/zhihao1998/LLM4NetLab) • [Workshop](https://dl.acm.org/doi/10.1145/3748496.3748990)

- **NETLLMBENCH (2024)**  
  Framework to evaluate LLMs on **network configuration and management** with automatic verification and error-feedback loops.  
  Links: [GitHub](https://github.com/tum-lkn/netllmbench) • [Paper (PDF)](https://mediatum.ub.tum.de/doc/1759791/kcf28g7qtggkzwspep8jmpn6z.netllmbench.pdf)

## Related (pre-2024 or adjacent)
Older AIOps/incident datasets exist (e.g., log/anomaly corpora), but we keep this repo centered on **post-2023** LLM-oriented support benchmarks.
