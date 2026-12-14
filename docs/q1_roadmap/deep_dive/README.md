# Deep Dive 专题与论文精读索引

> 本目录用于存放**复杂底层原理**与**重点论文/代码仓库精读笔记**。  
> **使用原则：** 主文档中只保留“让你快速理解并能动手”的最小概念；当你实操遇到瓶颈、或需要深入某篇论文源码/数学公式时，在这里按需补充对应文档。

---

## 一、基础原理专题（随项目按需补齐）

| 专题文档（预留链接） | 对应阶段 | 计划涵盖内容 | 状态 |
| :--- | :--- | :--- | :--- |
| [urdf_mjcf_and_frames.md](./urdf_mjcf_and_frames.md) | P0 | URDF vs MJCF 标签差异、惯量张量核对、TF/SE(3) 变换与旋转表示（四元数坑点） | `待补充` |
| [pd_and_actuator_sim2real.md](./pd_and_actuator_sim2real.md) | P0 / P1 | 电机 PD 刚度/阻尼整定、执行器延迟建模、力矩限制与真机保护机制 | `待补充` |
| [fk_ik_retargeting.md](./fk_ik_retargeting.md) | P1 | 正逆运动学、雅可比矩阵、GMR 优化目标与足端防滑移处理 | `待补充` |
| [rl_ppo_and_reward.md](./rl_ppo_and_reward.md) | P1 / P2 | MDP 构建、PPO 关键超参、Motion Tracking 奖励项拆解与消融方法 | `待补充` |
| [teacher_student_dagger.md](./teacher_student_dagger.md) | P1 / P2 / P3 | 特权信息设计、DAgger 迭代采样、历史观测编码与蒸馏损失设计 | `待补充` |
| [elevation_map_and_foothold.md](./elevation_map_and_foothold.md) | P2 | 以机器人为中心的高度图构建、深度图去噪、落脚点约束与双 Critic | `待补充` |
| [qp_wbc_and_tsid.md](./qp_wbc_and_tsid.md) | P3 | 浮动基座拉格朗日动力学、Pinocchio RNEA/CRBA、TSID 任务优先级与 QP 求解 | `待补充` |
| [mpc_and_crocoddyl.md](./mpc_and_crocoddyl.md) | P3 | 质心动力学简化模型（LIPM/SRBD）、DDP/FDDP 与 Crocoddyl 轨迹优化 | `待补充` |

---

## 二、重点项目与论文精读（按推荐研究顺序）

| 精读笔记（预留链接） | 对应阶段 | 论文 / 仓库主题 | 状态 |
| :--- | :--- | :--- | :--- |
| [paper_opentrack.md](./paper_opentrack.md) | P1 | OpenTrack / Any2Track：Specialist → Generalist 蒸馏与 AnyAdapter 动力学适应 | `待补充` |
| [paper_supermimic.md](./paper_supermimic.md) | P1 | SuperMimic：可微动力学世界模型与采样效率分析 | `待补充` |
| [paper_beyondmimic.md](./paper_beyondmimic.md) | P1 | BeyondMimic：高动态动作、接触切换与 MJLab 迁移 | `待补充` |
| [paper_sonic_holomotion.md](./paper_sonic_holomotion.md) | P1 / P3 | HoloMotion & SONIC (GR00T-WBC)：Motion Token 与大规模通用基础控制器架构 | `待补充` |
| [paper_rpl_ht2.md](./paper_rpl_ht2.md) | P2 | HT-2（Transformer 盲行走）与 RPL（多地形专家+多视角深度蒸馏）对比 | `待补充` |
| [paper_beamdojo_pim.md](./paper_beamdojo_pim.md) | P2 | BeamDojo（稀疏落脚点）与 PIM（感知内模型） | `待补充` |
| [paper_hover_m3imic_hugwbc.md](./paper_hover_m3imic_hugwbc.md) | P3 | HOVER / M3imic / HUGWBC 多模态与多步态 Neural WBC 架构对比 | `待补充` |

---

## 三、如何触发补充？

当你推进到某个环节时，直接告诉我你想深挖哪一篇，例如：
* *“我现在做到 P1 的 OpenTrack 了，帮我把 `paper_opentrack.md` 补上，重点讲 AnyAdapter 怎么写。”*
* *“我在调 MuJoCo 的 PD 参数一直抖，帮我补一下 `pd_and_actuator_sim2real.md`。”*
