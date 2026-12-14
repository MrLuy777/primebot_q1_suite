# 05 · P3：Whole-Body Control（全身控制与动态平衡）

> **阶段定位：** 第三核心方向。  
> **核心策略：** **两条路线并行发展，先各自建立可验证基线，最后再考虑融合（Hybrid WBC）**。

---

## 1. 一分钟看懂 P3（自动驾驶类比）

如果说 P1/P2 是让机器人“照着动作走”或“看路走”，**WBC（全身控制）** 解决的是**“全身 20~30 个关节怎么像一个整体一样协同工作”**：比如单脚站立时，另一条腿要踢出去，同时腰、手、质心要主动摆动来抵消反作用力，且脚底不能打滑。

目前业内有两条截然不同的路线（就像 AD 里的 **规则/优化控车** vs **端到端神经网络**）：
* **路线 A · Learning-based WBC（学习型）：** 类似 AD 的端到端大模型策略。把动作参考、速度指令、身体姿态等条件喂给神经网络，直接输出全身动作（`HOVER / SONIC / M3imic / HUGWBC`）。
* **路线 B · Model-based WBC（模型驱动）：** 类似 AD 里的 **横纵向 MPC + QP**。用精确的刚体物理方程算出质量矩阵、接触力和摩擦锥约束，每毫秒解一次二次规划（QP），算出最优关节力矩（`Pinocchio + TSID + Crocoddyl`）。

> ⚠️ **重要区分：** 不能把“神经网络输出关节目标”和“QP 显式求解接触力 / 关节力矩”当成同一种控制器！虽然系统层可以结合，但必须先各自打通基线。

---

## 2. 动手前必须懂的最小概念（极速版）

* **Pinocchio：** 机器人学最常用的高速 C++/Python 刚体动力学库。给定当前关节角和速度，它帮你秒算出：**质心位置 CoM、质心雅可比、质量矩阵 $M(q)$、科氏力与重力项**（不用自己手推拉格朗日方程）。
* **TSID（Task Space Inverse Dynamics）：** 基于 Pinocchio 的 QP-WBC 框架。你可以同时下发多个任务（如“保持骨盆水平 + 左脚踩死地面 + 右脚走圆弧 + 质心别倒”），设置**任务优先级（先保平衡，再追上肢动作）**，它自动在摩擦锥和关节力矩约束下算出每个关节该出多大力。
  * 👉 [深入专题：Pinocchio 动力学与 TSID QP-WBC 推导](./deep_dive/qp_wbc_and_tsid.md)（待补充）
* **Crocoddyl & MPC：** TSID 只管“当前这一拍”的最优力矩；**MPC / Crocoddyl（DDP/FDDP）** 则像 AD 里的滚动时域规划，会**往前看未来 0.5–1 秒**的接触序列与质心轨迹，提前为迈步/起跳做准备。
  * 👉 [深入专题：MPC 与 Crocoddyl 轨迹优化](./deep_dive/mpc_and_crocoddyl.md)（待补充）
* **多模态条件控制（Neural WBC）：** 既能听“速度指令（vx, vy, yaw）”，又能听“上半身遥操作目标位置”，还能接“全身参考动作”，用一个统一策略切换执行。

---

## 3. 路线 A：Learning-based WBC 重点项目

| 项目 | 定位 | 核心研究内容 | 官方入口 |
| :--- | :--- | :--- | :--- |
| **HOVER** | `重点复现` | 通用 Neural WBC、Teacher–Student、动作条件与 Sim2Real 部署 | [GitHub](https://github.com/NVlabs/HOVER) · [主页](https://hover-versatile-humanoid.github.io/) |
| **SONIC** | `标杆对照` | 大规模通用运动控制器与 Latent Motion 表示（见 P1.6） | [GitHub](https://github.com/NVlabs/GR00T-WholeBodyControl) |
| **M3imic** | `进阶研究` | 人体姿态、空间关键点和关节参考等异构多模态条件如何进统一策略 | [GitHub](https://github.com/Renforce-Dynamics/MultiModalWBC) |
| **HUGWBC** | `对比研究` | 多步态（走/跑/跳）与全身技能统一策略及真机验证 | [GitHub](https://github.com/InternRobotics/HugWBC) · [主页](https://hugwbc.github.io/) |
| **AGILE** | `工程参考` | 训练、评估与真机部署工程组织 | [GitHub](https://github.com/nvidia-isaac/WBC-AGILE) |

* **深挖预留：** [HOVER / M3imic / HUGWBC 架构精读](./deep_dive/paper_hover_m3imic_hugwbc.md)（待补充）

---

## 4. 路线 B：Model-based WBC（Q1 自主开发的三个递进实验）

推荐基于 [Pinocchio](https://github.com/stack-of-tasks/pinocchio) + [TSID](https://github.com/stack-of-tasks/tsid)（进阶加 [Crocoddyl](https://github.com/loco-3d/crocoddyl)），在 Q1 上由简到难完成三个递进实验：

1. **实验 1 · 双脚支撑 QP 控制：**
   * **目标：** 双脚踩实地面，保持躯干姿态和 CoM 位置（可做小幅蹲起/左右晃质心），同时满足关节限位与摩擦锥约束。
   * **核心点：** 任务优先级、接触力分配、逆动力学闭环。
2. **实验 2 · 单脚支撑与动态平衡：**
   * **目标：** 一条腿支撑地面，另一条腿抬起按轨迹摆动；动态调整 CoM 到支撑脚上方并分配接触力。
   * **核心点：** 浮动基座动力学、足端轨迹跟踪、单脚稳定性。
3. **实验 3 · 全身多任务协调：**
   * **目标：** 同时协调 CoM、躯干姿态、双脚接触/摆动与上肢末端目标（如手去够空间某点），处理任务冲突时的优先级降级。
   * **核心点：** 多任务 QP、硬/软约束处理、实测控制频率（保证实时性）。

---

## 5. P3 验收门槛

* **核心评测维度：** 全身协调与物理约束。
* **建议记录指标：** CoM 误差、躯干姿态误差、接触力 / 摩擦约束违例次数、QP 求解时间、外力扰动恢复能力。
* **通过标准：** 完成双脚支撑、单脚支撑和多任务协调实验；**仿真与真机结果必须分开报告**。
