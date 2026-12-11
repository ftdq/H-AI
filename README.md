# H-AI: LLM-Enabled Hybrid Human–AI Literature Map

This repository accompanies the manuscript **“A Survey on LLM Enabled Hybrid Human-AI.”** It provides a curated map of the literature used to examine how large language models (LLMs) are changing hybrid human–AI (H-AI) systems and to develop the Physical–Cyber–Thinking–Social Spaces for Artificial Intelligence (PCTS-AI) framework.

The repository originally contained a broad list of LLM resources. The current version replaces that list with the literature set actually used in the revised manuscript and documents how the set was assembled.

> **Snapshot status:** search executed on 4 August 2026; manuscript-level citation audit synchronized on 10 August 2026; README documentation updated on 11 December 2026.

## Contents

- [Scope](#scope)
- [PCTS-AI at a glance](#pcts-ai-at-a-glance)
- [Design principles](#design-principles)
- [Evaluation blueprint](#evaluation-blueprint)
- [Application scenarios](#application-scenarios)
- [Search strategy](#search-strategy)
- [Review workflow](#review-workflow)
- [Human assessment and adjudication](#human-assessment-and-adjudication)
- [Final evidence map](#final-evidence-map)
- [Curated reference collection](#curated-reference-collection)
- [Inclusion boundaries](#inclusion-boundaries)
- [Interpretation notes](#important-interpretation-notes)
- [Reproducibility and supplementary records](#reproducibility-and-supplementary-records)
- [How to use this repository](#how-to-use-this-repository)
- [Citation](#citation)
- [Maintenance](#maintenance)

## Scope

We use **H-AI** for systems in which human cognitive input and AI computation are structurally coupled to accomplish a task. **LLM-enabled H-AI** is the subset in which a large language model or multimodal foundation model supports interaction, reasoning, retrieval, or content generation.

The review focuses on five connected areas:

1. frameworks and theoretical foundations;
2. human–AI interaction and system design;
3. evaluation, trust, reliability, and governance;
4. applications, especially healthcare and scientific research;
5. deployment, infrastructure, latency, privacy, and scalability.

The work is a **structured scoping review and framework synthesis**, not a formal systematic review or meta-analysis.

## PCTS-AI at a glance

| Space | Role in H-AI | Representative concerns |
|---|---|---|
| Physical Space | Embodied and multimodal interaction between users and systems | interaction latency, modality switching, AR/VR, speech, gesture, gaze, haptics |
| Cyber Space | Communication, computing, data, and security substrate | end-to-end latency, data integrity, privacy boundaries, edge/cloud coordination |
| Thinking Space | Cognitive support while preserving human judgment and decision authority | hallucination, uncertainty, retrieval, memory, override, calibration |
| Social Space | Coordination among people and AI agents | role clarity, trust calibration, handover, accountability, coordination overhead |

PCTS-AI treats these spaces as coupled parts of one system rather than independent modules. The manuscript links the decomposition to runtime interfaces, candidate metrics, staged evaluation, and domain-specific profiles.

![The PCTS-AI framework](figures/pcts-ai-framework.jpg)

*Figure 1. The four spaces and the runtime state flows among them (manuscript Fig. 5).*

Most cross-space failures originate at the interfaces, so the literature map is organized by both space and interface:

| Interface | State exchanged | Typical failure |
|---|---|---|
| Physical–Cyber | sensor streams, rendered output, control commands | delayed or corrupted interaction data |
| Cyber–Thinking | retrieved context, evidence, inference requests | stale, inconsistent, or incomplete context |
| Thinking–Social | proposals, uncertainty, overrides, handover | unrecorded overrides, unclear ownership |
| Cyber–Social | coordination messages, shared task state | lost or tampered messages, divergent state |
| Physical–Social | alerts, task status, role cues | misrouted alerts, role ambiguity |

## Design principles

Five cross-space principles follow from the framework's foundations. Each is paired here with the decision it forces and the measure that indicates whether it is working. The full mapping, including the evaluation stage and the open research question, is Table V of the manuscript.

| Principle | What it requires | How it is checked |
|---|---|---|
| **P1 Human authority** | One named decision owner per function; AI actions classified as advisory or executable, with an explicit grant before an action becomes executable. | user override rate, role ambiguity rate, appropriate intervention and unauthorized-action rates |
| **P2 Reversibility and gating** | Proposed, confirmed, and applied states; rollback for reversible actions; confirmation with a stated reason for irreversible ones. | interaction latency, latency-budget compliance, rollback success rate, state recovery time |
| **P3 Capability transparency** | Source provenance, capability boundaries, and an unsupported or uncertain tag on each claim or intermediate artifact. | hallucination rate, decision calibration error, claim inspection and user error-detection rates |
| **P4 Cross-space consistency** | A shared state contract per interface with a timestamp, a maximum staleness, and a reconciliation rule for conflicting state. | end-to-end data latency, latency-budget compliance, state-inconsistency rate, reconciliation time |
| **P5 Trust calibration** | Task-conditioned reliability and evidence cues instead of a static confidence claim; reliance audited across repeated trials. | trust calibration score, appropriate reliance rate, erroneous-suggestion adoption rate |

## Evaluation blueprint

```mermaid
flowchart LR
    S1["Stage 1<br/>each space in isolation"] --> S2["Stage 2<br/>space pairs and triples"]
    S2 --> S3["Stage 3<br/>full system with users"]
    S1 -.-> M1["per-space metrics<br/>prespecified protocol"]
    S2 -.-> M2["injected delay, stale state,<br/>erroneous AI output"]
    S3 -.-> M3["task outcome, override,<br/>error detection, calibration"]
```

Stage 1 checks each space against the per-space metrics under a prespecified protocol. Stage 2 tests coupling directly by injecting the failures that coupling predicts: communication delay, stale state, and erroneous AI output. Stage 3 evaluates the full system with users over repeated sessions rather than in a single exposure. When two designs are compared, the underlying model is held fixed so that differences are attributable to design rather than to model capability.

## Application scenarios

The repository uses two scenarios to show how the framework adapts. Both are design analyses, not validated deployments.

### Smart healthcare: surgical assistance

![Surgical assistance](figures/surgical-assistance.jpg)

*Figure 2. Space-level roles in intelligent surgical assistance (manuscript Fig. 6).*

| Space | Role in the scenario | Design concern |
|---|---|---|
| Physical | AR overlays of anatomy and vital signs; voice, gesture, and haptic control | keeping attention on the patient rather than the interface |
| Cyber | intraoperative imaging, sensor, and record data; edge processing for latency-critical feedback | latency budget, data locality, audit path |
| Thinking | real-time anomaly flags and evidence-linked suggestions | surgeon confirmation, uncertainty display, override logging |
| Social | coordination of surgeons, anesthetists, nurses, and remote consultants | named owners for alerts and handovers |

### Scientific discovery: target discovery

![Target discovery](figures/target-discovery.jpg)

*Figure 3. Space-level roles in early-stage target discovery (manuscript Fig. 7).*

| Space | Role in the scenario | Design concern |
|---|---|---|
| Physical | inspection of molecular structures and interaction with AI assistants | cognitive cost of switching between representations |
| Cyber | public and private databases, high-performance computing | provenance, versioning, reproducibility |
| Thinking | literature synthesis, candidate targets with evidence, conflict flags | unsupported claims, uncertainty, researcher authority |
| Social | coordination between computational biologists and medicinal chemists | handover logs, shared intermediate results, attribution |

Safety-critical operations impose stricter requirements on the same four spaces, especially on latency, reliability, and accountability.

## Search strategy

### Time scope

- **Core LLM-enabled literature:** 1 January 2019 to 31 July 2026.
- **Framework and foundational literature:** handled in a separate track without a uniform starting year.
- **Search execution date:** 4 August 2026.

### Discovery sources

| Source | Role | Query coverage |
|---|---|---:|
| OpenAlex | Cross-disciplinary coverage and record discovery | 7 core queries |
| PubMed | Healthcare, clinical, and human-centered applications | 27 queries |
| arXiv | Computer science, LLM, agent, and interaction literature | 27 queries |
| Crossref | Supplementary discovery and DOI/metadata checking | 27 queries |

All **88 planned query–source combinations** completed successfully. Failed or rate-limited attempts were preserved separately during the audit but were not counted as successful retrievals.

### Keyword blocks

- **Model terms:** “large language model,” “LLM,” “foundation model,” “generative AI,” and “multimodal large language model.”
- **Human-system terms:** “human-AI,” “human-machine,” “hybrid intelligence,” “augmented intelligence,” “human-in-the-loop,” “human-centered AI,” and “human-AI teaming.”
- **Task and evaluation terms:** collaboration, interaction, coordination, decision support, cognitive augmentation, trust calibration, multi-agent, framework, architecture, evaluation, metric, healthcare, scientific discovery, and safety-critical.

Core queries combined model and human-system terms, with task or evaluation terms where appropriate. Framework queries combined hybrid-intelligence, human-centered-AI, or human-AI-teaming terms with framework and evaluation concepts. Exact-title and DOI retrieval was also used during claim-level citation checks when broad queries did not recover a known relevant record.

## Review workflow

```mermaid
flowchart TD
    A["88 successful query-source combinations"] --> B["19,810 normalized record occurrences"]
    B --> C["10,157 phrase- and date-eligible occurrences"]
    C --> D["5,559 unique records after DOI/title deduplication"]
    D --> E["Deterministic title-and-abstract screening"]
    E --> F["3,490 records advanced to thematic clustering"]
    E --> G["2,069 records closed as exclusions"]
    F --> H["90 representative body-citation candidates"]
    H --> I["Independent assessment by two human research assistants"]
    I --> J["Author adjudication of 13 disagreements"]
    J --> K["79 references retained through screening"]
    J --> L["11 candidates not retained"]
```

### Exact counts and interpretation

| Stage | Count | Interpretation |
|---|---:|---|
| Normalized record occurrences | 19,810 | Combined source-level retrievals before deduplication |
| Phrase- and date-eligible occurrences | 10,157 | Records retained after local phrase/date validation |
| Unique records | 5,559 | DOI- and title-deduplicated candidate pool |
| Potential inclusions | 3,490 | Records advanced by deterministic title/abstract rules |
| Boundary records | 1,510 | Records lacking enough explicit title/abstract evidence |
| Initial exclusions | 559 | Records failing the deterministic scope rules |
| Automated-stage exclusions | 2,069 | Boundary records plus initial exclusions |
| Representative citation candidates | 90 | A prespecified manuscript-citation quota, not a corpus inclusion count |
| Final retained references | 79 | References retained through screening and cited after citation-fit review |
| Candidates not retained | 11 | Records removed after citation-fit review |

## Human assessment and adjudication

Two human research assistants independently assessed the same 90 citation candidates using separate worksheets.

| Measure | Result |
|---|---:|
| Identical decisions | 77/90 |
| Raw agreement | 85.6% |
| Cohen’s κ | 0.235 |
| Joint retentions | 74 |
| Joint exclusions | 3 |
| Disagreements adjudicated by the authors | 13 |
| Final retentions after adjudication and manuscript cross-check | 79 |

Both assessors retained most candidates (80/90 and 81/90). This class imbalance depresses Cohen’s κ, so the manuscript reports κ together with raw agreement and the 2 × 2 decision counts.

## Final evidence map

The 79 retained references are assigned a primary theme for navigation. Many papers contribute to more than one theme.

| Primary theme | References |
|---|---:|
| Framework and foundations | 13 |
| Interaction and design | 9 |
| Evaluation, trust, and reliability | 6 |
| Applications | 47 |
| Deployment and infrastructure | 4 |
| **Total** | **79** |

> The current manuscript cites one further foundational record, Ning and Liu (2015), which was added outside the screening track for the framework section. It is listed separately at the end of the curated collection and is not counted in this table.

Citation-fit assessment classified **48 references as high fit** and **31 as conditional fit**. Provenance checking matched all **79/79 references** to the 5,559-record search pool. Their selection routes were:

- 65 references carried forward from the manuscript and reconciled with the search pool;
- 10 references added through representative thematic selection;
- 4 references retained through the gold-standard route.

## Curated reference collection

The entries below are the references cited in the current manuscript. The first five groups contain the 79 references retained through screening; the final group contains one foundational record added outside that track. The groups are navigation labels, not mutually exclusive scientific categories. The BibTeX key is shown after each entry so that readers can map the list to the manuscript.

<details>
<summary><strong>Framework and foundations (13)</strong></summary>

- **2025** — Gong, Ruihao and Ding, Yifu and Wang, Zining and Lv, Chengtao and Zheng, Xingyu and Du, Jinyang and Yong, Yang and Gu, Shiqiao and Qin, Haotong and Guo, Jinyang and others. “A survey of low-bit large language models: Basics, systems, and algorithms.” *Neural networks*. `gong2024survey`
- **2025** — Ping Fan Ke et al.. “[Human-AI Synergy in Survey Development: Implications from Large Language Models in Business and Research](https://doi.org/10.1145/3700597).” *ACM Transactions on Management Information Systems*. `ha_hai02764`
- **2025** — Kheddar, Hamza. “Transformers and large language models for efficient intrusion detection systems: A comprehensive survey.” *Information Fusion*. `kheddar2025transformers`
- **2024** — Wang, Liyuan and Zhang, Xingxing and Su, Hang and Zhu, Jun. “A comprehensive survey of continual learning: Theory, method and application.” *IEEE Transactions on Pattern Analysis and Machine Intelligence*. `wang2024comprehensive`
- **2024** — Agrawal, Garima and Kumarage, Tharindu and Alghamdi, Zeyad and Liu, Huan. “Can knowledge graphs reduce hallucinations in llms?: A survey.” *Proceedings of the 2024 Conference of the North American Chapter of the Association for Computational Linguistics: Human Language Technologies (Volume 1: Long Papers)*. `agrawal2023can`
- **2024** — Li, Zhuoyan and Lu, Zhuoran and Yin, Ming. “Decoding ai’s nudge: A unified framework to predict human behavior in ai-assisted decision making.” *Proceedings of the AAAI Conference on Artificial Intelligence*. `li2024decoding`
- **2023** — Wayne Xin Zhao and Kun Zhou and Junyi Li and Tianyi Tang and Xiaolei Wang and Yupeng Hou and Yingqian Min and Beichen Zhang and Junjie Zhang and Zican Dong and Yifan Du and Chen Yang and Yushuo Chen and Zhipeng Chen and Jinhao Jiang and Ruiyang Ren and Yifan Li and Xinyu Tang and Zikang Liu and Peiyu Liu and Jian{-}Yun Nie and Ji{-}Rong Wen. “[A Survey of Large Language Models](https://doi.org/10.48550/arxiv.2303.18223).” *CoRR*. `zhao2023survey`
- **2023** — Hai, Rihan and Koutras, Christos and Quix, Christoph and Jarke, Matthias. “Data lakes: A survey of functions and systems.” *IEEE Transactions on Knowledge and Data Engineering*. `hai2023data`
- **2023** — Sreedharan, Sarath. “Human-aware AI—A foundational framework for human--AI interaction.” *AI Magazine*. `sreedharan2023human`
- **2023** — Yu, Junliang and Yin, Hongzhi and Xia, Xin and Chen, Tong and Li, Jundong and Huang, Zi. “Self-supervised learning for recommender systems: A survey.” *IEEE Transactions on Knowledge and Data Engineering*. `yu2023self`
- **2023** — Huang, Jie and Chang, Kevin Chen-Chuan. “Towards reasoning in large language models: A survey.” *Findings of the association for computational linguistics: ACL 2023*. `huang2022towards`
- **2022** — Shi, Feifei and Zhou, Fang and Liu, Hong and Chen, Liming and Ning, Huansheng. “Survey and tutorial on hybrid human-artificial intelligence.” *Tsinghua Science and Technology*. `shi2022survey`
- **2020** — Zeynep Akata et al.. “[A Research Agenda for Hybrid Intelligence: Augmenting Human Intellect With Collaborative, Adaptive, Responsible, and Explainable Artificial Intelligence](https://doi.org/10.1109/mc.2020.2996587).” *Computer*. `ha_hai00202`

</details>

<details>
<summary><strong>Interaction and design (9)</strong></summary>

- **2026** — Andrea Caridi et al.. “[AI-Assisted Value Investing: A Human-in-the-Loop Framework for Prompt-Guided Financial Analysis and Decision Support](https://doi.org/10.3390/electronics15061155).” *Electronics*. `ha_hai00456`
- **2026** — Pullaiah Babu Alla. “[Augmenting Intelligent Process Automation through Generative AI for Human-in-the-Loop Decision Systems](https://doi.org/10.1016/j.dte.2025.100071).” *Digital Engineering*. `ha_hai00822`
- **2024** — Zhou, Tong and Chen, Yubo and Liu, Kang and Zhao, Jun. “Cogmg: Collaborative augmentation between large language model and knowledge graph.” *Proceedings of the 62nd Annual Meeting of the Association for Computational Linguistics (Volume 3: System Demonstrations)*. `zhou2024cogmg`
- **2024** — Yang, Diyi and Wu, Sherry Tongshuang and Hearst, Marti A. “Human-AI interaction in the age of LLMs.” *Proceedings of the 2024 Conference of the North American Chapter of the Association for Computational Linguistics: Human Language Technologies (Volume 5: Tutorial Abstracts)*. `yang2024human`
- **2024** — Sharma, Ashish and Rao, Sudha and Brockett, Chris and Malhotra, Akanksha and Jojic, Nebojsa and Dolan, William B. “Investigating agency of llms in human-ai collaboration tasks.” *Proceedings of the 18th Conference of the European Chapter of the Association for Computational Linguistics (Volume 1: Long Papers)*. `sharma2023investigating`
- **2024** — Yan, Haoqiu and Zhu, Yongxin and Zheng, Kai and Liu, Bing and Cao, Haoyu and Jiang, Deqiang and Xu, Linli. “Talk with human-like agents: Empathetic dialogue through perceptible acoustic reception and reaction.” *Proceedings of the 62nd Annual Meeting of the Association for Computational Linguistics (Volume 1: Long Papers)*. `yan2024talk`
- **2022** — Tongshuang Wu et al.. “[AI Chains: Transparent and Controllable Human-AI Interaction by Chaining Large Language Model Prompts](https://doi.org/10.1145/3491102.3517582).” *CHI Conference on Human Factors in Computing Systems*. `ha_hai00462`
- **2022** — Wei, Jason and Wang, Xuezhi and Schuurmans, Dale and Bosma, Maarten and Xia, Fei and Chi, Ed and Le, Quoc V and Zhou, Denny and others. “Chain-of-thought prompting elicits reasoning in large language models.” *Advances in neural information processing systems*. `wei2022chain`
- **2022** — Yuntao Bai and Saurav Kadavath and Sandipan Kundu and Amanda Askell and Jackson Kernion and Andy Jones and Anna Chen and Anna Goldie and Azalia Mirhoseini and Cameron McKinnon and Carol Chen and Catherine Olsson and Christopher Olah and Danny Hernandez and Dawn Drain and Deep Ganguli and Dustin Li and Eli Tran{-}Johnson and Ethan Perez and Jamie Kerr and Jared Mueller and Jeffrey Ladish and Joshua Landau and Kamal Ndousse and Kamile Lukosiute and Liane Lovitt and Michael Sellitto and Nelson Elhage and Nicholas Schiefer and Noem{\\'{\\i}} Mercado and Nova DasSarma and Robert Lasenby and Robin Larson and Sam Ringer and Scott Johnston and Shauna Kravec and Sheer El Showk and Stanislav Fort and Tamera Lanham and Timothy Telleen{-}Lawton and Tom Conerly and Tom Henighan and Tristan Hume and Samuel R. Bowman and Zac Hatfield{-}Dodds and Ben Mann and Dario Amodei and Nicholas Joseph and Sam McCandlish and Tom Brown and Jared Kaplan. “[Constitutional {AI:} Harmlessness from {AI} Feedback](https://doi.org/10.48550/arxiv.2212.08073).” *CoRR*. `bai2022constitutional`

</details>

<details>
<summary><strong>Evaluation, trust, and reliability (6)</strong></summary>

- **2026** — Zhu Hai Dong et al.. “[An Experimental Comparison of Three Large Language Models for Mental Health Support with University Students](https://openalex.org/W7155657965).” *OSF Preprints (OSF Preprints)*. `ha_hai00621`
- **2025** — Xu, Fangzhi and Lin, Qika and Han, Jiawei and Zhao, Tianzhe and Liu, Jun and Cambria, Erik. “Are large language models really good logical reasoners? a comprehensive evaluation and beyond.” *IEEE Transactions on Knowledge and Data Engineering*. `xu2025large`
- **2025** — Cheonsu Jeong. “[Design and Evaluation Methods for LLM-Based Explainable AI (XAI)-Based Human-AI Collaboration Systems](https://doi.org/10.54364/aaiml.2025.53240).” *Advances in Artificial Intelligence and Machine Learning*. `ha_hai01571`
- **2024** — Afzaal, Hamza and Alim, Usman. “Evaluating Force-based Haptics for Immersive Tangible Interactions with Surface Visualizations.” *IEEE Transactions on Visualization and Computer Graphics*. `afzaal2024evaluating`
- **2022** — Ann Yuan et al.. “[Wordcraft: Story Writing With Large Language Models](https://doi.org/10.1145/3490099.3511105).” *27th International Conference on Intelligent User Interfaces*. `ha_hai05480`
- **2021** — Liu, Jinshan and Park, Jung-Min. ““seeing is not always believing”: Detecting perception error attacks against autonomous vehicles.” *IEEE Transactions on Dependable and Secure Computing*. `liu2021seeing`

</details>

<details>
<summary><strong>Applications (47)</strong></summary>

- **2026** — Ji Wang et al.. “[Application of multi-agent in energy materials research](https://doi.org/10.1360/csb-2025-5793).” *Chinese Science Bulletin (Chinese Version)*. `ha_hai00675`
- **2026** — Dacheng Dai et al.. “[Human-Centered AI in Sleep Health Management: Scoping Review of Stakeholder Perspectives and Co-Design Practices.](https://doi.org/10.2196/93779).” *Journal of Medical Internet Research*. `ha_hai02790`
- **2026** — Aqi Dong et al.. “[Human–AI Collaboration Across Decision Support, Autonomous Systems, and LLM Agents: A Systematic Review and Collaboration Convergence Framework](https://doi.org/10.3390/su18115313).” *Sustainability*. `ha_hai02681`
- **2025** — Fan, Zhihao and Wei, Lai and Tang, Jialong and Chen, Wei and Siyuan, Wang and Wei, Zhongyu and Huang, Fei. “Ai hospital: Benchmarking large language models in a multi-agent medical interaction simulator.” *Proceedings of the 31st International Conference on Computational Linguistics*. `fan2024ai`
- **2025** — Su, Zhenpeng and Xing, W and Lin, Zijia and Xiong, Yizhe and Lv, Minxuan and Ma, Guangyuan and Chen, Hui and Hu, Songlin and Ding, Guiguang. “Cartesianmoe: Boosting knowledge sharing among experts via cartesian product routing in mixture-of-experts.” *Proceedings of the 2025 Conference of the Nations of the Americas Chapter of the Association for Computational Linguistics: Human Language Technologies (Volume 1: Long Papers)*. `su2024cartesianmoe`
- **2025** — Xu, Yongxin and Jiang, Xinke and Chu, Xu and Qiu, Rihong and Feng, Yujie and Ding, Hongxin and Zhao, Junfeng and Wang, Yasha and Xie, Bing. “DearLLM: Enhancing Personalized Healthcare via Large Language Models-Deduced Feature Correlations.” *Proceedings of the AAAI Conference on Artificial Intelligence*. `xu2025dearllm`
- **2025** — DeepSeek{-}AI. “[DeepSeek-R1: Incentivizing Reasoning Capability in LLMs via Reinforcement Learning](https://doi.org/10.48550/arxiv.2501.12948).” *CoRR*. `guo2025deepseek`
- **2025** — Bao, Guangsheng and Zhang, Hongbo and Wang, Cunxiang and Yang, Linyi and Zhang, Yue. “How likely do llms with cot mimic human reasoning?.” *Proceedings of the 31st International Conference on Computational Linguistics*. `bao2024likely`
- **2025** — Wang, Yuchi and Guo, Junliang and Bai, Jianhong and Yu, Runyi and He, Tianyu and Tan, Xu and Sun, Xu and Bian, Jiang. “Instructavatar: Text-guided emotion and motion control for avatar generation.” *Proceedings of the AAAI Conference on Artificial Intelligence*. `wang2025instructavatar`
- **2025** — He, Qiyuan and Wang, Yizhong and Yu, Jianfei and Wang, Wenya. “Language Models over Large-Scale Knowledge Base: on Capacity, Flexibility and Reasoning for New Facts.” *Proceedings of the 31st International Conference on Computational Linguistics*. `he2025language`
- **2025** — Qwen Team. “[Qwen3 Technical Report](https://doi.org/10.48550/arxiv.2505.09388).” *CoRR*. `bai2023qwen`
- **2025** — Rizwan Qureshi and Ranjan Sapkota and Abbas Shah and Amgad Muneer and Anas Zafar and Ashmal Vayani and Maged Shoman and Abdelrahman B. M. Eldaly and Kai Zhang and Ferhat Sadak and Shaina Raza and Xinqi Fan and Ravid Shwartz{-}Ziv and Hong Yan and Vinjia Jain and Aman Chadha and Manoj Karkee and Jia Wu and Seyedali Mirjalili. “[Thinking Beyond Tokens: From Brain-Inspired Intelligence to Cognitive Foundations for Artificial General Intelligence and its Societal Impact](https://doi.org/10.48550/arxiv.2507.00951).” *CoRR*. `qureshi2025thinking`
- **2024** — Zhisheng Zheng and Puyuan Peng and Ziyang Ma and Xie Chen and Eunsol Choi and David Harwath. “[{BAT:} Learning to Reason about Spatial Sounds with Large Language Models](https://proceedings.mlr.press/v235/zheng24i.html).” *Forty-first International Conference on Machine Learning, {ICML} 2024, Vienna, Austria, July 21-27, 2024*. `zheng2024bat`
- **2024** — Srinivasan, Arvind and Ellemose, Johannes and Butcher, Peter WS and Ritsos, Panagiotis D and Elmqvist, Niklas. “Attention-Aware Visualization: Tracking and Responding to User Perception Over Time.” *IEEE Transactions on Visualization and Computer Graphics*. `srinivasan2024attention`
- **2024** — Gupta, Kunal and Zhang, Yuewei and Gunasekaran, Tamil Selvan and Krishna, Nanditha and Pai, Yun Suen and Billinghurst, Mark. “Caevr: Biosignals-driven context-aware empathy in virtual reality.” *IEEE Transactions on Visualization and Computer Graphics*. `gupta2024caevr`
- **2024** — Li, Dawei and Yang, Shu and Tan, Zhen and Baik, Jae Young and Yun, Sukwon and Lee, Joseph and Chacko, Aaron and Hou, Bojian and Duong-Tran, Duy and Ding, Ying and others. “Dalk: Dynamic co-augmentation of llms and kg to answer alzheimer’s disease questions with scientific literature.” *Findings of the Association for Computational Linguistics: EMNLP 2024*. `li2024dalk`
- **2024** — Pedreschi, Dino and Pappalardo, Luca and Ferragina, Emanuele and Baeza-Yates, Ricardo and Barab{\\'a}si, Albert-L{\\'a}szl{\\'o} and Dignum, Frank and Dignum, Virginia and Eliassi-Rad, Tina and Giannotti, Fosca and Kert{\\'e}sz, J{\\'a}nos and others. “Human-AI coevolution.” *Artificial Intelligence*. `pedreschi2024human`
- **2024** — Amayuelas, Alfonso and Wong, Kyle and Pan, Liangming and Chen, Wenhu and Wang, William Yang. “Knowledge of knowledge: Exploring known-unknowns uncertainty with large language models.” *Findings of the Association for Computational Linguistics: ACL 2024*. `amayuelas2023knowledge`
- **2024** — Kwon, Taeyoon and Ong, Kai Tzu-iunn and Kang, Dongjin and Moon, Seungjun and Lee, Jeong Ryong and Hwang, Dosik and Sohn, Beomseok and Sim, Yongsik and Lee, Dongha and Yeo, Jinyoung. “Large language models are clinical reasoners: Reasoning-aware diagnosis framework with prompt-generated rationales.” *Proceedings of the AAAI conference on artificial intelligence*. `kwon2024large`
- **2024** — Javaid, Shumaila and Fahim, Hamza and He, Bin and Saeed, Nasir. “Large language models for UAVs: Current state and pathways to the future.” *IEEE Open Journal of Vehicular Technology*. `javaid2024large`
- **2024** — Zhang, Kai and Kang, Yangyang and Zhao, Fubang and Liu, Xiaozhong. “Llm-based medical assistant personalization with short-and long-term memory coordination.” *Proceedings of the 2024 Conference of the North American Chapter of the Association for Computational Linguistics: Human Language Technologies (Volume 1: Long Papers)*. `zhang2023llm`
- **2024** — Sangho Suh et al.. “[Luminate: Structured Generation and Exploration of Design Space with Large Language Models for Human-AI Co-Creation](https://doi.org/10.1145/3613904.3642400).” *Proceedings of the CHI Conference on Human Factors in Computing Systems*. `ha_hai03545`
- **2024** — Liu, Yixin and Shi, Kejian and He, Katherine and Ye, Longtian and Fabbri, Alexander Richard and Liu, Pengfei and Radev, Dragomir and Cohan, Arman. “On learning to summarize with large language models as references.” *Proceedings of the 2024 Conference of the North American Chapter of the Association for Computational Linguistics: Human Language Technologies (Volume 1: Long Papers)*. `liu2023learning`
- **2024** — Wang, Qineng and Wang, Zihao and Su, Ying and Tong, Hanghang and Song, Yangqiu. “Rethinking the bounds of llm reasoning: Are multi-agent discussions the key?.” *Proceedings of the 62nd Annual Meeting of the Association for Computational Linguistics (Volume 1: Long Papers)*. `wang2024rethinking`
- **2024** — Li, Zhuowan and Li, Cheng and Zhang, Mingyang and Mei, Qiaozhu and Bendersky, Michael. “Retrieval augmented generation or long-context llms? a comprehensive study and hybrid approach.” *Proceedings of the 2024 Conference on Empirical Methods in Natural Language Processing: Industry Track*. `li2024retrieval`
- **2024** — Qian, Cheng and He, Bingxiang and Zhuang, Zhong and Deng, Jia and Qin, Yujia and Cong, Xin and Zhang, Zhong and Zhou, Jie and Lin, Yankai and Liu, Zhiyuan and others. “Tell me more! towards implicit user intention understanding of language model driven agents.” *Proceedings of the 62nd Annual Meeting of the Association for Computational Linguistics (Volume 1: Long Papers)*. `qian2024tell`
- **2023** — OpenAI. “[{GPT-4} Technical Report](https://doi.org/10.48550/arxiv.2303.08774).” *CoRR*. `achiam2023gpt`
- **2023** — Wysocki, Oskar and Davies, Jessica Katharine and Vigo, Markel and Armstrong, Anne Caroline and Landers, D{\\'o}nal and Lee, Rebecca and Freitas, Andr{\\'e}. “Assessing the communication gap between AI models and healthcare professionals: Explainability, utility and trust in AI-driven clinical decision-making.” *Artificial Intelligence*. `wysocki2023assessing`
- **2023** — Kumar, Shivani and Mondal, Ishani and Akhtar, Md Shad and Chakraborty, Tanmoy. “Explaining (sarcastic) utterances to enhance affect understanding in multimodal dialogues.” *Proceedings of the AAAI conference on artificial intelligence*. `kumar2023explaining`
- **2023** — Gemini Team. “[Gemini: {A} Family of Highly Capable Multimodal Models](https://doi.org/10.48550/arxiv.2312.11805).” *CoRR*. `team2023gemini`
- **2023** — Zhang, Zihan and Fang, Meng and Chen, Ling and Namazi-Rad, Mohammad-Reza and Wang, Jun. “How do large language models capture the ever-changing world knowledge? a review of recent advances.” *Proceedings of the 2023 conference on empirical methods in natural language processing*. `zhang2023large`
- **2023** — Thirunavukarasu, Arun James and Ting, Darren Shu Jeng and Elangovan, Kabilan and Gutierrez, Laura and Tan, Ting Fang and Ting, Daniel Shu Wei. “Large language models in medicine.” *Nature medicine*. `thirunavukarasu2023large`
- **2023** — Wu, Hai and Wen, Chenglu and Li, Wei and Li, Xin and Yang, Ruigang and Wang, Cheng. “Transformation-equivariant 3d object detection for autonomous driving.” *Proceedings of the AAAI Conference on Artificial Intelligence*. `wu2023transformation`
- **2022** — Woodward, Julia and Ruiz, Jaime. “Analytic review of using augmented reality for situational awareness.” *IEEE Transactions on Visualization and Computer Graphics*. `woodward2022analytic`
- **2022** — Sun, Zehua and Ke, Qiuhong and Rahmani, Hossein and Bennamoun, Mohammed and Wang, Gang and Liu, Jun. “Human action recognition from various data modalities: A review.” *IEEE transactions on pattern analysis and machine intelligence*. `sun2022human`
- **2022** — Fedus, William and Zoph, Barret and Shazeer, Noam. “Switch transformers: Scaling to trillion parameter models with simple and efficient sparsity.” *Journal of Machine Learning Research*. `fedus2022switch`
- **2022** — Zhou, Taotao and Han, Te and Droguett, Enrique Lopez. “Towards trustworthy machine fault diagnosis: A probabilistic Bayesian deep learning framework.” *Reliability Engineering \\& System Safety*. `zhou2022towards`
- **2020** — Liu, Jialun and Sun, Yifan and Han, Chuchu and Dou, Zhaopeng and Li, Wenhui. “Deep representation learning on long-tailed data: A learnable embedding augmentation perspective.” *Proceedings of the IEEE/CVF conference on computer vision and pattern recognition*. `liu2020deep`
- **2020** — Loghin, Dumitrel and Cai, Shaofeng and Chen, Gang and Dinh, Tien Tuan Anh and Fan, Feiyi and Lin, Qian and Ng, Janice and Ooi, Beng Chin and Sun, Xutao and Ta, Quang-Trung and others. “The disruptions of 5G on data-driven technologies and applications.” *IEEE transactions on knowledge and data engineering*. `loghin2020disruptions`
- **2019** — Shoujin Wang and Liang Hu and Yan Wang and Longbing Cao and Quan Z. Sheng and Mehmet A. Orgun. “[Sequential Recommender Systems: Challenges, Progress and Prospects](https://doi.org/10.24963/ijcai.2019/883).” *Proceedings of the Twenty-Eighth International Joint Conference on Artificial Intelligence, {IJCAI} 2019, Macao, China, August 10-16, 2019*. `wang2019sequential`
- **2017** — Vaswani, Ashish and Shazeer, Noam and Parmar, Niki and Uszkoreit, Jakob and Jones, Llion and Gomez, Aidan N and Kaiser, {\\L}ukasz and Polosukhin, Illia. “Attention is all you need.” *Advances in neural information processing systems*. `vaswani2017attention`
- **2013** — Broeksema, Bertjan and Baudel, Thomas and Telea, Alex and Crisafulli, Paolo. “Decision exploration lab: A visual analytics solution for decision management.” *IEEE Transactions on Visualization and Computer Graphics*. `broeksema2013decision`
- **2012** — Sharma, Abhishek and Forbus, Kenneth. “Modeling the evolution of knowledge in learning systems.” *Proceedings of the AAAI Conference on Artificial Intelligence*. `sharma2012modeling`
- **2005** — Liao, Shu-Hsien. “Expert system methodologies and applications—a decade review from 1995 to 2004.” *Expert systems with applications*. `liao2005expert`
- **2000** — Hollan, James and Hutchins, Edwin and Kirsh, David. “Distributed cognition: toward a new foundation for human-computer interaction research.” *ACM Transactions on Computer-Human Interaction (TOCHI)*. `hollan2000distributed`
- **1997** — Daniel, Milan and H{\\'a}jek, Petr and Nguyen, Phuong Hoang. “CADIAG-2 and MYCIN-like systems.” *Artificial Intelligence in Medicine*. `daniel1997cadiag`
- **1981** — Buchanan, Bruce G and Feigenbaum, Edward A. “DENDRAL and Meta-DENDRAL: Their applications dimension.” *Readings in artificial intelligence*. `buchanan1981dendral`

</details>

<details>
<summary><strong>Deployment and infrastructure (4)</strong></summary>

- **2026** — Ankur Srivastava et al.. “[Agentic AI in services: orchestrating human–machine synergy for service excellence](https://doi.org/10.1108/ijqss-03-2026-303).” *International Journal of Quality and Service Sciences*. `ha_hai00384`
- **2026** — Stefano Palermi et al.. “[Large language models in sports cardiology: Challenges, governance, and human-in-the-loop integration](https://doi.org/10.1016/j.pcad.2026.07.005).” *Progress in Cardiovascular Diseases*. `ha_hai03289`
- **2025** — Raza, Shaina and Qureshi, Rizwan and others. “Who is Responsible? The Data, Models, Users or Regulations? A Comprehensive Survey on Responsible Generative AI for a Sustainable Future.” *arXiv preprint arXiv:2502.08650*. `raza2025responsible`
- **2023** — Tang, Xinyu and Guo, Cheng and Choo, Kim-Kwang Raymond and Liu, Yining. “An efficient and dynamic privacy-preserving federated learning system for edge computing.” *IEEE Transactions on Information Forensics and Security*. `tang2023efficient`

</details>

<details>
<summary><strong>Foundational record added outside screening (1)</strong></summary>

- **2015** — Ning, Huansheng and Liu, Hong. “Cyber-physical-social-thinking space based science and technology framework for the Internet of Things.” *Science China Information Sciences*. `ning2015cpst`

</details>

## Inclusion boundaries

Core records had to:

- address an LLM, foundation model, generative model, or multimodal foundation model;
- include substantive human input, oversight, decision making, collaboration, or interaction;
- support at least one framework, design, evaluation, application, or deployment claim.

Core exclusions covered model-only work, AI-to-AI coordination without a substantive human role, non-English records, records outside the core date window, non-scholarly outputs, and records with insufficient title/abstract information for a decision. Earlier framework and foundational records were evaluated in their separate track.

## Important interpretation notes

- **The 79 references are manuscript citations, not “79 studies included” in a systematic review.** The current manuscript cites 80 references: the 79 retained through screening plus one foundational record (Ning and Liu, 2015) added outside the screening track for the framework section.
- The deterministic screening stage is a reproducible title/abstract procedure, not a claim of dual-reviewer full-text screening of all 5,559 records.
- The 90-record set is a prespecified representative citation quota.
- Citation-route and exact-title/DOI supplementation entered the same merge, deduplication, screening, and provenance workflow.
- arXiv records may have later peer-reviewed versions; readers should verify the version of record before reusing a citation.
- Direct searches did not include every subscription database. OpenAlex and Crossref provided broader discovery and metadata coverage, while PubMed and arXiv supplied domain-specific retrieval.

## Reproducibility and supplementary records

The complete record-level audit trail is distributed with the manuscript as **Supplementary Data**. It includes:

- source-specific query strings, timestamps, result limits, and retrieval logs;
- raw occurrences and deduplicated records;
- deterministic screening decisions and reason codes;
- thematic clusters and representative scores;
- the two independent 90-record assessment sheets;
- agreement statistics and author adjudication;
- the synchronized 79 retained and 11 non-retained decisions;
- retained-reference provenance.

This GitHub README is the public-facing literature map. It does not replace the record-level Supplementary Data or claim that every retrieved paper underwent full-text systematic-review screening.

## How to use this repository

```mermaid
flowchart TD
    Q{"What are you looking for?"}
    Q -->|"the framework"| A["PCTS-AI at a glance → Design principles"]
    Q -->|"design guidance"| B["Design principles → Application scenarios"]
    Q -->|"evaluation"| C["Evaluation blueprint → manuscript Table IV"]
    Q -->|"literature"| D["Final evidence map → Curated reference collection"]
    Q -->|"reproduction"| E["Review workflow → Reproducibility"]
```

- Use the thematic groups to locate literature relevant to a PCTS-AI space or evaluation problem.
- Use the BibTeX keys to find the corresponding citations in the manuscript.
- Check the Supplementary Data when reproducing the search or auditing a screening decision.
- Verify DOI, publication status, and version-of-record metadata before reusing a reference.

## Citation

If this literature map or the PCTS-AI framework supports your work, please cite the accompanying manuscript:

> Chunlong Han, Huansheng Ning, Feifei Shi, and Jianguo Ding. “A Survey on LLM Enabled Hybrid Human-AI.” Manuscript.

Publication metadata will be added here when it becomes available.

## Maintenance

The collection is a frozen snapshot aligned with the revised manuscript rather than a continuously updated “awesome list.” Future updates should record the search date, source coverage, query changes, screening rules, and any changes to the retained-reference set.
