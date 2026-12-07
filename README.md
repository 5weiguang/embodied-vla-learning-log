# Embodied AI & VLA · Research Learning Log

个人具身智能与视觉语言动作模型学习记录：论文阅读、源码理解和可核查的运行结果。

**最近整理：2026-11-20。** 新增 Diffusion Policy 与 π0.5 图文笔记、真实问答纠错及后续研究计划。π0.5 完成一轮六讲引导阅读；Diffusion Policy 引导学习至第七讲，第五讲补救和第六讲考核待完成。引导阅读、独立掌握、代码运行与本人复现分别记录；本次未新增模型实验。

**视觉工程项目：** [道路目标检测与多目标跟踪](https://github.com/5weiguang/road-vision-tracking) · YOLO11n 四类检测微调、ByteTrack 视频跟踪，以及固定测试集和 CPU 耗时对照。

## 当前进度

| 学习线 | 实际进度 | 入口 |
|---|---|---|
| RT-1 论文 | 已读完（完成一轮引导阅读）；独立复述继续巩固 | [详细笔记与图表](notes/papers/RT-1.md) · [学习进度](notes/RT-1学习进度.md) |
| RT-2 论文 | 已读完（完成一轮引导阅读）；训练任务与输入模态的区分继续巩固 | [详细笔记与图表](notes/papers/RT-2.md) · [学习进度](notes/RT-2学习进度.md) |
| RT-2 代码与实践 | 未开始；本次仅整理阅读笔记与图表 | [阅读与实践边界](notes/papers/RT-2.md#s12) |
| Open X-Embodiment 论文 | 已读完（完成一轮正文与主要实验的引导阅读）；独立复述待巩固 | [详细笔记与图表](notes/papers/Open-X-Embodiment.md) · [学习进度](notes/Open-X-Embodiment学习进度.md) |
| Open X-Embodiment 代码与实践 | 未开始；无数据加载、训练或机器人评估 | [阅读与实践边界](notes/papers/Open-X-Embodiment.md#s11) |
| Octo 论文 | 已读完（正文主线、公式、主要实验与附录 E 的引导阅读）；独立复述待巩固 | [详细笔记与图表](notes/papers/Octo.md) · [学习进度](notes/Octo学习进度.md) |
| Octo 代码与实践 | 未开始；按要求暂不读具体代码 | [阅读与实践边界](notes/papers/Octo.md#s14) |
| OpenVLA 论文 | 已读完（完成一轮正文核心内容引导阅读与整体复述）；独立巩固继续 | [详细笔记与图表](notes/papers/OpenVLA.md) · [学习进度](notes/OpenVLA学习进度.md) |
| OpenVLA 代码与实践 | 未系统开展；仅为解释核对了动作截断相关函数，未运行模型 | [学习边界与下一步](notes/papers/OpenVLA.md#s11) |
| RDT-1B 论文 | 已读完（七讲引导学习）；独立自测与答题尚未完成 | [原有笔记](notes/papers/RDT-1B.md) · [完整档案](notes/papers/RDT-1B/RDT-1B_学习记录与科研实验计划.md) · [学习进度](notes/RDT-1B学习进度.md) |
| Mini-RDT 教学实践 | 已归档源码和 Linux CPU 样例，辅助 Windows quick 通过；本人正式复现、多种子和闭环实验待完成 | [项目、运行方法与结果来源](experiments/mini-rdt-cpu/README.md) |
| π0 论文 | 已读完（正文核心引导阅读与整体复述）；纠错后问答已确认，延迟自测待完成 | [图文笔记](notes/papers/pi0.md) · [学习进度与纠错](notes/pi0学习进度.md) · [快速复习卡](notes/pi0复习卡.md) |
| π0 代码与实践 | 未开始；图解与公式算例不是模型实验 | [范围与续学](notes/papers/pi0.md#s12) |
| FAST 论文 | 已读完（正文主线、主要实验与关键附录引导阅读）；量化/BPE与后处理题需独立巩固 | [图文笔记](notes/papers/FAST.md) · [学习进度与纠错](notes/FAST学习进度.md) · [复习卡](notes/FAST复习卡.md) |
| FAST 代码与实践 | 助手辅助编码数值验证已运行；官方源码、策略训练、机器人评估与本人独立复现未开展 | [脚本、运行方法与结果边界](experiments/FAST/README.md) |
| Diffusion Policy 论文 | 引导至第七讲；第五讲补救、第六讲独立考核待完成 | [图文笔记](notes/papers/Diffusion-Policy.md) · [七讲档案](notes/Diffusion-Policy学习进度.md) |
| π0.5 论文 | 六讲引导阅读完成；独立掌握与全部附录待巩固 | [图文笔记](notes/papers/pi0.5.md) · [六讲档案](notes/pi0.5学习进度.md) |
| 两篇后续实践 | 本次无新模型运行；教学实验与本人复现待完成 | [对照与研究计划](notes/papers/Diffusion-Policy与pi0.5对照与研究计划.md) · [归档记录](weekly/2026-11-20.md) |
| RT-1 代码 | 已学推理主线与动作编码；新增图片/文本输入实践；FiLM 零初始化尚待确认理解 | [源码导读](rt1/项目导读与学习路线.md) |
| RT-1 实践 | 保留测试与单步推理记录；新增 50/100 步闭环仿真诊断，两次均未抓取成功 | [实验记录](experiments/RT-1/README.md) |
| 文献整理 | 共 53 篇；已读完 9 篇，阅读中 1 篇，待读 43 篇 | [完整表格](#文献与笔记) · [原 13 篇目录](研/README.md) |

没有将完整训练、真实语言指令理解或机器人任务成功率记为复现完成。
RT-1 运行证据来自已有本地记录；Mini-RDT 的随包结果与本次辅助检查分别标注，具体见项目 README。辅助整理、问答学习与独立实践分别记录。

## 文献与笔记

[少样本机器人学习与数据增强专题](notes/few-shot-robot-learning/README.md)收录 20 篇研究与 2 篇综述，含阅读优先级与研究问题。新增候选的年份和来源沿用专题清单，待逐篇核验。

| 论文 | 年份 | 方向 | 阅读状态 | 笔记 | 原文 / 项目 | 实验记录 |
|---|---|---|---|---|---|---|
| RT-1 | 2022 | VLA | 已读完（引导阅读） | [详细笔记](notes/papers/RT-1.md) | [来源](https://arxiv.org/abs/2212.06817) | [接口验证完成](experiments/RT-1/README.md) |
| RT-2 | 2023 | VLA | 已读完（引导阅读） | [详细笔记](notes/papers/RT-2.md) | [来源](https://arxiv.org/abs/2307.15818) | 未开始 |
| Open-X-Embodiment | 2023 | 跨机器人数据 | 已读完（引导阅读） | [详细笔记](notes/papers/Open-X-Embodiment.md) | [来源](https://robotics-transformer-x.github.io/) | 未开始 |
| Octo | 2024 | 通用策略 | 已读完（引导阅读） | [详细笔记](notes/papers/Octo.md) | [来源](https://octo-models.github.io/) | 未开始 |
| OpenVLA | 2024 | VLA | 已读完（正文核心引导阅读） | [详细笔记](notes/papers/OpenVLA.md) | [来源](https://openvla.github.io/) | 未开始 |
| RDT-1B | 2024（预印本）/ 2025（ICLR） | 扩散策略 / 双臂操作 | 已读完（七讲引导学习；独立自测待完成） | [原有笔记](notes/papers/RDT-1B.md) · [学习档案](notes/papers/RDT-1B/RDT-1B_学习记录与科研实验计划.md) | [论文](https://arxiv.org/abs/2410.07864) · [项目](https://rdt-robotics.github.io/rdt-robotics/) | [Mini-RDT：样例已归档，本人正式复现待完成](experiments/mini-rdt-cpu/README.md) |
| pi0 | 2024（首版；本轮读 v4） | 流匹配 VLA | 已读完（正文核心引导阅读与纠错） | [图文笔记](notes/papers/pi0.md) · [学习进度](notes/pi0学习进度.md) · [复习卡](notes/pi0复习卡.md) | [论文 v4](https://arxiv.org/abs/2410.24164v4) | 未开始 |
| FAST | 2025 | 动作表示 | 已读完（正文主线与关键附录引导阅读） | [图文笔记](notes/papers/FAST.md) · [学习进度](notes/FAST学习进度.md) · [复习卡](notes/FAST复习卡.md) | [论文 v1](https://arxiv.org/abs/2501.09747v1) · [项目](https://www.pi.website/research/fast) | [辅助编码验证已运行；策略训练未开展](experiments/FAST/README.md) |
| SpatialVLA | 2025 | 空间感知 VLA | 待读（已有整理） | [笔记](notes/papers/SpatialVLA.md) | [来源](https://spatialvla.github.io/) | 未开始 |
| pi0.5 | 2025 | 开放环境泛化 | 已读完（六讲引导阅读；独立掌握待巩固） | [笔记](notes/papers/pi0.5.md) | [来源](https://arxiv.org/abs/2504.16054) | 未开始 |
| robomimic | 2021 | 模仿学习 | 待读（已有整理） | [笔记](notes/papers/robomimic.md) | [来源](https://arxiv.org/abs/2108.03298v2) | 未开始 |
| RoboAug | 2026 | 视觉增强 | 待读（已有整理） | [笔记](notes/papers/RoboAug.md) | [来源](https://arxiv.org/abs/2602.14032v2) | 未开始 |
| DRAIL | 2026 | 视觉增强 | 待读（已有整理） | [笔记](notes/papers/DRAIL.md) | [来源](https://arxiv.org/abs/2603.04845v1) | 未开始 |
| ACT | 2023 | 模仿学习 | 待读（导读模板） | [笔记](notes/papers/ACT.md) | [论文](https://arxiv.org/abs/2304.13705) | [未开始](experiments/ACT/README.md) |
| Diffusion-Policy | 2023 | 模仿学习 | 阅读中（引导至第七讲；第五讲待补救，第六讲未考核） | [笔记](notes/papers/Diffusion-Policy.md) | [论文](https://arxiv.org/abs/2303.04137) | [未开始](experiments/Diffusion-Policy/README.md) |
| VIMA | 2023（ICML） | 多模态机器人策略 | 待读（导读模板） | [笔记](notes/papers/VIMA.md) | [论文](https://arxiv.org/abs/2210.03094) | [未开始](experiments/VIMA/README.md) |
| GenAug | 2023 | 视觉增强 | 待读（导读模板） | [笔记](notes/papers/GenAug.md) | [论文](https://arxiv.org/abs/2302.06671) | [未开始](experiments/GenAug/README.md) |
| MimicGen | 2023 | 示范数据生成 | 待读（导读模板） | [笔记](notes/papers/MimicGen.md) | [论文](https://arxiv.org/abs/2310.17596) | [未开始](experiments/MimicGen/README.md) |
| DROID | 2024 | 机器人数据集 | 待读（导读模板） | [笔记](notes/papers/DROID.md) | [论文](https://arxiv.org/abs/2403.12945) | [未开始](experiments/DROID/README.md) |
| RoboCasa | 2024 | 机器人仿真 | 待读（导读模板） | [笔记](notes/papers/RoboCasa.md) | [论文](https://arxiv.org/abs/2406.02523) | [未开始](experiments/RoboCasa/README.md) |
| RoboTwin | 2025 | 仿真到现实评测 | 待读（导读模板） | [笔记](notes/papers/RoboTwin.md) | [论文](https://arxiv.org/abs/2504.13059) | [未开始](experiments/RoboTwin/README.md) |
| OpenVLA-OFT | 2025 | VLA 微调 | 待读（导读模板） | [笔记](notes/papers/OpenVLA-OFT.md) | [论文](https://arxiv.org/abs/2502.19645) | [未开始](experiments/OpenVLA-OFT/README.md) |
| SmolVLA | 2025 | 轻量 VLA | 待读（导读模板） | [笔记](notes/papers/SmolVLA.md) | [论文](https://arxiv.org/abs/2506.01844) | [未开始](experiments/SmolVLA/README.md) |
| CLIP | 2021 | VLM | 待读（候选） | 尚未建立 | [论文](https://arxiv.org/abs/2103.00020) | 未开始 |
| DreamerV3 | 2023 | 世界模型 | 待读（候选） | 尚未建立 | [论文](https://arxiv.org/abs/2301.04104) | 未开始 |
| Mobile-ALOHA | 2024 | 移动双臂模仿学习 | 待读（导读） | [导读](notes/papers/新增10篇论文导读_2026-11-10.md) | [论文](https://arxiv.org/abs/2401.02117) | 未开始 |
| BridgeData-V2 | 2023 | 机器人数据集 | 待读（导读） | [导读](notes/papers/新增10篇论文导读_2026-11-10.md) | [论文](https://arxiv.org/abs/2308.12952) | 未开始 |
| PaLM-E | 2023 | 具身多模态基础模型 | 待读（导读） | [导读](notes/papers/新增10篇论文导读_2026-11-10.md) | [论文](https://arxiv.org/abs/2303.03378) | 未开始 |
| SayCan | 2022 | 语言规划与技能组合 | 待读（导读） | [导读](notes/papers/新增10篇论文导读_2026-11-10.md) | [论文](https://arxiv.org/abs/2204.01691) | 未开始 |
| CALVIN | 2021 | 长时序评测 | 待读（导读） | [导读](notes/papers/新增10篇论文导读_2026-11-10.md) | [论文](https://arxiv.org/abs/2112.03227) | 未开始 |
| LIBERO | 2023 | 终身学习评测 | 待读（导读） | [导读](notes/papers/新增10篇论文导读_2026-11-10.md) | [论文](https://arxiv.org/abs/2306.03310) | 未开始 |
| GR-1 | 2023 | 视频预训练机器人策略 | 待读（导读） | [导读](notes/papers/新增10篇论文导读_2026-11-10.md) | [论文](https://arxiv.org/abs/2312.13139) | 未开始 |
| UniPi | 2023 | 视频规划与通用策略 | 待读（导读） | [导读](notes/papers/新增10篇论文导读_2026-11-10.md) | [论文](https://arxiv.org/abs/2302.00111) | 未开始 |
| 3D-VLA | 2024 | 三维VLA与世界模型 | 待读（导读） | [导读](notes/papers/新增10篇论文导读_2026-11-10.md) | [论文](https://arxiv.org/abs/2403.09631) | 未开始 |
| Genie | 2024 | 生成式世界模型 | 待读（导读） | [导读](notes/papers/新增10篇论文导读_2026-11-10.md) | [论文](https://arxiv.org/abs/2402.15391) | 未开始 |
| 3D Diffusion Policy | 2024 | 三维模仿学习 | 待读（候选） | 尚未建立 | [来源](https://arxiv.org/abs/2403.03954) | 未开始 |
| Equivariant Diffusion Policy | 2024预印本 | 等变模仿学习 | 待读（候选） | 尚未建立 | [来源](https://arxiv.org/abs/2407.01812) | 未开始 |
| Deep Networks for Few-Shot Manipulation Learning from Scratch | 2025 | 少样本机器人操作 | 待读（候选） | 尚未建立 | [来源](https://doi.org/10.1016/j.robot.2025.105056) | 未开始 |
| ControlVLA | 2025 | VLA 少样本适配 | 待读（候选） | 尚未建立 | [来源](https://proceedings.mlr.press/v305/li25c.html) | 未开始 |
| RoCoDA | 2024预印本 | 因果数据增强 | 待读（候选） | 尚未建立 | [来源](https://arxiv.org/abs/2411.16959) | 未开始 |
| DemoGen | 2025 | 示范数据生成 | 待读（候选） | 尚未建立 | [来源](https://roboticsproceedings.org/rss21/p157.html) | 未开始 |
| D-CODA | 2025 | 双臂数据增强 | 待读（候选） | 尚未建立 | [来源](https://proceedings.mlr.press/v305/liu25f.html) | 未开始 |
| SART | 2026 | 轨迹增强 | 待读（候选） | 尚未建立 | [来源](https://doi.org/10.1080/01691864.2026.2631642) | 未开始 |
| Action Chunking and Data Augmentation Yield Exponential Improvements in Behavior Cloning | 2026 | 模仿学习理论 | 待读（候选） | 尚未建立 | [来源](https://proceedings.iclr.cc/paper_files/paper/2026/hash/cd96cb9a239c37b39dbf34f3f5a4c56f-Abstract-Conference.html) | 未开始 |
| CACTI | 2022–2023 | 多任务模仿学习 | 待读（候选） | 尚未建立 | [来源](https://cacti-framework.github.io/) | 未开始 |
| Learning Force-Conditioned Visuomotor Diffusion Policy | 2025 | 阶段感知增强 / 装配 | 待读（候选） | 尚未建立 | [来源](https://www.sciencedirect.com/science/article/pii/S221384632500207X) | 未开始 |
| RoVi-Aug | 2025 | 视觉增强 | 待读（候选） | 尚未建立 | [来源](https://proceedings.mlr.press/v270/chen25a.html) | 未开始 |
| Depth-Augmented Diffusion Policy | 2026 | 深度视觉模仿学习 | 待读（候选） | 尚未建立 | [来源](https://doi.org/10.1038/s41598-026-62831-6) | 未开始 |
| CIVIL | 2026 | 模仿学习 | 待读（候选） | 尚未建立 | [来源](https://link.springer.com/article/10.1007/s10514-026-10266-3) | 未开始 |
| THE COLOSSEUM | 2024 | 视觉鲁棒性评测 | 待读（候选） | 尚未建立 | [来源](https://arxiv.org/abs/2402.08191) | 未开始 |
| LIBERO-Plus | 2026 | VLA 鲁棒性评测 | 待读（候选） | 尚未建立 | [来源](https://openaccess.thecvf.com/content/CVPR2026/html/Fei_LIBERO-Plus_A_Progressive_Robustness_Benchmark_for_Visual-Language-Action_Models_CVPR_2026_paper.html) | 未开始 |
| Diffusion Models for Robotic Manipulation: A Survey | 2025 | 扩散模型综述 | 待读（候选） | 尚未建立 | [来源](https://www.frontiersin.org/journals/robotics-and-ai/articles/10.3389/frobt.2025.1606247/full) | 未开始 |
| Diffusion Models in Robotics: A Comprehensive Review | 2026 | 扩散模型综述 | 待读（候选） | 尚未建立 | [来源](https://pmc.ncbi.nlm.nih.gov/articles/PMC13657930/) | 未开始 |


<!-- learning-progress:start -->
**共 53 篇：33 篇已有笔记或导读入口，20 篇候选；已读完 9 篇，阅读中 1 篇，待读 43 篇。**

已读完名单：RT-1、RT-2、Open-X-Embodiment、Octo、OpenVLA、RDT-1B、pi0、FAST、pi0.5。统计口径是一轮引导阅读/讲解完成；独立掌握、答题与实验复现分别记录。

![论文阅读进度](assets/learning_progress.svg)
<!-- learning-progress:end -->

10 月加入的 10 篇导读均为待读、未开始复现，对应实验文件是待填写模板；11 月 10 日另新增的 [10 篇未重复文献](notes/papers/新增10篇论文导读_2026-11-10.md)也均为待读、未开始复现。RT-1 已完成测试、合成输入和自带图片/文本的接口验证，完整论文实验仍未开展。

VIMA 的 2023 指 ICML 发表年份；预印本首次提交于 2022 年，见[原文版本记录](https://arxiv.org/abs/2210.03094)。

## 从这里开始

- [11 月 10 日新增 10 篇文献导读](notes/papers/新增10篇论文导读_2026-11-10.md)：保留远端新增清单，均为待读。
- [FAST：详细笔记、算法与实验证据](notes/papers/FAST.md) · [实际问答与待巩固项](notes/FAST学习进度.md) · [快速复习卡](notes/FAST复习卡.md) · [编码教学验证](experiments/FAST/README.md) · [11 月 10 日记录](weekly/2026-11-10.md#fast)
- [π0：图文笔记、公式与四组实验](notes/papers/pi0.md) · [答题与纠错](notes/pi0学习进度.md) · [快速复习卡](notes/pi0复习卡.md) · [11 月 10 日记录](weekly/2026-11-10.md)
- [RDT-1B：七讲完整学习档案](notes/papers/RDT-1B/RDT-1B_学习记录与科研实验计划.md) · [状态与待办](notes/RDT-1B学习进度.md) · [Mini-RDT CPU 项目](experiments/mini-rdt-cpu/README.md) · [11 月 7 日归档记录](weekly/2026-11-07.md)
- [OpenVLA：完整正文主线、图表与纠错](notes/papers/OpenVLA.md) · [11 月 6 日学习情况总结](notes/OpenVLA学习进度.md) · [11 月 1 日历史记录](weekly/2026-11-01.md)
- [本周总结：2026-10-26—2026-11-01](weekly/2026-10-26_to_2026-11-01.md) · [周总结与每日记录目录](weekly/README.md)

- [Octo：完整笔记、附录 E 与核心公式](notes/papers/Octo.md) · [学习进度](notes/Octo学习进度.md) · [10 月 31 日记录](weekly/2026-10-31.md)

- [RT-1：50/100 步实验、视频与运行数据](experiments/RT-1/2026-10-30-horizon-comparison/README.md)

- [10 月 29 日 RT-1 代码实践记录](notes/RT-1代码学习记录_2026-10-29.md) · [10 月 30 日归档更新](weekly/2026-10-30.md)

- [13 篇文献详细总结：基础知识、方法与实验证据比较](研/13篇文献详细总结_基础知识与方法对比_2026-10-15.md)
- [RT-1 论文笔记](notes/papers/RT-1.md) · [RT-1 当前进度与下一步](notes/RT-1学习进度.md)
- [RT-2 论文笔记](notes/papers/RT-2.md) · [RT-2 当前进度与下一步](notes/RT-2学习进度.md)
- [Open X-Embodiment 论文笔记与图表](notes/papers/Open-X-Embodiment.md) · [学习进度与下一步](notes/Open-X-Embodiment学习进度.md)
- [RT-1 代码、依赖与下载入口](rt1/README.md) · [复现结果](rt1/复现结果.md)
- [新增 10 篇与目录更新说明](README_新增10篇_使用说明.md)
- [10 月 29 日 RT-2 阅读总结](weekly/2026-10-29.md) · [10 月 28 日 RT-1 阅读总结](weekly/2026-10-28.md) · [10 月 26 日更新记录](weekly/2026-10-26.md) · [10 月 25 日归档记录](weekly/2026-10-25.md)

## 更新方式

阅读后更新对应笔记及进度表；实际运行后保留环境、命令和结果证据，再更新实验记录。
本仓库使用 README 文献表作为唯一论文统计源；修改阅读状态后运行 `python scripts/update_learning_progress.py --write` 刷新总数、[统计 JSON](data/learning_progress.json) 和上方进度图，再运行 `python scripts/update_learning_progress.py --check` 检查一致性及重复条目。实验状态不会被阅读计数自动改为完成。参见 [上传说明](HOW_TO_UPLOAD.md)。

论文 PDF、虚拟环境、数据集与模型权重保留在本地；仓库提供论文入口、下载脚本及小型结果文件。
第三方 RT-1 源码保留原许可证，兼容修改见 `rt1/compatibility.patch`；论文结论归原作者。笔记、图解及辅助数值教学不代表论文模型实验复现，已运行的例子另行保留脚本与结果。
