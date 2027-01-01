<div align="center">

# Awesome Recursive Self-Improvement

[![arXiv](https://img.shields.io/badge/arXiv-coming%20soon-b31b1b.svg)](#citation) [![Website](https://img.shields.io/badge/Website-Project%20Page-2f5d8f.svg)](https://tianjinyellow.github.io/rsi-survey/) [![GitHub](https://img.shields.io/badge/GitHub-Repo-181717.svg?logo=github)](https://github.com/TianjinYellow/Awesome-Recursive-Self-Improvement) [![PRs Welcome](https://img.shields.io/badge/PRs-welcome-brightgreen.svg)](https://github.com/TianjinYellow/Awesome-Recursive-Self-Improvement/pulls) [![Awesome](https://awesome.re/badge.svg)](https://awesome.re)

<p align="center">
  Yudi Zhang<sup>1</sup>,
  Tianjin Huang<sup>2,†</sup><br>
  <sup>1</sup>Delft University of Technology,
  <sup>2</sup>University of Exeter<br>
  <sup>†</sup>Corresponding Author
</p>

</div>

This repository accompanies our survey **Recursive Self-Improvement: A Reinforcement Learning Formulation and a Survey**. The survey asks what makes self-improvement *recursive* and which problems it inherits from reinforcement learning (RL).

- 📄 We maintain a curated list of papers and benchmarks on self-improving and recursively self-improving systems built on foundation models.
- 🧭 The list follows the survey's taxonomy: methods are grouped by **level (L1 to L4)** and, within each level, by the part of the agent system they update.
- 🔁 For recursive methods, we also record the **improvement mode**: *Explicit* when the signal that directs a self-update measures what the updated improver goes on to produce, *Implicit* otherwise.
- 🤝 If you find missing papers, outdated links, or incorrect metadata, please feel free to open an issue or submit a pull request!

## Table of Contents

- [Overview](#overview)
- [Iterative Self-Improvement](#iterative)
  - [L1: Fixed Environment, Criteria, and Validation](#l1)
  - [L2: Co-Evolving Environment, Criteria, and Validation](#l2)
- [Recursive Self-Improvement](#recursive)
  - [L3: Fixed Environment, Criteria, and Validation](#l3)
  - [L4: Co-Evolving Environment, Criteria, and Validation](#l4)
- [Benchmarks](#benchmarks)
- [Related Surveys](#related-surveys)
- [Citation](#citation)

---

<a id="overview"></a>

## Overview

> A self-improving system pairs an **agent system** (one or more models with their harnesses: prompts and control code, tools and skills, memory, world model, and, for several agents, a multi-agent structure) with four components that improve it: an **environment** *E* that supplies tasks, **criteria** *C* that score experience, an **improver** *U* that updates the agent system, and a **validation** *Val* that decides whether an update is kept. With these components fixed, self-improvement can be cast as RL with the agent system as the policy. It is **recursive** when the improver also updates itself while the agent system becomes stronger.

| | *E*, *C*, *Val* fixed | *E*, *C*, or *Val* co-evolving |
|---|---|---|
| **Static improver** (iterative) | **L1** | **L2** |
| **Self-updating improver** (recursive) | **L3** | **L4** |

**Marks.** ⋆ added from a later arXiv search (July to December 2026) and not screened; \* a fixed system also updates a component of the improver, so the process stays iterative; † provisional level (or mode), to be confirmed from the full text; ‡ self-updates accepted without a measured estimate of their effect; § an optimizer that shares no component with the agents it improves.

---

<a id="iterative"></a>

## Iterative Self-Improvement

> The improver is static: it updates the agent system but not itself. Most current self-improving systems are iterative; recursive systems reuse their objects and improvers.

<a id="l1"></a>

### L1: Fixed Environment, Criteria, and Validation

> The designer fixes *E*, *C*, *U*, and *Val*, and only the agent system evolves.

<a id="l1-weights"></a>

#### Model Weights

> The model is fine-tuned on its own filtered or self-rewarded outputs.

- **[NeurIPS'22] STaR** — *STaR: Bootstrapping Reasoning With Reasoning*  
  [![arXiv](https://img.shields.io/badge/arXiv-2203.14465-b31b1b.svg)](https://arxiv.org/abs/2203.14465)

- **[EMNLP'23] LMSI** — *Large Language Models Can Self-Improve*  
  [![arXiv](https://img.shields.io/badge/arXiv-2210.11610-b31b1b.svg)](https://arxiv.org/abs/2210.11610)

- **[TMLR'24] ReST<sup>EM</sup>** — *Beyond Human Data: Scaling Self-Training for Problem-Solving with Language Models*  
  [![arXiv](https://img.shields.io/badge/arXiv-2312.06585-b31b1b.svg)](https://arxiv.org/abs/2312.06585)

- **[ICML'24] Self-Rewarding** — *Self-Rewarding Language Models*  
  [![arXiv](https://img.shields.io/badge/arXiv-2401.10020-b31b1b.svg)](https://arxiv.org/abs/2401.10020)

- **[EMNLP'25] Meta-Rewarding** — *Meta-Rewarding Language Models: Self-Improving Alignment with LLM-as-a-Meta-Judge*  
  [![arXiv](https://img.shields.io/badge/arXiv-2407.19594-b31b1b.svg)](https://arxiv.org/abs/2407.19594)

- **[ICLR'25] SCoRe** — *Training Language Models to Self-Correct via Reinforcement Learning*  
  [![arXiv](https://img.shields.io/badge/arXiv-2409.12917-b31b1b.svg)](https://arxiv.org/abs/2409.12917)

- **[NeurIPS'25] TTRL** — *TTRL: Test-Time Reinforcement Learning*  
  [![arXiv](https://img.shields.io/badge/arXiv-2504.16084-b31b1b.svg)](https://arxiv.org/abs/2504.16084)

- **[ICML'26] PSV** — *Propose, Solve, Verify: Self-Play Through Formal Verification*  
  [![arXiv](https://img.shields.io/badge/arXiv-2512.18160-b31b1b.svg)](https://arxiv.org/abs/2512.18160)

- **[arXiv'26.07] MetaEvolve** — *Teaching LLMs to Self-Evolve: Cultivating Core Meta-Skills with Reinforcement Learning*  
  [![arXiv](https://img.shields.io/badge/arXiv-2607.21971-b31b1b.svg)](https://arxiv.org/abs/2607.21971)

- **[arXiv'26.07] SERPO** — *SERPO: Self-Evolving Rubric Policy Optimization for Open-Ended Test-Time Reinforcement Learning*  
  [![arXiv](https://img.shields.io/badge/arXiv-2607.26873-b31b1b.svg)](https://arxiv.org/abs/2607.26873)

- **[arXiv'26.09] DCE** — *Recursive Self-Improvement via On-Policy Distillation for Reasoning*  
  [![arXiv](https://img.shields.io/badge/arXiv-2609.30652-b31b1b.svg)](https://arxiv.org/abs/2609.30652)

- **[arXiv'26.10] Cross-capability RSI** — *Recursive Self-Improvement in Unified Multimodal Models*  
  [![arXiv](https://img.shields.io/badge/arXiv-2610.03002-b31b1b.svg)](https://arxiv.org/abs/2610.03002)

- **[arXiv'26.10] SIGMA** — *SIGMA: Self-Improving Alignment Generalization from a Model Spec*  
  [![arXiv](https://img.shields.io/badge/arXiv-2610.07935-b31b1b.svg)](https://arxiv.org/abs/2610.07935)

<a id="l1-prompts"></a>

#### Prompts and Control Code

> An LLM or an evolutionary search rewrites prompts and programs against a fixed score.

- **[ICLR'24] OPRO** — *Large Language Models as Optimizers*  
  [![arXiv](https://img.shields.io/badge/arXiv-2309.03409-b31b1b.svg)](https://arxiv.org/abs/2309.03409)

- **[ICLR'24] EvoPrompt** — *EvoPrompt: Connecting LLMs with Evolutionary Algorithms Yields Powerful Prompt Optimizers*  
  [![arXiv](https://img.shields.io/badge/arXiv-2309.08532-b31b1b.svg)](https://arxiv.org/abs/2309.08532)

- **[arXiv'24.06] TextGrad** — *TextGrad: Automatic "Differentiation" via Text*  
  [![arXiv](https://img.shields.io/badge/arXiv-2406.07496-b31b1b.svg)](https://arxiv.org/abs/2406.07496)

- **[ICLR'26] GEPA** — *GEPA: Reflective Prompt Evolution Can Outperform Reinforcement Learning*  
  [![arXiv](https://img.shields.io/badge/arXiv-2507.19457-b31b1b.svg)](https://arxiv.org/abs/2507.19457)

- **[arXiv'25.08] EvoCurr** — *EvoCurr: Self-evolving Curriculum with Behavior Code Generation for Complex Decision-making*  
  [![arXiv](https://img.shields.io/badge/arXiv-2508.09586-b31b1b.svg)](https://arxiv.org/abs/2508.09586)

- **[arXiv'25.09] SATLUTION** — *Autonomous Code Evolution Meets NP-Completeness*  
  [![arXiv](https://img.shields.io/badge/arXiv-2509.07367-b31b1b.svg)](https://arxiv.org/abs/2509.07367)

- **[arXiv'26.08] VideoHarness-RSI** — *VideoHarness-RSI: Recursive Harness Self-Improvement for Long-Video Understanding with Frozen Vision-Language Models*  
  [![arXiv](https://img.shields.io/badge/arXiv-2608.24302-b31b1b.svg)](https://arxiv.org/abs/2608.24302)

- **[arXiv'26.09] Dream-RSI<sup>\*</sup>** — *Dream-RSI: Recursive Self-Improvement through Evolving Worlds*  
  [![arXiv](https://img.shields.io/badge/arXiv-2609.14858-b31b1b.svg)](https://arxiv.org/abs/2609.14858)

- **[arXiv'26.09] Turbo Harness** — *Turbo Harness: Instance-Adaptive Harness Optimization*  
  [![arXiv](https://img.shields.io/badge/arXiv-2609.40330-b31b1b.svg)](https://arxiv.org/abs/2609.40330)

- **[arXiv'26.10] HarnessMM** — *HarnessMinusMinus: A Technical Report on Efficient Agent Harnesses*  
  [![arXiv](https://img.shields.io/badge/arXiv-2610.32813-b31b1b.svg)](https://arxiv.org/abs/2610.32813)

- **[arXiv'26.11] LongCapHarness** — *LongCapHarness: Capability-Guided Auto-Harnessing for Long-Context Reasoning*  
  [![arXiv](https://img.shields.io/badge/arXiv-2611.10463-b31b1b.svg)](https://arxiv.org/abs/2611.10463)

<a id="l1-harness"></a>

#### Whole Harness

> Prompts, tools and skills, and memory are updated together.

- **[arXiv'26.09] RRSI** — *RRSI: Regularized Recursive Self-Improvement of Agent Harnesses*  
  [![arXiv](https://img.shields.io/badge/arXiv-2609.24972-b31b1b.svg)](https://arxiv.org/abs/2609.24972)

- **[arXiv'26.10] Harness²<sup>\*</sup>** — *Harness²: Recursive Agent Harnessing for an Open World*  
  [![arXiv](https://img.shields.io/badge/arXiv-2610.14224-b31b1b.svg)](https://arxiv.org/abs/2610.14224)

- **[arXiv'26.11] SIM<sup>\*</sup>** — *Self-Improvement Memory Enables Continual Recursive Self-Improvement*  
  [![arXiv](https://img.shields.io/badge/arXiv-2611.18856-b31b1b.svg)](https://arxiv.org/abs/2611.18856)

- **[arXiv'26.11] GUARD<sup>\*</sup>** — *GUARD: Stabilizing Recursive Self-Improvement with Regret Guidance*  
  [![arXiv](https://img.shields.io/badge/arXiv-2611.23476-b31b1b.svg)](https://arxiv.org/abs/2611.23476)

<a id="l1-tools"></a>

#### Tools and Skills

> Agents write tools or distill skills from their trajectories and keep those that pass a fixed check.

- **[TMLR'24] Voyager** — *Voyager: An Open-Ended Embodied Agent with Large Language Models*  
  [![arXiv](https://img.shields.io/badge/arXiv-2305.16291-b31b1b.svg)](https://arxiv.org/abs/2305.16291)

- **[ACL'25] ToolMaker** — *LLM Agents Making Agent Tools*  
  [![arXiv](https://img.shields.io/badge/arXiv-2502.11705-b31b1b.svg)](https://arxiv.org/abs/2502.11705)

- **[arXiv'25.04] SkillWeaver** — *SkillWeaver: Web Agents can Self-Improve by Discovering and Honing Skills*  
  [![arXiv](https://img.shields.io/badge/arXiv-2504.07079-b31b1b.svg)](https://arxiv.org/abs/2504.07079)

- **[arXiv'25.05] Alita** — *Alita: Generalist Agent Enabling Scalable Agentic Reasoning with Minimal Predefinition and Maximal Self-Evolution*  
  [![arXiv](https://img.shields.io/badge/arXiv-2505.20286-b31b1b.svg)](https://arxiv.org/abs/2505.20286)

- **[arXiv'26.09] SCAFFOLD** — *SCAFFOLD: Self-Improving Web Agents via Recursive Parametric Skill Abstraction*  
  [![arXiv](https://img.shields.io/badge/arXiv-2609.05511-b31b1b.svg)](https://arxiv.org/abs/2609.05511)

<a id="l1-memory"></a>

#### Memory

> Agents store trajectories, insights, or playbooks and reuse them in later tasks.

- **[NeurIPS'23] Reflexion** — *Reflexion: Language Agents with Verbal Reinforcement Learning*  
  [![arXiv](https://img.shields.io/badge/arXiv-2303.11366-b31b1b.svg)](https://arxiv.org/abs/2303.11366)

- **[EACL'26] Dynamic Cheatsheet** — *Dynamic Cheatsheet: Test-Time Learning with Adaptive Memory*  
  [![arXiv](https://img.shields.io/badge/arXiv-2504.07952-b31b1b.svg)](https://arxiv.org/abs/2504.07952)

- **[ICLR'26] ACE** — *Agentic Context Engineering: Evolving Contexts for Self-Improving Language Models*  
  [![arXiv](https://img.shields.io/badge/arXiv-2510.04618-b31b1b.svg)](https://arxiv.org/abs/2510.04618)

- **[arXiv'26.08] Recuris** — *Recursive Experiential-Working Memory Evolution for Long-Horizon Agent Harnesses*  
  [![arXiv](https://img.shields.io/badge/arXiv-2608.24876-b31b1b.svg)](https://arxiv.org/abs/2608.24876)

- **[arXiv'26.11] MixUA** — *Who Remembers What? Multi-Granularity Memory Extraction for Multi-User, Multi-Agent Interaction*  
  [![arXiv](https://img.shields.io/badge/arXiv-2611.10439-b31b1b.svg)](https://arxiv.org/abs/2611.10439)

- **[arXiv'26.11] FGSE** — *When Should Agents Remember? Falsification-Gated Self-Evolution for LLM Agents*  
  [![arXiv](https://img.shields.io/badge/arXiv-2611.14326-b31b1b.svg)](https://arxiv.org/abs/2611.14326)

<a id="l1-world"></a>

#### World Model

> Agents learn or refine a model of their environment from their own experience.

- **[NeurIPS'26] SWIRL** — *Self-Improving World Modelling with Latent Actions*  
  [![arXiv](https://img.shields.io/badge/arXiv-2602.06130-b31b1b.svg)](https://arxiv.org/abs/2602.06130)

- **[EMNLP'26] CoMAP** — *CoMAP: Co-Evolving World Models and Agent Policies for LLM Agents*  
  [![arXiv](https://img.shields.io/badge/arXiv-2606.02372-b31b1b.svg)](https://arxiv.org/abs/2606.02372)

- **[EMNLP Findings'26] Self-evolving world models** — *Self-Evolving World Models for LLM Agent Planning*  
  [![arXiv](https://img.shields.io/badge/arXiv-2606.30639-b31b1b.svg)](https://arxiv.org/abs/2606.30639)

- **[arXiv'26.09] RSIAgent** — *RSIAgent: Autonomous Exploration for Recursive Self-improvement in New Environments*  
  [![arXiv](https://img.shields.io/badge/arXiv-2609.15364-b31b1b.svg)](https://arxiv.org/abs/2609.15364)

- **[arXiv'26.10] Memento 3** — *Memento 3: Model-Based Recursive Self-Improvement through Reflective Rulebooks*  
  [![arXiv](https://img.shields.io/badge/arXiv-2610.11794-b31b1b.svg)](https://arxiv.org/abs/2610.11794)

<a id="l1-mas"></a>

#### Multi-Agent Structure

> The roles, topology, or workflow that organizes several agents is searched or trained.

- **[ICML'24] GPTSwarm** — *Language Agents as Optimizable Graphs*  
  [![arXiv](https://img.shields.io/badge/arXiv-2402.16823-b31b1b.svg)](https://arxiv.org/abs/2402.16823)

- **[ICLR'25] ADAS** — *Automated Design of Agentic Systems*  
  [![arXiv](https://img.shields.io/badge/arXiv-2408.08435-b31b1b.svg)](https://arxiv.org/abs/2408.08435)

- **[ICLR'25] AFlow** — *AFlow: Automating Agentic Workflow Generation*  
  [![arXiv](https://img.shields.io/badge/arXiv-2410.10762-b31b1b.svg)](https://arxiv.org/abs/2410.10762)

- **[ICML'25] G-Designer** — *G-Designer: Architecting Multi-agent Communication Topologies via Graph Neural Networks*  
  [![arXiv](https://img.shields.io/badge/arXiv-2410.11782-b31b1b.svg)](https://arxiv.org/abs/2410.11782)

- **[ICLR'25] Multiagent fine-tuning** — *Multiagent Finetuning: Self Improvement with Diverse Reasoning Chains*  
  [![arXiv](https://img.shields.io/badge/arXiv-2501.05707-b31b1b.svg)](https://arxiv.org/abs/2501.05707)

- **[ICLR'26] MASS** — *Multi-Agent Design: Optimizing Agents with Better Prompts and Topologies*  
  [![arXiv](https://img.shields.io/badge/arXiv-2502.02533-b31b1b.svg)](https://arxiv.org/abs/2502.02533)

- **[ACL Findings'26] TPGO** — *Learning to Evolve: A Self-Improving Framework for Multi-Agent Systems via Textual Parameter Graph Optimization*  
  [![arXiv](https://img.shields.io/badge/arXiv-2604.20714-b31b1b.svg)](https://arxiv.org/abs/2604.20714)

- **[arXiv'26.11] SciMARS** — *SciMARS: Multi-Agent Recursive Self-Improvement for Closed-Loop Scientific Discovery*  
  [![arXiv](https://img.shields.io/badge/arXiv-2611.12552-b31b1b.svg)](https://arxiv.org/abs/2611.12552)

<a id="l2"></a>

### L2: Co-Evolving Environment, Criteria, and Validation

> A static improver also updates the environment or the criteria, for example by proposing its own tasks or training its own judge. Such an update counts only when the proposer or the criterion is itself trained or selected on observed outcomes of the system's own runs.

<a id="l2-weights-env"></a>

#### Weights + Environment

> Self-generated tasks, curricula, and self-play environments for training the model.

- **[ICLR'25] WebRL** — *WebRL: Training LLM Web Agents via Self-Evolving Online Curriculum Reinforcement Learning*  
  [![arXiv](https://img.shields.io/badge/arXiv-2411.02337-b31b1b.svg)](https://arxiv.org/abs/2411.02337)

- **[ICML'25] STP** — *STP: Self-play LLM Theorem Provers with Iterative Conjecturing and Proving*  
  [![arXiv](https://img.shields.io/badge/arXiv-2502.00212-b31b1b.svg)](https://arxiv.org/abs/2502.00212)

- **[NeurIPS'25] Absolute Zero** — *Absolute Zero: Reinforced Self-play Reasoning with Zero Data*  
  [![arXiv](https://img.shields.io/badge/arXiv-2505.03335-b31b1b.svg)](https://arxiv.org/abs/2505.03335)

- **[ICLR Workshop'26] SQLM** — *Self-Questioning Language Models*  
  [![arXiv](https://img.shields.io/badge/arXiv-2508.03682-b31b1b.svg)](https://arxiv.org/abs/2508.03682)

- **[arXiv'25.09] CLPO** — *CLPO: Curriculum Learning meets Policy Optimization for LLM Reasoning*  
  [![arXiv](https://img.shields.io/badge/arXiv-2509.25004-b31b1b.svg)](https://arxiv.org/abs/2509.25004)

- **[ICLR'26] Search self-play** — *Search Self-play: Pushing the Frontier of Agent Capability without Supervision*  
  [![arXiv](https://img.shields.io/badge/arXiv-2510.18821-b31b1b.svg)](https://arxiv.org/abs/2510.18821)

- **[arXiv'25.11] OpenSIR** — *OpenSIR: Open-Ended Self-Improving Reasoner*  
  [![arXiv](https://img.shields.io/badge/arXiv-2511.00602-b31b1b.svg)](https://arxiv.org/abs/2511.00602)

- **[ICML'26] SSR** — *Toward Training Superintelligent Software Agents through Self-Play SWE-RL*  
  [![arXiv](https://img.shields.io/badge/arXiv-2512.18552-b31b1b.svg)](https://arxiv.org/abs/2512.18552)

- **[arXiv'26.05] EvoEnv** — *Learning to Build the Environment: Self-Evolving Reasoning RL via Verifiable Environment Synthesis*  
  [![arXiv](https://img.shields.io/badge/arXiv-2605.14392-b31b1b.svg)](https://arxiv.org/abs/2605.14392)

- **[ICLR Workshop'26] ACE** — *ACE: Self-Evolving LLM Coding Framework via Adversarial Unit Test Generation and Preference Optimization*  
  [![arXiv](https://img.shields.io/badge/arXiv-2605.16299-b31b1b.svg)](https://arxiv.org/abs/2605.16299)

- **[arXiv'26.08] SPADE** — *SPADE: Self-Play in Adaptive Synthetic Executable Environments*  
  [![arXiv](https://img.shields.io/badge/arXiv-2608.19197-b31b1b.svg)](https://arxiv.org/abs/2608.19197)

- **[arXiv'26.09] DiagEvo<sup>⋆</sup>** — *Learning What to Practice: Diagnosis-Guided Self-Evolution for Language Models*  
  [![arXiv](https://img.shields.io/badge/arXiv-2609.00768-b31b1b.svg)](https://arxiv.org/abs/2609.00768)

<a id="l2-harness-env"></a>

#### Harness + Environment

> Tasks and skills co-evolve for a harness on top of the model.

- **[arXiv'26.07] SkillMentor<sup>†</sup>** — *SkillMentor: LLM Agent Self-Evolution via Learning Blind-Spot Diagnosis*  
  [![arXiv](https://img.shields.io/badge/arXiv-2607.27360-b31b1b.svg)](https://arxiv.org/abs/2607.27360)

- **[arXiv'26.09] V-Gym** — *V-Gym: Enhancing Agentic Visual Reasoning via Skill-Data Co-Evolution*  
  [![arXiv](https://img.shields.io/badge/arXiv-2609.34682-b31b1b.svg)](https://arxiv.org/abs/2609.34682)

<a id="l2-weights-crit"></a>

#### Weights + Criteria

> Learned or self-written rewards, judges, rubrics, and verifiers that co-evolve with the policy.

- **[NeurIPS'25] CURE** — *Co-Evolving LLM Coder and Unit Tester via Reinforcement Learning*  
  [![arXiv](https://img.shields.io/badge/arXiv-2506.03136-b31b1b.svg)](https://arxiv.org/abs/2506.03136)

- **[ACL'26] REFORM** — *Teach a Reward Model to Correct Itself: Reward Guided Adversarial Failure Discovery for Robust Reward Modeling*  
  [![arXiv](https://img.shields.io/badge/arXiv-2507.06419-b31b1b.svg)](https://arxiv.org/abs/2507.06419)

- **[arXiv'25.10] ASL** — *Towards Agentic Self-Learning LLMs in Search Environment*  
  [![arXiv](https://img.shields.io/badge/arXiv-2510.14253-b31b1b.svg)](https://arxiv.org/abs/2510.14253)

- **[ICLR'26] LaSeR** — *LaSeR: Reinforcement Learning with Last-Token Self-Rewarding*  
  [![arXiv](https://img.shields.io/badge/arXiv-2510.14943-b31b1b.svg)](https://arxiv.org/abs/2510.14943)

- **[CVPR'26] Adversarial critic** — *JarvisEvo: Towards a Self-Evolving Photo Editing Agent with Synergistic Editor-Evaluator Optimization*  
  [![arXiv](https://img.shields.io/badge/arXiv-2511.23002-b31b1b.svg)](https://arxiv.org/abs/2511.23002)

- **[ICML'26] CoNL** — *Conversation for Non-verifiable Learning: Self-Evolving LLMs through Meta-Evaluation*  
  [![arXiv](https://img.shields.io/badge/arXiv-2601.21464-b31b1b.svg)](https://arxiv.org/abs/2601.21464)

- **[arXiv'26.02] Rubrics** — *Reinforcing Chain-of-Thought Reasoning with Self-Evolving Rubrics*  
  [![arXiv](https://img.shields.io/badge/arXiv-2602.10885-b31b1b.svg)](https://arxiv.org/abs/2602.10885)

- **[arXiv'26.05] ICRL** — *ICRL: Learning to Internalize Self-Critique with Reinforcement Learning*  
  [![arXiv](https://img.shields.io/badge/arXiv-2605.15224-b31b1b.svg)](https://arxiv.org/abs/2605.15224)

- **[arXiv'26.06] RefGRPO** — *Closing the Reflection Gap: A Free Calibration Bonus for Agentic RL*  
  [![arXiv](https://img.shields.io/badge/arXiv-2606.14211-b31b1b.svg)](https://arxiv.org/abs/2606.14211)

- **[arXiv'26.08] J-Zero<sup>⋆</sup>** — *J-Zero: Unified Challenger–Solver–Judge Self-Evolution from Zero Data*  
  [![arXiv](https://img.shields.io/badge/arXiv-2608.26582-b31b1b.svg)](https://arxiv.org/abs/2608.26582)

- **[arXiv'26.09] UnifiedPlayers** — *UnifiedPlayers: Enhance Tool-Integrated Reasoning in Agentic Reinforcement Learning*  
  [![arXiv](https://img.shields.io/badge/arXiv-2609.20089-b31b1b.svg)](https://arxiv.org/abs/2609.20089)

- **[arXiv'26.09] CoVer** — *Information-Gain Rewards over Diversity-Pruned Tests: GT-Anchored Verifier Co-Training for Reliable Code Generation*  
  [![arXiv](https://img.shields.io/badge/arXiv-2609.21208-b31b1b.svg)](https://arxiv.org/abs/2609.21208)

- **[arXiv'26.10] FAULT** — *My FAULT: Self-Diagnosis as Credit Assignment in Self-Evolving Agentic Reinforcement Learning*  
  [![arXiv](https://img.shields.io/badge/arXiv-2610.01161-b31b1b.svg)](https://arxiv.org/abs/2610.01161)

<a id="l2-harness-crit"></a>

#### Harness + Criteria

> A harness component and the criteria behind its feedback co-evolve.

- **[arXiv'26.10] RIWANav<sup>†</sup>** — *RIWANav: Recursive World-Action Models with Self-Improvement for Urban Navigation*  
  [![arXiv](https://img.shields.io/badge/arXiv-2610.08640-b31b1b.svg)](https://arxiv.org/abs/2610.08640)

---

<a id="recursive"></a>

## Recursive Self-Improvement

> The improver updates itself while the agent system becomes stronger: policy improvement one level up. Each entry shows its **level** and its **improvement mode** (*Explicit* or *Implicit*).

<a id="l3"></a>

### L3: Fixed Environment, Criteria, and Validation

> The improver updates itself, while *E*, *C*, and *Val* stay fixed.

<a id="l3-weights"></a>

#### Weights

> A model learns to direct the updates of its own weights, for example by writing its own fine-tuning data and directives.

- **[NeurIPS'25] SEAL** — *Self-Adapting Language Models*  
  [![arXiv](https://img.shields.io/badge/arXiv-2506.10943-b31b1b.svg)](https://arxiv.org/abs/2506.10943) ![Level](https://img.shields.io/badge/Level-L3-6F42C1.svg) ![Mode](https://img.shields.io/badge/Mode-Explicit-2EA44F.svg)

- **[arXiv'26.01] Self-edit templates** — *Search over Self-Edit Strategies for LLM Adaptation*  
  [![arXiv](https://img.shields.io/badge/arXiv-2601.14532-b31b1b.svg)](https://arxiv.org/abs/2601.14532) ![Level](https://img.shields.io/badge/Level-L3-6F42C1.svg) ![Mode](https://img.shields.io/badge/Mode-Explicit-2EA44F.svg)

- **[ICLR Workshop'26] MASS** — *Test-Time Meta-Adaptation with Self-Synthesis*  
  [![arXiv](https://img.shields.io/badge/arXiv-2603.03524-b31b1b.svg)](https://arxiv.org/abs/2603.03524) ![Level](https://img.shields.io/badge/Level-L3-6F42C1.svg) ![Mode](https://img.shields.io/badge/Mode-Explicit-2EA44F.svg)

- **[AAAI Bridge'26] SOLAR** — *SOLAR: A Self-Optimizing Open-Ended Autonomous Agent for Lifelong Learning and Continual Adaptation*  
  [![arXiv](https://img.shields.io/badge/arXiv-2605.20189-b31b1b.svg)](https://arxiv.org/abs/2605.20189) ![Level](https://img.shields.io/badge/Level-L3-6F42C1.svg) ![Mode](https://img.shields.io/badge/Mode-Explicit-2EA44F.svg)

- **[arXiv'26.06] Sleep** — *Language Models Need Sleep: Learning to Self-Modify and Consolidate Memories*  
  [![arXiv](https://img.shields.io/badge/arXiv-2606.03979-b31b1b.svg)](https://arxiv.org/abs/2606.03979) ![Level](https://img.shields.io/badge/Level-L3-6F42C1.svg) ![Mode](https://img.shields.io/badge/Mode-Explicit-2EA44F.svg)

- **[arXiv'26.10] Multi-agent self-supervision<sup>⋆‡</sup>** — *Recursive Self-Improvement through Multi-Agent Self-Supervision*  
  [![arXiv](https://img.shields.io/badge/arXiv-2610.12176-b31b1b.svg)](https://arxiv.org/abs/2610.12176) ![Level](https://img.shields.io/badge/Level-L3%E2%80%A0-6F42C1.svg) ![Mode](https://img.shields.io/badge/Mode-Implicit-D9822B.svg)

- **[arXiv'26.10] R²Orch<sup>⋆</sup>** — *R²Orch: Recursive Self-Improvement for Agent Orchestration via Self-Play within a Skill-Internalization Loop*  
  [![arXiv](https://img.shields.io/badge/arXiv-2610.22740-b31b1b.svg)](https://arxiv.org/abs/2610.22740) ![Level](https://img.shields.io/badge/Level-L3%E2%80%A0-6F42C1.svg) ![Mode](https://img.shields.io/badge/Mode-Explicit-2EA44F.svg)

- **[arXiv'26.11] Self-rewriting<sup>⋆</sup>** — *Language Models Can Rewrite Their Own Weights*  
  [![arXiv](https://img.shields.io/badge/arXiv-2611.21885-b31b1b.svg)](https://arxiv.org/abs/2611.21885) ![Level](https://img.shields.io/badge/Level-L3%E2%80%A0-6F42C1.svg) ![Mode](https://img.shields.io/badge/Mode-Implicit-D9822B.svg)

- **[arXiv'26.11] Self-WSP<sup>⋆</sup>** — *Self-WSP: Can Language Models Improve Themselves Through Weight-Space Programming?*  
  [![arXiv](https://img.shields.io/badge/arXiv-2611.28833-b31b1b.svg)](https://arxiv.org/abs/2611.28833) ![Level](https://img.shields.io/badge/Level-L3%E2%80%A0-6F42C1.svg) ![Mode](https://img.shields.io/badge/Mode-Implicit-D9822B.svg)

<a id="l3-weights-harness"></a>

#### Weights and Harness

> The improver updates both the model and its harness.

- **[arXiv'26.10] RSIPO<sup>⋆</sup>** — *RSIPO: Recursive Self-Improving Policy Optimization for Agentic Reinforcement Learning via Skill-Policy Co-Evolution*  
  [![arXiv](https://img.shields.io/badge/arXiv-2610.15772-b31b1b.svg)](https://arxiv.org/abs/2610.15772) ![Level](https://img.shields.io/badge/Level-L3%E2%80%A0-6F42C1.svg) ![Mode](https://img.shields.io/badge/Mode-Explicit-2EA44F.svg)

- **[arXiv'26.10] RSIFlow<sup>⋆‡</sup>** — *RSIFlow: Adaptive Self-Improvement Workflows with an Evolving Meta-Agent*  
  [![arXiv](https://img.shields.io/badge/arXiv-2610.21791-b31b1b.svg)](https://arxiv.org/abs/2610.21791) ![Level](https://img.shields.io/badge/Level-L3%E2%80%A0-6F42C1.svg) ![Mode](https://img.shields.io/badge/Mode-Implicit-D9822B.svg)

- **[arXiv'26.11] JoMoHa<sup>⋆</sup>** — *JoMoHa: Joint Model–Harness Optimization with Reinforcement Learning*  
  [![arXiv](https://img.shields.io/badge/arXiv-2611.11499-b31b1b.svg)](https://arxiv.org/abs/2611.11499) ![Level](https://img.shields.io/badge/Level-L3%E2%80%A0-6F42C1.svg) ![Mode](https://img.shields.io/badge/Mode-Explicit-2EA44F.svg)

- **[arXiv'26.11] MedicalRSI<sup>⋆</sup>** — *MedicalRSI: Medical Recursive Self-Improving Agents via Clinical Model-Harness Co-Evolution*  
  [![arXiv](https://img.shields.io/badge/arXiv-2611.26806-b31b1b.svg)](https://arxiv.org/abs/2611.26806) ![Level](https://img.shields.io/badge/Level-L3%E2%80%A0-6F42C1.svg) ![Mode](https://img.shields.io/badge/Mode-Explicit-2EA44F.svg)

<a id="l3-prompts"></a>

#### Prompts and Control Code

> The improver rewrites the prompts and code by which it improves the agent.

- **[COLM'24] STOP** — *Self-Taught Optimizer (STOP): Recursively Self-Improving Code Generation*  
  [![arXiv](https://img.shields.io/badge/arXiv-2310.02304-b31b1b.svg)](https://arxiv.org/abs/2310.02304) ![Level](https://img.shields.io/badge/Level-L3-6F42C1.svg) ![Mode](https://img.shields.io/badge/Mode-Explicit-2EA44F.svg)

- **[NeurIPS'26] SePO<sup>§</sup>** — *SePO: Self-Evolving Prompt Agent for System Prompt Optimization*  
  [![arXiv](https://img.shields.io/badge/arXiv-2606.04465-b31b1b.svg)](https://arxiv.org/abs/2606.04465) ![Level](https://img.shields.io/badge/Level-L3-6F42C1.svg) ![Mode](https://img.shields.io/badge/Mode-Explicit-2EA44F.svg)

- **[arXiv'26.06] Self-Harness<sup>⋆</sup>** — *Self-Harness: Harnesses That Improve Themselves*  
  [![arXiv](https://img.shields.io/badge/arXiv-2606.09498-b31b1b.svg)](https://arxiv.org/abs/2606.09498) ![Level](https://img.shields.io/badge/Level-L3%E2%80%A0-6F42C1.svg) ![Mode](https://img.shields.io/badge/Mode-Implicit-D9822B.svg)

- **[arXiv'26.08] MGM** — *Mendel Gödel Machine: Recursive Self-Improving Coding Agents via Comparative Evolution*  
  [![arXiv](https://img.shields.io/badge/arXiv-2608.07645-b31b1b.svg)](https://arxiv.org/abs/2608.07645) ![Level](https://img.shields.io/badge/Level-L3-6F42C1.svg) ![Mode](https://img.shields.io/badge/Mode-Explicit-2EA44F.svg)

- **[arXiv'26.08] HSI<sup>‡</sup>** — *Hierarchical Self-Improvement: A Framework for Task-Specific Evolvable Agent Harnesses*  
  [![arXiv](https://img.shields.io/badge/arXiv-2608.08466-b31b1b.svg)](https://arxiv.org/abs/2608.08466) ![Level](https://img.shields.io/badge/Level-L3%E2%80%A0-6F42C1.svg) ![Mode](https://img.shields.io/badge/Mode-Implicit-D9822B.svg)

- **[arXiv'26.09] Hyper agent** — *Hyper Algorithm Design Agent: Evolving Learnable Optimizer from Zero*  
  [![arXiv](https://img.shields.io/badge/arXiv-2609.35328-b31b1b.svg)](https://arxiv.org/abs/2609.35328) ![Level](https://img.shields.io/badge/Level-L3-6F42C1.svg) ![Mode](https://img.shields.io/badge/Mode-Implicit-D9822B.svg)

- **[arXiv'26.09] Self-evolving harness<sup>‡</sup>** — *Self-Evolving Harness on Multiple Tasks with the Agent as Its Own Optimizer*  
  [![arXiv](https://img.shields.io/badge/arXiv-2609.38372-b31b1b.svg)](https://arxiv.org/abs/2609.38372) ![Level](https://img.shields.io/badge/Level-L3-6F42C1.svg) ![Mode](https://img.shields.io/badge/Mode-Implicit-D9822B.svg)

- **[arXiv'26.10] VERSE<sup>‡</sup>** — *VERSE: Verified Self-Evolving Optimizer for Agent Harnesses*  
  [![arXiv](https://img.shields.io/badge/arXiv-2610.02616-b31b1b.svg)](https://arxiv.org/abs/2610.02616) ![Level](https://img.shields.io/badge/Level-L3-6F42C1.svg) ![Mode](https://img.shields.io/badge/Mode-Implicit-D9822B.svg)

- **[arXiv'26.10] Organon<sup>⋆‡</sup>** — *Organon: From Evolutionary Search to Recursive Self-Improving Agents for Scientific Discovery*  
  [![arXiv](https://img.shields.io/badge/arXiv-2610.33046-b31b1b.svg)](https://arxiv.org/abs/2610.33046) ![Level](https://img.shields.io/badge/Level-L3%E2%80%A0-6F42C1.svg) ![Mode](https://img.shields.io/badge/Mode-Implicit-D9822B.svg)

- **[arXiv'26.11] BOXBOX<sup>⋆</sup>** — *BOXBOX: Recursive Harness Self-Improvement for Long-Running Performance Optimization*  
  [![arXiv](https://img.shields.io/badge/arXiv-2611.09218-b31b1b.svg)](https://arxiv.org/abs/2611.09218) ![Level](https://img.shields.io/badge/Level-L3%E2%80%A0-6F42C1.svg) ![Mode](https://img.shields.io/badge/Mode-Implicit-D9822B.svg)

- **[arXiv'26.11] EvoViM<sup>⋆‡</sup>** — *EvoViM: Recursively Self-Evolving Visual Agents for Exploration with Deferred Queries*  
  [![arXiv](https://img.shields.io/badge/arXiv-2611.28574-b31b1b.svg)](https://arxiv.org/abs/2611.28574) ![Level](https://img.shields.io/badge/Level-L3%E2%80%A0-6F42C1.svg) ![Mode](https://img.shields.io/badge/Mode-Implicit-D9822B.svg)

<a id="l3-prompts-tools"></a>

#### Prompts, Control Code, and Tools

> Coding agents that edit their own source code, including the code that searches for updates.

- **[ACL'25] Gödel Agent** — *Gödel Agent: A Self-Referential Agent Framework for Recursive Self-Improvement*  
  [![arXiv](https://img.shields.io/badge/arXiv-2410.04444-b31b1b.svg)](https://arxiv.org/abs/2410.04444) ![Level](https://img.shields.io/badge/Level-L3-6F42C1.svg) ![Mode](https://img.shields.io/badge/Mode-Implicit-D9822B.svg)

- **[ICLR Workshop'25] SICA** — *A Self-Improving Coding Agent*  
  [![arXiv](https://img.shields.io/badge/arXiv-2504.15228-b31b1b.svg)](https://arxiv.org/abs/2504.15228) ![Level](https://img.shields.io/badge/Level-L3-6F42C1.svg) ![Mode](https://img.shields.io/badge/Mode-Implicit-D9822B.svg)

- **[ICLR'26] DGM** — *Darwin Gödel Machine: Open-Ended Evolution of Self-Improving Agents*  
  [![arXiv](https://img.shields.io/badge/arXiv-2505.22954-b31b1b.svg)](https://arxiv.org/abs/2505.22954) ![Level](https://img.shields.io/badge/Level-L3-6F42C1.svg) ![Mode](https://img.shields.io/badge/Mode-Implicit-D9822B.svg)

- **[ICLR'26] HGM** — *Huxley-Gödel Machine: Human-Level Coding Agent Development by an Approximation of the Optimal Self-Improving Machine*  
  [![arXiv](https://img.shields.io/badge/arXiv-2510.21614-b31b1b.svg)](https://arxiv.org/abs/2510.21614) ![Level](https://img.shields.io/badge/Level-L3-6F42C1.svg) ![Mode](https://img.shields.io/badge/Mode-Explicit-2EA44F.svg)

- **[ICLR Workshop'26] GEA** — *Group-Evolving Agents: Open-Ended Self-Improvement via Experience Sharing*  
  [![arXiv](https://img.shields.io/badge/arXiv-2602.04837-b31b1b.svg)](https://arxiv.org/abs/2602.04837) ![Level](https://img.shields.io/badge/Level-L3%E2%80%A0-6F42C1.svg) ![Mode](https://img.shields.io/badge/Mode-Implicit-D9822B.svg)

- **[arXiv'26.03] Hyperagents** — *Hyperagents*  
  [![arXiv](https://img.shields.io/badge/arXiv-2603.19461-b31b1b.svg)](https://arxiv.org/abs/2603.19461) ![Level](https://img.shields.io/badge/Level-L3-6F42C1.svg) ![Mode](https://img.shields.io/badge/Mode-Implicit-D9822B.svg)

- **[arXiv'26.07] Lean agent** — *Self-Modifying Lean Proof Agents with Verifier-Grounded Benchmark Coevolution*  
  [![arXiv](https://img.shields.io/badge/arXiv-2607.17352-b31b1b.svg)](https://arxiv.org/abs/2607.17352) ![Level](https://img.shields.io/badge/Level-L3-6F42C1.svg) ![Mode](https://img.shields.io/badge/Mode-Implicit-D9822B.svg)

- **[arXiv'26.09] SIFT** — *Self Improvement via Fast Tree-search*  
  [![arXiv](https://img.shields.io/badge/arXiv-2609.19526-b31b1b.svg)](https://arxiv.org/abs/2609.19526) ![Level](https://img.shields.io/badge/Level-L3%E2%80%A0-6F42C1.svg) ![Mode](https://img.shields.io/badge/Mode-Implicit-D9822B.svg)

- **[arXiv'26.09] SelfSearch<sup>⋆‡</sup>** — *SelfSearch: Reward-Free Search for Self-Improving Agents*  
  [![arXiv](https://img.shields.io/badge/arXiv-2609.37968-b31b1b.svg)](https://arxiv.org/abs/2609.37968) ![Level](https://img.shields.io/badge/Level-L3%E2%80%A0-6F42C1.svg) ![Mode](https://img.shields.io/badge/Mode-Implicit-D9822B.svg)

- **[arXiv'26.10] IDM<sup>⋆</sup>** — *Predict Before You Modify: Learning Improvement Dynamics for Self-Evolving Agents*  
  [![arXiv](https://img.shields.io/badge/arXiv-2610.13991-b31b1b.svg)](https://arxiv.org/abs/2610.13991) ![Level](https://img.shields.io/badge/Level-L3%E2%80%A0-6F42C1.svg) ![Mode](https://img.shields.io/badge/Mode-Implicit-D9822B.svg)

- **[arXiv'26.10] RSI on a budget<sup>⋆</sup>** — *Recursive Self-Improvement on a Budget: Scoring Code Edits Before They Run*  
  [![arXiv](https://img.shields.io/badge/arXiv-2610.29121-b31b1b.svg)](https://arxiv.org/abs/2610.29121) ![Level](https://img.shields.io/badge/Level-L3%E2%80%A0-6F42C1.svg) ![Mode](https://img.shields.io/badge/Mode-Explicit-2EA44F.svg)

- **[arXiv'26.11] ELITE<sup>⋆‡</sup>** — *Evaluation-Free Recursive Self-Improvement for Coding Agents*  
  [![arXiv](https://img.shields.io/badge/arXiv-2611.21056-b31b1b.svg)](https://arxiv.org/abs/2611.21056) ![Level](https://img.shields.io/badge/Level-L3%E2%80%A0-6F42C1.svg) ![Mode](https://img.shields.io/badge/Mode-Implicit-D9822B.svg)

<a id="l3-skills"></a>

#### Tools and Skills

> The improver evolves the meta-skills that create or revise skills.

- **[arXiv'26.07] MetaSkill-Evolve** — *MetaSkill-Evolve: Recursive Self-Improvement of LLM Agents via Two-Timescale Meta-Skill Evolution*  
  [![arXiv](https://img.shields.io/badge/arXiv-2607.05297-b31b1b.svg)](https://arxiv.org/abs/2607.05297) ![Level](https://img.shields.io/badge/Level-L3-6F42C1.svg) ![Mode](https://img.shields.io/badge/Mode-Explicit-2EA44F.svg)

- **[arXiv'26.10] HMED** — *Learning from Revision Consequences: Hindsight Meta-Experience Distillation for Self-Improving Agents*  
  [![arXiv](https://img.shields.io/badge/arXiv-2610.07979-b31b1b.svg)](https://arxiv.org/abs/2610.07979) ![Level](https://img.shields.io/badge/Level-L3%E2%80%A0-6F42C1.svg) ![Mode](https://img.shields.io/badge/Mode-Explicit-2EA44F.svg)

- **[arXiv'26.10] PhysEvo<sup>⋆</sup>** — *PhysEvo: Astra Can Act, Let It*  
  [![arXiv](https://img.shields.io/badge/arXiv-2610.08995-b31b1b.svg)](https://arxiv.org/abs/2610.08995) ![Level](https://img.shields.io/badge/Level-L3%E2%80%A0-6F42C1.svg) ![Mode](https://img.shields.io/badge/Mode-Implicit-D9822B.svg)

- **[arXiv'26.10] Skill<sup>∞</sup> <sup>⋆</sup>** — *Skill<sup>∞</sup>: Recursive Self-Improvement for Agent Skill Optimization*  
  [![arXiv](https://img.shields.io/badge/arXiv-2610.35434-b31b1b.svg)](https://arxiv.org/abs/2610.35434) ![Level](https://img.shields.io/badge/Level-L3%E2%80%A0-6F42C1.svg) ![Mode](https://img.shields.io/badge/Mode-Explicit-2EA44F.svg)

<a id="l4"></a>

### L4: Co-Evolving Environment, Criteria, and Validation

> The improver updates itself and at least one of *E*, *C*, or *Val*.

- **[arXiv'26.06] RQGM** — *The Red Queen Gödel Machine: Co-Evolving Agents and Their Evaluators*  
  [![arXiv](https://img.shields.io/badge/arXiv-2606.26294-b31b1b.svg)](https://arxiv.org/abs/2606.26294) ![Level](https://img.shields.io/badge/Level-L4-6F42C1.svg) ![Mode](https://img.shields.io/badge/Mode-Explicit-2EA44F.svg)

- **[arXiv'26.07] HASE** — *Harness-Aware Self-Evolving: Co-Evolving Model Weights, Harness, and Task Solutions*  
  [![arXiv](https://img.shields.io/badge/arXiv-2607.03935-b31b1b.svg)](https://arxiv.org/abs/2607.03935) ![Level](https://img.shields.io/badge/Level-L4%E2%80%A0-6F42C1.svg) ![Mode](https://img.shields.io/badge/Mode-Implicit-D9822B.svg)

---

<a id="benchmarks"></a>

## Benchmarks

> Environments used to evaluate self-improving systems, grouped by protocol.

<a id="bench-episodic"></a>

### Episodic and Open-Ended Task Suites

> Each task is solved independently, and improvement is measured by re-running the benchmark after each iteration.

- **[ICLR'21] ALFWorld** — *ALFWorld: Aligning Text and Embodied Environments for Interactive Learning*  
  [![arXiv](https://img.shields.io/badge/arXiv-2010.03768-b31b1b.svg)](https://arxiv.org/abs/2010.03768)  
  Domain: Embodied tasks · Metric: Success rate

- **[NeurIPS'21] MATH** — *Measuring Mathematical Problem Solving With the MATH Dataset*  
  [![arXiv](https://img.shields.io/badge/arXiv-2103.03874-b31b1b.svg)](https://arxiv.org/abs/2103.03874)  
  Domain: Mathematics · Metric: Accuracy

- **[NeurIPS'22] MineDojo** — *MineDojo: Building Open-Ended Embodied Agents with Internet-Scale Knowledge*  
  [![arXiv](https://img.shields.io/badge/arXiv-2206.08853-b31b1b.svg)](https://arxiv.org/abs/2206.08853)  
  Domain: Minecraft · Metric: Success rate

- **[ICLR'24] WebArena** — *WebArena: A Realistic Web Environment for Building Autonomous Agents*  
  [![arXiv](https://img.shields.io/badge/arXiv-2307.13854-b31b1b.svg)](https://arxiv.org/abs/2307.13854)  
  Domain: Web navigation · Metric: Success rate

- **[ICLR'24] SWE-bench** — *SWE-bench: Can Language Models Resolve Real-World GitHub Issues?*  
  [![arXiv](https://img.shields.io/badge/arXiv-2310.06770-b31b1b.svg)](https://arxiv.org/abs/2310.06770)  
  Domain: Software engineering · Metric: Resolve rate

- **[ICLR'24] GAIA** — *GAIA: a benchmark for General AI Assistants*  
  [![arXiv](https://img.shields.io/badge/arXiv-2311.12983-b31b1b.svg)](https://arxiv.org/abs/2311.12983)  
  Domain: General assistance · Metric: Exact match

- **[NeurIPS'24] OSWorld** — *OSWorld: Benchmarking Multimodal Agents for Open-Ended Tasks in Real Computer Environments*  
  [![arXiv](https://img.shields.io/badge/arXiv-2404.07972-b31b1b.svg)](https://arxiv.org/abs/2404.07972)  
  Domain: Computer use · Metric: Success rate

- **[ICLR'25] MLE-bench** — *MLE-bench: Evaluating Machine Learning Agents on Machine Learning Engineering*  
  [![arXiv](https://img.shields.io/badge/arXiv-2410.07095-b31b1b.svg)](https://arxiv.org/abs/2410.07095)  
  Domain: ML engineering · Metric: Medal rate

<a id="bench-streaming"></a>

### Streaming Benchmarks

> Tasks arrive in sequence, and the benchmark measures whether experience on earlier tasks improves later ones.

- **[NeurIPS'24] StreamBench** — *StreamBench: Towards Benchmarking Continuous Improvement of Language Agents*  
  [![arXiv](https://img.shields.io/badge/arXiv-2406.08747-b31b1b.svg)](https://arxiv.org/abs/2406.08747)  
  Domain: Multi-domain · Metric: Streaming accuracy

- **[arXiv'25.11] Evo-Memory** — *Evo-Memory: Benchmarking LLM Agent Test-time Learning with Self-Evolving Memory*  
  [![arXiv](https://img.shields.io/badge/arXiv-2511.20857-b31b1b.svg)](https://arxiv.org/abs/2511.20857)  
  Domain: Multi-domain · Metric: Gain from memory

- **[arXiv'26.04] SEA-Eval** — *SEA-Eval: A Benchmark for Evaluating Self-Evolving Agents Beyond Episodic Assessment*  
  [![arXiv](https://img.shields.io/badge/arXiv-2604.08988-b31b1b.svg)](https://arxiv.org/abs/2604.08988)  
  Domain: Multi-domain · Metric: Success, token cost

- **[arXiv'26.08] AgentStream** — *AgentStream: How Well Do Self-Evolving LLM Agents Perform Under Streaming Tasks?*  
  [![arXiv](https://img.shields.io/badge/arXiv-2608.00155-b31b1b.svg)](https://arxiv.org/abs/2608.00155)  
  Domain: Agentic tasks · Metric: Success rate

- **[arXiv'26.08] FinEvo-Bench** — *FinEvo-Bench: A Longitudinal Benchmark for Self-Evolving Agents in Professional Financial Workflows*  
  [![arXiv](https://img.shields.io/badge/arXiv-2608.06144-b31b1b.svg)](https://arxiv.org/abs/2608.06144)  
  Domain: Financial workflows · Metric: Rubric gain

<a id="bench-selfevo"></a>

### Self-Evolution Benchmarks

> The tasks the system learns from are separated from the tasks it is tested on, so that a gain can be attributed to the update.

- **[arXiv'26.06] SEAGym** — *SEAGym: An Evaluation Environment for Self-Evolving LLM Agents*  
  [![arXiv](https://img.shields.io/badge/arXiv-2606.17546-b31b1b.svg)](https://arxiv.org/abs/2606.17546)  
  Domain: Terminal use, QA · Metric: ID/OOD gain

- **[arXiv'26.08] GDPevo** — *GDPevo: Evaluating Agent Self-Evolution on Real Business Tasks*  
  [![arXiv](https://img.shields.io/badge/arXiv-2608.03764-b31b1b.svg)](https://arxiv.org/abs/2608.03764)  
  Domain: Enterprise workflows · Metric: Accuracy gain

<a id="bench-improver"></a>

### Benchmarks of the Improver

> An agent is scored by the system it builds or improves, using an evaluator hidden from it.

- **[arXiv'26.06] Meta-Agent Challenge** — *The Meta-Agent Challenge: Are Current Agents Capable of Autonomous Agent Development?*  
  [![arXiv](https://img.shields.io/badge/arXiv-2606.04455-b31b1b.svg)](https://arxiv.org/abs/2606.04455)  
  Domain: Agent development · Metric: Score of built agent

- **[arXiv'26.08] AI4AI-Bench** — *AI4AI-Bench: Benchmarking LLM Agents in Algorithmic Design for Recursive Self-Improvement*  
  [![arXiv](https://img.shields.io/badge/arXiv-2608.20318-b31b1b.svg)](https://arxiv.org/abs/2608.20318)  
  Domain: Training algorithms · Metric: Normalized score

- **[arXiv'26.10] RSIGym** — *RSIGym: A Flexible Environment for Recursive Self-Improvement*  
  [![arXiv](https://img.shields.io/badge/arXiv-2610.10310-b31b1b.svg)](https://arxiv.org/abs/2610.10310)  
  Domain: Multi-domain · Metric: Gap closure

---

<a id="related-surveys"></a>

## Related Surveys

> Surveys of self-evolving, self-improving, and recursively self-improving systems.

- **[arXiv'24.04]** *A Survey on Self-Evolution of Large Language Models*  
  [![arXiv](https://img.shields.io/badge/arXiv-2404.14387-b31b1b.svg)](https://arxiv.org/abs/2404.14387)

- **[arXiv'25.04]** *Advances and Challenges in Foundation Agents: From Brain-Inspired Intelligence to Evolutionary, Collaborative, and Safe Systems*  
  [![arXiv](https://img.shields.io/badge/arXiv-2504.01990-b31b1b.svg)](https://arxiv.org/abs/2504.01990)

- **[TMLR'26]** *A Survey of Self-Evolving Agents: What, When, How, and Where to Evolve on the Path to Artificial Super Intelligence*  
  [![arXiv](https://img.shields.io/badge/arXiv-2507.21046-b31b1b.svg)](https://arxiv.org/abs/2507.21046)

- **[arXiv'25.08]** *A Comprehensive Survey of Self-Evolving AI Agents: A New Paradigm Bridging Foundation Models and Lifelong Agentic Systems*  
  [![arXiv](https://img.shields.io/badge/arXiv-2508.07407-b31b1b.svg)](https://arxiv.org/abs/2508.07407)

- **[GitHub'26]** *Towards AI That Improves Itself: A Survey of Recursive Self-Improvement*  
  [![GitHub](https://img.shields.io/badge/GitHub-repo-181717.svg?logo=github)](https://github.com/Lee1003-lee/Awesome-RSI-Research)

- **[TMLR'26]** *A Survey of Agentic Reasoning for Large Language Models: Towards Recursively Self-Improving and Collective Agents*  
  [![arXiv](https://img.shields.io/badge/arXiv-2601.12538-b31b1b.svg)](https://arxiv.org/abs/2601.12538)

- **[TMLR'26]** *Self-Improvement of Large Language Models: A Technical Overview and Future Outlook*  
  [![arXiv](https://img.shields.io/badge/arXiv-2603.25681-b31b1b.svg)](https://arxiv.org/abs/2603.25681)

- **[arXiv'26.07]** *Recursive Self-Improvement in AI: From Bounded Self-Refinement to Autonomous Research Loops*  
  [![arXiv](https://img.shields.io/badge/arXiv-2607.07663-b31b1b.svg)](https://arxiv.org/abs/2607.07663)

- **[arXiv'26.07]** *Self-Improvements in Modern Agentic Systems: A Survey*  
  [![arXiv](https://img.shields.io/badge/arXiv-2607.13104-b31b1b.svg)](https://arxiv.org/abs/2607.13104)

---

<a id="citation"></a>

## Citation

If you find this repository useful, please consider citing the **original papers** listed above and/or citing our survey:

```bibtex
@misc{zhang2026rsisurvey,
  title  = {Recursive Self-Improvement: A Reinforcement Learning Formulation and a Survey},
  author = {Yudi Zhang and Tianjin Huang},
  year   = {2026},
  url    = {https://github.com/TianjinYellow/Awesome-Recursive-Self-Improvement}
}
```
