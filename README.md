<div align="center">

# Agent Workflows: Architecture, Frameworks, and Optimization

Yuyang Cheng<sup>1,*</sup>, Yijin Wang<sup>2,*</sup>, Changwei Peng<sup>2,*</sup>, Jindong Li<sup>1</sup>, Chenwei Xu<sup>3</sup>, Shang Sun<sup>4</sup>, Jiacheng Xian<sup>5</sup>,
Regina Zhang<sup>6</sup>, Bo Xiong<sup>7</sup>, Jiahong Liu<sup>8</sup>, Yong Zhao<sup>2</sup>, Menglin Yang<sup>1,†</sup>, Irwin King<sup>8</sup>

<sup>1</sup>The Hong Kong University of Science and Technology (Guangzhou)
<sup>2</sup>Sichuan University
<sup>3</sup>Southeast University
<sup>4</sup>Southwest Jiaotong University
<sup>5</sup>Independent Researcher
<sup>6</sup>Yale University
<sup>7</sup>Iowa State University
<sup>8</sup>The Chinese University of Hong Kong

<sup>*</sup>Equal contribution &nbsp;&nbsp; <sup>†</sup>Corresponding author

⭐ If you find this survey helpful, please star this repository! ⭐

</div>

---

## <a id="about"></a><picture><source media="(prefers-color-scheme: dark)" srcset="assets/readme/icons/about-dark.svg"><img src="assets/readme/icons/about-light.svg" width="35" align="top"></picture> About the Survey

As LLM agents take on more complex tasks, how reliably they finish those tasks depends more and
more on **workflow design**. This survey studies **agent workflows**, which we define as task processes that organize the activities of one or more LLM-based agents toward an intended outcome. We cover both predefined and adaptive workflows, with single or multiple agents.

We connect three questions that are usually studied separately:

| <a href="#architecture"><picture><source media="(prefers-color-scheme: dark)" srcset="assets/readme/icons/architecture-dark.svg"><img src="assets/readme/icons/architecture-light.svg" width="20" align="top"></picture> Architecture</a> | <a href="#frameworks"><picture><source media="(prefers-color-scheme: dark)" srcset="assets/readme/icons/frameworks-dark.svg"><img src="assets/readme/icons/frameworks-light.svg" width="20" align="top"></picture> Frameworks</a> | <a href="#optimization"><picture><source media="(prefers-color-scheme: dark)" srcset="assets/readme/icons/optimization-dark.svg"><img src="assets/readme/icons/optimization-light.svg" width="20" align="top"></picture> Optimization</a> |
|:---:|:---:|:---:|
| How are agent workflows **structured**? | What software **supports building** them? | How can they be **optimized**? |




## <a id="highlight"></a><picture><source media="(prefers-color-scheme: dark)" srcset="assets/readme/icons/highlight-dark.svg"><img src="assets/readme/icons/highlight-light.svg" width="35" align="top"></picture> Highlight

- **[A layered architecture.](#architecture)** We separate *agent execution*, *workflow orchestration*, and
  *runtime coordination*, and combine them into a layered stack with governance across all layers.
- **[A large framework comparison.](#framework-comparison)** We define **30 capability criteria** across **10 dimensions** and apply them to **32 frameworks and platforms** across four construction paradigms.
- **[Application-driven design.](#applications)** We identify **five requirement dimensions** and **three workflow forms**
  to guide workflow design, framework selection, and evaluation.
- **[Optimization with costs in view.](#optimization)** We relate optimization methods to their objectives and the
  workflow components they change, weighing reported gains against optimization and execution costs.
- **[Open challenges.](#open-challenges)** We outline research questions in long-horizon reliability, scalable multi-agent collaboration, and execution across system boundaries.


<p align="center"><img src="assets/fig1.png" width="70%" alt="Organization of the survey"></p>

## <picture><source media="(prefers-color-scheme: dark)" srcset="assets/readme/icons/outline-dark.svg"><img src="assets/readme/icons/outline-light.svg" width="35" align="top"></picture> Outline

<div align="center">

<table>
  <tr>
    <td align="center">
      ✦ &nbsp; EXPLORE SECTIONS &nbsp; ✦
    </td>
  </tr>
  <tr>
    <td align="center">
      <a href="#background">§&nbsp;Background</a>&nbsp;&nbsp;·
      <a href="#architecture">§&nbsp;Architecture</a>&nbsp;&nbsp;·
      <a href="#frameworks">§&nbsp;Frameworks</a>&nbsp;&nbsp;·
      <a href="#framework-comparison">§&nbsp;Framework&nbsp;Comparison</a>
      <br>
      <a href="#applications">§&nbsp;Applications</a>&nbsp;&nbsp;·
      <a href="#optimization">§&nbsp;Optimization</a>&nbsp;&nbsp;·
      <a href="#open-challenges">§&nbsp;Open&nbsp;Challenges</a>
    </td>
  </tr>
</table>

<sub>
<a href="#related-surveys">Related Surveys</a>&nbsp;&nbsp;·
<a href="#contributing">Contributing</a>
</sub>

</div>

## <a id="related-surveys"></a><picture><source media="(prefers-color-scheme: dark)" srcset="assets/readme/icons/related-surveys-dark.svg"><img src="assets/readme/icons/related-surveys-light.svg" width="35" align="top"></picture> Related Surveys

How our scope compares with existing surveys on agents, multi-agent systems, and workflows.

<div align="center">
  <img src="assets/tab1.png" width="80%" alt="Table 1: Comparison of related surveys">
  <p><em>Table 1. Comparison of related surveys.</em></p>
</div>

### 2026

- **Agentic Artificial Intelligence (AI): Architectures, Taxonomies, and Evaluation of Large Language Model Agents** — Arunkumar et al., 2026 · arXiv · [Paper](https://arxiv.org/abs/2601.12560)
- **A survey on the optimization of large language model-based agents** — Du et al., 2026 · CSUR · [Paper](https://doi.org/10.1145/3789261)
- **From Question Answering to Task Completion: A Survey on Agent System and Harness Design** — Guo et al., 2026 · Preprints.org · [Paper](https://doi.org/10.20944/preprints202606.1312.v1)
- **Agent Harness for Large Language Model Agents: A Survey** — Meng et al., 2026 · Preprints.org · [Paper](https://doi.org/10.20944/preprints202604.0428.v3)
- **Code as Agent Harness** — Ning et al., 2026 · arXiv · [Paper](https://arxiv.org/abs/2605.18747)
- **Self-Improvements in Modern Agentic Systems: A Survey** — Ren et al., 2026 · arXiv · [Paper](https://arxiv.org/abs/2607.13104)
- **From Static Templates to Dynamic Runtime Graphs: A Survey of Workflow Optimization for LLM Agents** — Yue et al., 2026 · Findings-EMNLP · [Paper](https://aclanthology.org/2026.findings-emnlp.1393/)
- **Co-Evolution in Agentic Systems: Toward Self-Directed Evolution Beyond Human Design** — Zong et al., 2026 · arXiv · [Paper](https://arxiv.org/abs/2608.10299)

### 2025

- **Agentic AI Frameworks: Architectures, Protocols, and Design Challenges** — Derouiche et al., 2025 · arXiv · [Paper](https://arxiv.org/abs/2508.10146)
- **A survey of agent interoperability protocols: MCP, ACP, A2A, and ANP** — Ehtesham et al., 2025 · arXiv · [Paper](https://arxiv.org/abs/2505.02279)
- **A Review of Prominent Paradigms for LLM-Based Agents: Tool Use, Planning (Including RAG), and Feedback Learning** — Li, 2025 · COLING · [Paper](https://aclanthology.org/2025.coling-main.652/)
- **Multi-Agent Collaboration Mechanisms: A Survey of LLMs** — Tran et al., 2025 · arXiv · [Paper](https://arxiv.org/abs/2501.06322)
- **A survey on AgentOps: Categorization, challenges, and future directions** — Wang et al., 2025 · arXiv · [Paper](https://arxiv.org/abs/2508.02121)
- **The rise and potential of large language model based agents: A survey** — Xi et al., 2025 · Sci China Inf Sci · [Paper](https://doi.org/10.1007/s11432-024-4222-0)
- **A Survey on Agent Workflow – Status and Future** — Yu et al., 2025 · ICAIBD · [Paper](https://doi.org/10.1109/ICAIBD64986.2025.11082076)

### 2024

- **A Survey on LLM-Based Multi-Agent System: Recent Advances and New Frontiers in Application** — Chen et al., 2024 · arXiv · [Paper](https://arxiv.org/abs/2412.17481)
- **Large language model based multi-agents: A survey of progress and challenges** — Guo et al., 2024 · IJCAI · [Paper](https://doi.org/10.24963/ijcai.2024/890)
- **A Survey on LLM-Based Multi-Agent Systems: Workflow, Infrastructure, and Challenges** — Li et al., 2024 · Vicinagearth · [Paper](https://doi.org/10.1007/s44336-024-00009-2)
- **A survey on large language model based autonomous agents** — Wang et al., 2024 · Front. Comput. Sci. · [Paper](https://doi.org/10.1007/s11704-024-40231-1)


---

## <a id="background"></a><picture><source media="(prefers-color-scheme: dark)" srcset="assets/readme/icons/background-dark.svg"><img src="assets/readme/icons/background-light.svg" width="35" align="top"></picture> Background: Workflow Paradigms

Agent workflows build on a long history of organizing work.

<div align="center">
  <img src="assets/fig2.png" width="80%" alt="Figure 2: Five workflow paradigms">
  <p><em>Figure 2. Five representative workflow paradigms, their main emphases, and selected works.</em></p>
</div>

---

## <a id="architecture"></a><picture><source media="(prefers-color-scheme: dark)" srcset="assets/readme/icons/architecture-dark.svg"><img src="assets/readme/icons/architecture-light.svg" width="35" align="top"></picture> Architecture

We represent this architecture as the following analytical abstraction, independent of any specific implementation:

$$
\mathcal{W} := \left\langle g, \mathcal{A}, \mathcal{O}, \mathcal{C}, \mathcal{R}, \Omega \right\rangle.
$$

Here $g$ is the task specification, $\mathcal{A}$ the set of agents, $\mathcal{O}$ the orchestration structure,
$\mathcal{C}$ the runtime coordination mechanisms, $\mathcal{R}$ the external resources,
and $\Omega$ the governance context.

### Agent Execution

The stateful loop through which an agent acts, observes feedback, and updates its context and memory.

- **Self-refine: Iterative refinement with self-feedback** — Madaan et al., 2023 · NeurIPS · [Paper](https://doi.org/10.52202/075280-2019)
- **Reflexion: Language Agents with Verbal Reinforcement Learning** — Shinn et al., 2023 · NeurIPS · [Paper](https://doi.org/10.52202/075280-0377)
- **Retrieval-augmented generation for knowledge-intensive NLP tasks** — Lewis et al., 2020 · NeurIPS · [Search](https://scholar.google.com/scholar?q=Retrieval-augmented%20generation%20for%20knowledge-intensive%20NLP%20tasks)
- **OpenAI Agents SDK** — OpenAI, 2026 · Docs · [Resource](https://openai.github.io/openai-agents-python/)
- **Sessions** — OpenAI · Docs · [Resource](https://openai.github.io/openai-agents-python/sessions/)
- **ReAct: Synergizing Reasoning and Acting in Language Models** — Yao et al., 2023 · ICLR · [Search](https://scholar.google.com/scholar?q=ReAct%3A%20Synergizing%20Reasoning%20and%20Acting%20in%20Language%20Models)
- **Unrolling the Codex Agent Loop** — Bolin, 2026 · Blog · [Resource](https://openai.com/index/unrolling-the-codex-agent-loop/)

### Workflow Orchestration

How execution units are arranged, along three dimensions: *control-flow structure*, *agent topology*, and *structural commitment and adaptation*.

- **Building effective agents** — Anthropic, 2024 · Blog · [Resource](https://www.anthropic.com/engineering/building-effective-agents)
- **Mixture-of-agents enhances large language model capabilities** — Wang et al., 2025 · ICLR · [Search](https://scholar.google.com/scholar?q=Mixture-of-agents%20enhances%20large%20language%20model%20capabilities)
- **FrugalGPT: How to Use Large Language Models While Reducing Cost and Improving Performance** — Chen et al., 2024 · TMLR · [Search](https://scholar.google.com/scholar?q=FrugalGPT%3A%20How%20to%20Use%20Large%20Language%20Models%20While%20Reducing%20Cost%20and%20Improving%20Performance)
- **AgentVerse: Facilitating multi-agent collaboration and exploring emergent behaviors** — Chen et al., 2024 · ICLR · [Search](https://scholar.google.com/scholar?q=AgentVerse%3A%20Facilitating%20multi-agent%20collaboration%20and%20exploring%20emergent%20behaviors)
- **MetaGPT: Meta programming for a multi-agent collaborative framework** — Hong et al., 2024 · ICLR · [Search](https://scholar.google.com/scholar?q=MetaGPT%3A%20Meta%20programming%20for%20a%20multi-agent%20collaborative%20framework)
- **Adaptive-RAG: Learning to adapt retrieval-augmented large language models through question complexity** — Jeong et al., 2024 · NAACL · [Paper](https://doi.org/10.18653/v1/2024.naacl-long.389)
- **An LLM compiler for parallel function calling** — Kim et al., 2024 · ICML · [Search](https://scholar.google.com/scholar?q=An%20LLM%20compiler%20for%20parallel%20function%20calling)
- **ChatDev: Communicative agents for software development** — Qian et al., 2024 · ACL · [Paper](https://doi.org/10.18653/v1/2024.acl-long.810)
- **AutoGen: Enabling next-gen LLM applications via multi-agent conversations** — Wu et al., 2024 · COLM · [Search](https://scholar.google.com/scholar?q=AutoGen%3A%20Enabling%20next-gen%20LLM%20applications%20via%20multi-agent%20conversations)
- **CAMEL: Communicative agents for “mind” exploration of large language model society** — Li et al., 2023 · NeurIPS · [Paper](https://doi.org/10.52202/075280-2264)
- **Agent Orchestration** — OpenAI · Docs · [Resource](https://openai.github.io/openai-agents-python/multi_agent/)
- **Capable language models can outgrow the benefits of collaboration** — Kim et al., 2026 · Nat. Mach. Intell. · [Paper](https://doi.org/10.1038/s42256-026-01268-y)
- **Why do multi-agent LLM systems fail?** — Cemri et al., 2025 · NeurIPS · [Paper](https://doi.org/10.52202/085713-4082)
### Runtime Coordination

How shared state and progress stay consistent while the workflow runs.

<div align="center">
  <img src="assets/tab2.png" width="80%" alt="Table 2. Representative workflow orchestration patterns and runtime coordination mechanisms.">
  <p><em>Table 2. Representative workflow orchestration patterns and runtime coordination mechanisms.</em></p>
</div>

- **ChatEval: Towards better LLM-based evaluators through multi-agent debate** — Chan et al., 2024 · ICLR · [Search](https://scholar.google.com/scholar?q=ChatEval%3A%20Towards%20better%20LLM-based%20evaluators%20through%20multi-agent%20debate)
- **Improving factuality and reasoning in language models through multiagent debate** — Du et al., 2024 · ICML · [Search](https://scholar.google.com/scholar?q=Improving%20factuality%20and%20reasoning%20in%20language%20models%20through%20multiagent%20debate)
- **Handoffs** — OpenAI · Docs · [Resource](https://openai.github.io/openai-agents-python/handoffs/)
- **The Orchestration of Multi-Agent Systems: Architectures, Protocols, and Enterprise Adoption** — Adimulam et al., 2026 · arXiv · [Paper](https://arxiv.org/abs/2601.13671)
- **Understanding agent scaling in LLM-based multi-agent systems via diversity** — Yang et al., 2026 · arXiv · [Paper](https://arxiv.org/abs/2602.03794)
- **New tools for building agents** — OpenAI, 2025 · Blog · [Resource](https://openai.com/index/new-tools-for-building-agents/)

### The Layered Stack and Governance

We organize these components into a layered stack, with governance as a plane that crosses all layers:

$$
\mathcal{S} = \langle L_0, L_1, L_2, L_3, L_4, L_5;\ \Omega \rangle,
$$

where $L_0$ is Access, $L_1$ Task, $L_2$ Orchestration, $L_3$ Coordination, $L_4$ Agent, and $L_5$ Resource,
and $\Omega$ is the governance plane that spans all six layers.


<div align="center">
  <img src="assets/fig3.png" width="80%" alt="Figure 3: Layered architecture of an agent workflow">
  <p><em>Figure 3. Layered architecture of an agent workflow.</em></p>
</div>

- **HuggingGPT: Solving AI tasks with ChatGPT and its friends in Hugging Face** — Shen et al., 2023 · NeurIPS · [Paper](https://doi.org/10.52202/075280-1657)
- **Agent2Agent (A2A) protocol** — The Linux Foundation, 2026 · Docs · [Resource](https://a2a-protocol.org/latest/)
- **Guardrails** — OpenAI · Docs · [Resource](https://openai.github.io/openai-agents-python/guardrails/)
- **Tracing** — OpenAI · Docs · [Resource](https://openai.github.io/openai-agents-python/tracing/)
- **The Agent Operating System (AOS): A Reference Operating Architecture for Distributed Agentic Systems** — Sharma et al., 2026 · arXiv · [Paper](https://arxiv.org/abs/2608.03214)
- **LATTICE: A governance-first architecture for authorized autonomous AI operations** — Calboreanu, 2026 · Front. Artif. Intell. · [Paper](https://doi.org/10.3389/frai.2026.1800407)
- **Governed Agentic AI for Software Platforms: A Reference Architecture for Safe Autonomy at Scale** — Karuppuchamy, 2026 · SoutheastCon · [Paper](https://doi.org/10.1109/SoutheastCon63549.2026.11475963)
- **Magentic-UI: Towards Human-in-the-loop Agentic Systems** — Mozannar et al., 2025 · arXiv · [Paper](https://arxiv.org/abs/2507.22358)
- **Specification (2025-11-25)** — Model Context Protocol, 2025 · Docs · [Resource](https://modelcontextprotocol.io/specification/2025-11-25)
- **AgentScope: A Flexible yet Robust Multi-Agent Platform** — Gao et al., 2024 · arXiv · [Paper](https://arxiv.org/abs/2402.14034)
- **Voyager: An open-ended embodied agent with large language models** — Wang et al., 2024 · TMLR · [Search](https://scholar.google.com/scholar?q=Voyager%3A%20An%20open-ended%20embodied%20agent%20with%20large%20language%20models)
- **AgentBench: Evaluating LLMs as agents** — Liu et al., 2024 · ICLR · [Search](https://scholar.google.com/scholar?q=AgentBench%3A%20Evaluating%20LLMs%20as%20agents)
- **AgentDojo: A dynamic environment to evaluate prompt injection attacks and defenses for LLM agents** — Debenedetti et al., 2024 · NeurIPS · [Paper](https://doi.org/10.52202/079017-2636)
- **Toolformer: Language models can teach themselves to use tools** — Schick et al., 2023 · NeurIPS · [Paper](https://doi.org/10.52202/075280-2997)
---

## <a id="frameworks"></a><picture><source media="(prefers-color-scheme: dark)" srcset="assets/readme/icons/frameworks-dark.svg"><img src="assets/readme/icons/frameworks-light.svg" width="35" align="top"></picture> Frameworks

The 32 frameworks and platforms are grouped by how users primarily define a workflow. See [Framework Comparison](#framework-comparison) for their capability ratings.


<div align="center">
  <img src="assets/fig4.png" width="80%" alt="Figure 4: Four construction paradigms">
  <p><em>Figure 4. Four construction paradigms for agent workflow frameworks.</em></p>
</div>

### Code-driven (11)

Define workflows in code using APIs, control flow, or graphs.

- **OpenAI Agents SDK** — [GitHub](https://github.com/openai/openai-agents-python)
- **Google ADK** — [GitHub](https://github.com/google/adk-python)
- **Microsoft Semantic Kernel** — [GitHub](https://github.com/microsoft/semantic-kernel)
- **AutoGen** — [Paper](https://arxiv.org/abs/2308.08155) · [GitHub](https://github.com/microsoft/autogen)
- **LangChain** — [GitHub](https://github.com/langchain-ai/langchain)
- **LangGraph** — [GitHub](https://github.com/langchain-ai/langgraph)
- **Agno** — [GitHub](https://github.com/agno-agi/agno)
- **CAMEL** — [Paper](https://doi.org/10.52202/075280-2264) · [GitHub](https://github.com/camel-ai/camel)
- **LlamaIndex** — [GitHub](https://github.com/run-llama/llama_index)
- **Microsoft Agent Framework** — [Docs](https://learn.microsoft.com/en-us/agent-framework/)
- **OpenAI Swarm** — [GitHub](https://github.com/openai/swarm)

### Configuration-driven (8)

Declare workflow components and settings in configuration files, schemas, or domain-specific languages.

- **CrewAI** — [GitHub](https://github.com/crewAIInc/crewAI)
- **AgentSPEX** — [Paper](https://arxiv.org/abs/2604.13346) · [GitHub](https://github.com/ScaleML/AgentSPEX)
- **ADL/MICA** — [Paper](https://arxiv.org/abs/2504.14787) · [GitHub](https://github.com/Mica-labs/MICA)
- **Nika** — [GitHub](https://github.com/supernovae-st/nika)
- **Rasa** — [Docs](https://rasa.com/docs/)
- **Docker-agent** — [GitHub](https://github.com/docker/docker-agent)
- **Nemo Agent Toolkit** — [GitHub](https://github.com/NVIDIA/NeMo-Agent-Toolkit)
- **DeerFlow** — [GitHub](https://github.com/bytedance/deer-flow) · [Website](https://deerflow.tech/)

### Low-code (8)

Assemble workflows with visual editors, templates, and built-in connectors.

- **Dify** — [GitHub](https://github.com/langgenius/dify)
- **Langflow** — [GitHub](https://github.com/langflow-ai/langflow)
- **n8n** — [GitHub](https://github.com/n8n-io/n8n)
- **AutoGen Studio** — [Paper](https://doi.org/10.18653/v1/2024.emnlp-demo.8) · [GitHub](https://github.com/microsoft/autogen/tree/main/python/packages/autogen-studio)
- **OpenAI Agent Builder** — [Website](https://platform.openai.com/agent-builder)
- **Microsoft Copilot Studio** — [Docs](https://learn.microsoft.com/en-us/microsoft-copilot-studio/)
- **Relevance AI** — [Docs](https://relevanceai.com/docs/get-started/introduction)
- **Google Opal** — [Docs](https://developers.google.com/opal)

### Goal-driven (5)

Specify a goal and let the system plan and organize the workflow.

- **Hermes Agent** — [GitHub](https://github.com/NousResearch/hermes-agent)
- **AutoGPT** — [GitHub](https://github.com/Significant-Gravitas/AutoGPT)
- **GPT-Engineer** — [GitHub](https://github.com/AntonOsika/gpt-engineer)
- **EvoAgentX** — [Paper](https://doi.org/10.18653/v1/2025.emnlp-demos.47) · [GitHub](https://github.com/ANative-Lab/EvoAgentX)
- **BabyAGI** — [GitHub](https://github.com/yoheinakajima/babyagi)

## <a id="framework-comparison"></a><picture><source media="(prefers-color-scheme: dark)" srcset="assets/readme/icons/framework-comparison-dark.svg"><img src="assets/readme/icons/framework-comparison-light.svg" width="35" align="top"></picture> Framework Comparison

We rate **32 frameworks** on **30 criteria** across **10 dimensions** (960 ratings in total), using official
documentation, source code, API references, and maintained examples.


<div align="center">
  <img src="assets/tab3.png" width="70%" alt="Table 3: Capability support across frameworks">
  <p><em>Table 3. Capability support across representative agent workflow frameworks.</em></p>
</div>



### Key Findings

- **Building is better supported than checking.** Full Support reaches 79.2% in Deployment and Production
  and 69.8% in Workflow Modeling, but only 42.2% in Observability and Auditability and 35.9% in Evaluation and Testing.
- **Human control is uneven.** 25 frameworks fully support human input, 18 support pause and resume, but only 8 support human override.
- **MCP is common; A2A is not.** 29 frameworks fully support tool invocation and 23 support MCP, while only 10 fully support A2A.
- **Paradigms have different strengths.** Code-driven frameworks lead in modeling, orchestration, and agent abstraction; low-code frameworks lead in security, observability, and evaluation.

<div align="center">
  <img src="assets/fig5.png" width="95%" alt="Figure 5: Distribution of support ratings by dimension">
  <p><em>Figure 5. Distribution of support ratings by capability dimension.</em></p>
</div>

---

## <a id="applications"></a><picture><source media="(prefers-color-scheme: dark)" srcset="assets/readme/icons/applications-dark.svg"><img src="assets/readme/icons/applications-light.svg" width="35" align="top"></picture> Applications

### Requirement Dimensions

| Dimension | Core question |
| :--- | :--- |
| **Result effectiveness** | Does the workflow achieve the intended outcome? |
| **Traceability** | Can the final output be traced back to its inputs and steps? |
| **Operational efficiency** | How much time and resource does a task consume? |
| **Robustness** | Does behavior hold up under failures and changing inputs? |
| **Safety governance** | Are permissions, approvals, and audits enforced? |

### Workflow Forms

<div align="center">
  <img src="assets/fig6.png" width="80%" alt="Figure 6: Three forms of application-driven agent workflows">
  <p><em>Figure 6. Three forms of application-driven agent workflows.</em></p>
</div>

| Form | What must be verified | Representative works |
| :--- | :--- | :--- |
| **Artifact-oriented** | A digital artifact or external state | SWE-agent, OpenHands, TaskWeaver, Data Interpreter, OSWorld |
| **Discovery-oriented** | An evidence-supported conclusion | ChemCrow, Coscientist, AI Scientist, Co-Scientist, Robin |
| **Decision-oriented** | A recommended action or an authorized operation | MDAgents, AgentClinic, FinRobot, TradingAgents |


---

## <a id="optimization"></a><picture><source media="(prefers-color-scheme: dark)" srcset="assets/readme/icons/optimization-dark.svg"><img src="assets/readme/icons/optimization-light.svg" width="35" align="top"></picture> Optimization




We examine **what** to optimize (objectives and metrics), **which** workflow components change (targets),
and **how** (methods).

 <div align="center">
  <img src="assets/tab4.png" width="80%" alt="Table 4. Representative metrics for agent workflow optimization.">
  <p><em>Table 4. Representative metrics for agent workflow optimization.</em></p>
</div>


Each metric above serves one of the five requirement dimensions introduced in [Applications](#applications).
Table 5 turns from *what* to *how*: it maps representative methods to the workflow components they change, using the notation from [Architecture](#architecture), where $\mathcal{O}$ is the orchestration structure, $\mathcal{A}$ the agents, $\mathcal{C}$ runtime coordination, and $\mathcal{R}$ external resources.


<div align="center">
  <img src="assets/tab5.png" width="80%" alt="Table 5: Optimization methods and their targets">
  <p><em>Table 5. Representative methods for optimizing agent workflows and their components.</em></p>
</div>

### Selected methods

#### Feedback-guided search

- **Darwin Gödel Machine: Open-Ended Evolution of Self-Improving Agents** — Zhang et al., 2026 · ICLR · [Search](https://scholar.google.com/scholar?q=Darwin%20G%C3%B6del%20Machine%3A%20Open-Ended%20Evolution%20of%20Self-Improving%20Agents)
- **AgentSquare: Automatic LLM Agent Search in Modular Design Space** — Shang et al., 2025 · ICLR · [Search](https://scholar.google.com/scholar?q=AgentSquare%3A%20Automatic%20LLM%20Agent%20Search%20in%20Modular%20Design%20Space)
- **ScoreFlow: Mastering LLM Agent Workflows via Score-based Preference Optimization** — Wang et al., 2025 · arXiv · [Paper](https://arxiv.org/abs/2502.04306)
- **Cut the Crap: An Economical Communication Pipeline for LLM-based Multi-Agent Systems** — Zhang et al., 2025 · ICLR · [Search](https://scholar.google.com/scholar?q=Cut%20the%20Crap%3A%20An%20Economical%20Communication%20Pipeline%20for%20LLM-based%20Multi-Agent%20Systems)
- **AFlow: Automating Agentic Workflow Generation** — Zhang et al., 2025 · ICLR · [Search](https://scholar.google.com/scholar?q=AFlow%3A%20Automating%20Agentic%20Workflow%20Generation)

#### Selection and routing

- **Cost-Effective Communication: An Auction-based Method for Language Agent Interaction** — Fan et al., 2026 · AAAI · [Paper](https://doi.org/10.1609/aaai.v40i35.40182)
- **SWE-Router: Routing in Multi-turn Agentic Software Engineering Tasks** — Son et al., 2026 · arXiv · [Paper](https://arxiv.org/abs/2607.00053)
- **NeuralFSM: Adaptive Multi-Agent Coordination via Learning Finite-State Execution Policy** — Wang et al., 2026 · ACL · [Paper](https://doi.org/10.18653/v1/2026.acl-long.1543)
- **AgentDropoutV2: Optimizing Information Flow in Multi-Agent Systems via Test-Time Rectify-or-Reject Pruning** — Wang et al., 2026 · arXiv · [Paper](https://arxiv.org/abs/2602.23258v2)
- **MasRouter: Learning to route LLMs for multi-agent systems** — Yue et al., 2025 · ACL · [Paper](https://doi.org/10.18653/v1/2025.acl-long.757)
- **Multi-agent Architecture Search via Agentic Supernet** — Zhang et al., 2025 · ICML · [Search](https://scholar.google.com/scholar?q=Multi-agent%20Architecture%20Search%20via%20Agentic%20Supernet)
- **EcoAct: Economic Agent Determines When to Register What Action** — Zhang et al., 2024 · arXiv · [Paper](https://arxiv.org/abs/2411.01643v1)

#### Experience and context updates

- **Agentic Context Engineering: Evolving Contexts for Self-Improving Language Models** — Zhang et al., 2026 · ICLR · [Search](https://scholar.google.com/scholar?q=Agentic%20Context%20Engineering%3A%20Evolving%20Contexts%20for%20Self-Improving%20Language%20Models)
- **Agent Workflow Memory** — Wang et al., 2025 · ICML · [Search](https://scholar.google.com/scholar?q=Agent%20Workflow%20Memory)
- **Reflexion: Language Agents with Verbal Reinforcement Learning** — Shinn et al., 2023 · NeurIPS · [Paper](https://doi.org/10.52202/075280-0377)

#### Planning and scheduling

- **Agentix: An Efficient Serving Engine for LLM Agents as General Programs** — Luo et al., 2026 · NSDI · [Search](https://scholar.google.com/scholar?q=Agentix%3A%20An%20Efficient%20Serving%20Engine%20for%20LLM%20Agents%20as%20General%20Programs)
- **An LLM compiler for parallel function calling** — Kim et al., 2024 · ICML · [Search](https://scholar.google.com/scholar?q=An%20LLM%20compiler%20for%20parallel%20function%20calling)
- **ADaPT: As-Needed Decomposition and Planning with Language Models** — Prasad et al., 2024 · Findings-NAACL · [Paper](https://doi.org/10.18653/v1/2024.findings-naacl.264)
- **Language Agent Tree Search Unifies Reasoning, Acting, and Planning in Language Models** — Zhou et al., 2024 · ICML · [Search](https://scholar.google.com/scholar?q=Language%20Agent%20Tree%20Search%20Unifies%20Reasoning%2C%20Acting%2C%20and%20Planning%20in%20Language%20Models)


---

## <a id="open-challenges"></a><picture><source media="(prefers-color-scheme: dark)" srcset="assets/readme/icons/open-challenges-dark.svg"><img src="assets/readme/icons/open-challenges-light.svg" width="35" align="top"></picture> Open Challenges

| Challenge | Open problems |
| :--- | :--- |
| **Reliability over long-horizon execution** | Long-horizon state reliability · Completion verification and recovery · Temporal validity |
| **Scalable multi-agent collaboration** | Coordination costs at scale · Shared state management · Scalable monitoring |
| **Workflow execution across system boundaries** | Semantic interoperability · Authorization across delegation · Traceability across systems |

---

## <a id="contributing"></a><picture><source media="(prefers-color-scheme: dark)" srcset="assets/readme/icons/contributing-dark.svg"><img src="assets/readme/icons/contributing-light.svg" width="35" align="top"></picture> Contributing

Missed a paper or framework? Please open an issue or a pull request. We are happy to add it!
