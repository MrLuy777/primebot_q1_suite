# 07 · 学练微闭环 Checklist（可执行学习与实战清单）

> **使用方法：** 严格遵循 **“学一个小概念 → 立刻做对应的最小实践 → 验收通过再进下一环”**。  
> **建议节奏：** 不要一次性把所有理论看完再写代码！先打通 `Loop 0.x` 和 `Loop 1.x` 形成完整正反馈，再按需解锁后续循环。

---

## 阶段零前：1 小时极速启动（认知 + 硬件摸底）

* **Loop 0.0 · 全局认知对齐**
  * [ ] `[读]` 通读 [01_快速入门_从自动驾驶看具身运控.md](./01_快速入门_从自动驾驶看具身运控.md)，把 AD 概念迁移到具身运控（15 分钟）
  * [ ] `[查]` 确认 Q1 实际硬件版本、SDK / 固件版本及开放的控制模式（是否允许自定义低层控制）
  * [ ] `[查]` 确认 Q1 真实关节数、关节命名、可控接口（位置/速度/力矩/PD）
  * [ ] `[查]` 确认能否读取关节力矩/电流、IMU 与电机状态
  * [ ] `[查]` **关键分叉确认：** 是否有深度相机或 LiDAR？（有 → P2 走 RPL；无 → P2 先走 HT-2 盲走）
  * [ ] `[查]` 确认相机安装位姿、内外参、传感器频率（如有）
  * [ ] `[查]` 确认现场急停、吊架/防跌倒条件

---

## Phase 0：Q1 本体底座与仿真适配（所有项目前置）

> 参考文档：[02_P0_本体底座与仿真适配.md](./02_P0_本体底座与仿真适配.md)

### Loop 0.1 · 模型核验与 MuJoCo 站立
* [ ] `[概念]` 搞懂 URDF vs MJCF、Link 坐标系（SE(3)/四元数）、关节正方向与零位
* [ ] `[动手]` 收集官方 URDF / MJCF / Mesh，核对关节顺序、轴向、限位、质量、惯量与碰撞体
* [ ] `[动手]` 在 MuJoCo 中加载 Q1，验证站立姿态、重力方向、逐关节小幅正弦测试及足底接触
* [ ] `[验收]` MuJoCo 站立不抖动不穿模，各关节运动方向与官方定义 100% 一致

### Loop 0.2 · 硬件接口与安全护栏
* [ ] `[概念]` 搞懂浮动基座状态定义、PD 控制（Kp/Kd）与 ROS2 DDS QoS 低延迟配置
* [ ] `[动手]` 封装 `q1_sdk_adapter`：统一 `RobotState`（位置/速度/力矩/IMU/时间戳）和 `RobotCommand`
* [ ] `[动手]` 实现安全层：控制权切换、使能、软件限位、急停、Watchdog 超时保护、安全姿态
* [ ] `[验收]` 吊架保护下完成真机**单关节 → 多关节 → 站立/小幅动作**闭环测试，安全链路全部触发有效

---

## Phase 1：Motion Imitation（最高优先级主线）

> 参考文档：[03_P1_动作模仿_Motion_Imitation.md](./03_P1_动作模仿_Motion_Imitation.md)

### Loop 1.1 · GMR 动作重定向（数据入口）`[必做]`
* [ ] `[概念]` 理解正/逆运动学（FK/IK）、Jacobian 与关节限位约束
* [ ] `[动手]` 部署 [GMR](https://github.com/YanjieZe/GMR)，适配 Q1 URDF/MJCF 骨架、比例与关节轴
* [ ] `[动手]` 转换首批 4 个基础动作：**站立、行走、蹲起、转身**，处理足底防滑与轨迹平滑
* [ ] `[验收]` 建立统一的 Q1 Motion Dataset，MuJoCo 回放重定向轨迹无穿地、无超限、无突变

### Loop 1.2 · OpenTrack 单动作专家策略 `[核心复现]`
* [ ] `[概念]` 理解 MDP、PPO、Motion Tracking Reward 设计与 Domain Randomization
* [ ] `[动手]` 拉取 [OpenTrack](https://github.com/GalaxyGeneralRobotics/OpenTrack)，先原样跑通官方基线（不急着改代码）
* [ ] `[动手]` 替换 Q1 模型与 GMR 数据，训出**单个动作（如行走）的 Specialist Policy**
* [ ] `[验收]` MuJoCo Sim2Sim 验证单动作稳定跟踪，记录关节 RMSE、速度误差、摔倒率

### Loop 1.3 · 多动作通用策略与动力学适应 `[核心复现]`
* [ ] `[概念]` 理解 Specialist → Generalist、DAgger / Policy Distillation 与 AnyAdapter
* [ ] `[动手]` 扩展多个动作专家，跑通 DAgger/蒸馏合并为 Generalist Policy
* [ ] `[动手]` 引入 AnyAdapter 与质量/摩擦/延迟扰动，做分布内与分布外测试
* [ ] `[验收]` 支持多动作平滑切换；导出 ONNX 模型接入 P0 `deploy/`，在吊架下完成 Q1 低风险真机动作复现

### Loop 1.4 · 训练效率与高动态专项 `[按主线推进]`
* [ ] `[概念]` 区分“可微动力学 World Model”与视觉生成模型；理解接触状态快速切换
* [ ] `[动手]` `[重点复现/对比]` 拉取 [SuperMimic](https://github.com/HybridRobotics/supermimic)，在 Q1 上对比 PPO 基线 vs 可微动力学的采样效率与误差
* [ ] `[动手]` `[重点专项]` 参考 [BeyondMimic](https://github.com/HybridRobotics/whole_body_tracking) / [MJLab](https://github.com/mujocolab/mjlab)，探索跳跃/落地冲击/跌倒恢复专项
* [ ] `[读研]` `[架构对照]` 精读 [HoloMotion](https://github.com/HorizonRobotics/HoloMotion) 与 [SONIC/GR00T-WBC](https://github.com/NVlabs/GR00T-WholeBodyControl) 的数据组织和 Latent Motion 设计

---

## Phase 2：Terrain-Adaptive Locomotion（复杂地形运动）

> 参考文档：[04_P2_复杂地形运动_Terrain.md](./04_P2_复杂地形运动_Terrain.md)

### Loop 2.1 · Blind Locomotion 盲行走 `[无深度/LiDAR 时优先]`
* [ ] `[概念]` 理解历史本体观测（状态+动作序列）与 Transformer 时序隐式地形适应
* [ ] `[动手]` 建立平地行走基线，参考 [HT-2](https://humanoid-challenging-terrain.github.io/) 过渡到随机斜坡与台阶微调
* [ ] `[验收]` 无外部视觉输入下，通过仿真斜坡、台阶与扰动测试，进入真机低风险坡面验证

### Loop 2.2 · Perceptive Locomotion 感知地形 `[有深度/LiDAR 时启动]`
* [ ] `[概念]` 理解机器人中心 Elevation Map、特权高度图 vs 带噪深度图的差异
* [ ] `[动手]` 复现 [RPL](https://github.com/amazon-far/RPL)：构建楼梯/斜坡/稀疏落脚地形 → 训分地形 Experts → 蒸馏至多深度视角 Student
* [ ] `[对照]` 参考 [NVIDIA AGILE](https://github.com/nvidia-isaac/WBC-AGILE) 的 Teacher/Student 观测设计与部署管线
* [ ] `[验收]` 覆盖平地、坡面、台阶及一类非规则地形，在传感器延迟与遮挡下通过率显著优于盲走基线

### Loop 2.3 · 精准落脚与感知内模型 `[重点研究]`
* [ ] `[概念]` 理解稀疏落脚奖励与双 Critic 结构
* [ ] `[动手]` 研究并复现 [BeamDojo](https://why618188.github.io/beamdojo/) 的平衡木/离散支撑点落脚实验
* [ ] `[读研]` 深读 [PIM](https://junfenglong.com/PIM/) 的 LiDAR 高程图与状态预测融合思路

---

## Phase 3：Whole-Body Control（全身协调与动态平衡）

> 参考文档：[05_P3_全身控制_WBC.md](./05_P3_全身控制_WBC.md)

### Loop 3.1 · Model-based QP-WBC（自主开发基线）`[自主开发]`
* [ ] `[概念]` 理解浮动基座动力学（质量矩阵/RNEA）、摩擦锥、CoM/ZMP、任务优先级与 QP 求解
* [ ] `[动手]` 用 [Pinocchio](https://github.com/stack-of-tasks/pinocchio) + [TSID](https://github.com/stack-of-tasks/tsid) 搭建 Q1 动力学与 QP 框架
* [ ] `[实验 1]` 完成**双脚支撑 QP 控制**（维持 CoM 与躯干姿态，无摩擦锥/限位违例）
* [ ] `[实验 2]` 完成**单脚支撑与动态平衡**（支撑腿力分配 + 摆动腿轨迹跟踪）
* [ ] `[实验 3]` 完成**全身多任务协调**（CoM + 躯干 + 双脚 + 上肢目标与优先级处理，达标实时频率）
* [ ] `[进阶]` 了解 [Crocoddyl](https://github.com/loco-3d/crocoddyl)（DDP/FDDP）与滚动时域 MPC

### Loop 3.2 · Learning-based Neural WBC `[重点复现]`
* [ ] `[概念]` 理解多条件（速度/上肢末端/参考动作）统一策略与 Teacher–Student 架构
* [ ] `[动手]` 复现 [HOVER](https://github.com/NVlabs/HOVER) 并适配 Q1，完成仿真与真机对照报告
* [ ] `[进阶]` 对比研究多模态控制 [M3imic](https://github.com/Renforce-Dynamics/MultiModalWBC) 与多步态统一策略 [HUGWBC](https://github.com/InternRobotics/HugWBC)

---

## Phase 4：Loco-Manipulation（后续拓展，P1–P3 稳固后启动）

> 参考文档：[06_P4_移动操作拓展_Loco_Manipulation.md](./06_P4_移动操作拓展_Loco_Manipulation.md)

* [ ] `[拓展]` 遥操作与数据闭环：[TWIST2](https://github.com/amazon-far/TWIST2)
* [ ] `[拓展]` 负载与物体交互残差控制：[ResMimic](https://github.com/amazon-far/ResMimic)
* [ ] `[拓展]` 多模态运动生成与全身 VLA：[OMG](https://github.com/Tsinghua-MARS-Lab/OMG) / [OpenHLM](https://github.com/OpenHLM-project/OpenHLM) / [OpenLambda](https://github.com/LambdaHumanoid/openlambda) / [UFO](https://github.com/Roboparty/UFO)
* [ ] `[验收]` 完成至少一个“移动 + 抓取/搬运”端到端真机任务

---

## 附录：按需补课知识总表 & 工程技能自检

> 不必按顺序提前学完，做到对应阶段时打勾确认即可：

### 1. 运动学与动力学（P0 / P1 遇到）
* [ ] 坐标系、旋转表示、四元数、$SE(3)$
* [ ] 正运动学 FK、逆运动学 IK、Jacobian 与奇异性
* [ ] 浮动基座刚体动力学（质量矩阵、科氏力、重力项）、CoM 与质心雅可比

### 2. 控制理论与动态平衡（P1 / P2 / P3 遇到）
* [ ] PD / PID 与阻抗控制
* [ ] 状态估计、IMU 与姿态估计
* [ ] 接触动力学、摩擦锥、落地冲击、CoM / ZMP / DCM 稳定性
* [ ] QP、任务优先级、逆动力学、MPC 与轨迹优化

### 3. 强化学习与策略训练（P1 / P2 遇到）
* [ ] MDP、PPO、Actor-Critic
* [ ] Observation / Action / Reward 设计与奖励消融
* [ ] Curriculum Learning、Domain Randomization
* [ ] Teacher–Student、DAgger、Distillation、Latent & World Model

### 4. 工程工具链自检（贯穿全程）
* [ ] **ROS2：** Topic / Service / QoS / DDS
* [ ] **实时系统：** 控制周期 / 延迟测量 / Watchdog
* [ ] **模型部署：** ONNX / TensorRT 导出与推理耗时 Profiling
* [ ] **仿真环境：** MuJoCo / MJLab / Isaac Lab
* [ ] **评测与调试：** 成功率/误差统计、日志录制、回放与失败归因
