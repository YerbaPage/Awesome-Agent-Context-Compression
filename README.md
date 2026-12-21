# Awesome Agent Context Compression

<div align="center">

[![Paper](https://img.shields.io/badge/Paper-EMNLP%202026-blue.svg)](https://www.preprints.org/manuscript/202605.2065)
[![Stars](https://img.shields.io/github/stars/YerbaPage/Awesome-Agent-Context-Compression?style=social)](https://github.com/YerbaPage/Awesome-Agent-Context-Compression)
[![Awesome](https://awesome.re/badge.svg)](https://awesome.re)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)
[![PRs Welcome](https://img.shields.io/badge/PRs-welcome-brightgreen.svg?style=flat-square)](http://makeapullrequest.com)

</div>

> A comprehensive survey and curated list of resources on **Context Compression in Long-Horizon LLM-based Agents** — covering observation compression, trajectory compression, plan & reasoning compression, memory state compression, and representation-level compression for coding agents, web/GUI agents, research agents, and multi-agent systems.

<!-- ## 📧 Contact

For questions, suggestions, or collaboration opportunities, please feel free to reach out:

**Your Name**
📧 Email: [your-email@example.com](mailto:your-email@example.com)

You can also open an issue in this repository for general discussions and suggestions. -->

---

## 📰 News

- **[2026.12.21]** Added 25 papers on recoverable context, cache-aware compaction, visual memory, and evidence retention from the December 7–21 arXiv search.
- **[2026.12]** Added 20 representative papers first submitted in November–December 2026 on agent context compaction, recoverable memory, multimodal/latent compression, and evaluation (literature search through December 7).
- **[2026.11]** Added 38 papers first released in September–October 2026 across compression methods, evaluation, and failure analysis (literature search through October 28).
- **[2026.08]** 🎉 Our survey is accepted to **EMNLP 2026 (Main Conference)**!
- **[2026.05]** Our survey [*Context Compression for LLM Agents: A Survey of Methods, Failure Modes, and Evaluation*](https://aclanthology.org/2026.emnlp-main.2396/) is released!
- **[2026.04]** Repository initialized with comprehensive paper list from our survey

---

## 🎯 Introduction

<p align="center">
  <img src="figures/intro.png" alt="Introduction" width="70%" />
</p>

With the rapid evolution of LLM agents, long context has become a central challenge across open-ended domains such as automated software engineering, visual GUI navigation, and deep research. As agents continuously interact with dynamic environments, their operational history forms an **unbounded agentic trajectory**. This trajectory, typified by the interleaved and heterogeneous ReAct paradigm of Actions, Thoughts, and Observations (A-T-O), can quickly exhaust the LLM context window and trigger severe **context explosion**. Such explosion leads to cascading failures in which information density drops, critical constraints fade, and long-horizon planning deteriorates.

- **Dynamic growth**: Context expands with every observation, action, and tool output
- **Heterogeneous composition**: A-T-O trajectories mix code, HTML, plans, and dialogue history
- **Multi-step dependency**: Information irrelevant now may matter later
- **Error propagation**: Compression mistakes compound over long horizons

This repository organizes the literature along three axes: **what** is selected for compression, **how** it is transformed, and **who** decides when compression occurs. These axes map onto the pipeline: targets define the input to **Select** (`S`), mechanisms implement **Compress** (`Φ`) and **Store** (`M`), and control policies govern when these stages, and when necessary **Recover** (`R`), are invoked.

| Axis | Dimension | Range |
|------|-----------|-------|
| **What** | Compression targets | Observation → Trajectory → Plan and reasoning → Memory state → Representation-level |
| **How** | Compression mechanisms | Masking and truncation → Summarization and abstraction → Pruning and reduction → Externalization and retrieval → Representation compression |
| **Who/When** | Control policies and intervention timing | System-controlled → External controller → Agent-controlled → Learned |

<p align="center">
  <img src="figures/taxonomy0824.png" alt="Agent context compression taxonomy" width="92%" />
</p>

---

## 📚 Table of Contents

- [Awesome Context Compression for LLM Agents](#awesome-context-compression-for-llm-agents)
  - [📰 News](#-news)
  - [🎯 Introduction](#-introduction)
  - [📚 Table of Contents](#-table-of-contents)
  - [🔗 Related Surveys](#-related-surveys)
  - [🏗️ Background \& Foundations](#️-background--foundations)
  - [🎯 Compression Targets(What)](#-compression-targetswhat)
    - [Observation Compression](#observation-compression)
    - [Trajectory Compression](#trajectory-compression)
    - [Plan and Reasoning Compression](#plan-and-reasoning-compression)
    - [Memory State Compression](#memory-state-compression)
    - [Representation-Level Compression](#representation-level-compression)
  - [🔧 Compression Mechanisms(How)](#-compression-mechanismshow)
    - [Masking and Truncation](#masking-and-truncation)
    - [Summarization and Abstraction](#summarization-and-abstraction)
    - [Pruning and Reduction](#pruning-and-reduction)
    - [Externalization and Retrieval](#externalization-and-retrieval)
    - [Representation Compression](#representation-compression)
  - [🧭 Control Policies and Intervention Timing(Who/When)](#-control-policies-and-intervention-timingwhowhen)
    - [System-Controlled Policies](#system-controlled-policies)
    - [External Controller Policies](#external-controller-policies)
    - [Agent-Controlled Policies](#agent-controlled-policies)
    - [Learned Policies](#learned-policies)
  - [⚠️ Failure Modes](#️-failure-modes)
  - [🌍 Domain-Specific Analysis](#-domain-specific-analysis)
    - [Coding Agents](#coding-agents)
    - [Web \& GUI Agents](#web--gui-agents)
    - [Research \& Deep-Search Agents](#research--deep-search-agents)
    - [Multi-Agent Systems](#multi-agent-systems)
  - [📊 Evaluation \& Benchmarks](#-evaluation--benchmarks)
  - [🔮 Future Directions](#-future-directions)
  - [🤝 Contributing](#-contributing)
    - [Paper Formatting Guidelines](#paper-formatting-guidelines)
    - [Badge Colors](#badge-colors)
  - [📄 License](#-license)
  - [📑 Citation](#-citation)
  - [⭐ Star History](#-star-history)

---

## 🔗 Related Surveys

<b>Agent Surveys</b>

<ul>
<li><i><b>The Rise and Potential of Large Language Model Based Agents: A Survey</b></i>, Xi et al., <a href="https://arxiv.org/abs/2309.07864" target="_blank"><img src="https://img.shields.io/badge/arXiv-2023.09-red" alt="arXiv Badge"></a></li>
<li><i><b>A Survey on Large Language Model Based Autonomous Agents</b></i>, Wang et al., <a href="https://doi.org/10.1007/s11704-024-40231-1" target="_blank"><img src="https://img.shields.io/badge/FCS-2024.03-blue" alt="FCS Badge"></a></li>
<li><i><b>A Survey of Context Engineering for Large Language Models</b></i>, Mei et al., <a href="https://arxiv.org/abs/2507.13334" target="_blank"><img src="https://img.shields.io/badge/arXiv-2025.07-red" alt="arXiv Badge"></a></li>
</ul>

<b>Prompt & Context Compression</b>

<ul>
<li><i><b>LLMLingua: Compressing Prompts for Accelerated Inference of Large Language Models</b></i>, Jiang et al., <a href="https://aclanthology.org/2023.emnlp-main.825/" target="_blank"><img src="https://img.shields.io/badge/EMNLP-2023.12-blue" alt="EMNLP Badge"></a>
    <a href="https://github.com/microsoft/LLMLingua" target="_blank"><img src="https://img.shields.io/github/stars/microsoft/LLMLingua.svg?style=social" alt="GitHub stars"></a></li>
<li><i><b>LongLLMLingua: Accelerating and Enhancing LLMs in Long Context Scenarios via Prompt Compression</b></i>, Jiang et al., <a href="https://arxiv.org/abs/2310.06839" target="_blank"><img src="https://img.shields.io/badge/ACL-2024-blue" alt="ACL Badge"></a>
    <a href="https://github.com/microsoft/LLMLingua" target="_blank"><img src="https://img.shields.io/github/stars/microsoft/LLMLingua.svg?style=social" alt="GitHub stars"></a></li>
<li><i><b>Compressing Context to Enhance Inference Efficiency of Large Language Models</b></i>, Li et al., <a href="https://aclanthology.org/2023.emnlp-main.391/" target="_blank"><img src="https://img.shields.io/badge/EMNLP-2023.12-blue" alt="EMNLP Badge"></a></li>
</ul>

<b>Tool Learning & Agent Evaluation</b>

<ul>
<li><i><b>Tool Learning with Foundation Models</b></i>, Qin et al., <a href="https://doi.org/10.1145/3704435" target="_blank"><img src="https://img.shields.io/badge/ACM_Computing_Surveys-2024-blue" alt="ACM Badge"></a></li>
<li><i><b>AgentBench: Evaluating LLMs as Agents</b></i>, Liu et al., <a href="https://arxiv.org/abs/2308.03688" target="_blank"><img src="https://img.shields.io/badge/ICLR-2024-blue" alt="ICLR Badge"></a></li>
<li><i><b>WebArena: A Realistic Web Environment for Building Autonomous Agents</b></i>, Zhou et al., <a href="https://arxiv.org/abs/2307.13854" target="_blank"><img src="https://img.shields.io/badge/ICLR-2024-blue" alt="ICLR Badge"></a></li>
</ul>

<b>Long Context</b>

<ul>
<li><i><b>Lost in the Middle: How Language Models Use Long Contexts</b></i>, Liu et al., <a href="https://aclanthology.org/2024.tacl-1.9/" target="_blank"><img src="https://img.shields.io/badge/TACL-2023-blue" alt="TACL Badge"></a></li>
<li><i><b>Longformer: The Long-Document Transformer</b></i>, Beltagy et al., <a href="https://arxiv.org/abs/2004.05150" target="_blank"><img src="https://img.shields.io/badge/arXiv-2020.04-red" alt="arXiv Badge"></a></li>
<li><i><b>LLM Maybe LongLM: SelfExtend LLM Context Window Without Tuning</b></i>, Jin et al., <a href="https://arxiv.org/abs/2401.01325" target="_blank"><img src="https://img.shields.io/badge/ICML-2024-blue" alt="ICML Badge"></a>
    <a href="https://github.com/datamllab/LongLM" target="_blank"><img src="https://img.shields.io/github/stars/datamllab/LongLM.svg?style=social" alt="GitHub stars"></a></li>
</ul>

---

## 🏗️ Background & Foundations

Agent context differs fundamentally from static prompts. The unified pipeline formulation is **S → C → M → R** (Sense → Compress → Memorize → Respond). Key challenges include:

- **Dynamic growth**: Context expands with every observation, action, and tool output
- **Heterogeneous composition**: A-T-O trajectories mix code, HTML, plans, and dialogue history
- **Multi-step dependency**: Information irrelevant now may matter later
- **Error propagation**: Compression mistakes compound over long horizons

<ul>
<li><i><b>ReAct: Synergizing Reasoning and Acting in Language Models</b></i>, Yao et al., <a href="https://arxiv.org/abs/2210.03629" target="_blank"><img src="https://img.shields.io/badge/ICLR-2023-blue" alt="ICLR Badge"></a>
    <a href="https://github.com/ysymyth/ReAct" target="_blank"><img src="https://img.shields.io/github/stars/ysymyth/ReAct.svg?style=social" alt="GitHub stars"></a></li>
</ul>

---

## 🎯 Compression Targets(What)

<p align="center">
  <img src="figures/targets_table.png" alt="A comparative anatomy of compression targets" width="92%" />
</p>

### Observation Compression

Compressing raw environment observations (HTML pages, code files, tool outputs, screenshots) before they enter the agent context.

<ul>
<li><i><b>BlinkAgent: Rethinking On-Device VLM Inference for Low-Latency Mobile GUI Agents</b></i>, Choi et al., <a href="https://arxiv.org/abs/2612.26032" target="_blank"><img src="https://img.shields.io/badge/arXiv-2026.12-red" alt="arXiv Badge"></a></li>
<li><i><b>Agentic-Grep: Grep-Centric Context Management with Feedback-Trained Reranking for Software Issue Localization</b></i>, Tao et al., <a href="https://arxiv.org/abs/2612.13150" target="_blank"><img src="https://img.shields.io/badge/arXiv-2026.12-red" alt="arXiv Badge"></a></li>
<li><i><b>TokenPilot: Cache-Efficient Context Management for LLM Agents</b></i>, Xu et al., <a href="https://arxiv.org/abs/2606.17016" target="_blank"><img src="https://img.shields.io/badge/EMNLP_Findings-2026-blue" alt="EMNLP Findings Badge"></a></li>
<li><i><b>The Complexity Trap: Simple Observation Masking Is as Efficient as LLM Summarization for Agent Context Management</b></i>, Lindenbauer et al., <a href="https://arxiv.org/abs/2508.21433" target="_blank"><img src="https://img.shields.io/badge/NeurIPS_Workshop-2025-blue" alt="NeurIPS Workshop Badge"></a></li>
<li><i><b>A Real-World WebAgent with Planning, Long Context Understanding, and Program Synthesis</b></i> (HTML-T5), Gur et al., <a href="https://arxiv.org/abs/2307.12856" target="_blank"><img src="https://img.shields.io/badge/ICLR-2024_(Oral)-blue" alt="ICLR Badge"></a></li>
<li><i><b>Learning to Contextualize Web Pages for Enhanced Decision Making by LLM Agents</b></i> (LCoW), Lee et al., <a href="https://arxiv.org/abs/2503.10689" target="_blank"><img src="https://img.shields.io/badge/arXiv-2025.03-red" alt="arXiv Badge"></a></li>
<li><i><b>SWE-Pruner: Self-Adaptive Context Pruning for Coding Agents</b></i>, Wang et al., <a href="https://arxiv.org/abs/2601.16746" target="_blank"><img src="https://img.shields.io/badge/arXiv-2026.01-red" alt="arXiv Badge"></a></li>
<li><i><b>PAL-UI: Planning with Active Look-back for Vision-Based GUI Agents</b></i>, Liu et al., <a href="https://arxiv.org/abs/2510.00413" target="_blank"><img src="https://img.shields.io/badge/arXiv-2025.10-red" alt="arXiv Badge"></a></li>
<li><i><b>MCP-Bench: Benchmarking Tool-Using LLM Agents with Complex Real-World Tasks via MCP Servers</b></i>, Wang et al., <a href="https://arxiv.org/abs/2508.20453" target="_blank"><img src="https://img.shields.io/badge/arXiv-2025.08-red" alt="arXiv Badge"></a></li>
<li><i><b>Step-DeepResearch Technical Report</b></i>, Hu et al., <a href="https://arxiv.org/abs/2512.20491" target="_blank"><img src="https://img.shields.io/badge/arXiv-2025.12-red" alt="arXiv Badge"></a></li>
<li><i><b>AttentionRAG: Attention-Guided Context Pruning in Retrieval-Augmented Generation</b></i>, Fang et al., <a href="https://arxiv.org/abs/2503.10720" target="_blank"><img src="https://img.shields.io/badge/arXiv-2025.03-red" alt="arXiv Badge"></a></li>
<li><i><b>LongCodeZip: Compress Long Context for Code Language Models</b></i>, Shi et al., <a href="https://arxiv.org/abs/2510.00446" target="_blank"><img src="https://img.shields.io/badge/ASE-2025-blue" alt="ASE Badge"></a></li>
<li><i><b>A Self-Evolving Framework for Efficient Terminal Agents via Observational Context Compression</b></i> (TACO), Ren et al., <a href="https://arxiv.org/abs/2604.19572" target="_blank"><img src="https://img.shields.io/badge/arXiv-2026.04-red" alt="arXiv Badge"></a></li>
<li><i><b>CodeOCR: On the Effectiveness of Vision Language Models in Code Understanding</b></i>, Shi et al., <a href="https://arxiv.org/abs/2602.01785" target="_blank"><img src="https://img.shields.io/badge/arXiv-2026.02-red" alt="arXiv Badge"></a></li>
<li><i><b>PACMS: Submodular Context Selection as a Pluggable Engine for LLM Agents</b></i>, Ghulyani et al., <a href="https://arxiv.org/abs/2606.20047" target="_blank"><img src="https://img.shields.io/badge/arXiv-2026.06-red" alt="arXiv Badge"></a></li>
<li><i><b>Context Compression Is Not One Thing: Readable Symbolic Re-expression vs. Coherent Summary at Matched Budget</b></i>, Bei et al., <a href="https://arxiv.org/abs/2606.14875" target="_blank"><img src="https://img.shields.io/badge/arXiv-2026.06-red" alt="arXiv Badge"></a></li>
<li><i><b>ZipRL: Adaptive Multi-Turn Context Compression with Hindsight Response Replay</b></i>, Hu et al., <a href="https://arxiv.org/abs/2605.28069" target="_blank"><img src="https://img.shields.io/badge/arXiv-2026.05-red" alt="arXiv Badge"></a></li>
<li><i><b>CADOC: Cache-Aware Dynamic Object Context for Long-Horizon Agents</b></i>, Yao et al., <a href="https://arxiv.org/abs/2609.37012" target="_blank"><img src="https://img.shields.io/badge/arXiv-2026.09-red" alt="arXiv Badge"></a></li>
<li><i><b>Agent-Controlled Forgetting for Tool-Using Agents: Reversible Context Curation in Practice</b></i>, Jan-Peter Franke, <a href="https://arxiv.org/abs/2610.10590" target="_blank"><img src="https://img.shields.io/badge/arXiv-2026.10-red" alt="arXiv Badge"></a></li>
<li><i><b>ECHOES: Seeing Beyond the Current Image via Recursive History Compression and Privileged On-Policy Distillation</b></i>, Guo et al., <a href="https://arxiv.org/abs/2610.22408" target="_blank"><img src="https://img.shields.io/badge/arXiv-2026.10-red" alt="arXiv Badge"></a></li>
<li><i><b>STP-GUI: Spatially-Aware Token Pruning for Efficient Web-GUI Agents</b></i>, Wang et al., <a href="https://arxiv.org/abs/2610.20390" target="_blank"><img src="https://img.shields.io/badge/arXiv-2026.10-red" alt="arXiv Badge"></a></li>
<li><i><b>TraceLite: Efficient Trace Reduction for SWE Agents via Optical Compression and Redundancy Removal</b></i>, Xiao et al., <a href="https://arxiv.org/abs/2610.28612" target="_blank"><img src="https://img.shields.io/badge/arXiv-2026.10-red" alt="arXiv Badge"></a></li>
<li><i><b>Rivet: Utility-Preserving Context Control for Repository-Level Coding Agents</b></i>, Pan et al., <a href="https://arxiv.org/abs/2610.34967" target="_blank"><img src="https://img.shields.io/badge/arXiv-2026.10-red" alt="arXiv Badge"></a></li>
<li><i><b>Tools Need Not Speak in Text: Latent Context Compression for Agents</b></i> (Coca-Cola), Liu et al., <a href="https://arxiv.org/abs/2611.06500" target="_blank"><img src="https://img.shields.io/badge/arXiv-2026.11-red" alt="arXiv Badge"></a>
    <a href="https://github.com/THU-Agent/Coca-cola" target="_blank"><img src="https://img.shields.io/github/stars/THU-Agent/Coca-cola.svg?style=social" alt="GitHub stars"></a></li>
<li><i><b>QRAE: Query-Relevant Attention Entropy for Context Compression in DeepSearch Agents</b></i>, Tan et al., <a href="https://arxiv.org/abs/2611.07976" target="_blank"><img src="https://img.shields.io/badge/arXiv-2026.11-red" alt="arXiv Badge"></a></li>
</ul>

### Trajectory Compression

Compressing the accumulated action–observation history of agent execution traces.

<ul>
<li><i><b>Penro Loop: The Endless Ascent Inside a Finite Context Window</b></i>, Xiangjin Xie, <a href="https://arxiv.org/abs/2612.27532" target="_blank"><img src="https://img.shields.io/badge/arXiv-2026.12-red" alt="arXiv Badge"></a>
    <a href="https://github.com/muzhi-xie/penro-loop" target="_blank"><img src="https://img.shields.io/github/stars/muzhi-xie/penro-loop.svg?style=social" alt="GitHub stars"></a></li>
<li><i><b>Hinge: Learning Efficient Long-Horizon Software Agents from Compaction Boundaries</b></i>, Sun et al., <a href="https://arxiv.org/abs/2612.23859" target="_blank"><img src="https://img.shields.io/badge/arXiv-2026.12-red" alt="arXiv Badge"></a></li>
<li><i><b>Endless-Harness: Parallel Context Management and On-Demand Skill Routing for Long-Horizon Agents</b></i>, Wang et al., <a href="https://arxiv.org/abs/2612.22220" target="_blank"><img src="https://img.shields.io/badge/arXiv-2026.12-red" alt="arXiv Badge"></a>
    <a href="https://github.com/endless-frontic/endless-memory" target="_blank"><img src="https://img.shields.io/github/stars/endless-frontic/endless-memory.svg?style=social" alt="GitHub stars"></a></li>
<li><i><b>Just Redefine the Portal: Freeing Agent Context Management from Prefix-Cache Awareness</b></i> (PORTAL), Qi et al., <a href="https://arxiv.org/abs/2612.19499" target="_blank"><img src="https://img.shields.io/badge/arXiv-2026.12-red" alt="arXiv Badge"></a></li>
<li><i><b>ColorGUI Technical Report: A Robust Real-Device Mobile GUI Agent Built on Model-Harness Co-Evolution</b></i>, Wang et al., <a href="https://arxiv.org/abs/2612.18323" target="_blank"><img src="https://img.shields.io/badge/arXiv-2026.12-red" alt="arXiv Badge"></a>
    <a href="https://github.com/MadeAgents/ColorGUI" target="_blank"><img src="https://img.shields.io/github/stars/MadeAgents/ColorGUI.svg?style=social" alt="GitHub stars"></a></li>
<li><i><b>Harness/Model Co-Design at the Architectural Level via Programmable Latent Context</b></i> (Activation Contexts), Ngom &amp; Kraska, <a href="https://arxiv.org/abs/2612.15697" target="_blank"><img src="https://img.shields.io/badge/arXiv-2026.12-red" alt="arXiv Badge"></a></li>
<li><i><b>CARTA: Coordinating Session Admission, Context Compaction, and Cache Eviction for Memory-Constrained LLM Agent Serving</b></i>, Shi et al., <a href="https://arxiv.org/abs/2612.14381" target="_blank"><img src="https://img.shields.io/badge/arXiv-2026.12-red" alt="arXiv Badge"></a></li>
<li><i><b>Recoverable Context Compression for Long-Horizon LLM Agents</b></i> (Context Bookmarking), Kim et al., <a href="https://arxiv.org/abs/2612.12493" target="_blank"><img src="https://img.shields.io/badge/AAAI-2027-blue" alt="AAAI Badge"></a></li>
<li><i><b>TokenPilot: Cache-Efficient Context Management for LLM Agents</b></i>, Xu et al., <a href="https://arxiv.org/abs/2606.17016" target="_blank"><img src="https://img.shields.io/badge/EMNLP_Findings-2026-blue" alt="EMNLP Findings Badge"></a></li>
<li><i><b>Improving the Efficiency of LLM Agent Systems through Trajectory Reduction</b></i> (AgentDiet), Xiao et al., <a href="https://arxiv.org/abs/2509.23586" target="_blank"><img src="https://img.shields.io/badge/FSE-2026-blue" alt="FSE Badge"></a></li>
<li><i><b>ReSum: Unlocking Long-Horizon Search Intelligence via Context Summarization</b></i>, Wu et al., <a href="https://arxiv.org/abs/2509.13313" target="_blank"><img src="https://img.shields.io/badge/arXiv-2026-red" alt="arXiv Badge"></a></li>
<li><i><b>WebClipper: Efficient Evolution of Web Agents with Graph-based Trajectory Pruning</b></i>, Wang et al., <a href="https://arxiv.org/abs/2602.12852" target="_blank"><img src="https://img.shields.io/badge/arXiv-2026.02-red" alt="arXiv Badge"></a></li>
<li><i><b>AgentFold: Long-Horizon Web Agents with Proactive Context Management</b></i>, Ye et al., <a href="https://arxiv.org/abs/2510.24699" target="_blank"><img src="https://img.shields.io/badge/ICLR-2026-blue" alt="ICLR Badge"></a></li>
<li><i><b>Active Context Compression: Autonomous Memory Management in LLM Agents</b></i> (Focus/ACC), Verma, <a href="https://arxiv.org/abs/2601.07190" target="_blank"><img src="https://img.shields.io/badge/arXiv-2026.01-red" alt="arXiv Badge"></a></li>
<li><i><b>Context as a Tool: Context Management for Long-Horizon SWE-Agents</b></i> (CAT), Liu et al., <a href="https://arxiv.org/abs/2512.22087" target="_blank"><img src="https://img.shields.io/badge/arXiv-2025.12-red" alt="arXiv Badge"></a></li>
<li><i><b>ContextEvolve: Multi-Agent Context Compression for Systems Code Optimization</b></i>, Su et al., <a href="https://arxiv.org/abs/2602.02597" target="_blank"><img src="https://img.shields.io/badge/arXiv-2026.02-red" alt="arXiv Badge"></a></li>
<li><i><b>ContextBudget: Budget-Aware Context Management for Long-Horizon Search Agents</b></i>, Wu et al., <a href="https://arxiv.org/abs/2604.01664" target="_blank"><img src="https://img.shields.io/badge/arXiv-2026.04-red" alt="arXiv Badge"></a></li>
<li><i><b>Improving the Efficiency of LLM Agent Systems through Trajectory Reduction</b></i> (BACM), Xiao et al., <a href="https://arxiv.org/abs/2509.23586" target="_blank"><img src="https://img.shields.io/badge/FSE-2026-blue" alt="FSE Badge"></a></li>
<li><i><b>LongSeeker: Elastic Context Orchestration for Long-Horizon Search Agents</b></i>, Lu et al., <a href="https://arxiv.org/abs/2605.05191" target="_blank"><img src="https://img.shields.io/badge/arXiv-2026.05-red" alt="arXiv Badge"></a></li>
<li><i><b>Scaling Long-Horizon LLM Agent via Context-Folding</b></i> (Context-Folding), Sun et al., <a href="https://arxiv.org/abs/2510.11967" target="_blank"><img src="https://img.shields.io/badge/arXiv-2025.10-red" alt="arXiv Badge"></a></li>
<li><i><b>Toward Reliable Context Compression for Long-Horizon Agents: An Empirical Study of Execution Instability</b></i>, Min et al., <a href="https://arxiv.org/abs/2608.06503" target="_blank"><img src="https://img.shields.io/badge/arXiv-2026.08-red" alt="arXiv Badge"></a></li>
<li><i><b>ACM: Agentic Context Management for Long Horizon Tasks</b></i>, Li et al., <a href="https://arxiv.org/abs/2607.23809" target="_blank"><img src="https://img.shields.io/badge/arXiv-2026.07-red" alt="arXiv Badge"></a></li>
<li><i><b>Context-Driven Incremental Compression for Multi-Turn Dialogue Generation</b></i>, Jung et al., <a href="https://arxiv.org/abs/2606.12411" target="_blank"><img src="https://img.shields.io/badge/arXiv-2026.06-red" alt="arXiv Badge"></a></li>
<li><i><b>Learning Agent-Compatible Context Management for Long-Horizon Tasks</b></i>, Yi et al., <a href="https://arxiv.org/abs/2605.30785" target="_blank"><img src="https://img.shields.io/badge/arXiv-2026.05-red" alt="arXiv Badge"></a></li>
<li><i><b>ZipRL: Adaptive Multi-Turn Context Compression with Hindsight Response Replay</b></i>, Hu et al., <a href="https://arxiv.org/abs/2605.28069" target="_blank"><img src="https://img.shields.io/badge/arXiv-2026.05-red" alt="arXiv Badge"></a></li>
<li><i><b>MemGUI-Agent: An End-to-End Long-Horizon Mobile GUI Agent with Proactive Context Management</b></i>, Liu et al., <a href="https://arxiv.org/abs/2606.19926" target="_blank"><img src="https://img.shields.io/badge/arXiv-2026.06-red" alt="arXiv Badge"></a></li>
<li><i><b>CoMem: Context Management with a Decoupled Long-Context Model</b></i>, Zhang et al., <a href="https://arxiv.org/abs/2605.30842" target="_blank"><img src="https://img.shields.io/badge/arXiv-2026.05-red" alt="arXiv Badge"></a></li>
<li><i><b>EvoDS: Self-Evolving Autonomous Data Science Agent with Skill Learning and Context Management</b></i>, Yang et al., <a href="https://arxiv.org/abs/2606.03841" target="_blank"><img src="https://img.shields.io/badge/arXiv-2026.06-red" alt="arXiv Badge"></a></li>
<li><i><b>Fictional Worldbuilding: Multi-Agent LLM Collaboration with Hierarchical Context Compression and Iterative Review</b></i>, Chen et al., <a href="https://arxiv.org/abs/2607.09403" target="_blank"><img src="https://img.shields.io/badge/arXiv-2026.07-red" alt="arXiv Badge"></a></li>
<li><i><b>MemoryWalker: Stop Training Agents on Contexts They Never Saw</b></i>, Zinco J et al., <a href="https://arxiv.org/abs/2609.00865" target="_blank"><img src="https://img.shields.io/badge/arXiv-2026.09-red" alt="arXiv Badge"></a></li>
<li><i><b>AttnCompress: Dynamic Attention-Guided Trajectory Compression for Software Engineering Agents</b></i>, Zeng et al., <a href="https://arxiv.org/abs/2609.08318" target="_blank"><img src="https://img.shields.io/badge/arXiv-2026.09-red" alt="arXiv Badge"></a></li>
<li><i><b>CliffCompaction: Cost-Efficient Compaction for Long-Horizon Coding Agents</b></i>, Nguyen et al., <a href="https://arxiv.org/abs/2609.26779" target="_blank"><img src="https://img.shields.io/badge/arXiv-2026.09-red" alt="arXiv Badge"></a></li>
<li><i><b>StateComp: Learning When to Compress History in Long Horizon Agents</b></i>, Wang et al., <a href="https://arxiv.org/abs/2609.27298" target="_blank"><img src="https://img.shields.io/badge/arXiv-2026.09-red" alt="arXiv Badge"></a></li>
<li><i><b>Continuous Context Management</b></i>, Hoy et al., <a href="https://arxiv.org/abs/2609.35540" target="_blank"><img src="https://img.shields.io/badge/arXiv-2026.09-red" alt="arXiv Badge"></a></li>
<li><i><b>FOCUS: Training-Free Decision-Preserving Context Compression for LLM Agents</b></i>, Dixit et al., <a href="https://arxiv.org/abs/2609.37590" target="_blank"><img src="https://img.shields.io/badge/arXiv-2026.09-red" alt="arXiv Badge"></a></li>
<li><i><b>Context Language Models</b></i>, Shao et al., <a href="https://arxiv.org/abs/2609.37725" target="_blank"><img src="https://img.shields.io/badge/arXiv-2026.09-red" alt="arXiv Badge"></a></li>
<li><i><b>ContextRender: From Execution Dependencies to Agent Context</b></i>, Kashmira et al., <a href="https://arxiv.org/abs/2609.37743" target="_blank"><img src="https://img.shields.io/badge/arXiv-2026.09-red" alt="arXiv Badge"></a></li>
<li><i><b>Persistent Context Graphs for Efficient Memory Compaction in LLM Agents</b></i>, Yang et al., <a href="https://arxiv.org/abs/2609.40118" target="_blank"><img src="https://img.shields.io/badge/arXiv-2026.09-red" alt="arXiv Badge"></a></li>
<li><i><b>AutoCompact: Learning When to Compact Context in Long-Horizon Coding Agents</b></i>, Zhang et al., <a href="https://arxiv.org/abs/2610.02163" target="_blank"><img src="https://img.shields.io/badge/arXiv-2026.10-red" alt="arXiv Badge"></a></li>
<li><i><b>ReFold: Training-Free Reversible Inter-Turn Context Folding for Long-Horizon Agents</b></i>, Su et al., <a href="https://arxiv.org/abs/2610.07863" target="_blank"><img src="https://img.shields.io/badge/arXiv-2026.10-red" alt="arXiv Badge"></a></li>
<li><i><b>CTXAgent - Self-Controlled Context Management of LLM Agents</b></i>, Busch et al., <a href="https://arxiv.org/abs/2610.34425" target="_blank"><img src="https://img.shields.io/badge/arXiv-2026.10-red" alt="arXiv Badge"></a></li>
<li><i><b>SUMONE: A Simple and Efficient Summarizer for Plug-and-Play Agent Memory</b></i>, Zhang et al., <a href="https://arxiv.org/abs/2611.06445" target="_blank"><img src="https://img.shields.io/badge/arXiv-2026.11-red" alt="arXiv Badge"></a></li>
<li><i><b>SpecCompact: Accelerating LLM Agent Context Compaction with Slot-Parallel Semantic Speculative Verification</b></i>, An et al., <a href="https://arxiv.org/abs/2611.06876" target="_blank"><img src="https://img.shields.io/badge/arXiv-2026.11-red" alt="arXiv Badge"></a></li>
<li><i><b>Rethinking Agent Trajectory Compression: A Workflow-Aware Perspective</b></i> (WAAC), Zhuang et al., <a href="https://arxiv.org/abs/2611.08865" target="_blank"><img src="https://img.shields.io/badge/arXiv-2026.11-red" alt="arXiv Badge"></a></li>
<li><i><b>Folio: Recoverable Multi-Resolution Context Folding for Long-Horizon Language Agents</b></i>, Ruan et al., <a href="https://arxiv.org/abs/2611.16627" target="_blank"><img src="https://img.shields.io/badge/arXiv-2026.11-red" alt="arXiv Badge"></a></li>
<li><i><b>CarryOn: Learning What to Keep in Context for Long-Horizon LLM Agents</b></i>, Li et al., <a href="https://arxiv.org/abs/2611.17808" target="_blank"><img src="https://img.shields.io/badge/arXiv-2026.11-red" alt="arXiv Badge"></a></li>
<li><i><b>Aggron: Aggressive Compression of Agentic KV Caches during Head-of-Line Stalls in the Request Queue</b></i>, Ravi et al., <a href="https://arxiv.org/abs/2611.26435" target="_blank"><img src="https://img.shields.io/badge/arXiv-2026.11-red" alt="arXiv Badge"></a></li>
<li><i><b>DMC-5: Dual-Model Collaboration with Cache-aware Context Compression for Long-horizon Agents</b></i>, Li et al., <a href="https://arxiv.org/abs/2611.30412" target="_blank"><img src="https://img.shields.io/badge/arXiv-2026.11-red" alt="arXiv Badge"></a></li>
<li><i><b>Letting Models Manage Their Own Context: Where We Stand</b></i>, Devoto et al., <a href="https://arxiv.org/abs/2611.34147" target="_blank"><img src="https://img.shields.io/badge/arXiv-2026.11-red" alt="arXiv Badge"></a></li>
<li><i><b>MMPact: Autonomous Multimodal Context Compaction for LLM Agents</b></i>, Luo et al., <a href="https://arxiv.org/abs/2611.36644" target="_blank"><img src="https://img.shields.io/badge/arXiv-2026.11-red" alt="arXiv Badge"></a>
    <a href="https://github.com/UCSB-NLP-Chang/MMPact" target="_blank"><img src="https://img.shields.io/github/stars/UCSB-NLP-Chang/MMPact.svg?style=social" alt="GitHub stars"></a></li>
<li><i><b>SuffiCE: Densifying Supervision for Context Compaction in Agentic Reinforcement Learning with Suffix-Compatibility Estimation</b></i>, Xue et al., <a href="https://arxiv.org/abs/2611.41420" target="_blank"><img src="https://img.shields.io/badge/arXiv-2026.11-red" alt="arXiv Badge"></a>
    <a href="https://github.com/xxyQwQ/SuffiCE" target="_blank"><img src="https://img.shields.io/github/stars/xxyQwQ/SuffiCE.svg?style=social" alt="GitHub stars"></a></li>
<li><i><b>Self-Context: Graph-Based Context Self-Management for Long-Horizon Agents</b></i>, Wang et al., <a href="https://arxiv.org/abs/2612.01681" target="_blank"><img src="https://img.shields.io/badge/arXiv-2026.12-red" alt="arXiv Badge"></a>
    <a href="https://github.com/XMUDeepLIT/Self-Context" target="_blank"><img src="https://img.shields.io/github/stars/XMUDeepLIT/Self-Context.svg?style=social" alt="GitHub stars"></a></li>
</ul>

### Plan and Reasoning Compression

Compressing planning traces, chain-of-thought reasoning, and intermediate deliberation.

<ul>
<li><i><b>DynaCAST: Intervention-Grounded State for Long-Horizon Language Agents</b></i>, Wang et al., <a href="https://arxiv.org/abs/2612.30799" target="_blank"><img src="https://img.shields.io/badge/arXiv-2026.12-red" alt="arXiv Badge"></a>
    <a href="https://github.com/whyyyyy123/DynaCAST" target="_blank"><img src="https://img.shields.io/github/stars/whyyyyy123/DynaCAST.svg?style=social" alt="GitHub stars"></a></li>
<li><i><b>ACON: Optimizing Context Compression for Long-horizon LLM Agents</b></i>, Kang et al., <a href="https://arxiv.org/abs/2510.00615" target="_blank"><img src="https://img.shields.io/badge/ICLR-2026-blue" alt="ICLR Badge"></a></li>
<li><i><b>PAACE: A Plan-Aware Automated Agent Context Engineering Framework</b></i>, Yuksel, <a href="https://arxiv.org/abs/2512.16970" target="_blank"><img src="https://img.shields.io/badge/arXiv-2025.12-red" alt="arXiv Badge"></a></li>
<li><i><b>Self-Compression of Chain-of-Thought via Multi-Agent Reinforcement Learning</b></i> (SCMA), Chen et al., <a href="https://arxiv.org/abs/2601.21919" target="_blank"><img src="https://img.shields.io/badge/arXiv-2026.01-red" alt="arXiv Badge"></a></li>
<li><i><b>COMPASS: Enhancing Agent Long-Horizon Reasoning with Evolving Context</b></i>, Wan et al., <a href="https://arxiv.org/abs/2510.08790" target="_blank"><img src="https://img.shields.io/badge/arXiv-2025.10-red" alt="arXiv Badge"></a></li>
<li><i><b>Compressed Step Information Memory for End-to-End Agent Foundation Models</b></i> (CSIM), Liu et al., <a href="https://openreview.net/forum?id=vUG2hpVJWR" target="_blank"><img src="https://img.shields.io/badge/OpenReview-2025.09-orange" alt="OpenReview Badge"></a></li>
<li><i><b>SWE-AGILE: A Software Agent Framework for Efficiently Managing Dynamic Reasoning Context</b></i>, Lian et al., <a href="https://arxiv.org/abs/2604.11716" target="_blank"><img src="https://img.shields.io/badge/arXiv-2026.04-red" alt="arXiv Badge"></a></li>
<li><i><b>HiAgent: Hierarchical Working Memory Management for Solving Long-Horizon Agent Tasks with Large Language Model</b></i> (HIAGENT), Hu et al., <a href="https://aclanthology.org/2025.acl-long.1575/" target="_blank"><img src="https://img.shields.io/badge/ACL-2025.07-blue" alt="ACL Badge"></a></li>
<li><i><b>Compress the Context, Keep the Commitments: A Formal Framework for Verifiable LLM Context Compression</b></i>, Trukhina et al., <a href="https://arxiv.org/abs/2605.17304" target="_blank"><img src="https://img.shields.io/badge/arXiv-2026.05-red" alt="arXiv Badge"></a></li>
<li><i><b>When Can Agents Forget Their Reasoning? ICLR for Long-Horizon Agent Context Compression</b></i>, Wang et al., <a href="https://arxiv.org/abs/2609.29875" target="_blank"><img src="https://img.shields.io/badge/arXiv-2026.09-red" alt="arXiv Badge"></a></li>
<li><i><b>ARSM: Auto-Regressive State Machine for Agentic Reasoning Compression</b></i>, Man et al., <a href="https://arxiv.org/abs/2609.32852" target="_blank"><img src="https://img.shields.io/badge/arXiv-2026.09-red" alt="arXiv Badge"></a></li>
</ul>

### Memory State Compression

Compressing and managing long-term memory states, knowledge stores, and persistent agent state.

<ul>
<li><i><b>DynaCAST: Intervention-Grounded State for Long-Horizon Language Agents</b></i>, Wang et al., <a href="https://arxiv.org/abs/2612.30799" target="_blank"><img src="https://img.shields.io/badge/arXiv-2026.12-red" alt="arXiv Badge"></a>
    <a href="https://github.com/whyyyyy123/DynaCAST" target="_blank"><img src="https://img.shields.io/github/stars/whyyyyy123/DynaCAST.svg?style=social" alt="GitHub stars"></a></li>
<li><i><b>WeLA: Everything as Evidence for Local Personal Agents</b></i>, Yuan et al., <a href="https://arxiv.org/abs/2612.28175" target="_blank"><img src="https://img.shields.io/badge/arXiv-2026.12-red" alt="arXiv Badge"></a></li>
<li><i><b>FlashMEM: Bridging Agent Memory and Efficient LLM Inference</b></i>, Shen et al., <a href="https://arxiv.org/abs/2612.11982" target="_blank"><img src="https://img.shields.io/badge/arXiv-2026.12-red" alt="arXiv Badge"></a>
    <a href="https://github.com/kvcache-ai/FlashMEM" target="_blank"><img src="https://img.shields.io/github/stars/kvcache-ai/FlashMEM.svg?style=social" alt="GitHub stars"></a></li>
<li><i><b>MEM1: Learning to Synergize Memory and Reasoning for Efficient Long-Horizon Agents</b></i>, Zhou et al., <a href="https://arxiv.org/abs/2506.15841" target="_blank"><img src="https://img.shields.io/badge/NeurIPS-2025-blue" alt="NeurIPS Badge"></a></li>
<li><i><b>AOI: Context-Aware Multi-Agent Operations via Dynamic Scheduling and Hierarchical Memory Compression</b></i>, Bai et al., <a href="https://arxiv.org/abs/2512.13956" target="_blank"><img src="https://img.shields.io/badge/arXiv-2026-red" alt="arXiv Badge"></a></li>
<li><i><b>AI Agents Need Memory Control Over More Context</b></i>, Bousetouane, <a href="https://arxiv.org/abs/2601.11653" target="_blank"><img src="https://img.shields.io/badge/arXiv-2026.01-red" alt="arXiv Badge"></a></li>
<li><i><b>Sculptor: Empowering LLMs with Cognitive Agency via Active Context Management</b></i>, Li et al., <a href="https://arxiv.org/abs/2508.04664" target="_blank"><img src="https://img.shields.io/badge/arXiv-2025.08-red" alt="arXiv Badge"></a></li>
<li><i><b>A Scalable Benchmark for Repository-Oriented Long-Horizon Conversational Context Management</b></i> (LoCoEval Framework), Liu et al., <a href="https://arxiv.org/abs/2603.06358" target="_blank"><img src="https://img.shields.io/badge/arXiv-2026.03-red" alt="arXiv Badge"></a></li>
<li><i><b>ContextWeaver: Selective and Dependency-Structured Memory Construction for LLM Agents</b></i>, Wu et al., <a href="https://arxiv.org/abs/2604.23069" target="_blank"><img src="https://img.shields.io/badge/arXiv-2026.04-red" alt="arXiv Badge"></a></li>
<li><i><b>Beyond Static Summarization: Proactive Memory Extraction for LLM Agents</b></i> (ProMem), Yang et al., <a href="https://arxiv.org/abs/2601.04463" target="_blank"><img src="https://img.shields.io/badge/arXiv-2026.01-red" alt="arXiv Badge"></a></li>
<li><i><b>OCR-Memory: Optical Context Retrieval for Long-Horizon Agent Memory</b></i>, Li et al., <a href="https://arxiv.org/abs/2604.26622" target="_blank"><img src="https://img.shields.io/badge/arXiv-2026.04-red" alt="arXiv Badge"></a></li>
<li><i><b>AgentProg: Empowering Long-Horizon GUI Agents with Program-Guided Context Management</b></i>, Tian et al., <a href="https://arxiv.org/abs/2512.10371" target="_blank"><img src="https://img.shields.io/badge/arXiv-2025.12-red" alt="arXiv Badge"></a></li>
<li><i><b>Git Context Controller: Manage the Context of LLM-based Agents like Git</b></i> (GCC), Wu et al., <a href="https://arxiv.org/abs/2508.00031" target="_blank"><img src="https://img.shields.io/badge/arXiv-2025.08-red" alt="arXiv Badge"></a></li>
<li><i><b>Agentic Context Management: Solving Agent Memory and Cost by Treating Them as Lifecycle and Architecture Problems</b></i>, Dadhich, <a href="https://arxiv.org/abs/2607.21503" target="_blank"><img src="https://img.shields.io/badge/arXiv-2026.07-red" alt="arXiv Badge"></a></li>
<li><i><b>Compress the Context, Keep the Commitments: A Formal Framework for Verifiable LLM Context Compression</b></i>, Trukhina et al., <a href="https://arxiv.org/abs/2605.17304" target="_blank"><img src="https://img.shields.io/badge/arXiv-2026.05-red" alt="arXiv Badge"></a></li>
<li><i><b>MemGUI-Agent: An End-to-End Long-Horizon Mobile GUI Agent with Proactive Context Management</b></i>, Liu et al., <a href="https://arxiv.org/abs/2606.19926" target="_blank"><img src="https://img.shields.io/badge/arXiv-2026.06-red" alt="arXiv Badge"></a></li>
<li><i><b>CoMem: Context Management with a Decoupled Long-Context Model</b></i>, Zhang et al., <a href="https://arxiv.org/abs/2605.30842" target="_blank"><img src="https://img.shields.io/badge/arXiv-2026.05-red" alt="arXiv Badge"></a></li>
<li><i><b>RoMeRL: Balancing Feedback Coverage and the Memory-Reward Trap in Self-Evolving Agent Memory</b></i>, Yang et al., <a href="https://arxiv.org/abs/2608.02508" target="_blank"><img src="https://img.shields.io/badge/arXiv-2026.08-red" alt="arXiv Badge"></a></li>
<li><i><b>Stop When Memory Suffices: Evidence-Conditioned Progressive Execution for LLM Agents</b></i>, Lin et al., <a href="https://arxiv.org/abs/2608.01285" target="_blank"><img src="https://img.shields.io/badge/arXiv-2026.08-red" alt="arXiv Badge"></a></li>
<li><i><b>MESA: Task-Adaptive Multi-Structure Evidence Selection for Long-Horizon Agent Memory</b></i>, Zhao et al., <a href="https://arxiv.org/abs/2608.10108" target="_blank"><img src="https://img.shields.io/badge/arXiv-2026.08-red" alt="arXiv Badge"></a></li>
<li><i><b>EvoDS: Self-Evolving Autonomous Data Science Agent with Skill Learning and Context Management</b></i>, Yang et al., <a href="https://arxiv.org/abs/2606.03841" target="_blank"><img src="https://img.shields.io/badge/arXiv-2026.06-red" alt="arXiv Badge"></a></li>
<li><i><b>Fictional Worldbuilding: Multi-Agent LLM Collaboration with Hierarchical Context Compression and Iterative Review</b></i>, Chen et al., <a href="https://arxiv.org/abs/2607.09403" target="_blank"><img src="https://img.shields.io/badge/arXiv-2026.07-red" alt="arXiv Badge"></a></li>
<li><i><b>LatentPress: Context Compression Beyond Text and Vision</b></i>, Xu et al., <a href="https://arxiv.org/abs/2609.01507" target="_blank"><img src="https://img.shields.io/badge/arXiv-2026.09-red" alt="arXiv Badge"></a></li>
<li><i><b>MemForest: Efficient Agent Memory Management via EventTree Partitioning and Progressive Merging</b></i>, Wang et al., <a href="https://arxiv.org/abs/2609.08273" target="_blank"><img src="https://img.shields.io/badge/arXiv-2026.09-red" alt="arXiv Badge"></a></li>
<li><i><b>ARSM: Auto-Regressive State Machine for Agentic Reasoning Compression</b></i>, Man et al., <a href="https://arxiv.org/abs/2609.32852" target="_blank"><img src="https://img.shields.io/badge/arXiv-2026.09-red" alt="arXiv Badge"></a></li>
<li><i><b>Continuous Context Management</b></i>, Hoy et al., <a href="https://arxiv.org/abs/2609.35540" target="_blank"><img src="https://img.shields.io/badge/arXiv-2026.09-red" alt="arXiv Badge"></a></li>
<li><i><b>Context Language Models</b></i>, Shao et al., <a href="https://arxiv.org/abs/2609.37725" target="_blank"><img src="https://img.shields.io/badge/arXiv-2026.09-red" alt="arXiv Badge"></a></li>
<li><i><b>REMORY: Learning Residual Memory for Context Compaction</b></i>, Xia et al., <a href="https://arxiv.org/abs/2610.11287" target="_blank"><img src="https://img.shields.io/badge/arXiv-2026.10-red" alt="arXiv Badge"></a></li>
<li><i><b>Pack Light, CarryOn: Building Object-Oriented Context for Long-Horizon Agents</b></i>, Lu et al., <a href="https://arxiv.org/abs/2610.18784" target="_blank"><img src="https://img.shields.io/badge/arXiv-2026.10-red" alt="arXiv Badge"></a></li>
<li><i><b>ECHOES: Seeing Beyond the Current Image via Recursive History Compression and Privileged On-Policy Distillation</b></i>, Guo et al., <a href="https://arxiv.org/abs/2610.22408" target="_blank"><img src="https://img.shields.io/badge/arXiv-2026.10-red" alt="arXiv Badge"></a></li>
<li><i><b>MemPrice: Online Memory Allocation via Adaptive Pricing for Long-Horizon Agents</b></i>, Zong et al., <a href="https://arxiv.org/abs/2610.24955" target="_blank"><img src="https://img.shields.io/badge/arXiv-2026.10-red" alt="arXiv Badge"></a></li>
<li><i><b>FlexA-Mem: Budget-Adaptive Agentic Memory for LLM Agents</b></i>, Xu et al., <a href="https://arxiv.org/abs/2610.33274" target="_blank"><img src="https://img.shields.io/badge/arXiv-2026.10-red" alt="arXiv Badge"></a></li>
<li><i><b>Forget Freely, Grep Later: Lossless, Index-Free Memory for Long-Horizon LLM Agents</b></i> (GrepMem), Yang et al., <a href="https://arxiv.org/abs/2611.25123" target="_blank"><img src="https://img.shields.io/badge/arXiv-2026.11-red" alt="arXiv Badge"></a></li>
<li><i><b>MemFolder: Structure-Guided Memory Folding for Efficient Agent Memory Management</b></i>, Liu et al., <a href="https://arxiv.org/abs/2611.26427" target="_blank"><img src="https://img.shields.io/badge/arXiv-2026.11-red" alt="arXiv Badge"></a>
    <a href="https://github.com/xuyang-liu16/MemFolder" target="_blank"><img src="https://img.shields.io/github/stars/xuyang-liu16/MemFolder.svg?style=social" alt="GitHub stars"></a></li>
<li><i><b>Self-Context: Graph-Based Context Self-Management for Long-Horizon Agents</b></i>, Wang et al., <a href="https://arxiv.org/abs/2612.01681" target="_blank"><img src="https://img.shields.io/badge/arXiv-2026.12-red" alt="arXiv Badge"></a>
    <a href="https://github.com/XMUDeepLIT/Self-Context" target="_blank"><img src="https://img.shields.io/github/stars/XMUDeepLIT/Self-Context.svg?style=social" alt="GitHub stars"></a></li>
<li><i><b>E2Mem: Learning to Evolve Agentic Memory Efficiently via Reasoning within Semantic Boundaries</b></i>, Zhang et al., <a href="https://arxiv.org/abs/2612.05645" target="_blank"><img src="https://img.shields.io/badge/arXiv-2026.12-red" alt="arXiv Badge"></a></li>
</ul>

### Representation-Level Compression

Compressing context at the embedding or KV-cache level rather than at the text level.

<ul>
<li><i><b>KV-Cheese: Proactive Learned KV Eviction for Long-Horizon Agents</b></i>, Sun et al., <a href="https://arxiv.org/abs/2612.22802" target="_blank"><img src="https://img.shields.io/badge/arXiv-2026.12-red" alt="arXiv Badge"></a></li>
<li><i><b>ActiViM: From Visual Compression to Active Memory for Long-Horizon Agents</b></i>, Li et al., <a href="https://arxiv.org/abs/2612.18158" target="_blank"><img src="https://img.shields.io/badge/arXiv-2026.12-red" alt="arXiv Badge"></a></li>
<li><i><b>Harness/Model Co-Design at the Architectural Level via Programmable Latent Context</b></i> (Activation Contexts), Ngom &amp; Kraska, <a href="https://arxiv.org/abs/2612.15697" target="_blank"><img src="https://img.shields.io/badge/arXiv-2026.12-red" alt="arXiv Badge"></a></li>
<li><i><b>AgentOCR: Reimagining Agent History via Optical Self-Compression</b></i>, Feng et al., <a href="https://arxiv.org/abs/2601.04786" target="_blank"><img src="https://img.shields.io/badge/arXiv-2026.01-red" alt="arXiv Badge"></a></li>
<li><i><b>Q-KVComm: Efficient Multi-Agent Communication Via Adaptive KV Cache Compression</b></i>, Kriuk & Ng, <a href="https://arxiv.org/abs/2512.17914" target="_blank"><img src="https://img.shields.io/badge/ICMSCI-2026-blue" alt="ICMSCI Badge"></a></li>
<li><i><b>Cross-Modal Memory Compression for Efficient Multi-Agent Debate</b></i> (DebateOCR), Wu et al., <a href="https://arxiv.org/abs/2602.00454" target="_blank"><img src="https://img.shields.io/badge/arXiv-2026.02-red" alt="arXiv Badge"></a></li>
<li><i><b>Autoencoding-Free Context Compression for LLMs via Contextual Semantic Anchors</b></i> (SAC), Liu et al., <a href="https://arxiv.org/abs/2510.08907" target="_blank"><img src="https://img.shields.io/badge/arXiv-2026-red" alt="arXiv Badge"></a></li>
<li><i><b>PoC: Performance-oriented Context Compression for Large Language Models via Performance Prediction</b></i>, Zhao et al., <a href="https://arxiv.org/abs/2603.19733" target="_blank"><img src="https://img.shields.io/badge/arXiv-2026.03-red" alt="arXiv Badge"></a></li>
<li><i><b>CodeOCR: On the Effectiveness of Vision Language Models in Code Understanding</b></i>, Shi et al., <a href="https://arxiv.org/abs/2602.01785" target="_blank"><img src="https://img.shields.io/badge/arXiv-2026.02-red" alt="arXiv Badge"></a></li>
<li><i><b>Beyond Position Bias: Shifting Context Compression from Position-Driven to Semantic-Driven</b></i>, Tang et al., <a href="https://arxiv.org/abs/2605.09463" target="_blank"><img src="https://img.shields.io/badge/arXiv-2026.05-red" alt="arXiv Badge"></a></li>
<li><i><b>CommitKV: Lifecycle-Aware KV Cache Compression via Commit Transitions for Multi-Turn Agents</b></i>, Huang et al., <a href="https://arxiv.org/abs/2608.07855" target="_blank"><img src="https://img.shields.io/badge/arXiv-2026.08-red" alt="arXiv Badge"></a></li>
<li><i><b>SeDeM: Selective Decompression of Hidden-State Memories for Long-Context QA</b></i>, Haghifam et al., <a href="https://arxiv.org/abs/2608.00311" target="_blank"><img src="https://img.shields.io/badge/arXiv-2026.08-red" alt="arXiv Badge"></a></li>
<li><i><b>GRC: Unifying Reasoning-Driven Generation, Retrieval and Compression</b></i>, Miao et al., <a href="https://arxiv.org/abs/2605.09100" target="_blank"><img src="https://img.shields.io/badge/arXiv-2026.05-red" alt="arXiv Badge"></a></li>
<li><i><b>LatentPress: Context Compression Beyond Text and Vision</b></i>, Xu et al., <a href="https://arxiv.org/abs/2609.01507" target="_blank"><img src="https://img.shields.io/badge/arXiv-2026.09-red" alt="arXiv Badge"></a></li>
<li><i><b>LatCom: Cross-Agent Latent Compression for Efficient Multi-Agent Collaboration</b></i>, Zhang et al., <a href="https://arxiv.org/abs/2609.37017" target="_blank"><img src="https://img.shields.io/badge/arXiv-2026.09-red" alt="arXiv Badge"></a></li>
<li><i><b>REMORY: Learning Residual Memory for Context Compaction</b></i>, Xia et al., <a href="https://arxiv.org/abs/2610.11287" target="_blank"><img src="https://img.shields.io/badge/arXiv-2026.10-red" alt="arXiv Badge"></a></li>
<li><i><b>LatComm: Reusable Context Compression for Latent Communication between Large Language Models</b></i>, Lin et al., <a href="https://arxiv.org/abs/2610.26840" target="_blank"><img src="https://img.shields.io/badge/arXiv-2026.10-red" alt="arXiv Badge"></a></li>
<li><i><b>TraceLite: Efficient Trace Reduction for SWE Agents via Optical Compression and Redundancy Removal</b></i>, Xiao et al., <a href="https://arxiv.org/abs/2610.28612" target="_blank"><img src="https://img.shields.io/badge/arXiv-2026.10-red" alt="arXiv Badge"></a></li>
<li><i><b>LensVLM: Selective Context Expansion for Compressed Visual Representation of Text</b></i>, Xie et al., <a href="https://arxiv.org/abs/2605.07019" target="_blank"><img src="https://img.shields.io/badge/NeurIPS-2026-blue" alt="NeurIPS Badge"></a></li>
<li><i><b>MemOnce: A Scalable Memory Architecture for Large Language Models</b></i>, Nie et al., <a href="https://arxiv.org/abs/2611.27973" target="_blank"><img src="https://img.shields.io/badge/arXiv-2026.11-red" alt="arXiv Badge"></a>
    <a href="https://github.com/Clare-Nie/MemOnce" target="_blank"><img src="https://img.shields.io/github/stars/Clare-Nie/MemOnce.svg?style=social" alt="GitHub stars"></a></li>
<li><i><b>Tools Need Not Speak in Text: Latent Context Compression for Agents</b></i> (Coca-Cola), Liu et al., <a href="https://arxiv.org/abs/2611.06500" target="_blank"><img src="https://img.shields.io/badge/arXiv-2026.11-red" alt="arXiv Badge"></a>
    <a href="https://github.com/THU-Agent/Coca-cola" target="_blank"><img src="https://img.shields.io/github/stars/THU-Agent/Coca-cola.svg?style=social" alt="GitHub stars"></a></li>
<li><i><b>MMPact: Autonomous Multimodal Context Compaction for LLM Agents</b></i>, Luo et al., <a href="https://arxiv.org/abs/2611.36644" target="_blank"><img src="https://img.shields.io/badge/arXiv-2026.11-red" alt="arXiv Badge"></a>
    <a href="https://github.com/UCSB-NLP-Chang/MMPact" target="_blank"><img src="https://img.shields.io/github/stars/UCSB-NLP-Chang/MMPact.svg?style=social" alt="GitHub stars"></a></li>
</ul>

---

## 🔧 Compression Mechanisms(How)

### Masking and Truncation

Simple but effective strategies that remove or mask parts of the context based on rules or heuristics.

<ul>
<li><i><b>Mark Now, Sweep Later: Scheduling Context Edits under Prefix Caching in LLM Agents</b></i> (LazySweep), Jia et al., <a href="https://arxiv.org/abs/2612.28038" target="_blank"><img src="https://img.shields.io/badge/arXiv-2026.12-red" alt="arXiv Badge"></a></li>
<li><i><b>Just Redefine the Portal: Freeing Agent Context Management from Prefix-Cache Awareness</b></i> (PORTAL), Qi et al., <a href="https://arxiv.org/abs/2612.19499" target="_blank"><img src="https://img.shields.io/badge/arXiv-2026.12-red" alt="arXiv Badge"></a></li>
<li><i><b>CARTA: Coordinating Session Admission, Context Compaction, and Cache Eviction for Memory-Constrained LLM Agent Serving</b></i>, Shi et al., <a href="https://arxiv.org/abs/2612.14381" target="_blank"><img src="https://img.shields.io/badge/arXiv-2026.12-red" alt="arXiv Badge"></a></li>
<li><i><b>Recoverable Context Compression for Long-Horizon LLM Agents</b></i> (Context Bookmarking), Kim et al., <a href="https://arxiv.org/abs/2612.12493" target="_blank"><img src="https://img.shields.io/badge/AAAI-2027-blue" alt="AAAI Badge"></a></li>
<li><i><b>The Complexity Trap: Simple Observation Masking Is as Efficient as LLM Summarization for Agent Context Management</b></i>, Lindenbauer et al., <a href="https://arxiv.org/abs/2508.21433" target="_blank"><img src="https://img.shields.io/badge/NeurIPS_Workshop-2025-blue" alt="NeurIPS Workshop Badge"></a></li>
<li><i><b>SWE-Pruner: Self-Adaptive Context Pruning for Coding Agents</b></i>, Wang et al., <a href="https://arxiv.org/abs/2601.16746" target="_blank"><img src="https://img.shields.io/badge/arXiv-2026.01-red" alt="arXiv Badge"></a></li>
<li><i><b>LLM Maybe LongLM: SelfExtend LLM Context Window Without Tuning</b></i>, Jin et al., <a href="https://arxiv.org/abs/2401.01325" target="_blank"><img src="https://img.shields.io/badge/ICML-2024-blue" alt="ICML Badge"></a>
    <a href="https://github.com/datamllab/LongLM" target="_blank"><img src="https://img.shields.io/github/stars/datamllab/LongLM.svg?style=social" alt="GitHub stars"></a></li>
<li><i><b>Longformer: The Long-Document Transformer</b></i>, Beltagy et al., <a href="https://arxiv.org/abs/2004.05150" target="_blank"><img src="https://img.shields.io/badge/arXiv-2020.04-red" alt="arXiv Badge"></a></li>
<li><i><b>SWE-AGILE: A Software Agent Framework for Efficiently Managing Dynamic Reasoning Context</b></i>, Lian et al., <a href="https://arxiv.org/abs/2604.11716" target="_blank"><img src="https://img.shields.io/badge/arXiv-2026.04-red" alt="arXiv Badge"></a></li>
<li><i><b>CliffCompaction: Cost-Efficient Compaction for Long-Horizon Coding Agents</b></i>, Nguyen et al., <a href="https://arxiv.org/abs/2609.26779" target="_blank"><img src="https://img.shields.io/badge/arXiv-2026.09-red" alt="arXiv Badge"></a></li>
<li><i><b>ReFold: Training-Free Reversible Inter-Turn Context Folding for Long-Horizon Agents</b></i>, Su et al., <a href="https://arxiv.org/abs/2610.07863" target="_blank"><img src="https://img.shields.io/badge/arXiv-2026.10-red" alt="arXiv Badge"></a></li>
<li><i><b>Knowing When to Stop: Efficient Context Processing via Latent Sufficiency Signals</b></i>, Xie et al., <a href="https://arxiv.org/abs/2502.01025" target="_blank"><img src="https://img.shields.io/badge/NeurIPS-2025-blue" alt="NeurIPS Badge"></a>
    <a href="https://github.com/ruoyuxie/when-to-stop" target="_blank"><img src="https://img.shields.io/github/stars/ruoyuxie/when-to-stop.svg?style=social" alt="GitHub stars"></a></li>
</ul>

### Summarization and Abstraction

Using LLMs or specialized models to produce condensed summaries of context segments.

<ul>
<li><i><b>Penro Loop: The Endless Ascent Inside a Finite Context Window</b></i>, Xiangjin Xie, <a href="https://arxiv.org/abs/2612.27532" target="_blank"><img src="https://img.shields.io/badge/arXiv-2026.12-red" alt="arXiv Badge"></a>
    <a href="https://github.com/muzhi-xie/penro-loop" target="_blank"><img src="https://img.shields.io/github/stars/muzhi-xie/penro-loop.svg?style=social" alt="GitHub stars"></a></li>
<li><i><b>Hinge: Learning Efficient Long-Horizon Software Agents from Compaction Boundaries</b></i>, Sun et al., <a href="https://arxiv.org/abs/2612.23859" target="_blank"><img src="https://img.shields.io/badge/arXiv-2026.12-red" alt="arXiv Badge"></a></li>
<li><i><b>Endless-Harness: Parallel Context Management and On-Demand Skill Routing for Long-Horizon Agents</b></i>, Wang et al., <a href="https://arxiv.org/abs/2612.22220" target="_blank"><img src="https://img.shields.io/badge/arXiv-2026.12-red" alt="arXiv Badge"></a>
    <a href="https://github.com/endless-frontic/endless-memory" target="_blank"><img src="https://img.shields.io/github/stars/endless-frontic/endless-memory.svg?style=social" alt="GitHub stars"></a></li>
<li><i><b>ColorGUI Technical Report: A Robust Real-Device Mobile GUI Agent Built on Model-Harness Co-Evolution</b></i>, Wang et al., <a href="https://arxiv.org/abs/2612.18323" target="_blank"><img src="https://img.shields.io/badge/arXiv-2026.12-red" alt="arXiv Badge"></a>
    <a href="https://github.com/MadeAgents/ColorGUI" target="_blank"><img src="https://img.shields.io/github/stars/MadeAgents/ColorGUI.svg?style=social" alt="GitHub stars"></a></li>
<li><i><b>What Gets Lost in a Handoff? Query Awareness and Information Reuse Across Questions</b></i>, Zheng et al., <a href="https://arxiv.org/abs/2612.16320" target="_blank"><img src="https://img.shields.io/badge/ECIR-2027_(Short)-blue" alt="ECIR Badge"></a>
    <a href="https://github.com/FabioZheng/handoff-information-reuse" target="_blank"><img src="https://img.shields.io/github/stars/FabioZheng/handoff-information-reuse.svg?style=social" alt="GitHub stars"></a></li>
<li><i><b>FlashMEM: Bridging Agent Memory and Efficient LLM Inference</b></i>, Shen et al., <a href="https://arxiv.org/abs/2612.11982" target="_blank"><img src="https://img.shields.io/badge/arXiv-2026.12-red" alt="arXiv Badge"></a>
    <a href="https://github.com/kvcache-ai/FlashMEM" target="_blank"><img src="https://img.shields.io/github/stars/kvcache-ai/FlashMEM.svg?style=social" alt="GitHub stars"></a></li>
<li><i><b>ACON: Optimizing Context Compression for Long-horizon LLM Agents</b></i>, Kang et al., <a href="https://arxiv.org/abs/2510.00615" target="_blank"><img src="https://img.shields.io/badge/ICLR-2026-blue" alt="ICLR Badge"></a></li>
<li><i><b>ReSum: Unlocking Long-Horizon Search Intelligence via Context Summarization</b></i>, Wu et al., <a href="https://arxiv.org/abs/2509.13313" target="_blank"><img src="https://img.shields.io/badge/arXiv-2026-red" alt="arXiv Badge"></a></li>
<li><i><b>PAL-UI: Planning with Active Look-back for Vision-Based GUI Agents</b></i>, Liu et al., <a href="https://arxiv.org/abs/2510.00413" target="_blank"><img src="https://img.shields.io/badge/arXiv-2025.10-red" alt="arXiv Badge"></a></li>
<li><i><b>Learning to Contextualize Web Pages for Enhanced Decision Making by LLM Agents</b></i> (LCoW), Lee et al., <a href="https://arxiv.org/abs/2503.10689" target="_blank"><img src="https://img.shields.io/badge/arXiv-2025.03-red" alt="arXiv Badge"></a></li>
<li><i><b>COMPASS: Enhancing Agent Long-Horizon Reasoning with Evolving Context</b></i>, Wan et al., <a href="https://arxiv.org/abs/2510.08790" target="_blank"><img src="https://img.shields.io/badge/arXiv-2025.10-red" alt="arXiv Badge"></a></li>
<li><i><b>AOI: Context-Aware Multi-Agent Operations via Dynamic Scheduling and Hierarchical Memory Compression</b></i>, Bai et al., <a href="https://arxiv.org/abs/2512.13956" target="_blank"><img src="https://img.shields.io/badge/arXiv-2026-red" alt="arXiv Badge"></a></li>
<li><i><b>LLMLingua: Compressing Prompts for Accelerated Inference of Large Language Models</b></i>, Jiang et al., <a href="https://aclanthology.org/2023.emnlp-main.825/" target="_blank"><img src="https://img.shields.io/badge/EMNLP-2023.12-blue" alt="EMNLP Badge"></a>
    <a href="https://github.com/microsoft/LLMLingua" target="_blank"><img src="https://img.shields.io/github/stars/microsoft/LLMLingua.svg?style=social" alt="GitHub stars"></a></li>
<li><i><b>LongLLMLingua: Accelerating and Enhancing LLMs in Long Context Scenarios via Prompt Compression</b></i>, Jiang et al., <a href="https://arxiv.org/abs/2310.06839" target="_blank"><img src="https://img.shields.io/badge/ACL-2024-blue" alt="ACL Badge"></a>
    <a href="https://github.com/microsoft/LLMLingua" target="_blank"><img src="https://img.shields.io/github/stars/microsoft/LLMLingua.svg?style=social" alt="GitHub stars"></a></li>
<li><i><b>Improving the Efficiency of LLM Agent Systems through Trajectory Reduction</b></i> (BACM), Xiao et al., <a href="https://arxiv.org/abs/2509.23586" target="_blank"><img src="https://img.shields.io/badge/FSE-2026-blue" alt="FSE Badge"></a></li>
<li><i><b>Scaling Long-Horizon LLM Agent via Context-Folding</b></i> (Context-Folding), Sun et al., <a href="https://arxiv.org/abs/2510.11967" target="_blank"><img src="https://img.shields.io/badge/arXiv-2025.10-red" alt="arXiv Badge"></a></li>
<li><i><b>HiAgent: Hierarchical Working Memory Management for Solving Long-Horizon Agent Tasks with Large Language Model</b></i> (HIAGENT), Hu et al., <a href="https://aclanthology.org/2025.acl-long.1575/" target="_blank"><img src="https://img.shields.io/badge/ACL-2025.07-blue" alt="ACL Badge"></a></li>
<li><i><b>Beyond Static Summarization: Proactive Memory Extraction for LLM Agents</b></i> (ProMem), Yang et al., <a href="https://arxiv.org/abs/2601.04463" target="_blank"><img src="https://img.shields.io/badge/arXiv-2026.01-red" alt="arXiv Badge"></a></li>
<li><i><b>Toward Reliable Context Compression for Long-Horizon Agents: An Empirical Study of Execution Instability</b></i>, Min et al., <a href="https://arxiv.org/abs/2608.06503" target="_blank"><img src="https://img.shields.io/badge/arXiv-2026.08-red" alt="arXiv Badge"></a></li>
<li><i><b>ACM: Agentic Context Management for Long Horizon Tasks</b></i>, Li et al., <a href="https://arxiv.org/abs/2607.23809" target="_blank"><img src="https://img.shields.io/badge/arXiv-2026.07-red" alt="arXiv Badge"></a></li>
<li><i><b>Agentic Context Management: Solving Agent Memory and Cost by Treating Them as Lifecycle and Architecture Problems</b></i>, Dadhich, <a href="https://arxiv.org/abs/2607.21503" target="_blank"><img src="https://img.shields.io/badge/arXiv-2026.07-red" alt="arXiv Badge"></a></li>
<li><i><b>Context Compression Is Not One Thing: Readable Symbolic Re-expression vs. Coherent Summary at Matched Budget</b></i>, Bei et al., <a href="https://arxiv.org/abs/2606.14875" target="_blank"><img src="https://img.shields.io/badge/arXiv-2026.06-red" alt="arXiv Badge"></a></li>
<li><i><b>Learning Agent-Compatible Context Management for Long-Horizon Tasks</b></i>, Yi et al., <a href="https://arxiv.org/abs/2605.30785" target="_blank"><img src="https://img.shields.io/badge/arXiv-2026.05-red" alt="arXiv Badge"></a></li>
<li><i><b>ZipRL: Adaptive Multi-Turn Context Compression with Hindsight Response Replay</b></i>, Hu et al., <a href="https://arxiv.org/abs/2605.28069" target="_blank"><img src="https://img.shields.io/badge/arXiv-2026.05-red" alt="arXiv Badge"></a></li>
<li><i><b>Compress the Context, Keep the Commitments: A Formal Framework for Verifiable LLM Context Compression</b></i>, Trukhina et al., <a href="https://arxiv.org/abs/2605.17304" target="_blank"><img src="https://img.shields.io/badge/arXiv-2026.05-red" alt="arXiv Badge"></a></li>
<li><i><b>MemGUI-Agent: An End-to-End Long-Horizon Mobile GUI Agent with Proactive Context Management</b></i>, Liu et al., <a href="https://arxiv.org/abs/2606.19926" target="_blank"><img src="https://img.shields.io/badge/arXiv-2026.06-red" alt="arXiv Badge"></a></li>
<li><i><b>CoMem: Context Management with a Decoupled Long-Context Model</b></i>, Zhang et al., <a href="https://arxiv.org/abs/2605.30842" target="_blank"><img src="https://img.shields.io/badge/arXiv-2026.05-red" alt="arXiv Badge"></a></li>
<li><i><b>EvoDS: Self-Evolving Autonomous Data Science Agent with Skill Learning and Context Management</b></i>, Yang et al., <a href="https://arxiv.org/abs/2606.03841" target="_blank"><img src="https://img.shields.io/badge/arXiv-2026.06-red" alt="arXiv Badge"></a></li>
<li><i><b>Fictional Worldbuilding: Multi-Agent LLM Collaboration with Hierarchical Context Compression and Iterative Review</b></i>, Chen et al., <a href="https://arxiv.org/abs/2607.09403" target="_blank"><img src="https://img.shields.io/badge/arXiv-2026.07-red" alt="arXiv Badge"></a></li>
<li><i><b>MemForest: Efficient Agent Memory Management via EventTree Partitioning and Progressive Merging</b></i>, Wang et al., <a href="https://arxiv.org/abs/2609.08273" target="_blank"><img src="https://img.shields.io/badge/arXiv-2026.09-red" alt="arXiv Badge"></a></li>
<li><i><b>StateComp: Learning When to Compress History in Long Horizon Agents</b></i>, Wang et al., <a href="https://arxiv.org/abs/2609.27298" target="_blank"><img src="https://img.shields.io/badge/arXiv-2026.09-red" alt="arXiv Badge"></a></li>
<li><i><b>ARSM: Auto-Regressive State Machine for Agentic Reasoning Compression</b></i>, Man et al., <a href="https://arxiv.org/abs/2609.32852" target="_blank"><img src="https://img.shields.io/badge/arXiv-2026.09-red" alt="arXiv Badge"></a></li>
<li><i><b>Continuous Context Management</b></i>, Hoy et al., <a href="https://arxiv.org/abs/2609.35540" target="_blank"><img src="https://img.shields.io/badge/arXiv-2026.09-red" alt="arXiv Badge"></a></li>
<li><i><b>Adapting Context Compression for Long-Horizon Agents with Counterfactual Continuations</b></i>, Min et al., <a href="https://arxiv.org/abs/2609.36526" target="_blank"><img src="https://img.shields.io/badge/arXiv-2026.09-red" alt="arXiv Badge"></a></li>
<li><i><b>AutoCompact: Learning When to Compact Context in Long-Horizon Coding Agents</b></i>, Zhang et al., <a href="https://arxiv.org/abs/2610.02163" target="_blank"><img src="https://img.shields.io/badge/arXiv-2026.10-red" alt="arXiv Badge"></a></li>
<li><i><b>REMORY: Learning Residual Memory for Context Compaction</b></i>, Xia et al., <a href="https://arxiv.org/abs/2610.11287" target="_blank"><img src="https://img.shields.io/badge/arXiv-2026.10-red" alt="arXiv Badge"></a></li>
<li><i><b>ECHOES: Seeing Beyond the Current Image via Recursive History Compression and Privileged On-Policy Distillation</b></i>, Guo et al., <a href="https://arxiv.org/abs/2610.22408" target="_blank"><img src="https://img.shields.io/badge/arXiv-2026.10-red" alt="arXiv Badge"></a></li>
<li><i><b>Prune the Summary, Not the History: Source-Judged Compaction for Long-Horizon Agents</b></i>, Min et al., <a href="https://arxiv.org/abs/2610.20927" target="_blank"><img src="https://img.shields.io/badge/arXiv-2026.10-red" alt="arXiv Badge"></a></li>
<li><i><b>CTXAgent - Self-Controlled Context Management of LLM Agents</b></i>, Busch et al., <a href="https://arxiv.org/abs/2610.34425" target="_blank"><img src="https://img.shields.io/badge/arXiv-2026.10-red" alt="arXiv Badge"></a></li>
<li><i><b>Rivet: Utility-Preserving Context Control for Repository-Level Coding Agents</b></i>, Pan et al., <a href="https://arxiv.org/abs/2610.34967" target="_blank"><img src="https://img.shields.io/badge/arXiv-2026.10-red" alt="arXiv Badge"></a></li>
<li><i><b>SUMONE: A Simple and Efficient Summarizer for Plug-and-Play Agent Memory</b></i>, Zhang et al., <a href="https://arxiv.org/abs/2611.06445" target="_blank"><img src="https://img.shields.io/badge/arXiv-2026.11-red" alt="arXiv Badge"></a></li>
<li><i><b>SpecCompact: Accelerating LLM Agent Context Compaction with Slot-Parallel Semantic Speculative Verification</b></i>, An et al., <a href="https://arxiv.org/abs/2611.06876" target="_blank"><img src="https://img.shields.io/badge/arXiv-2026.11-red" alt="arXiv Badge"></a></li>
<li><i><b>MemFolder: Structure-Guided Memory Folding for Efficient Agent Memory Management</b></i>, Liu et al., <a href="https://arxiv.org/abs/2611.26427" target="_blank"><img src="https://img.shields.io/badge/arXiv-2026.11-red" alt="arXiv Badge"></a>
    <a href="https://github.com/xuyang-liu16/MemFolder" target="_blank"><img src="https://img.shields.io/github/stars/xuyang-liu16/MemFolder.svg?style=social" alt="GitHub stars"></a></li>
<li><i><b>Aggron: Aggressive Compression of Agentic KV Caches during Head-of-Line Stalls in the Request Queue</b></i>, Ravi et al., <a href="https://arxiv.org/abs/2611.26435" target="_blank"><img src="https://img.shields.io/badge/arXiv-2026.11-red" alt="arXiv Badge"></a></li>
<li><i><b>DMC-5: Dual-Model Collaboration with Cache-aware Context Compression for Long-horizon Agents</b></i>, Li et al., <a href="https://arxiv.org/abs/2611.30412" target="_blank"><img src="https://img.shields.io/badge/arXiv-2026.11-red" alt="arXiv Badge"></a></li>
<li><i><b>Letting Models Manage Their Own Context: Where We Stand</b></i>, Devoto et al., <a href="https://arxiv.org/abs/2611.34147" target="_blank"><img src="https://img.shields.io/badge/arXiv-2026.11-red" alt="arXiv Badge"></a></li>
<li><i><b>MMPact: Autonomous Multimodal Context Compaction for LLM Agents</b></i>, Luo et al., <a href="https://arxiv.org/abs/2611.36644" target="_blank"><img src="https://img.shields.io/badge/arXiv-2026.11-red" alt="arXiv Badge"></a>
    <a href="https://github.com/UCSB-NLP-Chang/MMPact" target="_blank"><img src="https://img.shields.io/github/stars/UCSB-NLP-Chang/MMPact.svg?style=social" alt="GitHub stars"></a></li>
<li><i><b>SuffiCE: Densifying Supervision for Context Compaction in Agentic Reinforcement Learning with Suffix-Compatibility Estimation</b></i>, Xue et al., <a href="https://arxiv.org/abs/2611.41420" target="_blank"><img src="https://img.shields.io/badge/arXiv-2026.11-red" alt="arXiv Badge"></a>
    <a href="https://github.com/xxyQwQ/SuffiCE" target="_blank"><img src="https://img.shields.io/github/stars/xxyQwQ/SuffiCE.svg?style=social" alt="GitHub stars"></a></li>
<li><i><b>Self-Context: Graph-Based Context Self-Management for Long-Horizon Agents</b></i>, Wang et al., <a href="https://arxiv.org/abs/2612.01681" target="_blank"><img src="https://img.shields.io/badge/arXiv-2026.12-red" alt="arXiv Badge"></a>
    <a href="https://github.com/XMUDeepLIT/Self-Context" target="_blank"><img src="https://img.shields.io/github/stars/XMUDeepLIT/Self-Context.svg?style=social" alt="GitHub stars"></a></li>
<li><i><b>E2Mem: Learning to Evolve Agentic Memory Efficiently via Reasoning within Semantic Boundaries</b></i>, Zhang et al., <a href="https://arxiv.org/abs/2612.05645" target="_blank"><img src="https://img.shields.io/badge/arXiv-2026.12-red" alt="arXiv Badge"></a></li>
</ul>

### Pruning and Reduction

Selectively removing less important tokens, segments, or episodes from context.

<ul>
<li><i><b>GateTree: Gated Context Sharing for Adaptive Multi-Agent Collaboration</b></i>, Han et al., <a href="https://arxiv.org/abs/2612.30161" target="_blank"><img src="https://img.shields.io/badge/ICLR-2027-blue" alt="ICLR Badge"></a>
    <a href="https://github.com/hanshenmesen/GateTree" target="_blank"><img src="https://img.shields.io/github/stars/hanshenmesen/GateTree.svg?style=social" alt="GitHub stars"></a></li>
<li><i><b>BlinkAgent: Rethinking On-Device VLM Inference for Low-Latency Mobile GUI Agents</b></i>, Choi et al., <a href="https://arxiv.org/abs/2612.26032" target="_blank"><img src="https://img.shields.io/badge/arXiv-2026.12-red" alt="arXiv Badge"></a></li>
<li><i><b>Agentic-Grep: Grep-Centric Context Management with Feedback-Trained Reranking for Software Issue Localization</b></i>, Tao et al., <a href="https://arxiv.org/abs/2612.13150" target="_blank"><img src="https://img.shields.io/badge/arXiv-2026.12-red" alt="arXiv Badge"></a></li>
<li><i><b>TokenPilot: Cache-Efficient Context Management for LLM Agents</b></i>, Xu et al., <a href="https://arxiv.org/abs/2606.17016" target="_blank"><img src="https://img.shields.io/badge/EMNLP_Findings-2026-blue" alt="EMNLP Findings Badge"></a></li>
<li><i><b>WebClipper: Efficient Evolution of Web Agents with Graph-based Trajectory Pruning</b></i>, Wang et al., <a href="https://arxiv.org/abs/2602.12852" target="_blank"><img src="https://img.shields.io/badge/arXiv-2026.02-red" alt="arXiv Badge"></a></li>
<li><i><b>ContextEvolve: Multi-Agent Context Compression for Systems Code Optimization</b></i>, Su et al., <a href="https://arxiv.org/abs/2602.02597" target="_blank"><img src="https://img.shields.io/badge/arXiv-2026.02-red" alt="arXiv Badge"></a></li>
<li><i><b>PoC: Performance-oriented Context Compression for Large Language Models via Performance Prediction</b></i>, Zhao et al., <a href="https://arxiv.org/abs/2603.19733" target="_blank"><img src="https://img.shields.io/badge/arXiv-2026.03-red" alt="arXiv Badge"></a></li>
<li><i><b>Compressing Context to Enhance Inference Efficiency of Large Language Models</b></i> (Selective Context), Li et al., <a href="https://aclanthology.org/2023.emnlp-main.391/" target="_blank"><img src="https://img.shields.io/badge/EMNLP-2023.12-blue" alt="EMNLP Badge"></a></li>
<li><i><b>Improving the Efficiency of LLM Agent Systems through Trajectory Reduction</b></i> (AgentDiet), Xiao et al., <a href="https://arxiv.org/abs/2509.23586" target="_blank"><img src="https://img.shields.io/badge/FSE-2026-blue" alt="FSE Badge"></a></li>
<li><i><b>AttentionRAG: Attention-Guided Context Pruning in Retrieval-Augmented Generation</b></i>, Fang et al., <a href="https://arxiv.org/abs/2503.10720" target="_blank"><img src="https://img.shields.io/badge/arXiv-2025.03-red" alt="arXiv Badge"></a></li>
<li><i><b>LongCodeZip: Compress Long Context for Code Language Models</b></i>, Shi et al., <a href="https://arxiv.org/abs/2510.00446" target="_blank"><img src="https://img.shields.io/badge/ASE-2025-blue" alt="ASE Badge"></a></li>
<li><i><b>ContextWeaver: Selective and Dependency-Structured Memory Construction for LLM Agents</b></i>, Wu et al., <a href="https://arxiv.org/abs/2604.23069" target="_blank"><img src="https://img.shields.io/badge/arXiv-2026.04-red" alt="arXiv Badge"></a></li>
<li><i><b>AgentProg: Empowering Long-Horizon GUI Agents with Program-Guided Context Management</b></i>, Tian et al., <a href="https://arxiv.org/abs/2512.10371" target="_blank"><img src="https://img.shields.io/badge/arXiv-2025.12-red" alt="arXiv Badge"></a></li>
<li><i><b>A Self-Evolving Framework for Efficient Terminal Agents via Observational Context Compression</b></i> (TACO), Ren et al., <a href="https://arxiv.org/abs/2604.19572" target="_blank"><img src="https://img.shields.io/badge/arXiv-2026.04-red" alt="arXiv Badge"></a></li>
<li><i><b>LongSeeker: Elastic Context Orchestration for Long-Horizon Search Agents</b></i>, Lu et al., <a href="https://arxiv.org/abs/2605.05191" target="_blank"><img src="https://img.shields.io/badge/arXiv-2026.05-red" alt="arXiv Badge"></a></li>
<li><i><b>PACMS: Submodular Context Selection as a Pluggable Engine for LLM Agents</b></i>, Ghulyani et al., <a href="https://arxiv.org/abs/2606.20047" target="_blank"><img src="https://img.shields.io/badge/arXiv-2026.06-red" alt="arXiv Badge"></a></li>
<li><i><b>Learning Agent-Compatible Context Management for Long-Horizon Tasks</b></i>, Yi et al., <a href="https://arxiv.org/abs/2605.30785" target="_blank"><img src="https://img.shields.io/badge/arXiv-2026.05-red" alt="arXiv Badge"></a></li>
<li><i><b>RoMeRL: Balancing Feedback Coverage and the Memory-Reward Trap in Self-Evolving Agent Memory</b></i>, Yang et al., <a href="https://arxiv.org/abs/2608.02508" target="_blank"><img src="https://img.shields.io/badge/arXiv-2026.08-red" alt="arXiv Badge"></a></li>
<li><i><b>MESA: Task-Adaptive Multi-Structure Evidence Selection for Long-Horizon Agent Memory</b></i>, Zhao et al., <a href="https://arxiv.org/abs/2608.10108" target="_blank"><img src="https://img.shields.io/badge/arXiv-2026.08-red" alt="arXiv Badge"></a></li>
<li><i><b>CommitKV: Lifecycle-Aware KV Cache Compression via Commit Transitions for Multi-Turn Agents</b></i>, Huang et al., <a href="https://arxiv.org/abs/2608.07855" target="_blank"><img src="https://img.shields.io/badge/arXiv-2026.08-red" alt="arXiv Badge"></a></li>
<li><i><b>EvoDS: Self-Evolving Autonomous Data Science Agent with Skill Learning and Context Management</b></i>, Yang et al., <a href="https://arxiv.org/abs/2606.03841" target="_blank"><img src="https://img.shields.io/badge/arXiv-2026.06-red" alt="arXiv Badge"></a></li>
<li><i><b>AttnCompress: Dynamic Attention-Guided Trajectory Compression for Software Engineering Agents</b></i>, Zeng et al., <a href="https://arxiv.org/abs/2609.08318" target="_blank"><img src="https://img.shields.io/badge/arXiv-2026.09-red" alt="arXiv Badge"></a></li>
<li><i><b>When Can Agents Forget Their Reasoning? ICLR for Long-Horizon Agent Context Compression</b></i>, Wang et al., <a href="https://arxiv.org/abs/2609.29875" target="_blank"><img src="https://img.shields.io/badge/arXiv-2026.09-red" alt="arXiv Badge"></a></li>
<li><i><b>FOCUS: Training-Free Decision-Preserving Context Compression for LLM Agents</b></i>, Dixit et al., <a href="https://arxiv.org/abs/2609.37590" target="_blank"><img src="https://img.shields.io/badge/arXiv-2026.09-red" alt="arXiv Badge"></a></li>
<li><i><b>ContextRender: From Execution Dependencies to Agent Context</b></i>, Kashmira et al., <a href="https://arxiv.org/abs/2609.37743" target="_blank"><img src="https://img.shields.io/badge/arXiv-2026.09-red" alt="arXiv Badge"></a></li>
<li><i><b>Persistent Context Graphs for Efficient Memory Compaction in LLM Agents</b></i>, Yang et al., <a href="https://arxiv.org/abs/2609.40118" target="_blank"><img src="https://img.shields.io/badge/arXiv-2026.09-red" alt="arXiv Badge"></a></li>
<li><i><b>STP-GUI: Spatially-Aware Token Pruning for Efficient Web-GUI Agents</b></i>, Wang et al., <a href="https://arxiv.org/abs/2610.20390" target="_blank"><img src="https://img.shields.io/badge/arXiv-2026.10-red" alt="arXiv Badge"></a></li>
<li><i><b>TraceLite: Efficient Trace Reduction for SWE Agents via Optical Compression and Redundancy Removal</b></i>, Xiao et al., <a href="https://arxiv.org/abs/2610.28612" target="_blank"><img src="https://img.shields.io/badge/arXiv-2026.10-red" alt="arXiv Badge"></a></li>
<li><i><b>Rivet: Utility-Preserving Context Control for Repository-Level Coding Agents</b></i>, Pan et al., <a href="https://arxiv.org/abs/2610.34967" target="_blank"><img src="https://img.shields.io/badge/arXiv-2026.10-red" alt="arXiv Badge"></a></li>
<li><i><b>QRAE: Query-Relevant Attention Entropy for Context Compression in DeepSearch Agents</b></i>, Tan et al., <a href="https://arxiv.org/abs/2611.07976" target="_blank"><img src="https://img.shields.io/badge/arXiv-2026.11-red" alt="arXiv Badge"></a></li>
<li><i><b>Rethinking Agent Trajectory Compression: A Workflow-Aware Perspective</b></i> (WAAC), Zhuang et al., <a href="https://arxiv.org/abs/2611.08865" target="_blank"><img src="https://img.shields.io/badge/arXiv-2026.11-red" alt="arXiv Badge"></a></li>
<li><i><b>CarryOn: Learning What to Keep in Context for Long-Horizon LLM Agents</b></i>, Li et al., <a href="https://arxiv.org/abs/2611.17808" target="_blank"><img src="https://img.shields.io/badge/arXiv-2026.11-red" alt="arXiv Badge"></a></li>
</ul>

### Externalization and Retrieval

Moving information out of the prompt into external stores and retrieving on demand.

<ul>
<li><i><b>WeLA: Everything as Evidence for Local Personal Agents</b></i>, Yuan et al., <a href="https://arxiv.org/abs/2612.28175" target="_blank"><img src="https://img.shields.io/badge/arXiv-2026.12-red" alt="arXiv Badge"></a></li>
<li><i><b>Penro Loop: The Endless Ascent Inside a Finite Context Window</b></i>, Xiangjin Xie, <a href="https://arxiv.org/abs/2612.27532" target="_blank"><img src="https://img.shields.io/badge/arXiv-2026.12-red" alt="arXiv Badge"></a>
    <a href="https://github.com/muzhi-xie/penro-loop" target="_blank"><img src="https://img.shields.io/github/stars/muzhi-xie/penro-loop.svg?style=social" alt="GitHub stars"></a></li>
<li><i><b>Endless-Harness: Parallel Context Management and On-Demand Skill Routing for Long-Horizon Agents</b></i>, Wang et al., <a href="https://arxiv.org/abs/2612.22220" target="_blank"><img src="https://img.shields.io/badge/arXiv-2026.12-red" alt="arXiv Badge"></a>
    <a href="https://github.com/endless-frontic/endless-memory" target="_blank"><img src="https://img.shields.io/github/stars/endless-frontic/endless-memory.svg?style=social" alt="GitHub stars"></a></li>
<li><i><b>ActiViM: From Visual Compression to Active Memory for Long-Horizon Agents</b></i>, Li et al., <a href="https://arxiv.org/abs/2612.18158" target="_blank"><img src="https://img.shields.io/badge/arXiv-2026.12-red" alt="arXiv Badge"></a></li>
<li><i><b>Recoverable Context Compression for Long-Horizon LLM Agents</b></i> (Context Bookmarking), Kim et al., <a href="https://arxiv.org/abs/2612.12493" target="_blank"><img src="https://img.shields.io/badge/AAAI-2027-blue" alt="AAAI Badge"></a></li>
<li><i><b>FlashMEM: Bridging Agent Memory and Efficient LLM Inference</b></i>, Shen et al., <a href="https://arxiv.org/abs/2612.11982" target="_blank"><img src="https://img.shields.io/badge/arXiv-2026.12-red" alt="arXiv Badge"></a>
    <a href="https://github.com/kvcache-ai/FlashMEM" target="_blank"><img src="https://img.shields.io/github/stars/kvcache-ai/FlashMEM.svg?style=social" alt="GitHub stars"></a></li>
<li><i><b>Context as a Tool: Context Management for Long-Horizon SWE-Agents</b></i> (CAT), Liu et al., <a href="https://arxiv.org/abs/2512.22087" target="_blank"><img src="https://img.shields.io/badge/arXiv-2025.12-red" alt="arXiv Badge"></a></li>
<li><i><b>Step-DeepResearch Technical Report</b></i>, Hu et al., <a href="https://arxiv.org/abs/2512.20491" target="_blank"><img src="https://img.shields.io/badge/arXiv-2025.12-red" alt="arXiv Badge"></a></li>
<li><i><b>WebWeaver: Structuring Web-Scale Evidence with Dynamic Outlines for Open-Ended Deep Research</b></i>, Li et al., <a href="https://arxiv.org/abs/2509.13312" target="_blank"><img src="https://img.shields.io/badge/arXiv-2025.09-red" alt="arXiv Badge"></a></li>
<li><i><b>MEM1: Learning to Synergize Memory and Reasoning for Efficient Long-Horizon Agents</b></i>, Zhou et al., <a href="https://arxiv.org/abs/2506.15841" target="_blank"><img src="https://img.shields.io/badge/NeurIPS-2025-blue" alt="NeurIPS Badge"></a></li>
<li><i><b>A Scalable Benchmark for Repository-Oriented Long-Horizon Conversational Context Management</b></i> (LoCoEval Framework), Liu et al., <a href="https://arxiv.org/abs/2603.06358" target="_blank"><img src="https://img.shields.io/badge/arXiv-2026.03-red" alt="arXiv Badge"></a></li>
<li><i><b>OCR-Memory: Optical Context Retrieval for Long-Horizon Agent Memory</b></i>, Li et al., <a href="https://arxiv.org/abs/2604.26622" target="_blank"><img src="https://img.shields.io/badge/arXiv-2026.04-red" alt="arXiv Badge"></a></li>
<li><i><b>Git Context Controller: Manage the Context of LLM-based Agents like Git</b></i> (GCC), Wu et al., <a href="https://arxiv.org/abs/2508.00031" target="_blank"><img src="https://img.shields.io/badge/arXiv-2025.08-red" alt="arXiv Badge"></a></li>
<li><i><b>ACM: Agentic Context Management for Long Horizon Tasks</b></i>, Li et al., <a href="https://arxiv.org/abs/2607.23809" target="_blank"><img src="https://img.shields.io/badge/arXiv-2026.07-red" alt="arXiv Badge"></a></li>
<li><i><b>Agentic Context Management: Solving Agent Memory and Cost by Treating Them as Lifecycle and Architecture Problems</b></i>, Dadhich, <a href="https://arxiv.org/abs/2607.21503" target="_blank"><img src="https://img.shields.io/badge/arXiv-2026.07-red" alt="arXiv Badge"></a></li>
<li><i><b>Context-Driven Incremental Compression for Multi-Turn Dialogue Generation</b></i>, Jung et al., <a href="https://arxiv.org/abs/2606.12411" target="_blank"><img src="https://img.shields.io/badge/arXiv-2026.06-red" alt="arXiv Badge"></a></li>
<li><i><b>CoMem: Context Management with a Decoupled Long-Context Model</b></i>, Zhang et al., <a href="https://arxiv.org/abs/2605.30842" target="_blank"><img src="https://img.shields.io/badge/arXiv-2026.05-red" alt="arXiv Badge"></a></li>
<li><i><b>Stop When Memory Suffices: Evidence-Conditioned Progressive Execution for LLM Agents</b></i>, Lin et al., <a href="https://arxiv.org/abs/2608.01285" target="_blank"><img src="https://img.shields.io/badge/arXiv-2026.08-red" alt="arXiv Badge"></a></li>
<li><i><b>MESA: Task-Adaptive Multi-Structure Evidence Selection for Long-Horizon Agent Memory</b></i>, Zhao et al., <a href="https://arxiv.org/abs/2608.10108" target="_blank"><img src="https://img.shields.io/badge/arXiv-2026.08-red" alt="arXiv Badge"></a></li>
<li><i><b>SeDeM: Selective Decompression of Hidden-State Memories for Long-Context QA</b></i>, Haghifam et al., <a href="https://arxiv.org/abs/2608.00311" target="_blank"><img src="https://img.shields.io/badge/arXiv-2026.08-red" alt="arXiv Badge"></a></li>
<li><i><b>GRC: Unifying Reasoning-Driven Generation, Retrieval and Compression</b></i>, Miao et al., <a href="https://arxiv.org/abs/2605.09100" target="_blank"><img src="https://img.shields.io/badge/arXiv-2026.05-red" alt="arXiv Badge"></a></li>
<li><i><b>Fictional Worldbuilding: Multi-Agent LLM Collaboration with Hierarchical Context Compression and Iterative Review</b></i>, Chen et al., <a href="https://arxiv.org/abs/2607.09403" target="_blank"><img src="https://img.shields.io/badge/arXiv-2026.07-red" alt="arXiv Badge"></a></li>
<li><i><b>MemForest: Efficient Agent Memory Management via EventTree Partitioning and Progressive Merging</b></i>, Wang et al., <a href="https://arxiv.org/abs/2609.08273" target="_blank"><img src="https://img.shields.io/badge/arXiv-2026.09-red" alt="arXiv Badge"></a></li>
<li><i><b>CADOC: Cache-Aware Dynamic Object Context for Long-Horizon Agents</b></i>, Yao et al., <a href="https://arxiv.org/abs/2609.37012" target="_blank"><img src="https://img.shields.io/badge/arXiv-2026.09-red" alt="arXiv Badge"></a></li>
<li><i><b>ContextRender: From Execution Dependencies to Agent Context</b></i>, Kashmira et al., <a href="https://arxiv.org/abs/2609.37743" target="_blank"><img src="https://img.shields.io/badge/arXiv-2026.09-red" alt="arXiv Badge"></a></li>
<li><i><b>ReFold: Training-Free Reversible Inter-Turn Context Folding for Long-Horizon Agents</b></i>, Su et al., <a href="https://arxiv.org/abs/2610.07863" target="_blank"><img src="https://img.shields.io/badge/arXiv-2026.10-red" alt="arXiv Badge"></a></li>
<li><i><b>Agent-Controlled Forgetting for Tool-Using Agents: Reversible Context Curation in Practice</b></i>, Jan-Peter Franke, <a href="https://arxiv.org/abs/2610.10590" target="_blank"><img src="https://img.shields.io/badge/arXiv-2026.10-red" alt="arXiv Badge"></a></li>
<li><i><b>Pack Light, CarryOn: Building Object-Oriented Context for Long-Horizon Agents</b></i>, Lu et al., <a href="https://arxiv.org/abs/2610.18784" target="_blank"><img src="https://img.shields.io/badge/arXiv-2026.10-red" alt="arXiv Badge"></a></li>
<li><i><b>FlexA-Mem: Budget-Adaptive Agentic Memory for LLM Agents</b></i>, Xu et al., <a href="https://arxiv.org/abs/2610.33274" target="_blank"><img src="https://img.shields.io/badge/arXiv-2026.10-red" alt="arXiv Badge"></a></li>
<li><i><b>Folio: Recoverable Multi-Resolution Context Folding for Long-Horizon Language Agents</b></i>, Ruan et al., <a href="https://arxiv.org/abs/2611.16627" target="_blank"><img src="https://img.shields.io/badge/arXiv-2026.11-red" alt="arXiv Badge"></a></li>
<li><i><b>Forget Freely, Grep Later: Lossless, Index-Free Memory for Long-Horizon LLM Agents</b></i> (GrepMem), Yang et al., <a href="https://arxiv.org/abs/2611.25123" target="_blank"><img src="https://img.shields.io/badge/arXiv-2026.11-red" alt="arXiv Badge"></a></li>
<li><i><b>Self-Context: Graph-Based Context Self-Management for Long-Horizon Agents</b></i>, Wang et al., <a href="https://arxiv.org/abs/2612.01681" target="_blank"><img src="https://img.shields.io/badge/arXiv-2026.12-red" alt="arXiv Badge"></a>
    <a href="https://github.com/XMUDeepLIT/Self-Context" target="_blank"><img src="https://img.shields.io/github/stars/XMUDeepLIT/Self-Context.svg?style=social" alt="GitHub stars"></a></li>
</ul>

### Representation Compression

Compressing at the embedding, KV-cache, or visual representation level.

<ul>
<li><i><b>DynaCAST: Intervention-Grounded State for Long-Horizon Language Agents</b></i>, Wang et al., <a href="https://arxiv.org/abs/2612.30799" target="_blank"><img src="https://img.shields.io/badge/arXiv-2026.12-red" alt="arXiv Badge"></a>
    <a href="https://github.com/whyyyyy123/DynaCAST" target="_blank"><img src="https://img.shields.io/github/stars/whyyyyy123/DynaCAST.svg?style=social" alt="GitHub stars"></a></li>
<li><i><b>BlinkAgent: Rethinking On-Device VLM Inference for Low-Latency Mobile GUI Agents</b></i>, Choi et al., <a href="https://arxiv.org/abs/2612.26032" target="_blank"><img src="https://img.shields.io/badge/arXiv-2026.12-red" alt="arXiv Badge"></a></li>
<li><i><b>KV-Cheese: Proactive Learned KV Eviction for Long-Horizon Agents</b></i>, Sun et al., <a href="https://arxiv.org/abs/2612.22802" target="_blank"><img src="https://img.shields.io/badge/arXiv-2026.12-red" alt="arXiv Badge"></a></li>
<li><i><b>ActiViM: From Visual Compression to Active Memory for Long-Horizon Agents</b></i>, Li et al., <a href="https://arxiv.org/abs/2612.18158" target="_blank"><img src="https://img.shields.io/badge/arXiv-2026.12-red" alt="arXiv Badge"></a></li>
<li><i><b>Harness/Model Co-Design at the Architectural Level via Programmable Latent Context</b></i> (Activation Contexts), Ngom &amp; Kraska, <a href="https://arxiv.org/abs/2612.15697" target="_blank"><img src="https://img.shields.io/badge/arXiv-2026.12-red" alt="arXiv Badge"></a></li>
<li><i><b>AgentOCR: Reimagining Agent History via Optical Self-Compression</b></i>, Feng et al., <a href="https://arxiv.org/abs/2601.04786" target="_blank"><img src="https://img.shields.io/badge/arXiv-2026.01-red" alt="arXiv Badge"></a></li>
<li><i><b>Q-KVComm: Efficient Multi-Agent Communication Via Adaptive KV Cache Compression</b></i>, Kriuk & Ng, <a href="https://arxiv.org/abs/2512.17914" target="_blank"><img src="https://img.shields.io/badge/ICMSCI-2026-blue" alt="ICMSCI Badge"></a></li>
<li><i><b>Cross-Modal Memory Compression for Efficient Multi-Agent Debate</b></i> (DebateOCR), Wu et al., <a href="https://arxiv.org/abs/2602.00454" target="_blank"><img src="https://img.shields.io/badge/arXiv-2026.02-red" alt="arXiv Badge"></a></li>
<li><i><b>Autoencoding-Free Context Compression for LLMs via Contextual Semantic Anchors</b></i> (SAC), Liu et al., <a href="https://arxiv.org/abs/2510.08907" target="_blank"><img src="https://img.shields.io/badge/arXiv-2026-red" alt="arXiv Badge"></a></li>
<li><i><b>Compressed Step Information Memory for End-to-End Agent Foundation Models</b></i> (CSIM), Liu et al., <a href="https://openreview.net/forum?id=vUG2hpVJWR" target="_blank"><img src="https://img.shields.io/badge/OpenReview-2025.09-orange" alt="OpenReview Badge"></a></li>
<li><i><b>CodeOCR: On the Effectiveness of Vision Language Models in Code Understanding</b></i>, Shi et al., <a href="https://arxiv.org/abs/2602.01785" target="_blank"><img src="https://img.shields.io/badge/arXiv-2026.02-red" alt="arXiv Badge"></a></li>
<li><i><b>Context-Driven Incremental Compression for Multi-Turn Dialogue Generation</b></i>, Jung et al., <a href="https://arxiv.org/abs/2606.12411" target="_blank"><img src="https://img.shields.io/badge/arXiv-2026.06-red" alt="arXiv Badge"></a></li>
<li><i><b>Beyond Position Bias: Shifting Context Compression from Position-Driven to Semantic-Driven</b></i>, Tang et al., <a href="https://arxiv.org/abs/2605.09463" target="_blank"><img src="https://img.shields.io/badge/arXiv-2026.05-red" alt="arXiv Badge"></a></li>
<li><i><b>SeDeM: Selective Decompression of Hidden-State Memories for Long-Context QA</b></i>, Haghifam et al., <a href="https://arxiv.org/abs/2608.00311" target="_blank"><img src="https://img.shields.io/badge/arXiv-2026.08-red" alt="arXiv Badge"></a></li>
<li><i><b>GRC: Unifying Reasoning-Driven Generation, Retrieval and Compression</b></i>, Miao et al., <a href="https://arxiv.org/abs/2605.09100" target="_blank"><img src="https://img.shields.io/badge/arXiv-2026.05-red" alt="arXiv Badge"></a></li>
<li><i><b>LatentPress: Context Compression Beyond Text and Vision</b></i>, Xu et al., <a href="https://arxiv.org/abs/2609.01507" target="_blank"><img src="https://img.shields.io/badge/arXiv-2026.09-red" alt="arXiv Badge"></a></li>
<li><i><b>LatCom: Cross-Agent Latent Compression for Efficient Multi-Agent Collaboration</b></i>, Zhang et al., <a href="https://arxiv.org/abs/2609.37017" target="_blank"><img src="https://img.shields.io/badge/arXiv-2026.09-red" alt="arXiv Badge"></a></li>
<li><i><b>REMORY: Learning Residual Memory for Context Compaction</b></i>, Xia et al., <a href="https://arxiv.org/abs/2610.11287" target="_blank"><img src="https://img.shields.io/badge/arXiv-2026.10-red" alt="arXiv Badge"></a></li>
<li><i><b>LatComm: Reusable Context Compression for Latent Communication between Large Language Models</b></i>, Lin et al., <a href="https://arxiv.org/abs/2610.26840" target="_blank"><img src="https://img.shields.io/badge/arXiv-2026.10-red" alt="arXiv Badge"></a></li>
<li><i><b>TraceLite: Efficient Trace Reduction for SWE Agents via Optical Compression and Redundancy Removal</b></i>, Xiao et al., <a href="https://arxiv.org/abs/2610.28612" target="_blank"><img src="https://img.shields.io/badge/arXiv-2026.10-red" alt="arXiv Badge"></a></li>
<li><i><b>LensVLM: Selective Context Expansion for Compressed Visual Representation of Text</b></i>, Xie et al., <a href="https://arxiv.org/abs/2605.07019" target="_blank"><img src="https://img.shields.io/badge/NeurIPS-2026-blue" alt="NeurIPS Badge"></a></li>
<li><i><b>MemOnce: A Scalable Memory Architecture for Large Language Models</b></i>, Nie et al., <a href="https://arxiv.org/abs/2611.27973" target="_blank"><img src="https://img.shields.io/badge/arXiv-2026.11-red" alt="arXiv Badge"></a>
    <a href="https://github.com/Clare-Nie/MemOnce" target="_blank"><img src="https://img.shields.io/github/stars/Clare-Nie/MemOnce.svg?style=social" alt="GitHub stars"></a></li>
<li><i><b>Tools Need Not Speak in Text: Latent Context Compression for Agents</b></i> (Coca-Cola), Liu et al., <a href="https://arxiv.org/abs/2611.06500" target="_blank"><img src="https://img.shields.io/badge/arXiv-2026.11-red" alt="arXiv Badge"></a>
    <a href="https://github.com/THU-Agent/Coca-cola" target="_blank"><img src="https://img.shields.io/github/stars/THU-Agent/Coca-cola.svg?style=social" alt="GitHub stars"></a></li>
<li><i><b>MMPact: Autonomous Multimodal Context Compaction for LLM Agents</b></i>, Luo et al., <a href="https://arxiv.org/abs/2611.36644" target="_blank"><img src="https://img.shields.io/badge/arXiv-2026.11-red" alt="arXiv Badge"></a>
    <a href="https://github.com/UCSB-NLP-Chang/MMPact" target="_blank"><img src="https://img.shields.io/github/stars/UCSB-NLP-Chang/MMPact.svg?style=social" alt="GitHub stars"></a></li>
</ul>

---

## 🧭 Control Policies and Intervention Timing(Who/When)

> **Who decides** when compression happens, and **when** should the system intervene?

This axis captures the control logic that schedules compression, recovery, or memory updates. In practice, the same compression operator can be triggered by fixed system rules, an external manager, the agent itself, or a learned policy. The key distinction is not only the trigger source, but also whether intervention is reactive, periodic, or proactive.

| Policy | Who decides | Typical trigger | Strength | Limitation |
|--------|-------------|-----------------|----------|------------|
| **System-controlled** | Fixed system rule | Token budget, step count, length threshold | Cheap, predictable, easy to benchmark | Semantically blind |
| **External controller** | Separate module / planner | Utility estimate, state monitor, retriever signal | Modular and stable | Extra overhead and latency |
| **Agent-controlled** | The agent itself | Self-assessed need, task state, uncertainty | Semantically aware and proactive | Vulnerable to self-assessment errors |
| **Learned** | Trained policy | Reward / utility maximization | Adaptable to task objectives | Data- and compute-intensive |

### System-Controlled Policies

System-controlled policies apply fixed rules to trigger compression:

<ul>
<li><i><b>Mark Now, Sweep Later: Scheduling Context Edits under Prefix Caching in LLM Agents</b></i> (LazySweep), Jia et al., <a href="https://arxiv.org/abs/2612.28038" target="_blank"><img src="https://img.shields.io/badge/arXiv-2026.12-red" alt="arXiv Badge"></a></li>
<li><i><b>CARTA: Coordinating Session Admission, Context Compaction, and Cache Eviction for Memory-Constrained LLM Agent Serving</b></i>, Shi et al., <a href="https://arxiv.org/abs/2612.14381" target="_blank"><img src="https://img.shields.io/badge/arXiv-2026.12-red" alt="arXiv Badge"></a></li>
<li><i><b>Improving the Efficiency of LLM Agent Systems through Trajectory Reduction</b></i> (AgentDiet), Xiao et al., <a href="https://arxiv.org/abs/2509.23586" target="_blank"><img src="https://img.shields.io/badge/FSE-2026-blue" alt="FSE Badge"></a></li>
<li><i><b>The Complexity Trap: Simple Observation Masking Is as Efficient as LLM Summarization for Agent Context Management</b></i>, Lindenbauer et al., <a href="https://arxiv.org/abs/2508.21433" target="_blank"><img src="https://img.shields.io/badge/NeurIPS_Workshop-2025-blue" alt="NeurIPS Workshop Badge"></a></li>
<li><i><b>SWE-Pruner: Self-Adaptive Context Pruning for Coding Agents</b></i>, Wang et al., <a href="https://arxiv.org/abs/2601.16746" target="_blank"><img src="https://img.shields.io/badge/arXiv-2026.01-red" alt="arXiv Badge"></a></li>
<li><i><b>Toward Reliable Context Compression for Long-Horizon Agents: An Empirical Study of Execution Instability</b></i>, Min et al., <a href="https://arxiv.org/abs/2608.06503" target="_blank"><img src="https://img.shields.io/badge/arXiv-2026.08-red" alt="arXiv Badge"></a></li>
<li><i><b>PACMS: Submodular Context Selection as a Pluggable Engine for LLM Agents</b></i>, Ghulyani et al., <a href="https://arxiv.org/abs/2606.20047" target="_blank"><img src="https://img.shields.io/badge/arXiv-2026.06-red" alt="arXiv Badge"></a></li>
<li><i><b>Context Compression Is Not One Thing: Readable Symbolic Re-expression vs. Coherent Summary at Matched Budget</b></i>, Bei et al., <a href="https://arxiv.org/abs/2606.14875" target="_blank"><img src="https://img.shields.io/badge/arXiv-2026.06-red" alt="arXiv Badge"></a></li>
<li><i><b>Beyond Position Bias: Shifting Context Compression from Position-Driven to Semantic-Driven</b></i>, Tang et al., <a href="https://arxiv.org/abs/2605.09463" target="_blank"><img src="https://img.shields.io/badge/arXiv-2026.05-red" alt="arXiv Badge"></a></li>
<li><i><b>CommitKV: Lifecycle-Aware KV Cache Compression via Commit Transitions for Multi-Turn Agents</b></i>, Huang et al., <a href="https://arxiv.org/abs/2608.07855" target="_blank"><img src="https://img.shields.io/badge/arXiv-2026.08-red" alt="arXiv Badge"></a></li>
<li><i><b>GRC: Unifying Reasoning-Driven Generation, Retrieval and Compression</b></i>, Miao et al., <a href="https://arxiv.org/abs/2605.09100" target="_blank"><img src="https://img.shields.io/badge/arXiv-2026.05-red" alt="arXiv Badge"></a></li>
<li><i><b>Fictional Worldbuilding: Multi-Agent LLM Collaboration with Hierarchical Context Compression and Iterative Review</b></i>, Chen et al., <a href="https://arxiv.org/abs/2607.09403" target="_blank"><img src="https://img.shields.io/badge/arXiv-2026.07-red" alt="arXiv Badge"></a></li>
<li><i><b>CliffCompaction: Cost-Efficient Compaction for Long-Horizon Coding Agents</b></i>, Nguyen et al., <a href="https://arxiv.org/abs/2609.26779" target="_blank"><img src="https://img.shields.io/badge/arXiv-2026.09-red" alt="arXiv Badge"></a></li>
<li><i><b>CADOC: Cache-Aware Dynamic Object Context for Long-Horizon Agents</b></i>, Yao et al., <a href="https://arxiv.org/abs/2609.37012" target="_blank"><img src="https://img.shields.io/badge/arXiv-2026.09-red" alt="arXiv Badge"></a></li>
<li><i><b>ReFold: Training-Free Reversible Inter-Turn Context Folding for Long-Horizon Agents</b></i>, Su et al., <a href="https://arxiv.org/abs/2610.07863" target="_blank"><img src="https://img.shields.io/badge/arXiv-2026.10-red" alt="arXiv Badge"></a></li>
<li><i><b>TraceLite: Efficient Trace Reduction for SWE Agents via Optical Compression and Redundancy Removal</b></i>, Xiao et al., <a href="https://arxiv.org/abs/2610.28612" target="_blank"><img src="https://img.shields.io/badge/arXiv-2026.10-red" alt="arXiv Badge"></a></li>
<li><i><b>FlexA-Mem: Budget-Adaptive Agentic Memory for LLM Agents</b></i>, Xu et al., <a href="https://arxiv.org/abs/2610.33274" target="_blank"><img src="https://img.shields.io/badge/arXiv-2026.10-red" alt="arXiv Badge"></a></li>
<li><i><b>Folio: Recoverable Multi-Resolution Context Folding for Long-Horizon Language Agents</b></i>, Ruan et al., <a href="https://arxiv.org/abs/2611.16627" target="_blank"><img src="https://img.shields.io/badge/arXiv-2026.11-red" alt="arXiv Badge"></a></li>
<li><i><b>Aggron: Aggressive Compression of Agentic KV Caches during Head-of-Line Stalls in the Request Queue</b></i>, Ravi et al., <a href="https://arxiv.org/abs/2611.26435" target="_blank"><img src="https://img.shields.io/badge/arXiv-2026.11-red" alt="arXiv Badge"></a></li>
</ul>

### External Controller Policies

External-controller policies delegate the decision to a separate module:

<ul>
<li><i><b>GateTree: Gated Context Sharing for Adaptive Multi-Agent Collaboration</b></i>, Han et al., <a href="https://arxiv.org/abs/2612.30161" target="_blank"><img src="https://img.shields.io/badge/ICLR-2027-blue" alt="ICLR Badge"></a>
    <a href="https://github.com/hanshenmesen/GateTree" target="_blank"><img src="https://img.shields.io/github/stars/hanshenmesen/GateTree.svg?style=social" alt="GitHub stars"></a></li>
<li><i><b>DiffContext: Learning Adaptive Budgets for Risk-Controlled Context Compression</b></i>, Tang et al., <a href="https://arxiv.org/abs/2612.28907" target="_blank"><img src="https://img.shields.io/badge/arXiv-2026.12-red" alt="arXiv Badge"></a></li>
<li><i><b>WeLA: Everything as Evidence for Local Personal Agents</b></i>, Yuan et al., <a href="https://arxiv.org/abs/2612.28175" target="_blank"><img src="https://img.shields.io/badge/arXiv-2026.12-red" alt="arXiv Badge"></a></li>
<li><i><b>Endless-Harness: Parallel Context Management and On-Demand Skill Routing for Long-Horizon Agents</b></i>, Wang et al., <a href="https://arxiv.org/abs/2612.22220" target="_blank"><img src="https://img.shields.io/badge/arXiv-2026.12-red" alt="arXiv Badge"></a>
    <a href="https://github.com/endless-frontic/endless-memory" target="_blank"><img src="https://img.shields.io/github/stars/endless-frontic/endless-memory.svg?style=social" alt="GitHub stars"></a></li>
<li><i><b>TokenPilot: Cache-Efficient Context Management for LLM Agents</b></i>, Xu et al., <a href="https://arxiv.org/abs/2606.17016" target="_blank"><img src="https://img.shields.io/badge/EMNLP_Findings-2026-blue" alt="EMNLP Findings Badge"></a></li>
<li><i><b>PAL-UI: Planning with Active Look-back for Vision-Based GUI Agents</b></i>, Liu et al., <a href="https://arxiv.org/abs/2510.00413" target="_blank"><img src="https://img.shields.io/badge/arXiv-2025.10-red" alt="arXiv Badge"></a></li>
<li><i><b>AOI: Context-Aware Multi-Agent Operations via Dynamic Scheduling and Hierarchical Memory Compression</b></i>, Bai et al., <a href="https://arxiv.org/abs/2512.13956" target="_blank"><img src="https://img.shields.io/badge/arXiv-2026-red" alt="arXiv Badge"></a></li>
<li><i><b>ContextBudget: Budget-Aware Context Management for Long-Horizon Search Agents</b></i>, Wu et al., <a href="https://arxiv.org/abs/2604.01664" target="_blank"><img src="https://img.shields.io/badge/arXiv-2026.04-red" alt="arXiv Badge"></a></li>
<li><i><b>Step-DeepResearch Technical Report</b></i>, Hu et al., <a href="https://arxiv.org/abs/2512.20491" target="_blank"><img src="https://img.shields.io/badge/arXiv-2025.12-red" alt="arXiv Badge"></a></li>
<li><i><b>Agentic Context Management: Solving Agent Memory and Cost by Treating Them as Lifecycle and Architecture Problems</b></i>, Dadhich, <a href="https://arxiv.org/abs/2607.21503" target="_blank"><img src="https://img.shields.io/badge/arXiv-2026.07-red" alt="arXiv Badge"></a></li>
<li><i><b>Learning Agent-Compatible Context Management for Long-Horizon Tasks</b></i>, Yi et al., <a href="https://arxiv.org/abs/2605.30785" target="_blank"><img src="https://img.shields.io/badge/arXiv-2026.05-red" alt="arXiv Badge"></a></li>
<li><i><b>Compress the Context, Keep the Commitments: A Formal Framework for Verifiable LLM Context Compression</b></i>, Trukhina et al., <a href="https://arxiv.org/abs/2605.17304" target="_blank"><img src="https://img.shields.io/badge/arXiv-2026.05-red" alt="arXiv Badge"></a></li>
<li><i><b>CoMem: Context Management with a Decoupled Long-Context Model</b></i>, Zhang et al., <a href="https://arxiv.org/abs/2605.30842" target="_blank"><img src="https://img.shields.io/badge/arXiv-2026.05-red" alt="arXiv Badge"></a></li>
<li><i><b>Stop When Memory Suffices: Evidence-Conditioned Progressive Execution for LLM Agents</b></i>, Lin et al., <a href="https://arxiv.org/abs/2608.01285" target="_blank"><img src="https://img.shields.io/badge/arXiv-2026.08-red" alt="arXiv Badge"></a></li>
<li><i><b>MESA: Task-Adaptive Multi-Structure Evidence Selection for Long-Horizon Agent Memory</b></i>, Zhao et al., <a href="https://arxiv.org/abs/2608.10108" target="_blank"><img src="https://img.shields.io/badge/arXiv-2026.08-red" alt="arXiv Badge"></a></li>
<li><i><b>SeDeM: Selective Decompression of Hidden-State Memories for Long-Context QA</b></i>, Haghifam et al., <a href="https://arxiv.org/abs/2608.00311" target="_blank"><img src="https://img.shields.io/badge/arXiv-2026.08-red" alt="arXiv Badge"></a></li>
<li><i><b>StateComp: Learning When to Compress History in Long Horizon Agents</b></i>, Wang et al., <a href="https://arxiv.org/abs/2609.27298" target="_blank"><img src="https://img.shields.io/badge/arXiv-2026.09-red" alt="arXiv Badge"></a></li>
<li><i><b>ContextRender: From Execution Dependencies to Agent Context</b></i>, Kashmira et al., <a href="https://arxiv.org/abs/2609.37743" target="_blank"><img src="https://img.shields.io/badge/arXiv-2026.09-red" alt="arXiv Badge"></a></li>
<li><i><b>MemPrice: Online Memory Allocation via Adaptive Pricing for Long-Horizon Agents</b></i>, Zong et al., <a href="https://arxiv.org/abs/2610.24955" target="_blank"><img src="https://img.shields.io/badge/arXiv-2026.10-red" alt="arXiv Badge"></a></li>
<li><i><b>QRAE: Query-Relevant Attention Entropy for Context Compression in DeepSearch Agents</b></i>, Tan et al., <a href="https://arxiv.org/abs/2611.07976" target="_blank"><img src="https://img.shields.io/badge/arXiv-2026.11-red" alt="arXiv Badge"></a></li>
<li><i><b>Rethinking Agent Trajectory Compression: A Workflow-Aware Perspective</b></i> (WAAC), Zhuang et al., <a href="https://arxiv.org/abs/2611.08865" target="_blank"><img src="https://img.shields.io/badge/arXiv-2026.11-red" alt="arXiv Badge"></a></li>
<li><i><b>CarryOn: Learning What to Keep in Context for Long-Horizon LLM Agents</b></i>, Li et al., <a href="https://arxiv.org/abs/2611.17808" target="_blank"><img src="https://img.shields.io/badge/arXiv-2026.11-red" alt="arXiv Badge"></a></li>
<li><i><b>DMC-5: Dual-Model Collaboration with Cache-aware Context Compression for Long-horizon Agents</b></i>, Li et al., <a href="https://arxiv.org/abs/2611.30412" target="_blank"><img src="https://img.shields.io/badge/arXiv-2026.11-red" alt="arXiv Badge"></a></li>
</ul>

### Agent-Controlled Policies

Agent-controlled policies make compression part of the agent's own action space:

<ul>
<li><i><b>Penro Loop: The Endless Ascent Inside a Finite Context Window</b></i>, Xiangjin Xie, <a href="https://arxiv.org/abs/2612.27532" target="_blank"><img src="https://img.shields.io/badge/arXiv-2026.12-red" alt="arXiv Badge"></a>
    <a href="https://github.com/muzhi-xie/penro-loop" target="_blank"><img src="https://img.shields.io/github/stars/muzhi-xie/penro-loop.svg?style=social" alt="GitHub stars"></a></li>
<li><i><b>ActiViM: From Visual Compression to Active Memory for Long-Horizon Agents</b></i>, Li et al., <a href="https://arxiv.org/abs/2612.18158" target="_blank"><img src="https://img.shields.io/badge/arXiv-2026.12-red" alt="arXiv Badge"></a></li>
<li><i><b>Context as a Tool: Context Management for Long-Horizon SWE-Agents</b></i> (CAT), Liu et al., <a href="https://arxiv.org/abs/2512.22087" target="_blank"><img src="https://img.shields.io/badge/arXiv-2025.12-red" alt="arXiv Badge"></a></li>
<li><i><b>Active Context Compression: Autonomous Memory Management in LLM Agents</b></i> (Focus/ACC), Verma, <a href="https://arxiv.org/abs/2601.07190" target="_blank"><img src="https://img.shields.io/badge/arXiv-2026.01-red" alt="arXiv Badge"></a></li>
<li><i><b>AgentFold: Long-Horizon Web Agents with Proactive Context Management</b></i>, Ye et al., <a href="https://arxiv.org/abs/2510.24699" target="_blank"><img src="https://img.shields.io/badge/ICLR-2026-blue" alt="ICLR Badge"></a></li>
<li><i><b>Sculptor: Empowering LLMs with Cognitive Agency via Active Context Management</b></i>, Li et al., <a href="https://arxiv.org/abs/2508.04664" target="_blank"><img src="https://img.shields.io/badge/arXiv-2025.08-red" alt="arXiv Badge"></a></li>
<li><i><b>MEM1: Learning to Synergize Memory and Reasoning for Efficient Long-Horizon Agents</b></i>, Zhou et al., <a href="https://arxiv.org/abs/2506.15841" target="_blank"><img src="https://img.shields.io/badge/NeurIPS-2025-blue" alt="NeurIPS Badge"></a></li>
<li><i><b>ACM: Agentic Context Management for Long Horizon Tasks</b></i>, Li et al., <a href="https://arxiv.org/abs/2607.23809" target="_blank"><img src="https://img.shields.io/badge/arXiv-2026.07-red" alt="arXiv Badge"></a></li>
<li><i><b>Context-Driven Incremental Compression for Multi-Turn Dialogue Generation</b></i>, Jung et al., <a href="https://arxiv.org/abs/2606.12411" target="_blank"><img src="https://img.shields.io/badge/arXiv-2026.06-red" alt="arXiv Badge"></a></li>
<li><i><b>ZipRL: Adaptive Multi-Turn Context Compression with Hindsight Response Replay</b></i>, Hu et al., <a href="https://arxiv.org/abs/2605.28069" target="_blank"><img src="https://img.shields.io/badge/arXiv-2026.05-red" alt="arXiv Badge"></a></li>
<li><i><b>MemGUI-Agent: An End-to-End Long-Horizon Mobile GUI Agent with Proactive Context Management</b></i>, Liu et al., <a href="https://arxiv.org/abs/2606.19926" target="_blank"><img src="https://img.shields.io/badge/arXiv-2026.06-red" alt="arXiv Badge"></a></li>
<li><i><b>ARSM: Auto-Regressive State Machine for Agentic Reasoning Compression</b></i>, Man et al., <a href="https://arxiv.org/abs/2609.32852" target="_blank"><img src="https://img.shields.io/badge/arXiv-2026.09-red" alt="arXiv Badge"></a></li>
<li><i><b>Continuous Context Management</b></i>, Hoy et al., <a href="https://arxiv.org/abs/2609.35540" target="_blank"><img src="https://img.shields.io/badge/arXiv-2026.09-red" alt="arXiv Badge"></a></li>
<li><i><b>Context Language Models</b></i>, Shao et al., <a href="https://arxiv.org/abs/2609.37725" target="_blank"><img src="https://img.shields.io/badge/arXiv-2026.09-red" alt="arXiv Badge"></a></li>
<li><i><b>AutoCompact: Learning When to Compact Context in Long-Horizon Coding Agents</b></i>, Zhang et al., <a href="https://arxiv.org/abs/2610.02163" target="_blank"><img src="https://img.shields.io/badge/arXiv-2026.10-red" alt="arXiv Badge"></a></li>
<li><i><b>Agent-Controlled Forgetting for Tool-Using Agents: Reversible Context Curation in Practice</b></i>, Jan-Peter Franke, <a href="https://arxiv.org/abs/2610.10590" target="_blank"><img src="https://img.shields.io/badge/arXiv-2026.10-red" alt="arXiv Badge"></a></li>
<li><i><b>CTXAgent - Self-Controlled Context Management of LLM Agents</b></i>, Busch et al., <a href="https://arxiv.org/abs/2610.34425" target="_blank"><img src="https://img.shields.io/badge/arXiv-2026.10-red" alt="arXiv Badge"></a></li>
<li><i><b>Forget Freely, Grep Later: Lossless, Index-Free Memory for Long-Horizon LLM Agents</b></i> (GrepMem), Yang et al., <a href="https://arxiv.org/abs/2611.25123" target="_blank"><img src="https://img.shields.io/badge/arXiv-2026.11-red" alt="arXiv Badge"></a></li>
<li><i><b>Letting Models Manage Their Own Context: Where We Stand</b></i>, Devoto et al., <a href="https://arxiv.org/abs/2611.34147" target="_blank"><img src="https://img.shields.io/badge/arXiv-2026.11-red" alt="arXiv Badge"></a></li>
<li><i><b>MMPact: Autonomous Multimodal Context Compaction for LLM Agents</b></i>, Luo et al., <a href="https://arxiv.org/abs/2611.36644" target="_blank"><img src="https://img.shields.io/badge/arXiv-2026.11-red" alt="arXiv Badge"></a>
    <a href="https://github.com/UCSB-NLP-Chang/MMPact" target="_blank"><img src="https://img.shields.io/github/stars/UCSB-NLP-Chang/MMPact.svg?style=social" alt="GitHub stars"></a></li>
<li><i><b>Self-Context: Graph-Based Context Self-Management for Long-Horizon Agents</b></i>, Wang et al., <a href="https://arxiv.org/abs/2612.01681" target="_blank"><img src="https://img.shields.io/badge/arXiv-2026.12-red" alt="arXiv Badge"></a>
    <a href="https://github.com/XMUDeepLIT/Self-Context" target="_blank"><img src="https://img.shields.io/github/stars/XMUDeepLIT/Self-Context.svg?style=social" alt="GitHub stars"></a></li>
</ul>

### Learned Policies

Learned policies optimize compression behavior from data:

<ul>
<li><i><b>DiffContext: Learning Adaptive Budgets for Risk-Controlled Context Compression</b></i>, Tang et al., <a href="https://arxiv.org/abs/2612.28907" target="_blank"><img src="https://img.shields.io/badge/arXiv-2026.12-red" alt="arXiv Badge"></a></li>
<li><i><b>Hinge: Learning Efficient Long-Horizon Software Agents from Compaction Boundaries</b></i>, Sun et al., <a href="https://arxiv.org/abs/2612.23859" target="_blank"><img src="https://img.shields.io/badge/arXiv-2026.12-red" alt="arXiv Badge"></a></li>
<li><i><b>KV-Cheese: Proactive Learned KV Eviction for Long-Horizon Agents</b></i>, Sun et al., <a href="https://arxiv.org/abs/2612.22802" target="_blank"><img src="https://img.shields.io/badge/arXiv-2026.12-red" alt="arXiv Badge"></a></li>
<li><i><b>ColorGUI Technical Report: A Robust Real-Device Mobile GUI Agent Built on Model-Harness Co-Evolution</b></i>, Wang et al., <a href="https://arxiv.org/abs/2612.18323" target="_blank"><img src="https://img.shields.io/badge/arXiv-2026.12-red" alt="arXiv Badge"></a>
    <a href="https://github.com/MadeAgents/ColorGUI" target="_blank"><img src="https://img.shields.io/github/stars/MadeAgents/ColorGUI.svg?style=social" alt="GitHub stars"></a></li>
<li><i><b>ActiViM: From Visual Compression to Active Memory for Long-Horizon Agents</b></i>, Li et al., <a href="https://arxiv.org/abs/2612.18158" target="_blank"><img src="https://img.shields.io/badge/arXiv-2026.12-red" alt="arXiv Badge"></a></li>
<li><i><b>ACON: Optimizing Context Compression for Long-horizon LLM Agents</b></i>, Kang et al., <a href="https://arxiv.org/abs/2510.00615" target="_blank"><img src="https://img.shields.io/badge/ICLR-2026-blue" alt="ICLR Badge"></a></li>
<li><i><b>COMPASS: Enhancing Agent Long-Horizon Reasoning with Evolving Context</b></i>, Wan et al., <a href="https://arxiv.org/abs/2510.08790" target="_blank"><img src="https://img.shields.io/badge/arXiv-2025.10-red" alt="arXiv Badge"></a></li>
<li><i><b>ReSum: Unlocking Long-Horizon Search Intelligence via Context Summarization</b></i>, Wu et al., <a href="https://arxiv.org/abs/2509.13313" target="_blank"><img src="https://img.shields.io/badge/arXiv-2026-red" alt="arXiv Badge"></a></li>
<li><i><b>AOI: Context-Aware Multi-Agent Operations via Dynamic Scheduling and Hierarchical Memory Compression</b></i>, Bai et al., <a href="https://arxiv.org/abs/2512.13956" target="_blank"><img src="https://img.shields.io/badge/arXiv-2026-red" alt="arXiv Badge"></a></li>
<li><i><b>ACM: Agentic Context Management for Long Horizon Tasks</b></i>, Li et al., <a href="https://arxiv.org/abs/2607.23809" target="_blank"><img src="https://img.shields.io/badge/arXiv-2026.07-red" alt="arXiv Badge"></a></li>
<li><i><b>Context-Driven Incremental Compression for Multi-Turn Dialogue Generation</b></i>, Jung et al., <a href="https://arxiv.org/abs/2606.12411" target="_blank"><img src="https://img.shields.io/badge/arXiv-2026.06-red" alt="arXiv Badge"></a></li>
<li><i><b>Learning Agent-Compatible Context Management for Long-Horizon Tasks</b></i>, Yi et al., <a href="https://arxiv.org/abs/2605.30785" target="_blank"><img src="https://img.shields.io/badge/arXiv-2026.05-red" alt="arXiv Badge"></a></li>
<li><i><b>ZipRL: Adaptive Multi-Turn Context Compression with Hindsight Response Replay</b></i>, Hu et al., <a href="https://arxiv.org/abs/2605.28069" target="_blank"><img src="https://img.shields.io/badge/arXiv-2026.05-red" alt="arXiv Badge"></a></li>
<li><i><b>Beyond Position Bias: Shifting Context Compression from Position-Driven to Semantic-Driven</b></i>, Tang et al., <a href="https://arxiv.org/abs/2605.09463" target="_blank"><img src="https://img.shields.io/badge/arXiv-2026.05-red" alt="arXiv Badge"></a></li>
<li><i><b>MemGUI-Agent: An End-to-End Long-Horizon Mobile GUI Agent with Proactive Context Management</b></i>, Liu et al., <a href="https://arxiv.org/abs/2606.19926" target="_blank"><img src="https://img.shields.io/badge/arXiv-2026.06-red" alt="arXiv Badge"></a></li>
<li><i><b>CoMem: Context Management with a Decoupled Long-Context Model</b></i>, Zhang et al., <a href="https://arxiv.org/abs/2605.30842" target="_blank"><img src="https://img.shields.io/badge/arXiv-2026.05-red" alt="arXiv Badge"></a></li>
<li><i><b>RoMeRL: Balancing Feedback Coverage and the Memory-Reward Trap in Self-Evolving Agent Memory</b></i>, Yang et al., <a href="https://arxiv.org/abs/2608.02508" target="_blank"><img src="https://img.shields.io/badge/arXiv-2026.08-red" alt="arXiv Badge"></a></li>
<li><i><b>Stop When Memory Suffices: Evidence-Conditioned Progressive Execution for LLM Agents</b></i>, Lin et al., <a href="https://arxiv.org/abs/2608.01285" target="_blank"><img src="https://img.shields.io/badge/arXiv-2026.08-red" alt="arXiv Badge"></a></li>
<li><i><b>MESA: Task-Adaptive Multi-Structure Evidence Selection for Long-Horizon Agent Memory</b></i>, Zhao et al., <a href="https://arxiv.org/abs/2608.10108" target="_blank"><img src="https://img.shields.io/badge/arXiv-2026.08-red" alt="arXiv Badge"></a></li>
<li><i><b>SeDeM: Selective Decompression of Hidden-State Memories for Long-Context QA</b></i>, Haghifam et al., <a href="https://arxiv.org/abs/2608.00311" target="_blank"><img src="https://img.shields.io/badge/arXiv-2026.08-red" alt="arXiv Badge"></a></li>
<li><i><b>EvoDS: Self-Evolving Autonomous Data Science Agent with Skill Learning and Context Management</b></i>, Yang et al., <a href="https://arxiv.org/abs/2606.03841" target="_blank"><img src="https://img.shields.io/badge/arXiv-2026.06-red" alt="arXiv Badge"></a></li>
<li><i><b>MemoryWalker: Stop Training Agents on Contexts They Never Saw</b></i>, Zinco J et al., <a href="https://arxiv.org/abs/2609.00865" target="_blank"><img src="https://img.shields.io/badge/arXiv-2026.09-red" alt="arXiv Badge"></a></li>
<li><i><b>StateComp: Learning When to Compress History in Long Horizon Agents</b></i>, Wang et al., <a href="https://arxiv.org/abs/2609.27298" target="_blank"><img src="https://img.shields.io/badge/arXiv-2026.09-red" alt="arXiv Badge"></a></li>
<li><i><b>Continuous Context Management</b></i>, Hoy et al., <a href="https://arxiv.org/abs/2609.35540" target="_blank"><img src="https://img.shields.io/badge/arXiv-2026.09-red" alt="arXiv Badge"></a></li>
<li><i><b>Context Language Models</b></i>, Shao et al., <a href="https://arxiv.org/abs/2609.37725" target="_blank"><img src="https://img.shields.io/badge/arXiv-2026.09-red" alt="arXiv Badge"></a></li>
<li><i><b>AutoCompact: Learning When to Compact Context in Long-Horizon Coding Agents</b></i>, Zhang et al., <a href="https://arxiv.org/abs/2610.02163" target="_blank"><img src="https://img.shields.io/badge/arXiv-2026.10-red" alt="arXiv Badge"></a></li>
<li><i><b>ECHOES: Seeing Beyond the Current Image via Recursive History Compression and Privileged On-Policy Distillation</b></i>, Guo et al., <a href="https://arxiv.org/abs/2610.22408" target="_blank"><img src="https://img.shields.io/badge/arXiv-2026.10-red" alt="arXiv Badge"></a></li>
<li><i><b>SUMONE: A Simple and Efficient Summarizer for Plug-and-Play Agent Memory</b></i>, Zhang et al., <a href="https://arxiv.org/abs/2611.06445" target="_blank"><img src="https://img.shields.io/badge/arXiv-2026.11-red" alt="arXiv Badge"></a></li>
<li><i><b>Tools Need Not Speak in Text: Latent Context Compression for Agents</b></i> (Coca-Cola), Liu et al., <a href="https://arxiv.org/abs/2611.06500" target="_blank"><img src="https://img.shields.io/badge/arXiv-2026.11-red" alt="arXiv Badge"></a>
    <a href="https://github.com/THU-Agent/Coca-cola" target="_blank"><img src="https://img.shields.io/github/stars/THU-Agent/Coca-cola.svg?style=social" alt="GitHub stars"></a></li>
<li><i><b>CarryOn: Learning What to Keep in Context for Long-Horizon LLM Agents</b></i>, Li et al., <a href="https://arxiv.org/abs/2611.17808" target="_blank"><img src="https://img.shields.io/badge/arXiv-2026.11-red" alt="arXiv Badge"></a></li>
<li><i><b>Forget Freely, Grep Later: Lossless, Index-Free Memory for Long-Horizon LLM Agents</b></i> (GrepMem), Yang et al., <a href="https://arxiv.org/abs/2611.25123" target="_blank"><img src="https://img.shields.io/badge/arXiv-2026.11-red" alt="arXiv Badge"></a></li>
<li><i><b>SuffiCE: Densifying Supervision for Context Compaction in Agentic Reinforcement Learning with Suffix-Compatibility Estimation</b></i>, Xue et al., <a href="https://arxiv.org/abs/2611.41420" target="_blank"><img src="https://img.shields.io/badge/arXiv-2026.11-red" alt="arXiv Badge"></a>
    <a href="https://github.com/xxyQwQ/SuffiCE" target="_blank"><img src="https://img.shields.io/github/stars/xxyQwQ/SuffiCE.svg?style=social" alt="GitHub stars"></a></li>
<li><i><b>E2Mem: Learning to Evolve Agentic Memory Efficiently via Reasoning within Semantic Boundaries</b></i>, Zhang et al., <a href="https://arxiv.org/abs/2612.05645" target="_blank"><img src="https://img.shields.io/badge/arXiv-2026.12-red" alt="arXiv Badge"></a></li>
</ul>

---

## ⚠️ Failure Modes

<p align="center">
  <img src="figures/section5.png" alt="Failure modes taxonomy" width="92%" />
</p>

<p align="center">
  <img src="figures/cases123.png" alt="Failure modes cases" width="92%" />
</p>

We organize context compression failures by the earliest stage at which they arise: **F1: Pre-compression Decision Error** (wrong moment, target, or granularity), **F2: In-compression Information Loss** (semantic or structural corruption during transformation), and **F3: Post-compression Access Failure** (information cannot be correctly recovered when needed).

<ul>
<li><b>F1: Pre-compression Decision Error</b>: The system compresses too early, selects the wrong content, or uses an overly coarse granularity, causing important information to disappear before compression begins. Representative work includes <i><b>Beyond Static Summarization: Proactive Memory Extraction for LLM Agents</b></i> (Yang et al., <a href="https://arxiv.org/abs/2601.04463" target="_blank">arXiv</a>) and <i><b>Context as a Tool: Context Management for Long-Horizon SWE-Agents</b></i> (Liu et al., <a href="https://arxiv.org/abs/2512.22087" target="_blank">arXiv</a>).</li>
<li><b>F2: In-compression Information Loss</b>: The compression step itself distorts semantics, structure, relations, or constraints, so the compressed state is no longer faithful to the original task evidence. Representative work includes <i><b>HaluMem: Evaluating Hallucinations in Memory Systems of Agents</b></i> (Chen et al., <a href="https://arxiv.org/abs/2511.03506" target="_blank">arXiv</a>), <i><b>Learning How to Remember: A Meta-Cognitive Management Method for Structured and Transferable Agent Memory</b></i> (Liang et al., <a href="https://arxiv.org/abs/2601.07470" target="_blank">arXiv</a>), and <i><b>ContextWeaver: Selective and Dependency-Structured Memory Construction for LLM Agents</b></i> (Wu et al., <a href="https://arxiv.org/abs/2604.23069" target="_blank">arXiv</a>).</li>
<li><b>F3: Post-compression Access Failure</b>: The compressed information remains stored somewhere, but retrieval or reconstruction fails later, so the agent cannot recover the right state when it is needed. Representative work includes <i><b>OCR-Memory: Optical Context Retrieval for Long-Horizon Agent Memory</b></i> (Li et al., <a href="https://arxiv.org/abs/2604.26622" target="_blank">arXiv</a>) and <i><b>KVCache-Centric Memory for LLM Agents</b></i> (Zeng et al., <a href="https://openreview.net/forum?id=YolJOZOGhI" target="_blank">OpenReview</a>).</li>
</ul>

Together, these three categories form a temporal failure taxonomy over the compression pipeline: the earliest causal failure determines the label, because downstream errors in agent workflows often propagate from an upstream mistake.

<b>Further Studies on Compression Failures and Evidence Preservation</b>

<ul>
<li><i><b>Self-Induced Livelock in LLM Agent Harnesses</b></i>, Xu et al., <a href="https://arxiv.org/abs/2612.29384" target="_blank"><img src="https://img.shields.io/badge/arXiv-2026.12-red" alt="arXiv Badge"></a></li>
<li><i><b>Testing Context Compression for Long AI Agent Runs: An Evidence-Retention Benchmark</b></i>, Anton Sokolov, <a href="https://arxiv.org/abs/2612.22551" target="_blank"><img src="https://img.shields.io/badge/arXiv-2026.12-red" alt="arXiv Badge"></a></li>
<li><i><b>Let Me Check: Reviewing and Revising LLM Constraints After Context Compaction</b></i>, Kai Zheng, <a href="https://arxiv.org/abs/2612.21553" target="_blank"><img src="https://img.shields.io/badge/arXiv-2026.12-red" alt="arXiv Badge"></a></li>
<li><i><b>What Gets Lost in a Handoff? Query Awareness and Information Reuse Across Questions</b></i>, Zheng et al., <a href="https://arxiv.org/abs/2612.16320" target="_blank"><img src="https://img.shields.io/badge/ECIR-2027_(Short)-blue" alt="ECIR Badge"></a>
    <a href="https://github.com/FabioZheng/handoff-information-reuse" target="_blank"><img src="https://img.shields.io/github/stars/FabioZheng/handoff-information-reuse.svg?style=social" alt="GitHub stars"></a></li>
<li><i><b>CATCH: Counterfactual Assessment of Trajectory Context Handling for Long-Horizon Agents</b></i>, Chen et al., <a href="https://arxiv.org/abs/2612.15367" target="_blank"><img src="https://img.shields.io/badge/AAAI-2027-blue" alt="AAAI Badge"></a></li>
<li><i><b>Remembering Is Not Being Right: Long-Horizon Agents Hold State but Do Not Check It</b></i>, Wang et al., <a href="https://arxiv.org/abs/2612.11030" target="_blank"><img src="https://img.shields.io/badge/arXiv-2026.12-red" alt="arXiv Badge"></a>
    <a href="https://github.com/R0k1e/vendor-onboarding" target="_blank"><img src="https://img.shields.io/github/stars/R0k1e/vendor-onboarding.svg?style=social" alt="GitHub stars"></a></li>
<li><i><b>What Eviction Destroys: A Restore-Counterfactual Audit of Forgetting in Agent Memory</b></i>, Chen Shen, <a href="https://arxiv.org/abs/2609.08279" target="_blank"><img src="https://img.shields.io/badge/arXiv-2026.09-red" alt="arXiv Badge"></a></li>
<li><i><b>Correct Now, Insufficient Later: Auditing Update Sufficiency in Context Compression</b></i>, Guangzhe Zhang, <a href="https://arxiv.org/abs/2609.20045" target="_blank"><img src="https://img.shields.io/badge/arXiv-2026.09-red" alt="arXiv Badge"></a></li>
<li><i><b>Adapting Context Compression for Long-Horizon Agents with Counterfactual Continuations</b></i>, Min et al., <a href="https://arxiv.org/abs/2609.36526" target="_blank"><img src="https://img.shields.io/badge/arXiv-2026.09-red" alt="arXiv Badge"></a></li>
<li><i><b>Prune the Summary, Not the History: Source-Judged Compaction for Long-Horizon Agents</b></i>, Min et al., <a href="https://arxiv.org/abs/2610.20927" target="_blank"><img src="https://img.shields.io/badge/arXiv-2026.10-red" alt="arXiv Badge"></a></li>
<li><i><b>KEEP-Bench: Evaluating Evidence Preservation in Context Compression</b></i>, Man et al., <a href="https://arxiv.org/abs/2610.26827" target="_blank"><img src="https://img.shields.io/badge/arXiv-2026.10-red" alt="arXiv Badge"></a></li>
<li><i><b>Compaction Laundering: Provenance Destruction in Context-Compacting Coding Agents</b></i>, Arshan Dabirsiaghi, <a href="https://arxiv.org/abs/2610.29869" target="_blank"><img src="https://img.shields.io/badge/arXiv-2026.10-red" alt="arXiv Badge"></a></li>
<li><i><b>Do Agents Still Follow the Rules? Benchmarking Rule Compliance under Agent Context Compaction</b></i> (ARCBench), Zha et al., <a href="https://arxiv.org/abs/2611.03223" target="_blank"><img src="https://img.shields.io/badge/arXiv-2026.11-red" alt="arXiv Badge"></a></li>
<li><i><b>CompAct-Bench: A Benchmark for Working-Context Compaction in Long-Horizon Agent Tasks</b></i>, Chen et al., <a href="https://arxiv.org/abs/2611.25673" target="_blank"><img src="https://img.shields.io/badge/arXiv-2026.11-red" alt="arXiv Badge"></a></li>
<li><i><b>DC-Bench: Does Agent Memory Keep What Decisions Depend On?</b></i>, Oks et al., <a href="https://arxiv.org/abs/2612.01503" target="_blank"><img src="https://img.shields.io/badge/arXiv-2026.12-red" alt="arXiv Badge"></a></li>
<li><i><b>Lost in Compaction: Evaluating Side-Constraint Loss under Context Compaction</b></i> (COMPINT), Wang et al., <a href="https://arxiv.org/abs/2608.11242" target="_blank"><img src="https://img.shields.io/badge/arXiv-2026.08-red" alt="arXiv Badge"></a></li>
<li><i><b>Governance Decay: How Context Compaction Silently Erases Safety Constraints in Long-Horizon LLM Agents</b></i> (ConstraintRot), Shiyang Chen, <a href="https://arxiv.org/abs/2606.22528" target="_blank"><img src="https://img.shields.io/badge/arXiv-2026.06-red" alt="arXiv Badge"></a></li>
</ul>

---

## 🌍 Domain-Specific Analysis

<p align="center">
  <img src="figures/section6.png" alt="Domain specific" width="92%" />
</p>

<p align="center">
  <img src="figures/domain_taxonomy.png" alt="Domain taxonomy" width="92%" />
</p>

### Coding Agents

<p align="center">
  <img src="figures/coding_table.png" alt="Pipeline-level comparison of recent production-grade coding agents" width="92%" />
</p>

Coding agents require **high structural fidelity** — compressed context must preserve code structure, file relationships, and error traces faithfully.

<ul>
<li><i><b>Self-Induced Livelock in LLM Agent Harnesses</b></i>, Xu et al., <a href="https://arxiv.org/abs/2612.29384" target="_blank"><img src="https://img.shields.io/badge/arXiv-2026.12-red" alt="arXiv Badge"></a></li>
<li><i><b>Mark Now, Sweep Later: Scheduling Context Edits under Prefix Caching in LLM Agents</b></i> (LazySweep), Jia et al., <a href="https://arxiv.org/abs/2612.28038" target="_blank"><img src="https://img.shields.io/badge/arXiv-2026.12-red" alt="arXiv Badge"></a></li>
<li><i><b>Penro Loop: The Endless Ascent Inside a Finite Context Window</b></i>, Xiangjin Xie, <a href="https://arxiv.org/abs/2612.27532" target="_blank"><img src="https://img.shields.io/badge/arXiv-2026.12-red" alt="arXiv Badge"></a>
    <a href="https://github.com/muzhi-xie/penro-loop" target="_blank"><img src="https://img.shields.io/github/stars/muzhi-xie/penro-loop.svg?style=social" alt="GitHub stars"></a></li>
<li><i><b>Hinge: Learning Efficient Long-Horizon Software Agents from Compaction Boundaries</b></i>, Sun et al., <a href="https://arxiv.org/abs/2612.23859" target="_blank"><img src="https://img.shields.io/badge/arXiv-2026.12-red" alt="arXiv Badge"></a></li>
<li><i><b>KV-Cheese: Proactive Learned KV Eviction for Long-Horizon Agents</b></i>, Sun et al., <a href="https://arxiv.org/abs/2612.22802" target="_blank"><img src="https://img.shields.io/badge/arXiv-2026.12-red" alt="arXiv Badge"></a></li>
<li><i><b>CARTA: Coordinating Session Admission, Context Compaction, and Cache Eviction for Memory-Constrained LLM Agent Serving</b></i>, Shi et al., <a href="https://arxiv.org/abs/2612.14381" target="_blank"><img src="https://img.shields.io/badge/arXiv-2026.12-red" alt="arXiv Badge"></a></li>
<li><i><b>Agentic-Grep: Grep-Centric Context Management with Feedback-Trained Reranking for Software Issue Localization</b></i>, Tao et al., <a href="https://arxiv.org/abs/2612.13150" target="_blank"><img src="https://img.shields.io/badge/arXiv-2026.12-red" alt="arXiv Badge"></a></li>
<li><i><b>Recoverable Context Compression for Long-Horizon LLM Agents</b></i> (Context Bookmarking), Kim et al., <a href="https://arxiv.org/abs/2612.12493" target="_blank"><img src="https://img.shields.io/badge/AAAI-2027-blue" alt="AAAI Badge"></a></li>
<li><i><b>SWE-Pruner: Self-Adaptive Context Pruning for Coding Agents</b></i>, Wang et al., <a href="https://arxiv.org/abs/2601.16746" target="_blank"><img src="https://img.shields.io/badge/arXiv-2026.01-red" alt="arXiv Badge"></a></li>
<li><i><b>Context as a Tool: Context Management for Long-Horizon SWE-Agents</b></i> (CAT), Liu et al., <a href="https://arxiv.org/abs/2512.22087" target="_blank"><img src="https://img.shields.io/badge/arXiv-2025.12-red" alt="arXiv Badge"></a></li>
<li><i><b>The Complexity Trap: Simple Observation Masking Is as Efficient as LLM Summarization for Agent Context Management</b></i>, Lindenbauer et al., <a href="https://arxiv.org/abs/2508.21433" target="_blank"><img src="https://img.shields.io/badge/NeurIPS_Workshop-2025-blue" alt="NeurIPS Workshop Badge"></a></li>
<li><i><b>Active Context Compression: Autonomous Memory Management in LLM Agents</b></i> (Focus/ACC), Verma, <a href="https://arxiv.org/abs/2601.07190" target="_blank"><img src="https://img.shields.io/badge/arXiv-2026.01-red" alt="arXiv Badge"></a></li>
<li><i><b>Improving the Efficiency of LLM Agent Systems through Trajectory Reduction</b></i> (AgentDiet), Xiao et al., <a href="https://arxiv.org/abs/2509.23586" target="_blank"><img src="https://img.shields.io/badge/FSE-2026-blue" alt="FSE Badge"></a></li>
<li><i><b>ContextEvolve: Multi-Agent Context Compression for Systems Code Optimization</b></i>, Su et al., <a href="https://arxiv.org/abs/2602.02597" target="_blank"><img src="https://img.shields.io/badge/arXiv-2026.02-red" alt="arXiv Badge"></a></li>
<li><i><b>A Scalable Benchmark for Repository-Oriented Long-Horizon Conversational Context Management</b></i> (LoCoEval Framework), Liu et al., <a href="https://arxiv.org/abs/2603.06358" target="_blank"><img src="https://img.shields.io/badge/arXiv-2026.03-red" alt="arXiv Badge"></a></li>
<li><i><b>SWE-AGILE: A Software Agent Framework for Efficiently Managing Dynamic Reasoning Context</b></i>, Lian et al., <a href="https://arxiv.org/abs/2604.11716" target="_blank"><img src="https://img.shields.io/badge/arXiv-2026.04-red" alt="arXiv Badge"></a></li>
<li><i><b>A Self-Evolving Framework for Efficient Terminal Agents via Observational Context Compression</b></i> (TACO), Ren et al., <a href="https://arxiv.org/abs/2604.19572" target="_blank"><img src="https://img.shields.io/badge/arXiv-2026.04-red" alt="arXiv Badge"></a></li>
<li><i><b>LongCodeZip: Compress Long Context for Code Language Models</b></i>, Shi et al., <a href="https://arxiv.org/abs/2510.00446" target="_blank"><img src="https://img.shields.io/badge/ASE-2025-blue" alt="ASE Badge"></a></li>
<li><i><b>CodeOCR: On the Effectiveness of Vision Language Models in Code Understanding</b></i>, Shi et al., <a href="https://arxiv.org/abs/2602.01785" target="_blank"><img src="https://img.shields.io/badge/arXiv-2026.02-red" alt="arXiv Badge"></a></li>
<li><i><b>ACM: Agentic Context Management for Long Horizon Tasks</b></i>, Li et al., <a href="https://arxiv.org/abs/2607.23809" target="_blank"><img src="https://img.shields.io/badge/arXiv-2026.07-red" alt="arXiv Badge"></a></li>
<li><i><b>CoMem: Context Management with a Decoupled Long-Context Model</b></i>, Zhang et al., <a href="https://arxiv.org/abs/2605.30842" target="_blank"><img src="https://img.shields.io/badge/arXiv-2026.05-red" alt="arXiv Badge"></a></li>
<li><i><b>Stop When Memory Suffices: Evidence-Conditioned Progressive Execution for LLM Agents</b></i>, Lin et al., <a href="https://arxiv.org/abs/2608.01285" target="_blank"><img src="https://img.shields.io/badge/arXiv-2026.08-red" alt="arXiv Badge"></a></li>
<li><i><b>MESA: Task-Adaptive Multi-Structure Evidence Selection for Long-Horizon Agent Memory</b></i>, Zhao et al., <a href="https://arxiv.org/abs/2608.10108" target="_blank"><img src="https://img.shields.io/badge/arXiv-2026.08-red" alt="arXiv Badge"></a></li>
<li><i><b>AttnCompress: Dynamic Attention-Guided Trajectory Compression for Software Engineering Agents</b></i>, Zeng et al., <a href="https://arxiv.org/abs/2609.08318" target="_blank"><img src="https://img.shields.io/badge/arXiv-2026.09-red" alt="arXiv Badge"></a></li>
<li><i><b>CliffCompaction: Cost-Efficient Compaction for Long-Horizon Coding Agents</b></i>, Nguyen et al., <a href="https://arxiv.org/abs/2609.26779" target="_blank"><img src="https://img.shields.io/badge/arXiv-2026.09-red" alt="arXiv Badge"></a></li>
<li><i><b>Beyond Token Savings: A Systematic Study of Context Compression in LLM Agents</b></i>, Satish et al., <a href="https://arxiv.org/abs/2609.32961" target="_blank"><img src="https://img.shields.io/badge/arXiv-2026.09-red" alt="arXiv Badge"></a></li>
<li><i><b>Persistent Context Graphs for Efficient Memory Compaction in LLM Agents</b></i>, Yang et al., <a href="https://arxiv.org/abs/2609.40118" target="_blank"><img src="https://img.shields.io/badge/arXiv-2026.09-red" alt="arXiv Badge"></a></li>
<li><i><b>AutoCompact: Learning When to Compact Context in Long-Horizon Coding Agents</b></i>, Zhang et al., <a href="https://arxiv.org/abs/2610.02163" target="_blank"><img src="https://img.shields.io/badge/arXiv-2026.10-red" alt="arXiv Badge"></a></li>
<li><i><b>TraceLite: Efficient Trace Reduction for SWE Agents via Optical Compression and Redundancy Removal</b></i>, Xiao et al., <a href="https://arxiv.org/abs/2610.28612" target="_blank"><img src="https://img.shields.io/badge/arXiv-2026.10-red" alt="arXiv Badge"></a></li>
<li><i><b>Compaction Laundering: Provenance Destruction in Context-Compacting Coding Agents</b></i>, Arshan Dabirsiaghi, <a href="https://arxiv.org/abs/2610.29869" target="_blank"><img src="https://img.shields.io/badge/arXiv-2026.10-red" alt="arXiv Badge"></a></li>
<li><i><b>Compact-Bench: Measuring What Context Compaction Costs Long-Horizon Coding Agents</b></i>, Sun et al., <a href="https://arxiv.org/abs/2610.31710" target="_blank"><img src="https://img.shields.io/badge/arXiv-2026.10-red" alt="arXiv Badge"></a></li>
<li><i><b>Rivet: Utility-Preserving Context Control for Repository-Level Coding Agents</b></i>, Pan et al., <a href="https://arxiv.org/abs/2610.34967" target="_blank"><img src="https://img.shields.io/badge/arXiv-2026.10-red" alt="arXiv Badge"></a></li>
<li><i><b>The Hidden Costs of Forgetting: A Study of Trajectory Deletion in Software Engineering Agents</b></i>, Vallecillos-Ruiz et al., <a href="https://arxiv.org/abs/2610.35496" target="_blank"><img src="https://img.shields.io/badge/arXiv-2026.10-red" alt="arXiv Badge"></a></li>
<li><i><b>SUMONE: A Simple and Efficient Summarizer for Plug-and-Play Agent Memory</b></i>, Zhang et al., <a href="https://arxiv.org/abs/2611.06445" target="_blank"><img src="https://img.shields.io/badge/arXiv-2026.11-red" alt="arXiv Badge"></a></li>
<li><i><b>Context Has a Price: Adding and Removing Context for LLM Coding Agents under Prefix Caching</b></i>, Yang et al., <a href="https://arxiv.org/abs/2611.22238" target="_blank"><img src="https://img.shields.io/badge/arXiv-2026.11-red" alt="arXiv Badge"></a></li>
<li><i><b>CompAct-Bench: A Benchmark for Working-Context Compaction in Long-Horizon Agent Tasks</b></i>, Chen et al., <a href="https://arxiv.org/abs/2611.25673" target="_blank"><img src="https://img.shields.io/badge/arXiv-2026.11-red" alt="arXiv Badge"></a></li>
</ul>

### Web & GUI Agents

Web agents face **heterogeneous observations** — HTML, screenshots, and DOM trees that need domain-specific compression.

<ul>
<li><i><b>BlinkAgent: Rethinking On-Device VLM Inference for Low-Latency Mobile GUI Agents</b></i>, Choi et al., <a href="https://arxiv.org/abs/2612.26032" target="_blank"><img src="https://img.shields.io/badge/arXiv-2026.12-red" alt="arXiv Badge"></a></li>
<li><i><b>ColorGUI Technical Report: A Robust Real-Device Mobile GUI Agent Built on Model-Harness Co-Evolution</b></i>, Wang et al., <a href="https://arxiv.org/abs/2612.18323" target="_blank"><img src="https://img.shields.io/badge/arXiv-2026.12-red" alt="arXiv Badge"></a>
    <a href="https://github.com/MadeAgents/ColorGUI" target="_blank"><img src="https://img.shields.io/github/stars/MadeAgents/ColorGUI.svg?style=social" alt="GitHub stars"></a></li>
<li><i><b>Screenshot or Text Memory for GUI Agents? Public Benchmarks Almost Never Test When Pixels Matter</b></i>, Luo et al., <a href="https://arxiv.org/abs/2612.16433" target="_blank"><img src="https://img.shields.io/badge/arXiv-2026.12-red" alt="arXiv Badge"></a></li>
<li><i><b>AgentFold: Long-Horizon Web Agents with Proactive Context Management</b></i>, Ye et al., <a href="https://arxiv.org/abs/2510.24699" target="_blank"><img src="https://img.shields.io/badge/ICLR-2026-blue" alt="ICLR Badge"></a></li>
<li><i><b>ReSum: Unlocking Long-Horizon Search Intelligence via Context Summarization</b></i>, Wu et al., <a href="https://arxiv.org/abs/2509.13313" target="_blank"><img src="https://img.shields.io/badge/arXiv-2026-red" alt="arXiv Badge"></a></li>
<li><i><b>Learning to Contextualize Web Pages for Enhanced Decision Making by LLM Agents</b></i> (LCoW), Lee et al., <a href="https://arxiv.org/abs/2503.10689" target="_blank"><img src="https://img.shields.io/badge/arXiv-2025.03-red" alt="arXiv Badge"></a></li>
<li><i><b>PAL-UI: Planning with Active Look-back for Vision-Based GUI Agents</b></i>, Liu et al., <a href="https://arxiv.org/abs/2510.00413" target="_blank"><img src="https://img.shields.io/badge/arXiv-2025.10-red" alt="arXiv Badge"></a></li>
<li><i><b>WebClipper: Efficient Evolution of Web Agents with Graph-based Trajectory Pruning</b></i>, Wang et al., <a href="https://arxiv.org/abs/2602.12852" target="_blank"><img src="https://img.shields.io/badge/arXiv-2026.02-red" alt="arXiv Badge"></a></li>
<li><i><b>A Real-World WebAgent with Planning, Long Context Understanding, and Program Synthesis</b></i> (HTML-T5), Gur et al., <a href="https://arxiv.org/abs/2307.12856" target="_blank"><img src="https://img.shields.io/badge/ICLR-2024_(Oral)-blue" alt="ICLR Badge"></a></li>
<li><i><b>WebArena: A Realistic Web Environment for Building Autonomous Agents</b></i>, Zhou et al., <a href="https://arxiv.org/abs/2307.13854" target="_blank"><img src="https://img.shields.io/badge/ICLR-2024-blue" alt="ICLR Badge"></a></li>
<li><i><b>OCR-Memory: Optical Context Retrieval for Long-Horizon Agent Memory</b></i>, Li et al., <a href="https://arxiv.org/abs/2604.26622" target="_blank"><img src="https://img.shields.io/badge/arXiv-2026.04-red" alt="arXiv Badge"></a></li>
<li><i><b>AgentProg: Empowering Long-Horizon GUI Agents with Program-Guided Context Management</b></i>, Tian et al., <a href="https://arxiv.org/abs/2512.10371" target="_blank"><img src="https://img.shields.io/badge/arXiv-2025.12-red" alt="arXiv Badge"></a></li>
<li><i><b>ZipRL: Adaptive Multi-Turn Context Compression with Hindsight Response Replay</b></i>, Hu et al., <a href="https://arxiv.org/abs/2605.28069" target="_blank"><img src="https://img.shields.io/badge/arXiv-2026.05-red" alt="arXiv Badge"></a></li>
<li><i><b>MemGUI-Agent: An End-to-End Long-Horizon Mobile GUI Agent with Proactive Context Management</b></i>, Liu et al., <a href="https://arxiv.org/abs/2606.19926" target="_blank"><img src="https://img.shields.io/badge/arXiv-2026.06-red" alt="arXiv Badge"></a></li>
<li><i><b>Stop When Memory Suffices: Evidence-Conditioned Progressive Execution for LLM Agents</b></i>, Lin et al., <a href="https://arxiv.org/abs/2608.01285" target="_blank"><img src="https://img.shields.io/badge/arXiv-2026.08-red" alt="arXiv Badge"></a></li>
<li><i><b>Pack Light, CarryOn: Building Object-Oriented Context for Long-Horizon Agents</b></i>, Lu et al., <a href="https://arxiv.org/abs/2610.18784" target="_blank"><img src="https://img.shields.io/badge/arXiv-2026.10-red" alt="arXiv Badge"></a></li>
<li><i><b>ECHOES: Seeing Beyond the Current Image via Recursive History Compression and Privileged On-Policy Distillation</b></i>, Guo et al., <a href="https://arxiv.org/abs/2610.22408" target="_blank"><img src="https://img.shields.io/badge/arXiv-2026.10-red" alt="arXiv Badge"></a></li>
<li><i><b>STP-GUI: Spatially-Aware Token Pruning for Efficient Web-GUI Agents</b></i>, Wang et al., <a href="https://arxiv.org/abs/2610.20390" target="_blank"><img src="https://img.shields.io/badge/arXiv-2026.10-red" alt="arXiv Badge"></a></li>
</ul>

### Research & Deep-Search Agents

Research agents need **high recoverability** — the ability to retrieve externalized information accurately over long horizons.

<ul>
<li><i><b>Recoverable Context Compression for Long-Horizon LLM Agents</b></i> (Context Bookmarking), Kim et al., <a href="https://arxiv.org/abs/2612.12493" target="_blank"><img src="https://img.shields.io/badge/AAAI-2027-blue" alt="AAAI Badge"></a></li>
<li><i><b>COMPASS: Enhancing Agent Long-Horizon Reasoning with Evolving Context</b></i>, Wan et al., <a href="https://arxiv.org/abs/2510.08790" target="_blank"><img src="https://img.shields.io/badge/arXiv-2025.10-red" alt="arXiv Badge"></a></li>
<li><i><b>Step-DeepResearch Technical Report</b></i>, Hu et al., <a href="https://arxiv.org/abs/2512.20491" target="_blank"><img src="https://img.shields.io/badge/arXiv-2025.12-red" alt="arXiv Badge"></a></li>
<li><i><b>WebWeaver: Structuring Web-Scale Evidence with Dynamic Outlines for Open-Ended Deep Research</b></i>, Li et al., <a href="https://arxiv.org/abs/2509.13312" target="_blank"><img src="https://img.shields.io/badge/arXiv-2025.09-red" alt="arXiv Badge"></a></li>
<li><i><b>ContextBudget: Budget-Aware Context Management for Long-Horizon Search Agents</b></i>, Wu et al., <a href="https://arxiv.org/abs/2604.01664" target="_blank"><img src="https://img.shields.io/badge/arXiv-2026.04-red" alt="arXiv Badge"></a></li>
<li><i><b>ReSum: Unlocking Long-Horizon Search Intelligence via Context Summarization</b></i>, Wu et al., <a href="https://arxiv.org/abs/2509.13313" target="_blank"><img src="https://img.shields.io/badge/arXiv-2026-red" alt="arXiv Badge"></a></li>
<li><i><b>Improving the Efficiency of LLM Agent Systems through Trajectory Reduction</b></i> (BACM), Xiao et al., <a href="https://arxiv.org/abs/2509.23586" target="_blank"><img src="https://img.shields.io/badge/FSE-2026-blue" alt="FSE Badge"></a></li>
<li><i><b>LongSeeker: Elastic Context Orchestration for Long-Horizon Search Agents</b></i>, Lu et al., <a href="https://arxiv.org/abs/2605.05191" target="_blank"><img src="https://img.shields.io/badge/arXiv-2026.05-red" alt="arXiv Badge"></a></li>
<li><i><b>ACM: Agentic Context Management for Long Horizon Tasks</b></i>, Li et al., <a href="https://arxiv.org/abs/2607.23809" target="_blank"><img src="https://img.shields.io/badge/arXiv-2026.07-red" alt="arXiv Badge"></a></li>
<li><i><b>Context Compression Is Not One Thing: Readable Symbolic Re-expression vs. Coherent Summary at Matched Budget</b></i>, Bei et al., <a href="https://arxiv.org/abs/2606.14875" target="_blank"><img src="https://img.shields.io/badge/arXiv-2026.06-red" alt="arXiv Badge"></a></li>
<li><i><b>Learning Agent-Compatible Context Management for Long-Horizon Tasks</b></i>, Yi et al., <a href="https://arxiv.org/abs/2605.30785" target="_blank"><img src="https://img.shields.io/badge/arXiv-2026.05-red" alt="arXiv Badge"></a></li>
<li><i><b>ZipRL: Adaptive Multi-Turn Context Compression with Hindsight Response Replay</b></i>, Hu et al., <a href="https://arxiv.org/abs/2605.28069" target="_blank"><img src="https://img.shields.io/badge/arXiv-2026.05-red" alt="arXiv Badge"></a></li>
<li><i><b>Context Language Models</b></i>, Shao et al., <a href="https://arxiv.org/abs/2609.37725" target="_blank"><img src="https://img.shields.io/badge/arXiv-2026.09-red" alt="arXiv Badge"></a></li>
<li><i><b>Pack Light, CarryOn: Building Object-Oriented Context for Long-Horizon Agents</b></i>, Lu et al., <a href="https://arxiv.org/abs/2610.18784" target="_blank"><img src="https://img.shields.io/badge/arXiv-2026.10-red" alt="arXiv Badge"></a></li>
<li><i><b>SUMONE: A Simple and Efficient Summarizer for Plug-and-Play Agent Memory</b></i>, Zhang et al., <a href="https://arxiv.org/abs/2611.06445" target="_blank"><img src="https://img.shields.io/badge/arXiv-2026.11-red" alt="arXiv Badge"></a></li>
<li><i><b>Tools Need Not Speak in Text: Latent Context Compression for Agents</b></i> (Coca-Cola), Liu et al., <a href="https://arxiv.org/abs/2611.06500" target="_blank"><img src="https://img.shields.io/badge/arXiv-2026.11-red" alt="arXiv Badge"></a>
    <a href="https://github.com/THU-Agent/Coca-cola" target="_blank"><img src="https://img.shields.io/github/stars/THU-Agent/Coca-cola.svg?style=social" alt="GitHub stars"></a></li>
<li><i><b>QRAE: Query-Relevant Attention Entropy for Context Compression in DeepSearch Agents</b></i>, Tan et al., <a href="https://arxiv.org/abs/2611.07976" target="_blank"><img src="https://img.shields.io/badge/arXiv-2026.11-red" alt="arXiv Badge"></a></li>
<li><i><b>Forget Freely, Grep Later: Lossless, Index-Free Memory for Long-Horizon LLM Agents</b></i> (GrepMem), Yang et al., <a href="https://arxiv.org/abs/2611.25123" target="_blank"><img src="https://img.shields.io/badge/arXiv-2026.11-red" alt="arXiv Badge"></a></li>
</ul>

### Multi-Agent Systems

Multi-agent settings face unique challenges: inter-agent communication bandwidth, shared memory compression, and coordination overhead.

<ul>
<li><i><b>GateTree: Gated Context Sharing for Adaptive Multi-Agent Collaboration</b></i>, Han et al., <a href="https://arxiv.org/abs/2612.30161" target="_blank"><img src="https://img.shields.io/badge/ICLR-2027-blue" alt="ICLR Badge"></a>
    <a href="https://github.com/hanshenmesen/GateTree" target="_blank"><img src="https://img.shields.io/github/stars/hanshenmesen/GateTree.svg?style=social" alt="GitHub stars"></a></li>
<li><i><b>What Gets Lost in a Handoff? Query Awareness and Information Reuse Across Questions</b></i>, Zheng et al., <a href="https://arxiv.org/abs/2612.16320" target="_blank"><img src="https://img.shields.io/badge/ECIR-2027_(Short)-blue" alt="ECIR Badge"></a>
    <a href="https://github.com/FabioZheng/handoff-information-reuse" target="_blank"><img src="https://img.shields.io/github/stars/FabioZheng/handoff-information-reuse.svg?style=social" alt="GitHub stars"></a></li>
<li><i><b>Harness/Model Co-Design at the Architectural Level via Programmable Latent Context</b></i> (Activation Contexts), Ngom &amp; Kraska, <a href="https://arxiv.org/abs/2612.15697" target="_blank"><img src="https://img.shields.io/badge/arXiv-2026.12-red" alt="arXiv Badge"></a></li>
<li><i><b>AOI: Context-Aware Multi-Agent Operations via Dynamic Scheduling and Hierarchical Memory Compression</b></i>, Bai et al., <a href="https://arxiv.org/abs/2512.13956" target="_blank"><img src="https://img.shields.io/badge/arXiv-2026-red" alt="arXiv Badge"></a></li>
<li><i><b>Q-KVComm: Efficient Multi-Agent Communication Via Adaptive KV Cache Compression</b></i>, Kriuk & Ng, <a href="https://arxiv.org/abs/2512.17914" target="_blank"><img src="https://img.shields.io/badge/ICMSCI-2026-blue" alt="ICMSCI Badge"></a></li>
<li><i><b>Cross-Modal Memory Compression for Efficient Multi-Agent Debate</b></i> (DebateOCR), Wu et al., <a href="https://arxiv.org/abs/2602.00454" target="_blank"><img src="https://img.shields.io/badge/arXiv-2026.02-red" alt="arXiv Badge"></a></li>
<li><i><b>ContextEvolve: Multi-Agent Context Compression for Systems Code Optimization</b></i>, Su et al., <a href="https://arxiv.org/abs/2602.02597" target="_blank"><img src="https://img.shields.io/badge/arXiv-2026.02-red" alt="arXiv Badge"></a></li>
<li><i><b>Self-Compression of Chain-of-Thought via Multi-Agent Reinforcement Learning</b></i> (SCMA), Chen et al., <a href="https://arxiv.org/abs/2601.21919" target="_blank"><img src="https://img.shields.io/badge/arXiv-2026.01-red" alt="arXiv Badge"></a></li>
<li><i><b>EvoDS: Self-Evolving Autonomous Data Science Agent with Skill Learning and Context Management</b></i>, Yang et al., <a href="https://arxiv.org/abs/2606.03841" target="_blank"><img src="https://img.shields.io/badge/arXiv-2026.06-red" alt="arXiv Badge"></a></li>
<li><i><b>Fictional Worldbuilding: Multi-Agent LLM Collaboration with Hierarchical Context Compression and Iterative Review</b></i>, Chen et al., <a href="https://arxiv.org/abs/2607.09403" target="_blank"><img src="https://img.shields.io/badge/arXiv-2026.07-red" alt="arXiv Badge"></a></li>
<li><i><b>LatCom: Cross-Agent Latent Compression for Efficient Multi-Agent Collaboration</b></i>, Zhang et al., <a href="https://arxiv.org/abs/2609.37017" target="_blank"><img src="https://img.shields.io/badge/arXiv-2026.09-red" alt="arXiv Badge"></a></li>
<li><i><b>Context Language Models</b></i>, Shao et al., <a href="https://arxiv.org/abs/2609.37725" target="_blank"><img src="https://img.shields.io/badge/arXiv-2026.09-red" alt="arXiv Badge"></a></li>
<li><i><b>LatComm: Reusable Context Compression for Latent Communication between Large Language Models</b></i>, Lin et al., <a href="https://arxiv.org/abs/2610.26840" target="_blank"><img src="https://img.shields.io/badge/arXiv-2026.10-red" alt="arXiv Badge"></a></li>
</ul>

---

## 📊 Evaluation & Benchmarks

Our survey proposes a four-dimensional evaluation metric system **Q = (D, R, P, O)**:

| Dimension | Description |
|-----------|-------------|
| **D (Density)** | Information density after compression |
| **R (Recoverability)** | Ability to retrieve externalized information |
| **P (Error Propagation)** | How compression errors compound over steps |
| **O (Overhead)** | Computational cost of the compression itself |

<b>Relevant Benchmarks and Evaluation</b>

<ul>
<li><i><b>Self-Induced Livelock in LLM Agent Harnesses</b></i>, Xu et al., <a href="https://arxiv.org/abs/2612.29384" target="_blank"><img src="https://img.shields.io/badge/arXiv-2026.12-red" alt="arXiv Badge"></a></li>
<li><i><b>Testing Context Compression for Long AI Agent Runs: An Evidence-Retention Benchmark</b></i>, Anton Sokolov, <a href="https://arxiv.org/abs/2612.22551" target="_blank"><img src="https://img.shields.io/badge/arXiv-2026.12-red" alt="arXiv Badge"></a></li>
<li><i><b>Let Me Check: Reviewing and Revising LLM Constraints After Context Compaction</b></i>, Kai Zheng, <a href="https://arxiv.org/abs/2612.21553" target="_blank"><img src="https://img.shields.io/badge/arXiv-2026.12-red" alt="arXiv Badge"></a></li>
<li><i><b>Screenshot or Text Memory for GUI Agents? Public Benchmarks Almost Never Test When Pixels Matter</b></i>, Luo et al., <a href="https://arxiv.org/abs/2612.16433" target="_blank"><img src="https://img.shields.io/badge/arXiv-2026.12-red" alt="arXiv Badge"></a></li>
<li><i><b>CATCH: Counterfactual Assessment of Trajectory Context Handling for Long-Horizon Agents</b></i>, Chen et al., <a href="https://arxiv.org/abs/2612.15367" target="_blank"><img src="https://img.shields.io/badge/AAAI-2027-blue" alt="AAAI Badge"></a></li>
<li><i><b>Remembering Is Not Being Right: Long-Horizon Agents Hold State but Do Not Check It</b></i>, Wang et al., <a href="https://arxiv.org/abs/2612.11030" target="_blank"><img src="https://img.shields.io/badge/arXiv-2026.12-red" alt="arXiv Badge"></a>
    <a href="https://github.com/R0k1e/vendor-onboarding" target="_blank"><img src="https://img.shields.io/github/stars/R0k1e/vendor-onboarding.svg?style=social" alt="GitHub stars"></a></li>
<li><i><b>WebArena: A Realistic Web Environment for Building Autonomous Agents</b></i>, Zhou et al., <a href="https://arxiv.org/abs/2307.13854" target="_blank"><img src="https://img.shields.io/badge/ICLR-2024-blue" alt="ICLR Badge"></a></li>
<li><i><b>AgentBench: Evaluating LLMs as Agents</b></i>, Liu et al., <a href="https://arxiv.org/abs/2308.03688" target="_blank"><img src="https://img.shields.io/badge/ICLR-2024-blue" alt="ICLR Badge"></a></li>
<li><i><b>MCP-Bench: Benchmarking Tool-Using LLM Agents with Complex Real-World Tasks via MCP Servers</b></i>, Wang et al., <a href="https://arxiv.org/abs/2508.20453" target="_blank"><img src="https://img.shields.io/badge/arXiv-2025.08-red" alt="arXiv Badge"></a></li>
<li><i><b>What Eviction Destroys: A Restore-Counterfactual Audit of Forgetting in Agent Memory</b></i>, Chen Shen, <a href="https://arxiv.org/abs/2609.08279" target="_blank"><img src="https://img.shields.io/badge/arXiv-2026.09-red" alt="arXiv Badge"></a></li>
<li><i><b>Correct Now, Insufficient Later: Auditing Update Sufficiency in Context Compression</b></i>, Guangzhe Zhang, <a href="https://arxiv.org/abs/2609.20045" target="_blank"><img src="https://img.shields.io/badge/arXiv-2026.09-red" alt="arXiv Badge"></a></li>
<li><i><b>Beyond Token Savings: A Systematic Study of Context Compression in LLM Agents</b></i>, Satish et al., <a href="https://arxiv.org/abs/2609.32961" target="_blank"><img src="https://img.shields.io/badge/arXiv-2026.09-red" alt="arXiv Badge"></a></li>
<li><i><b>GACC-Bench: Benchmarking Goal-Adaptive Context Compression Ability across Large Language Models</b></i>, Liu et al., <a href="https://arxiv.org/abs/2610.21893" target="_blank"><img src="https://img.shields.io/badge/arXiv-2026.10-red" alt="arXiv Badge"></a></li>
<li><i><b>KEEP-Bench: Evaluating Evidence Preservation in Context Compression</b></i>, Man et al., <a href="https://arxiv.org/abs/2610.26827" target="_blank"><img src="https://img.shields.io/badge/arXiv-2026.10-red" alt="arXiv Badge"></a></li>
<li><i><b>Compact-Bench: Measuring What Context Compaction Costs Long-Horizon Coding Agents</b></i>, Sun et al., <a href="https://arxiv.org/abs/2610.31710" target="_blank"><img src="https://img.shields.io/badge/arXiv-2026.10-red" alt="arXiv Badge"></a></li>
<li><i><b>The Hidden Costs of Forgetting: A Study of Trajectory Deletion in Software Engineering Agents</b></i>, Vallecillos-Ruiz et al., <a href="https://arxiv.org/abs/2610.35496" target="_blank"><img src="https://img.shields.io/badge/arXiv-2026.10-red" alt="arXiv Badge"></a></li>
<li><i><b>Do Agents Still Follow the Rules? Benchmarking Rule Compliance under Agent Context Compaction</b></i> (ARCBench), Zha et al., <a href="https://arxiv.org/abs/2611.03223" target="_blank"><img src="https://img.shields.io/badge/arXiv-2026.11-red" alt="arXiv Badge"></a></li>
<li><i><b>Context Has a Price: Adding and Removing Context for LLM Coding Agents under Prefix Caching</b></i>, Yang et al., <a href="https://arxiv.org/abs/2611.22238" target="_blank"><img src="https://img.shields.io/badge/arXiv-2026.11-red" alt="arXiv Badge"></a></li>
<li><i><b>CompAct-Bench: A Benchmark for Working-Context Compaction in Long-Horizon Agent Tasks</b></i>, Chen et al., <a href="https://arxiv.org/abs/2611.25673" target="_blank"><img src="https://img.shields.io/badge/arXiv-2026.11-red" alt="arXiv Badge"></a></li>
<li><i><b>Letting Models Manage Their Own Context: Where We Stand</b></i>, Devoto et al., <a href="https://arxiv.org/abs/2611.34147" target="_blank"><img src="https://img.shields.io/badge/arXiv-2026.11-red" alt="arXiv Badge"></a></li>
<li><i><b>DC-Bench: Does Agent Memory Keep What Decisions Depend On?</b></i>, Oks et al., <a href="https://arxiv.org/abs/2612.01503" target="_blank"><img src="https://img.shields.io/badge/arXiv-2026.12-red" alt="arXiv Badge"></a></li>
</ul>

---

## 🔮 Future Directions

1. **Compression–Retrieval Boundary** — When to compress in-context vs. externalize and retrieve?
2. **Recoverable Compression** — Compression with guaranteed information recoverability
3. **Multi-Agent Compression** — Efficient shared context compression across agent teams
4. **End-to-End Training** — Learning compression policies jointly with agent objectives
5. **Domain-Specific Methods** — Tailored compression for code, web, research domains
6. **Standardized Benchmarks** — Unified evaluation for agent context compression

---

## 🤝 Contributing

We welcome contributions! Please follow these guidelines:

1. **Fork** the repository
2. **Create** a feature branch
3. **Add** relevant papers with proper formatting
4. **Submit** a pull request with a clear description

### Paper Formatting Guidelines

```markdown
<li><i><b>Paper Title</b></i>, Author et al., <a href="URL" target="_blank"><img src="https://img.shields.io/badge/SOURCE-YEAR.MM-COLOR" alt="SOURCE Badge"></a></li>
```

### Badge Colors
- ![arXiv Badge](https://img.shields.io/badge/arXiv-red) `red` for arXiv papers
- ![Conference Badge](https://img.shields.io/badge/Conference-blue) `blue` for conference/journal papers
- ![OpenReview Badge](https://img.shields.io/badge/OpenReview-orange) `orange` for OpenReview submissions
- ![GitHub Badge](https://img.shields.io/badge/GitHub-white) `white` for GitHub repositories

---

## 📄 License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

---

## 📑 Citation

If you find this survey helpful in your research, please consider citing:

```bibtex
@article{202605.2065,
	doi = {10.20944/preprints202605.2065.v1},
	url = {https://doi.org/10.20944/preprints202605.2065.v1},
	year = 2026,
	month = {May},
	publisher = {Preprints},
	author = {Yifei Wang and Ziteng Wang and Yuling Shi and Silin Chen and Xinrui Wang and Yueqi Wang and Beijun Shen and Linjing Li and Xiaodong Gu and Julian McAuley and Daniel Dajun Zeng},
	title = {Context Compression for LLM Agents: A Survey of Methods, Failure Modes, and Evaluation},
	journal = {Preprints}
}
```

---

**Star ⭐ this repository if you find it helpful!**

This repository is actively maintained and we **keep updating** it with the latest work on context compression for LLM agents. Contributions are very welcome — feel free to open an issue or pull request!

---

## ⭐ Star History

<p align="center">
  <a href="https://star-history.com/#YerbaPage/Awesome-Agent-Context-Compression&Date">
    <img src="https://api.star-history.com/svg?repos=YerbaPage/Awesome-Agent-Context-Compression&type=Date" alt="Star History Chart" width="70%" />
  </a>
</p>

---


