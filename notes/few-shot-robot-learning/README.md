# 少样本机器人学习与数据增强 | Few-shot Robot Learning & Data Augmentation

建立日期：2026-12-07。新研究学习线：Data-Efficient Visuomotor Imitation Learning。本专题的 22 篇文献均可在[仓库文献总表](../../README.md#文献与笔记)查看，其中 4 篇沿用原有条目及其阅读记录。新增条目均为待读候选，未开展复现。来源为第一轮选题调研，尚需逐篇核实版本、全文、代码和实验条件。

## 文献索引（20篇研究 + 2篇综述）

P0：选题前精读；P1：方法及实验；P2：扩展。

| ID | 文献 | 年份/版本待核 | 优先级 | 学习重点 | 状态 |
|---|---|---|---|---|---|
| F01 | [Diffusion Policy](https://arxiv.org/abs/2303.04137) · [已有笔记](../papers/Diffusion-Policy.md) | 2023 | P0 | 动作块、扩散训练 | 沿用原阅读中状态 |
| F02 | [3D Diffusion Policy](https://arxiv.org/abs/2403.03954) | 2024 | P1 | 三维表征与数据效率 | 待读 |
| F03 | [Equivariant Diffusion Policy](https://arxiv.org/abs/2407.01812) | 2024预印本 | P0 | 对称性与样本效率 | 待读 |
| F04 | [Deep Networks for Few-Shot Manipulation Learning from Scratch](https://doi.org/10.1016/j.robot.2025.105056) | 2025 | P0 | 少量示教、输入模态 | 待读 |
| F05 | [ControlVLA](https://proceedings.mlr.press/v305/li25c.html) | 2025 | P2 | 少样本适配 | 待读 |
| F06 | [MimicGen](https://arxiv.org/abs/2310.17596) · [已有笔记](../papers/MimicGen.md) | 2023 | P1 | 示教轨迹生成 | 待读 |
| F07 | [RoCoDA](https://arxiv.org/abs/2411.16959) | 2024预印本 | P0 | 因果不变性、等变增强 | 待读 |
| F08 | [DemoGen](https://roboticsproceedings.org/rss21/p157.html) | 2025 | P0 | 视觉运动示教合成 | 待读 |
| F09 | [D-CODA](https://proceedings.mlr.press/v305/liu25f.html) | 2025 | P2 | 双臂增强一致性 | 待读 |
| F10 | [SART](https://doi.org/10.1080/01691864.2026.2631642) | 2026 | P0 | 空间精度与轨迹增强 | 待读 |
| F11 | [Action Chunking and Data Augmentation Yield Exponential Improvements in Behavior Cloning](https://proceedings.iclr.cc/paper_files/paper/2026/hash/cd96cb9a239c37b39dbf34f3f5a4c56f-Abstract-Conference.html) | 2026 | P1 | 动作块与增强理论 | 待读 |
| F12 | [CACTI](https://cacti-framework.github.io/) | 2022–2023 | P1 | 多任务多场景学习 | 待读 |
| F13 | [GenAug](https://arxiv.org/abs/2302.06671) · [已有笔记](../papers/GenAug.md) | 2023 | P1 | 生成式视觉增强 | 待读 |
| F14 | [Learning Force-Conditioned Visuomotor Diffusion Policy](https://www.sciencedirect.com/science/article/pii/S221384632500207X) | 2025 | P0 | 装配阶段选择性增强 | 待读 |
| F15 | [RoVi-Aug](https://proceedings.mlr.press/v270/chen25a.html) | 2025 | P1 | 外观、视角增强 | 待读 |
| F16 | [RoboAug](https://arxiv.org/abs/2602.14032) · [已有笔记](../papers/RoboAug.md) | 2026预印本 | P0 | 语义增强与区域对比 | 待读 |
| F17 | [Depth-Augmented Diffusion Policy](https://doi.org/10.1038/s41598-026-62831-6) | 2026 | P1 | 深度与视觉鲁棒性 | 待读 |
| F18 | [CIVIL](https://link.springer.com/article/10.1007/s10514-026-10266-3) | 2026 | P1 | 任务相关性 | 待读 |
| F19 | [THE COLOSSEUM](https://arxiv.org/abs/2402.08191) | 2024 | P0 | 环境扰动评估 | 待读 |
| F20 | [LIBERO-Plus](https://openaccess.thecvf.com/content/CVPR2026/html/Fei_LIBERO-Plus_A_Progressive_Robustness_Benchmark_for_Visual-Language-Action_Models_CVPR_2026_paper.html) | 2026 | P1 | 多维度泛化评估 | 待读 |
| S01 | [Diffusion Models for Robotic Manipulation: A Survey](https://www.frontiersin.org/journals/robotics-and-ai/articles/10.3389/frobt.2025.1606247/full) | 2025 | P2 | 综述 | 待读 |
| S02 | [Diffusion Models in Robotics: A Comprehensive Review](https://pmc.ncbi.nlm.nih.gov/articles/PMC13657930/) | 2026 | P2 | 综述 | 待读 |

实际清单为20篇研究与2篇综述，其中4篇链接既有笔记。链接沿用调研入口，未逐一重新核验，不表示已精读。

## 阅读顺序

RoCoDA → F14 阶段感知装配 → SART → DemoGen → RoboAug → Equivariant Diffusion Policy → F04 → THE COLOSSEUM。Diffusion Policy 沿用已有学习记录。

## 候选选题（尚未确认原创性）

- A：动作标签有效性感知增强；排查 RoCoDA 等因果/等变方法。
- B（优先调研）：固定预算下任务阶段自适应增强分配；排查阶段增强、SART、自动增强策略搜索、数据选择与重采样。
- C：动作块时序一致性增强；排查视频增强与共享随机变换。

## 学习与实验原则

先查重再复现，不直接启动新算法。每篇记录为什么做、如何解决、如何验证、能学到什么（行文、图表、句式、启发），并注明原文页/节/图表、代码及数据入口、结论边界。区分引导阅读、独立掌握、实际复现。候选平台为 [PushT 数据](https://huggingface.co/datasets/lerobot/pusht)、[robomimic](https://robomimic.github.io/docs/tutorials/training_diffusion_policy.html)。CPU 冒烟通过后再决定实验规模；按完整轨迹分割，固定示教子集、训练更新数及增强预算，控制阶段重采样混杂因素。当前没有新增实验结果。
