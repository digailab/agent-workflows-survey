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

</div>

---

## <a id="related-surveys"></a><picture><source media="(prefers-color-scheme: dark)" srcset="assets/readme/icons/related-surveys-dark.svg"><img src="assets/readme/icons/related-surveys-light.svg" width="35" align="top"></picture> Related Surveys

<div align="center">
  <img src="assets/tab1.png" width="80%" alt="Table 1: Comparison of related surveys">
  <p><em>Table 1. Comparison of related surveys.</em></p>
</div>

---

## <a id="background"></a><picture><source media="(prefers-color-scheme: dark)" srcset="assets/readme/icons/background-dark.svg"><img src="assets/readme/icons/background-light.svg" width="35" align="top"></picture> Background: Workflow Paradigms

Agent workflows build on a long history of organizing work.

<div align="center">
  <img src="assets/fig2.png" width="80%" alt="Figure 2: Five workflow paradigms">
  <p><em>Figure 2. Five representative workflow paradigms, their main emphases, and selected works.</em></p>
</div>

---

## <a id="architecture"></a><picture><source media="(prefers-color-scheme: dark)" srcset="assets/readme/icons/architecture-dark.svg"><img src="assets/readme/icons/architecture-light.svg" width="35" align="top"></picture> Architecture

### Workflow Orchestration

- **Mixture-of-agents enhances large language model capabilities** — Wang et al., 2025 · ICLR · [Search](https://scholar.google.com/scholar?q=Mixture-of-agents%20enhances%20large%20language%20model%20capabilities)
- **FrugalGPT: How to Use Large Language Models While Reducing Cost and Improving Performance** — Chen et al., 2024 · TMLR · [Search](https://scholar.google.com/scholar?q=FrugalGPT%3A%20How%20to%20Use%20Large%20Language%20Models%20While%20Reducing%20Cost%20and%20Improving%20Performance)
- **AgentVerse: Facilitating multi-agent collaboration and exploring emergent behaviors** — Chen et al., 2024 · ICLR · [Search](https://scholar.google.com/scholar?q=AgentVerse%3A%20Facilitating%20multi-agent%20collaboration%20and%20exploring%20emergent%20behaviors)
- **MetaGPT: Meta programming for a multi-agent collaborative framework** — Hong et al., 2024 · ICLR · [Search](https://scholar.google.com/scholar?q=MetaGPT%3A%20Meta%20programming%20for%20a%20multi-agent%20collaborative%20framework)
- **Adaptive-RAG: Learning to adapt retrieval-augmented large language models through question complexity** — Jeong et al., 2024 · NAACL · [Paper](https://doi.org/10.18653/v1/2024.naacl-long.389)
- **An LLM compiler for parallel function calling** — Kim et al., 2024 · ICML · [Search](https://scholar.google.com/scholar?q=An%20LLM%20compiler%20for%20parallel%20function%20calling)
- **ChatDev: Communicative agents for software development** — Qian et al., 2024 · ACL · [Paper](https://doi.org/10.18653/v1/2024.acl-long.810)
- **AutoGen: Enabling next-gen LLM applications via multi-agent conversations** — Wu et al., 2024 · COLM · [Search](https://scholar.google.com/scholar?q=AutoGen%3A%20Enabling%20next-gen%20LLM%20applications%20via%20multi-agent%20conversations)
- **CAMEL: Communicative agents for “mind” exploration of large language model society** — Li et al., 2023 · NeurIPS · [Paper](https://doi.org/10.52202/075280-2264)
- **Capable language models can outgrow the benefits of collaboration** — Kim et al., 2026 · Nat. Mach. Intell. · [Paper](https://doi.org/10.1038/s42256-026-01268-y)
- **Why do multi-agent LLM systems fail?** — Cemri et al., 2025 · NeurIPS · [Paper](https://doi.org/10.52202/085713-4082)

### Runtime Coordination

- **ChatEval: Towards better LLM-based evaluators through multi-agent debate** — Chan et al., 2024 · ICLR · [Search](https://scholar.google.com/scholar?q=ChatEval%3A%20Towards%20better%20LLM-based%20evaluators%20through%20multi-agent%20debate)
- **Improving factuality and reasoning in language models through multiagent debate** — Du et al., 2024 · ICML · [Search](https://scholar.google.com/scholar?q=Improving%20factuality%20and%20reasoning%20in%20language%20models%20through%20multiagent%20debate)
- **The Orchestration of Multi-Agent Systems: Architectures, Protocols, and Enterprise Adoption** — Adimulam et al., 2026 · arXiv · [Paper](https://arxiv.org/abs/2601.13671)
- **Understanding agent scaling in LLM-based multi-agent systems via diversity** — Yang et al., 2026 · arXiv · [Paper](https://arxiv.org/abs/2602.03794)

---

## <a id="frameworks"></a><picture><source media="(prefers-color-scheme: dark)" srcset="assets/readme/icons/frameworks-dark.svg"><img src="assets/readme/icons/frameworks-light.svg" width="35" align="top"></picture> Frameworks

### <a id="framework-index"></a>Construction Paradigms

The 32 frameworks and platforms are grouped by how users primarily define a workflow.

<div align="center">
  <img src="assets/fig4.png" width="80%" alt="Figure 4: Four construction paradigms">
  <p><em>Figure 4. Four construction paradigms for agent workflow frameworks.</em></p>
</div>

#### Code-driven (11)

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

#### Configuration-driven (8)

Declare workflow components and settings in configuration files, schemas, or domain-specific languages.

- **CrewAI** — [GitHub](https://github.com/crewAIInc/crewAI)
- **AgentSPEX** — [Paper](https://arxiv.org/abs/2604.13346) · [GitHub](https://github.com/ScaleML/AgentSPEX)
- **ADL/MICA** — [Paper](https://arxiv.org/abs/2504.14787) · [GitHub](https://github.com/Mica-labs/MICA)
- **Nika** — [GitHub](https://github.com/supernovae-st/nika)
- **Rasa** — [Docs](https://rasa.com/docs/)
- **Docker-agent** — [GitHub](https://github.com/docker/docker-agent)
- **Nemo Agent Toolkit** — [GitHub](https://github.com/NVIDIA/NeMo-Agent-Toolkit)
- **DeerFlow** — [GitHub](https://github.com/bytedance/deer-flow) · [Website](https://deerflow.tech/)

#### Low-code (8)

Assemble workflows with visual editors, templates, and built-in connectors.

- **Dify** — [GitHub](https://github.com/langgenius/dify)
- **Langflow** — [GitHub](https://github.com/langflow-ai/langflow)
- **n8n** — [GitHub](https://github.com/n8n-io/n8n)
- **AutoGen Studio** — [Paper](https://doi.org/10.18653/v1/2024.emnlp-demo.8) · [GitHub](https://github.com/microsoft/autogen/tree/main/python/packages/autogen-studio)
- **OpenAI Agent Builder** — [Website](https://platform.openai.com/agent-builder)
- **Microsoft Copilot Studio** — [Docs](https://learn.microsoft.com/en-us/microsoft-copilot-studio/)
- **Relevance AI** — [Docs](https://relevanceai.com/docs/get-started/introduction)
- **Google Opal** — [Docs](https://developers.google.com/opal)

#### Goal-driven (5)

Specify a goal and let the system plan and organize the workflow.

- **Hermes Agent** — [GitHub](https://github.com/NousResearch/hermes-agent)
- **AutoGPT** — [GitHub](https://github.com/Significant-Gravitas/AutoGPT)
- **GPT-Engineer** — [GitHub](https://github.com/AntonOsika/gpt-engineer)
- **EvoAgentX** — [Paper](https://doi.org/10.18653/v1/2025.emnlp-demos.47) · [GitHub](https://github.com/ANative-Lab/EvoAgentX)
- **BabyAGI** — [GitHub](https://github.com/yoheinakajima/babyagi)

### <a id="framework-comparison"></a><picture><source media="(prefers-color-scheme: dark)" srcset="assets/readme/icons/framework-comparison-dark.svg"><img src="assets/readme/icons/framework-comparison-light.svg" width="35" align="top"></picture> Framework Comparison

We rate **32 frameworks** on **30 criteria** across **10 dimensions** (960 ratings in total), using official
documentation, source code, API references, and maintained examples. The ratings reflect evidence reviewed through **October 8, 2026**.

| Symbol | Rating | Meaning |
| :---: | :--- | :--- |
| ✓ | Full Support | An official, maintained mechanism satisfies the criterion without custom implementation. |
| ○ | Partial Support | Official support is incomplete, restricted, experimental, or requires combining official components. |
| ✗ | No Support | The review found no identifiable official support. |
| ? | Unclear | The available evidence is insufficient or conflicting. |

<div align="center">
  <img src="assets/tab3.png" width="70%" alt="Table 3: Capability support across frameworks">
  <p><em>Table 3. Capability support across representative agent workflow frameworks.</em> · <a href="assets/tab3.png">View full-size matrix</a></p>
</div>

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
Table 5 maps representative methods to the workflow components they change. Its notation uses $\mathcal{O}$ for orchestration structure, $\mathcal{A}$ for agents, $\mathcal{C}$ for runtime coordination, and $\mathcal{R}$ for external resources.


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
