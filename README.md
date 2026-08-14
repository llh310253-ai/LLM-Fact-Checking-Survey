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
