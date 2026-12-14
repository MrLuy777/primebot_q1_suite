# 03 · P1：Motion Imitation（从人体动作到通用运动策略）

> **阶段定位：** 第一个正式研究项目（**最高优先级启动**）。  
> **推荐主线：** `GMR`（数据重定向）→ `OpenTrack`（专家策略与通用策略）→ `SuperMimic`（训练效率研究）。  
> `BeyondMimic` 做高动态专项；`HoloMotion / SONIC` 用作产业标杆和架构对照，不要求一开始从零训练其大模型。

---

## 1. 一分钟看懂 P1（自动驾驶类比）

在自动驾驶里，新手学开车往往先模仿“人类老司机录下的轨迹”。人形机器人也是同理：**先照着人类的动作（走路、蹲起、转身）学会控制身体平衡**。
* **为什么不能直接把人体动作播出来？** 因为人的身高、比例、自由度和 Q1 不一样（直接播肯定踩空摔倒）。所以要先用 **GMR** 做“轨迹翻译（重定向）”，再用强化学习 **OpenTrack** 在物理仿真里训出能抗干扰、真能站稳跟着走的策略。

> ⚠️ **关键边界：** 开源项目里常见的 **G1**（宇树）的关节空间、动作权重和执行器参数**不能直接套用到 Q1**。复用的是方法、训练流程和工程架构；Q1 必须重新适配模型、观测动作空间、执行器与真机策略。

---

## 2. 动手前必须懂的最小概念（极速版）

* **Motion Retargeting（动作重定向）：** 把人体动作（如 MoCap 或视频提取的骨骼姿态）映射到 Q1 的关节空间，同时处理身体比例缩放、关节限位、足底贴地防穿模和轨迹平滑。
  * 👉 [深入专题：正逆运动学 FK/IK 与 GMR 重定向原理](./deep_dive/fk_ik_retargeting.md)（待补充）
* **Specialist vs Generalist（单动作专家 vs 多动作通用策略）：**
  * `Specialist`：只针对某一个动作（如“一直向前走”）训出来的 PPO 策略，好训但泛化差。
  * `Generalist`：把很多专家策略通过 **DAgger / Policy Distillation（策略蒸馏）** 合并成一个统一模型，能听指令实时切换动作。
  * 👉 [深入专题：PPO 与 Motion Tracking 奖励函数设计](./deep_dive/rl_ppo_and_reward.md)（待补充）
  * 👉 [深入专题：Teacher–Student 与 DAgger 蒸馏实战](./deep_dive/teacher_student_dagger.md)（待补充）
* **AnyAdapter（动力学适应）：** 当真机质量、摩擦或电机响应和仿真不一致时，用在线历史观测自适应调整策略表现（类似 AD 里的在线系统辨识/自适应控制）。
* **可微动力学 World Model（SuperMimic）：** 这里的世界模型是指**“预测下一帧机器人物理状态的动力学模型”**（不是生成视频的模型）。因为物理可微，梯度可以直接传回策略网络，从而大幅减少仿真采样次数。

---

## 3. 核心项目拆解（按实战顺序）

### P1.1 · GMR — General Motion Retargeting `[必做 · 数据入口]`
* **官方代码：** [YanjieZe/GMR](https://github.com/YanjieZe/GMR)
* **解决什么：** 把人体动作映射为 Q1 可执行的参考关节运动。
* **Q1 落地动作：**
  1. 适配 Q1 的 URDF / MJCF 与关节名称；
  2. 完成骨架、关节轴、身体比例映射；
  3. 处理关节限位、速度约束、足端接触（避免悬空或穿地）和动作平滑；
  4. 建立统一的 **Q1 Motion Dataset** 格式。
* **建议首批动作：** 站立 → 行走 → 蹲起 → 转身，逐步扩展到跑跳。

### P1.2 · OpenTrack / Any2Track `[核心复现 · 主训练项目]`
* **官方资源：** [GitHub](https://github.com/GalaxyGeneralRobotics/OpenTrack) · [论文 (arXiv:2509.13833)](https://arxiv.org/abs/2509.13833)
* **深挖预留：** [OpenTrack 源码与 AnyAdapter 精读](./deep_dive/paper_opentrack.md)（待补充）
* **解决什么：** 从单动作 Specialist 走向多动作 Generalist，并适应动力学差异。
* **Q1 落地动作：**
  1. 跑通官方原始基线（不要一上来魔改代码）；
  2. 复现 Q1 单个动作的 Specialist Policy；
  3. 扩展多个动作专家与统一数据采样；
  4. 研究 DAgger / Policy Distillation 合并为通用策略；
  5. 研究 AnyAdapter 对质量/摩擦/执行器变化的适应；
  6. 导出推理模型（如 ONNX），改造对接 P0 的 Q1 部署接口。
* **重点关注问题：** 动作切换平滑度、策略泛化、蒸馏误差、真机动力学偏差。

### P1.3 · SuperMimic `[重点复现 / 对比 · 高效训练]`
* **官方代码：** [HybridRobotics/supermimic](https://github.com/HybridRobotics/supermimic)
* **深挖预留：** [SuperMimic 可微世界模型精读](./deep_dive/paper_supermimic.md)（待补充）
* **解决什么：** 利用可微动力学世界模型辅助运动策略训练，研究训练采样效率。
* **Q1 落地动作：**
  1. 先建立标准 PPO Motion Tracking 基线；
  2. 复现可微动力学模型与策略优化流程；
  3. 对比实验：训练时间、采样效率、跟踪误差；
  4. 分析“世界模型预测误差”对策略优化的影响。

### P1.4 · BeyondMimic `[重点专项 · 高动态动作]`
* **官方资源：** [原仓库 (whole_body_tracking)](https://github.com/HybridRobotics/whole_body_tracking) · [MJLab](https://github.com/mujocolab/mjlab)
* **深挖预留：** [BeyondMimic 与高动态接触切换精读](./deep_dive/paper_beyondmimic.md)（待补充）
* **定位：** 作为 OpenTrack 主线的高动态补充，**不必重复构建一整套通用系统**。
* **研究重点：** 跳跃、翻滚、侧手翻、腾空落地等复杂动作中的**接触状态快速切换**、大范围姿态变化与落地冲击，逐步增加跌倒恢复与复杂动作组合。

### P1.5 & P1.6 · 产业标杆对照（重点读懂，暂不从零训练大模型）
* **HoloMotion：** [HorizonRobotics/HoloMotion](https://github.com/HorizonRobotics/HoloMotion) —— 关注大规模动作数据如何组织、模型结构、与 SuperMimic 训练路线的衔接。
* **SONIC / GR00T-WBC：** [NVlabs/GR00T-WholeBodyControl](https://github.com/NVlabs/GR00T-WholeBodyControl) —— 关注如何把大规模运动跟踪做成通用基础控制器（`Motion Token / Latent`），明确上层任务意图与底层身体控制的分工、部署频率与硬件接口。
* **深挖预留：** [HoloMotion & SONIC 架构精读](./deep_dive/paper_sonic_holomotion.md)（待补充）

---

## 4. P1 实战推进顺序与验收门槛

| 步骤 | 里程碑 | 关键验证内容 |
| :--- | :--- | :--- |
| **1** | **动作数据可用** | GMR 输出 Q1 关节轨迹；检查关节映射、限位、速度、足端接触和轨迹连续性 |
| **2** | **单动作可跟踪** | 在 MuJoCo 中完成至少 1 个稳定动作的 Tracking；记录位置/速度误差、摔倒率和接触异常 |
| **3** | **多动作可切换** | 训练多个 Specialist 并蒸馏/融合为 Generalist；测试训练动作、未见动作片段与切换边界 |
| **4** | **动力学适应有效** | 改变质量、摩擦、执行器响应、延迟，评估策略适应性（区分分布内 vs 分布外） |
| **5** | **Q1 真机闭环** | 从低风险动作（站立/小步走）开始，完成状态估计、策略推理、安全保护与真机重复实验 |

* **阶段评测核心指标：** 关节位置 RMSE、速度误差、动作成功率、摔倒率、切换成功率、推理延迟。
* **通过标准：** 多动作稳定跟踪；同时给出训练内、训练外和真机重复实验结果。
