# 大语言模型后训练文献索引

按研究问题整理的 40 篇论文。点击名称可查看 arXiv 摘要、版本历史及全文。

## RLHF 与策略优化

| 论文 | 阅读重点 |
| --- | --- |
| [偏好微调](https://arxiv.org/abs/1909.08593) | 用人类偏好调整语言模型 |
| [PPO](https://arxiv.org/abs/1707.06347) | 裁剪策略更新幅度 |
| [InstructGPT](https://arxiv.org/abs/2203.02155) | 指令微调、奖励建模与策略优化 |
| [Helpful and Harmless](https://arxiv.org/abs/2204.05862) | 帮助性与无害性偏好 |
| [Constitutional AI](https://arxiv.org/abs/2212.08073) | 用 AI 反馈训练助手 |

## 偏好优化

| 论文 | 阅读重点 |
| --- | --- |
| [DPO](https://arxiv.org/abs/2305.18290) | 从偏好对直接优化策略 |
| [IPO](https://arxiv.org/abs/2310.12036) | 偏好学习的统一目标 |
| [KTO](https://arxiv.org/abs/2402.01306) | 利用单条正负反馈 |
| [ORPO](https://arxiv.org/abs/2403.07691) | 将偏好优化并入监督微调 |
| [SimPO](https://arxiv.org/abs/2405.14734) | 无参考模型的偏好优化 |
| [SPIN](https://arxiv.org/abs/2401.01335) | 利用模型自生成数据进行自博弈微调 |

## 可验证奖励与推理

| 论文 | 阅读重点 |
| --- | --- |
| [DeepSeekMath · GRPO](https://arxiv.org/abs/2402.03300) | 用同一问题的多条回答估算相对优势 |
| [DeepSeek-R1](https://arxiv.org/abs/2501.12948) | 可验证奖励与推理能力 |
| [DAPO](https://arxiv.org/abs/2503.14476) | 动态采样与非对称裁剪 |
| [Dr. GRPO](https://arxiv.org/abs/2503.20783) | 回答长度和奖励标准差对更新的影响 |
| [GSPO](https://arxiv.org/abs/2507.18071) | 按序列计算重要性比率 |
| [PRIME](https://arxiv.org/abs/2502.01456) | 隐式过程奖励 |
| [Tülu 3](https://arxiv.org/abs/2411.15124) | 开放式后训练流程 |
| [RLOO](https://arxiv.org/abs/2402.14740) | 留一法估计基线 |
| [REINFORCE++](https://arxiv.org/abs/2501.03262) | 全局优势归一化 |

## 自训练与数据

| 论文 | 阅读重点 |
| --- | --- |
| [ReST-EM](https://arxiv.org/abs/2312.06585) | 生成、筛选和再训练 |
| [Self-Rewarding Language Models](https://arxiv.org/abs/2401.10020) | 模型为回答打分 |

## 综述与统一框架

| 论文 | 阅读重点 |
| --- | --- |
| [RLHF 综述](https://arxiv.org/abs/2312.14925) | 问题定义、方法与挑战 |
| [离策略与同策略学习](https://arxiv.org/abs/2604.07941) | 比较不同数据来源下的后训练 |
| [RLHF 与直接对齐](https://arxiv.org/abs/2601.06108) | 偏好学习的理论联系 |
| [大模型训练全流程](https://arxiv.org/abs/2610.33451) | 从数据、预训练到后训练 |

## 强化学习基础

| 论文 | 阅读重点 |
| --- | --- |
| [DQN](https://arxiv.org/abs/1312.5602) | 以 Atari 游戏为例学习动作价值 |

## 组内奖励、采样与优化

| 论文 | 阅读重点 |
| --- | --- |
| [AGPO](https://arxiv.org/abs/2503.15952) | 训练稳定性与生成开销 |
| [零方差问题](https://arxiv.org/abs/2509.21880) | 利用组内奖励相同的样本 |
| [XRPO](https://arxiv.org/abs/2510.06672) | 按探索价值分配采样预算 |
| [置信度与难度自适应优化](https://arxiv.org/abs/2606.07950) | 按学习难度调整训练权重 |
| [Pass@K Policy Optimization](https://arxiv.org/abs/2505.15201) | 针对多次尝试的成功率设计目标 |
| [GiGPO](https://arxiv.org/abs/2505.10978) | 多轮任务中的分组信用分配 |
| [SPA-RL](https://arxiv.org/abs/2505.20732) | 估计中间步骤对任务进度的贡献 |
| [推理模型中的熵](https://arxiv.org/abs/2505.22617) | 观察探索能力如何随训练变化 |
| [VAPO](https://arxiv.org/abs/2504.05118) | 长推理任务中的价值估计 |
| [Mu-GRPO](https://arxiv.org/abs/2605.17570) | 旧采样的复用与策略偏移 |
| [有噪声的验证器](https://arxiv.org/abs/2510.00915) | 分析奖励误判对学习的影响 |
| [奖励饱和](https://arxiv.org/abs/2609.33126) | 利用奖励已饱和的训练数据 |
| [用 pass@k 诊断探索](https://arxiv.org/abs/2511.16231) | 区分探索能力与单次答题准确率 |
