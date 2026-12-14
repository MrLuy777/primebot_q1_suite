# Q1 Humanoid Motion Intelligence · 研发路线图总览

> 原文档拆解自：[基于启元Q1的运控知识体系及学习规划.html](../基于启元Q1的运控知识体系及学习规划.html)  
> 本套文档面向**有自动驾驶（AD）工程背景、刚切入具身人形运控**的学习路线设计：强调 **“快速理解最小概念 → 立刻动手验证 → 遇到瓶颈再查 Deep Dive”**。

---

## 0. 文档导航

| 文档 | 定位 | 建议阅读时机 |
| :--- | :--- | :--- |
| [01_快速入门_从自动驾驶看具身运控.md](./01_快速入门_从自动驾驶看具身运控.md) | 15 分钟速通讲解稿（AD 类比 + 术语极速词典） | **第一步先读** |
| [02_P0_本体底座与仿真适配.md](./02_P0_本体底座与仿真适配.md) | Q1 Digital Twin、SDK Adapter 与安全链路 | 准备搭环境/接真机前 |
| [03_P1_动作模仿_Motion_Imitation.md](./03_P1_动作模仿_Motion_Imitation.md) | GMR 重定向 → OpenTrack → SuperMimic / BeyondMimic | 最高优先级研究主线 |
| [04_P2_复杂地形运动_Terrain.md](./04_P2_复杂地形运动_Terrain.md) | Blind (HT-2) vs Perceptive (RPL) / BeamDojo / PIM | P1 跑通后按传感器条件选线 |
| [05_P3_全身控制_WBC.md](./05_P3_全身控制_WBC.md) | Learning-based WBC 与 Model-based QP-WBC 并行与融合 | 建立多技能与显式动力学控制时 |
| [06_P4_移动操作拓展_Loco_Manipulation.md](./06_P4_移动操作拓展_Loco_Manipulation.md) | 遥操作、残差交互、运动生成与全身 VLA | P1–P3 稳定后的拓展方向 |
| [07_学练微闭环_Checklist.md](./07_学练微闭环_Checklist.md) | 按“学概念 → 跑验证”微闭环编排的勾选清单 | **全程作为执行看板** |
| [deep_dive/README.md](./deep_dive/README.md) | 复杂原理与重点论文的预留补档索引 | 实操卡壳或想深挖论文时 |

---

## 1. 核心定位与指导原则

* **主平台：** 启元 Q1（辅助平台：松延 Bumi）
* **仿真平台：** MuJoCo / Isaac Lab（含 MJLab）
* **最终目标：** 工程级真机项目——**以真机闭环为准，不以仿真 Demo 作为终点**。
* **研发原则：** 项目优先、知识按需（Just-in-Time）、实验可复现、仿真与真机结论分开。
* **核心方向（3 + 1）：**
  * **三大核心：** `Imitation`（动作模仿）、`Terrain`（复杂地形）、`WBC`（全身控制）
  * **后续拓展：** `Loco-Manipulation`（移动操作）

---

## 2. 思维框架：三个维度，不是互斥标签

`Imitation`、`Terrain`、`WBC` 并非严格正交的同一层级分类，一个项目往往横跨多个维度，应按 **“解决什么问题 + 使用什么方法 + 落在哪个工程层”** 来理解：

| 维度 | 核心问题 | 包含内容 |
| :--- | :--- | :--- |
| **维度 A · 研究问题 / 能力** | 机器人要具备什么能力？ | Imitation（跟踪参考动作）、Terrain（适应未知非结构化地形）、WBC（协调全身、接触与平衡）、Loco-Manipulation（移动与物体交互协同） |
| **维度 B · 技术方法** | 通过什么方法实现？ | Motion Retargeting / Tracking、RL / PPO / Reward Engineering、Teacher–Student / DAgger / Distillation、Model-based QP / Inverse Dynamics / MPC、World Model / Transformer / Latent |
| **维度 C · 工程系统层级** | 怎样形成可部署系统？ | 机器人模型与传感器 → 动作数据与环境建模 → 仿真、训练与评测 → 策略推理与控制接口 → Sim2Sim / Sim2Real / 真机验收 |

> **分类示例：**
> * **SONIC** 是通过大规模 Motion Tracking 学习得到的 Generalist WBC；
> * **RPL** 是通过专家策略和 Teacher–Student 学习复杂地形运动；
> * **ResMimic** 在通用运动策略之上增加面向物体交互的残差控制。

---

## 3. 完整研发路线树（P0 → P4）

不设置刚性周数，**每个阶段以可验证的工程交付物作为进入下一阶段的门槛**。

```mermaid
flowchart LR
    P0["P0 · 本体与工程底座<br/>URDF/MJCF + ROS2 Adapter<br/>交付: Digital Twin + Adapter"] --> P1["P1 · Motion Imitation<br/>GMR → OpenTrack → SuperMimic<br/>交付: Generalist Motion Policy"]
    P1 --> P2["P2 · Terrain Locomotion<br/>HT-2(盲走) / RPL(感知) / BeamDojo<br/>交付: Terrain Policy"]
    P1 --> P3["P3 · Whole-Body Control<br/>Neural WBC(HOVER) || QP-WBC(Pinocchio+TSID)<br/>交付: Unified WBC"]
    P2 --> P4["P4 · Loco-Manipulation<br/>TWIST2 / ResMimic / OMG / VLA<br/>交付: 任务级全身控制"]
    P3 --> P4
```

---

## 4. 项目优先级总表

| 阶段 | 项目 / 工具 | 建议投入 | 核心理由 | Q1 目标 |
| :--- | :--- | :--- | :--- | :--- |
| P0 | **Q1 Digital Twin + SDK Adapter** | `必须完成` | 后续训练与部署的本体基础 | 统一模型、状态、命令和安全接口 |
| P1 | **GMR** | `完整适配` | 建立 Q1 动作参考数据入口 | Q1 Motion Dataset |
| P1 | **OpenTrack** | `核心复现` | 专家策略、DAgger、动力学适应 | Generalist Motion Policy |
| P1 | **SuperMimic** | `重点复现 / 对比` | 研究可微动力学与训练效率 | Q1 Tracking 训练效率实验 |
| P1 | **BeyondMimic** | `高动态专项` | 复杂动作与接触切换 | 跳跃、翻滚、恢复 |
| P1 | **HoloMotion / SONIC** | `论文与架构研究` | 大规模通用运动控制标杆 | 借鉴数据、表示与部署设计 |
| P2 | **HT-2 / RPL** | `按传感器条件复现` | 盲行走与感知地形两条路径 | Terrain-Adaptive Policy |
| P2 | **BeamDojo / PIM** | `重点研究` | 精准落脚与感知内模型 | 稀疏支撑、地形预测 |
| P2/P3 | **AGILE** | `工程对照` | 训练、评估、蒸馏和 Sim2Real | 借鉴工程组织与部署 |
| P3 | **Pinocchio + TSID** | `自主开发` | 建立显式动力学与 QP-WBC 能力 | Q1 QP Controller |
| P3 | **HOVER** | `重点复现` | Neural WBC 与 Teacher–Student | Q1 Neural WBC 适配 |
| P3 | **M3imic / HUGWBC / Crocoddyl** | `进阶对比` | 多模态控制、多步态、最优控制 | 扩展统一 WBC 能力 |
| P4 | **TWIST2 / ResMimic / OMG / OpenHLM / OpenLambda** | `后续拓展` | 遥操作、交互、生成和全身 VLA | Whole-Body Task Execution |
| P4 | **UFO** | `后续研究` | 无监督技能学习 | 可复用技能库 |

---

## 5. 建议的 Q1 研发仓库组织

把第三方论文代码、Q1 适配层和统一评测解耦，避免将某一个项目仓库直接改成全部研究的“大杂烩”：

```text
q1-motion-intelligence/
├── q1_description/       # URDF / MJCF / Mesh / joint map
├── q1_sdk_adapter/       # ROS2 state / command / safety
├── q1_sim/               # MuJoCo model / validation
├── motion_data/          # GMR / retargeted motion / datasets
├── imitation/
│   ├── opentrack/        # Specialist / Generalist / AnyAdapter
│   ├── supermimic/       # Differentiable dynamics experiments
│   └── beyondmimic/      # High-dynamic tracking
├── terrain/
│   ├── blind_locomotion/ # HT-2 style
│   ├── rpl/              # Terrain experts / distillation
│   └── foothold/         # BeamDojo-style experiments
├── wbc/
│   ├── learning_based/   # HOVER / SONIC study
│   ├── pinocchio/        # Kinematics / dynamics
│   ├── tsid/             # QP whole-body control
│   └── crocoddyl/        # Optimal control
├── deploy/               # Policy inference / Q1 deployment
├── evaluation/           # Metrics / benchmarks / replay
└── docs/                 # Architecture / experiment / safety reports
```

> **工程建议：** 第三方原始代码尽量以 `submodule`、独立 fork 或清晰版本记录管理；Q1 的模型、SDK Adapter、评测和安全层作为长期资产。商业使用前需逐项核对第三方仓库许可证与模型权重许可。

---

## 6. 实验与交付纪律

* **每次实验必须保留：** 配置文件与代码版本、训练参数与随机种子、模型权重与部署版本、视频/日志与失败样本。
* **每次改进必须对比：** Baseline 与改进版、单变量消融、仿真与真机分开统计、多次重复与方差。
* **每个项目必须交付：** 可运行代码仓库、复现文档与架构图、评测报告与失败分析、可重复演示的真机 Demo。

---

## 7. 官方项目与论文索引

### P1 · Motion Imitation
* **GMR：** [GitHub](https://github.com/YanjieZe/GMR)
* **OpenTrack / Any2Track：** [GitHub](https://github.com/GalaxyGeneralRobotics/OpenTrack) · [Paper (arXiv:2509.13833)](https://arxiv.org/abs/2509.13833)
* **SuperMimic：** [GitHub](https://github.com/HybridRobotics/supermimic)
* **BeyondMimic：** [原仓库 (whole_body_tracking)](https://github.com/HybridRobotics/whole_body_tracking) · [MJLab](https://github.com/mujocolab/mjlab)
* **HoloMotion：** [GitHub](https://github.com/HorizonRobotics/HoloMotion)
* **SONIC / GR00T-WBC：** [GitHub](https://github.com/NVlabs/GR00T-WholeBodyControl)

### P2 · Terrain Locomotion
* **RPL：** [GitHub](https://github.com/amazon-far/RPL) · [Paper (arXiv:2602.03002)](https://arxiv.org/abs/2602.03002)
* **HT-2：** [项目主页 / 论文](https://humanoid-challenging-terrain.github.io/)
* **BeamDojo：** [项目主页](https://why618188.github.io/beamdojo/) · [Paper (arXiv:2502.10363)](https://arxiv.org/abs/2502.10363)
* **PIM：** [项目主页](https://junfenglong.com/PIM/)
* **NVIDIA AGILE：** [GitHub](https://github.com/nvidia-isaac/WBC-AGILE)

### P3 · Whole-Body Control (WBC)
* **HOVER：** [GitHub](https://github.com/NVlabs/HOVER) · [项目主页](https://hover-versatile-humanoid.github.io/)
* **M3imic：** [GitHub](https://github.com/Renforce-Dynamics/MultiModalWBC)
* **HUGWBC：** [GitHub](https://github.com/InternRobotics/HugWBC) · [项目主页](https://hugwbc.github.io/)
* **Pinocchio：** [GitHub](https://github.com/stack-of-tasks/pinocchio)
* **TSID：** [GitHub](https://github.com/stack-of-tasks/tsid)
* **Crocoddyl：** [GitHub](https://github.com/loco-3d/crocoddyl)

### P4 · Loco-Manipulation
* **TWIST2：** [GitHub](https://github.com/amazon-far/TWIST2)
* **ResMimic：** [GitHub](https://github.com/amazon-far/ResMimic)
* **OMG：** [GitHub](https://github.com/Tsinghua-MARS-Lab/OMG)
* **OpenHLM：** [GitHub](https://github.com/OpenHLM-project/OpenHLM)
* **OpenLambda / λ₀：** [GitHub](https://github.com/LambdaHumanoid/openlambda)
* **UFO：** [GitHub](https://github.com/Roboparty/UFO)
