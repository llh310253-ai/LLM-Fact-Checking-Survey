# LLM-Fact-Checking-Survey
# LLM Automated Fact-Checking Resources

This repository contains a curated list of recent papers (2023-2026) in the field of **Automated Fact-Checking (AFC) and Large Language Models (LLMs)**. This list is continuously updated as part of my weekly research progress.

## 1. Automated Fact-Checking Systems & Pipelines

* Complex Claim Verification with Evidence Retrieved in the Wild (Chen et al., 2024) [[Paper]](https://aclanthology.org/2024.naacl-long.196/) [[Code]](https://github.com/utexas-nlp/wild-fact-checking) ![NAACL 2024](https://img.shields.io/badge/NAACL_2024-007ec6)
  * **TL;DR**: 提出了第一个在开放网络中检索原始证据来核查复杂声明的流水线系统，并严格限制检索时间在声明发布之前，避免了数据泄露问题。
  * **Reading Notes**: 该研究解决了真实的业务痛点。引入严格的时间戳过滤机制配合长文本摘要降噪，能大幅提升系统的鲁棒性，对我们后续搭建高可用、松耦合的后端架构非常有借鉴意义。

## 2. Efficient Fact-Checking & Evaluation

* MiniCheck: Efficient Fact-Checking of LLMs on Grounding Documents (Luo et al., 2024) [[Paper]](https://aclanthology.org/2024.emnlp-main.499/) [[Code]](https://github.com/Liyan06/MiniCheck) ![EMNLP 2024](https://img.shields.io/badge/EMNLP_2024-d96b27)
  * **TL;DR**: 提出了一套轻量级、高效的事实核查模型 MiniCheck，专门用于验证大模型生成内容是否有文档支撑（Grounding），计算成本比 GPT-4 降低了 400 倍。
  * **Reading Notes**: 从工程落地角度看极具吸引力。在服务器算力资源有限的情况下，用微调的轻量级模型替代昂贵的商业大模型 API，是兼顾接口响应速度和核查准确率的极佳方案。

## 3. Interpretable & Program-Guided Reasoning

* Fact-Checking Complex Claims with Program-Guided Reasoning (Pan et al., 2023) [[Paper]](https://aclanthology.org/2023.acl-long.386/) [[Code]](https://github.com/nlp-uoregon/ProgramFC) ![ACL 2023](https://img.shields.io/badge/ACL_2023-cc0000)
  * **TL;DR**: 提出了 ProgramFC 程序引导核查模型。它利用大模型的上下文学习能力生成“推理程序”，将复杂的声明分解为可以用专门函数库解决的子任务序列。
  * **Reading Notes**: 将复杂推理转化为代码与函数执行（Function Calling）的思想，非常契合模块化开发思维。每个子任务对应具体的处理接口，方便了代码层面的调试和维护，并能有效避免大模型直接输出时产生的逻辑幻觉。

---

## Weekly Summary (Update: 2026.08.14)
通过本周的文献梳理，当前大模型事实核查的前沿研究非常关注系统的**落地可行性**与**过程可解释性**。无论是约束真实环境检索、利用蒸馏技术降低算力门槛，还是通过程序化函数调度实现复杂推理，都旨在打造更健壮、透明的底层架构。这为后续系统原型开发与前后端集成提供了明确的方向。
## 4. White-box Evaluation & Adaptive Search (白盒评估与自适应检索)

* Fact-Checking the Output of Large Language Models via Token-Level Uncertainty Quantification (ACL Findings 2024) [[Paper]](https://aclanthology.org/2024.findings-acl.558/) ![Findings 2024](https://img.shields.io/badge/Findings_of_ACL-2024-800080)
  * **TL;DR**: 提出了一种基于 Token 级别不确定性量化的事实核查与幻觉检测流水线，利用“声明条件概率”（CCP）直接提取底层 Logit 信息来评估预测的可靠性。
  * **Reading Notes**: 这种白盒评估方式在工程实践中极具价值。结合前后端分离的开发模式，可以在后端提取推断时的概率并流式推送到前端进行动态高亮，避免了二次调用外部大模型带来的巨大接口延迟。

* PASS-FC: Progressive and Adaptive Search Scheme for Fact Checking of Comprehensive Claims (arXiv 2025) [[Paper]](https://arxiv.org/abs/2504.09866) ![arXiv 2025](https://img.shields.io/badge/arXiv-2025-b31b1b)
  * **TL;DR**: 提出了一个渐进式且自适应的搜索框架。通过锚定声明后进入迭代搜索循环，系统动态评估当前证据是否充足，从而决定是终止还是生成新的查询指令。
  * **Reading Notes**: 其“自适应迭代”机制为复杂长文本的深度核查提供了非常智能的算法思路，这启发我们在系统后端引入智能体（Agent）和高级检索策略，从算法维度提升核查的上限与广度。

## 5. Agent-based Acting & Reasoning (智能体与主动推理)

* ReAct: Synergizing Reasoning and Acting in Language Models (Yao et al., 2023) [[Paper]](https://arxiv.org/abs/2210.03629) [[Code]](https://github.com/ysymyth/ReAct) ![ICLR 2023](https://img.shields.io/badge/ICLR_2023-007ec6)
  * **TL;DR**: 提出了 ReAct 框架，让大模型交替生成推理轨迹和动作，通过主动与简单的维基百科 API 交互，有效克服了单纯依赖思维链带来的事实幻觉与错误传播问题[cite: 7]。
  * **Reading Notes**: ReAct 框架彻底改变了静态核查范式。站在全栈系统架构的角度，我们可以在后端封装各种 API 接口让模型主动调用。这种闭环交互机制是未来打造高可信自动化核查引擎的必经之路。

* Interpretable AMR-Based Question Decomposition for Multi-hop Question Answering (Deng et al., 2022) [[Paper]](https://arxiv.org/abs/2206.08486) [[Code]](https://github.com/Tswings/QDAMR) ![arXiv 2022](https://img.shields.io/badge/arXiv-2022-b31b1b)
  * **TL;DR**: 提出基于抽象语义表示（AMR）的问题分解方法（QDAMR），通过解析 AMR 图并根据推理类型进行图分割，将复杂多跳问题拆解为简单的子问题按序回答，实现可解释推理[cite: 6]。
  * **Reading Notes**: 引入符号化图结构引导大模型拆解问题极具启发性。在后端引入这种确定性图分割算法，可让推理步骤变得透明、可追踪，有效避免大模型自行拆解时的逻辑遗漏。

## 6. Claim Extraction & Decontextualisation (声明提取与去上下文)

* Document-level Claim Extraction and Decontextualisation for Fact-Checking (Deng et al., 2024) [[Paper]](https://aclanthology.org/2024.acl-long.xxx) [[Code]](https://github.com/Tswings/AVeriTeC-DCE) ![ACL 2024](https://img.shields.io/badge/ACL_2024-cc0000)
  * **TL;DR**: 提出了一种文档级的主张提取与去上下文（Decontextualisation）方法，通过基于问答的框架提取模糊信息单元并生成问题，最终转化为陈述句，使声明能在脱离原文档时被独立理解[cite: 3]。
  * **Reading Notes**: 在工程落地时，可以在业务逻辑中前置接入这套自动重写与消歧 Pipeline，经过清洗标准化的声明再流转到下游大模型模块，从数据源头大幅提升系统准确率。

* Improving Zero-shot Sentence Decontextualisation with Content Selection and Planning (Deng et al., 2025) [[Paper]](https://arxiv.org/abs/xxx) [[Code]](https://github.com/Tswings/ECSP) ![EMNLP 2025](https://img.shields.io/badge/EMNLP_2025-d96b27)
  * **TL;DR**: 提出了一种用于零样本去上下文化的内容选择与规划框架（ECSP），通过将句子分割为基本语义单元（EDUs），识别歧义单元并提取上下文相关单元来重写句子[cite: 4]。
  * **Reading Notes**: 展示了在无需昂贵标注数据的情况下，利用 EDUs 实现高质量数据清洗的方法。在数据接入层采用该策略，可降低对特定领域微调数据的依赖，大幅提升证据库的检索召回率。

---

## Weekly Summary (Update: 2026.09.04)
近三周的文献梳理表明，构建可信且高效的自动化核查系统，必须在两端同时发力：
1. **输入端的数据治理**：利用去上下文技术（如基于 EDUs 和 AMR 的零样本重写与图分割）解决真实网络文本中严重的指代不清与歧义问题，夯实数据基础。
2. **处理端的主动性与透明度**：既需要向内挖掘底层的白盒概率分布（Token-Level Uncertainty）来低成本地控制幻觉，又需要向外拓展大模型的能动性（如 ReAct 与 PASS-FC），让其通过主动迭代检索与调用外部 API 来寻证。
这为我后续设计“高扩展性、可解释”的核查后端服务 Pipeline 提供了非常核心的算法路线。
