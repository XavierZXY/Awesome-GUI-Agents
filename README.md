# Awesome-GUI-Agents

A curated list of research papers, model architectures, training paradigms, and evaluation benchmarks for **Graphical User Interface (GUI) Agents**. This repository tracks the evolution from conversational LLMs to active agents capable of autonomous cross-application task execution.

---

## 📑 Table of Contents

* [Core Paradigms & Evolution](https://www.google.com/search?q=%23-core-paradigms--evolution)
* [Key Models & Architectures](https://www.google.com/search?q=%23-key-models--architecture-innovation)
* [Training Paradigms](https://www.google.com/search?q=%23-training-paradigms)
* [Memory Mechanisms](https://www.google.com/search?q=%23-memory-mechanisms)
* [Benchmarks & Evaluation](https://www.google.com/search?q=%23-benchmarks--evaluation)
* [Integration & Protocols (MCP)](https://www.google.com/search?q=%23-integration--protocols-mcp)
* [Security & Safety](https://www.google.com/search?q=%23-security--safety)
* [2026 Trends](https://www.google.com/search?q=%23-2026-technology-trends)

---

## 🧠 Core Paradigms & Evolution

Modern GUI Agents follow a standardized closed-loop process to bridge natural language and digital actions:

1. **Perception**: Parsing screen states via visual encoders (ViT) or Accessibility APIs.
2. **Reasoning**: Intent understanding and state verification using Chain-of-Thought (CoT).
3. **Planning**: Task decomposition into sub-goals.
4. **Acting**: Executing actions via mouse, keyboard, or system APIs.

### Evolutionary Path

* **2024 (Modular)**: Reliance on predefined workflows and external tools (OCR/UI detectors). These were often fragile in Out-of-Distribution (OOD) scenarios.
* **2025-2026 (End-to-End)**: Transition to native multi-modal agents (e.g., UI-TARS-2) that map pixels directly to action sequences with high adaptability.

---

## 🏗️ Key Models & Architecture Innovation

### Dedicated GUI Foundation Models

| Model | Entity (Date) | Core Features | SOTA Highlights |
| --- | --- | --- | --- |
| **UI-TARS-2** | ByteDance (2025/09) | Data flywheel, Multi-turn RL | AndroidWorld: 73.3; OSWorld: 47.5 |
| **GUI-Owl** | Tongyi Lab (2025/08) | Native end-to-end MLLM | Covers 10+ GUI benchmarks |
| **Ferret-UI Lite** | Apple (2025/09) | 3B compact agent for on-device use | 91.6% Grounding accuracy |
| **Kimi K2.5** | Moonshot AI (2026/01) | Ultra-long context, Office suite support | #1 on OSWorld (63.3%) |

### Hierarchical Architectures

* **CODA (Cerebrum-Cerebellum)**: Inspired by the human brain, this framework decouples high-level planning ("Cerebrum") from precise UI action execution ("Cerebellum") to reduce context burden and improve data efficiency.

---

## ⚙️ Training Paradigms

The field has shifted from static **Behavioral Cloning** to **Online Reinforcement Learning (RL)**.

* **Data Flywheel**: UI-TARS-2 utilizes model-generated trajectories for rejection sampling and interactive annotation, scaling data quality without heavy manual labor.
* **Process Reward Models (PRM)**: Provides feedback for individual reasoning steps rather than just the final outcome.
* **Trajectory-aware Relative Policy Optimization (TRPO)**: Aligns agent behavior with human preferences in dynamic environments.

---

## 💾 Memory Mechanisms

To solve "Long-horizon Task Collapse," agents now incorporate episodic and hierarchical memory.

* **History-Aware Reasoning (HAR)**: Encourages self-reflection on past errors to maintain stability in complex interaction chains.
* **Visual working memory ([TickCUA](https://arxiv.org/abs/2612.44286))**: Store a visual key while an alert is visible, then match it to the correct row after the list is sorted. Reversing the alert order tests whether the agent can make different clicks on the same final screen.
* **UI-Mem Hierarchy**:
* **High-level Workflows**: Global task strategies (e.g., "Send Email").
* **Mid-level Skills**: Atomic operations like "Fill Form".
* **Failure Modes**: Records traps to avoid in future attempts.



The memory-augmented policy can be represented as:

$$\pi_{mem}(a_t|s_t, h_t, \mathcal{M}) = f(s_t, h_t, \text{Retrieve}(\mathcal{M}, g))$$

Where $s_t$ is the state, $h_t$ is the history, $\mathcal{M}$ is the memory template, and $g$ is the current sub-goal.

---

## 📊 Benchmarks & Evaluation

| Benchmark | Environment | Focus |
| --- | --- | --- |
| **OSWorld** | Ubuntu/Windows VM | Complex software (Chrome, GIMP, etc.) |
| **AndroidWorld** | Android Simulator | Dynamic interaction and exploration |
| **MemGUI-Bench** | Mobile GUI | Long-term memory & cross-app information retention |
| **ProBench** | Mobile GUI | Process-related assessment (step-by-step accuracy) |

---

## 🔌 Integration & Protocols: MCP

The **Model Context Protocol (MCP)** by Anthropic has become the "USB-C" for AI agent connectivity.

* **Unified Interface**: Connects agents to GitHub, Slack, Google Drive, and more without custom glue code.
* **Code Execution**: Agents interact with MCP servers by generating execution code rather than loading massive tool definitions into the context window.
* **Privacy**: Keeps intermediate calculations in the execution environment, only syncing necessary results to the model.

---

## 🛡️ Security & Safety

As GUI agents gain system-level control, they face new attack vectors:

* **AEIA (Active Environment Injection)**: Malicious UI elements inducing unintended actions.
* **Indirect Prompt Injection**: Using web content to override user instructions.
* **MEXTRA**: Extracting private info (API keys) from the agent's long-term memory.

**Defensive Strategies**:

* **RTBAS Framework**: Intercepts suspicious tool calls using information flow control.
* **Takeover Mode**: Mandatory human intervention for high-risk actions like payments.

---

## 🚀 2026 Technology Trends

1. **Multi-Agent Orchestration**: Moving from monolithic agents to specialized teams (Manager, Worker, Reflector) to reduce hallucinations.
2. **Agent FinOps**: Optimizing costs by dynamically routing tasks to differently sized models (e.g., 3B for simple UI clicks vs. 72B for logic chains).
3. **Virtual Interns**: Platforms like **Manus AI** where agents plan and deliver results autonomously while humans act as "Supervisors".

---

需要我为您生成这些顶级模型的具体 GitHub 仓库链接列表吗？
