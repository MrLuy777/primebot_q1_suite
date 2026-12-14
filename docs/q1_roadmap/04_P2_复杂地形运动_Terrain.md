# 04 · P2：Terrain-Adaptive Locomotion（复杂地形运动）

> **阶段定位：** 第二核心方向。  
> **核心演进：** 从本体感觉驱动的 **Blind Locomotion（盲走）**，逐步走向 **深度 / LiDAR 感知（Perceptive）** 和 **精准落脚（Sparse Foothold）**。  
> **主项目推荐：** `RPL`（有感知条件时）与 `HT-2`（盲走/无感知条件时优先）。

---

## 1. 一分钟看懂 P2（自动驾驶类比）

* **Blind Locomotion（盲走）** $\leftrightarrow$ 闭着眼只靠 **IMU + 轮速计** 走崎岖土路：踩空或踢到台阶瞬间，通过历史几帧关节角度变化和姿态倾角变化“手感”快速反应调整（Transformer 时序记忆隐式估计地形）。
* **Perceptive Locomotion（感知行走）** $\leftrightarrow$ 用 **深度相机 / LiDAR** 扫描前方路况，构建局部高程图（**Elevation Map** ≈ AD 里的局部 BEV 栅格高程图），提前规划步态和精准落脚点（梅花桩/独木桥）。

---

## 2. 先按 Q1 传感器条件选路（关键分叉）

| 路线 | 适用条件 | 主力方法 | 先期验收目标 |
| :--- | :--- | :--- | :--- |
| **路线 A · Blind Locomotion** | Q1 暂无可用深度相机 / LiDAR | `HT-2` 思路（IMU + 关节状态 + 历史观测/动作） | 斜坡、台阶、随机高度地形、扰动下稳定行走 |
| **路线 B · Perceptive Locomotion** | Q1 有可调用的深度相机 / LiDAR | `RPL` 主线（地形专家 + 深度特征 + Teacher–Student 蒸馏） | 感知输入有效、未知地形泛化、传感器延迟下仍稳定 |

> **建议推进顺序：** 先建平地 Locomotion 基线 → HT-2 风格盲行走（传感器不足时优先）→ RPL 多地形专家与蒸馏 → BeamDojo 精准落脚 → PIM 感知内模型。

---

## 3. 动手前必须懂的最小概念（极速版）

* **特权高度图 vs 真实深度观测：** 仿真里 Teacher 可以直接拿脚下精确的 $H \times W$ 高度网格（无遮挡、无噪声、零延迟）；真机上 Student 只能拿到带噪点、视野遮挡且有延迟的深度图或历史本体状态。
* **Elevation Mapping（以机器人为中心的高程图）：** 把雷达/深度点云随自身运动投影到身体下方局部网格里，需要处理感知延迟与里程计漂移带来的地图误差。
  * 👉 [深入专题：Elevation Map、落脚点约束与双 Critic](./deep_dive/elevation_map_and_foothold.md)（待补充）
* **历史观测与时序建模：** 当单帧传感器看不清脚下（盲区或无视觉）时，把过去 10–30 帧的 `状态 + 动作` 喂给 Transformer 或 TCN，网络就能推断出地面坡度和摩擦情况。

---

## 4. 核心项目拆解

### P2.1 · RPL — Perceptive Locomotion `[核心复现 · 主项目]`
* **官方资源：** [amazon-far/RPL](https://github.com/amazon-far/RPL) · [论文 (arXiv:2602.03002)](https://arxiv.org/abs/2602.03002)
* **深挖预留：** [HT-2 与 RPL 论文精读](./deep_dive/paper_rpl_ht2.md)（待补充）
* **核心思路：** 先训练不同地形的专家（Per-Terrain Experts），再把专家能力蒸馏到使用多视角深度观测的 Student 策略。
* **实战步骤：**
  1. 构建楼梯、斜坡、稀疏落脚点等地形仿真任务；
  2. 训练分地形专家策略，保证覆盖率；
  3. 对比“特权高度图”与“真实深度相机观测”的能力差异；
  4. 复现多深度视角 Student 蒸馏，测试随机遮挡下的泛化；
  5. 完成 MuJoCo Sim2Sim 验证，再对接 Q1 传感器与控制接口。

### P2.2 · HT-2 `[重点复现 · 盲行走]`
* **官方资源：** [项目主页 / 论文](https://humanoid-challenging-terrain.github.io/)
* **核心思路：** 不依赖外部地形视觉，利用历史本体感觉和 Transformer 时序建模适应复杂地形。
* **实战价值：** 即使暂时没有深度相机，也能立即在 Q1 上开展复杂地形研究。从平地预训练过渡到复杂地形微调，评估陌生坡面、楼梯与户外地形泛化。

### P2.3 · BeamDojo `[重点研究 · 精准落脚]`
* **官方资源：** [项目主页](https://why618188.github.io/beamdojo/) · [论文 (arXiv:2502.10363)](https://arxiv.org/abs/2502.10363)
* **深挖预留：** [BeamDojo 与 PIM 精读](./deep_dive/paper_beamdojo_pim.md)（待补充）
* **核心思路：** 从“粗糙地面能走”升级为“在狭窄、离散支撑区域（平衡木、踏脚石）精准落脚”。
* **研究点：** 稀疏落脚点建模、足端落点奖励、双 Critic 结构、两阶段训练与扰动恢复；重点评估落点误差、滑移和失败类型。

### P2.4 · PIM `[论文深读 · 感知内模型]`
* **官方资源：** [项目主页](https://junfenglong.com/PIM/)（代码开放状态以主页为准，若无训练代码则以方法复现为主）
* **核心思路：** 利用 LiDAR 高程图与内部状态预测（Perception Internal Model），把环境感知融入运动控制，重点分析感知延迟、地图误差与运动稳定性。

### P2.5 · NVIDIA AGILE `[工程对照]`
* **官方代码：** [nvidia-isaac/WBC-AGILE](https://github.com/nvidia-isaac/WBC-AGILE)
* **关注点：** 训练管线、Teacher / Student 观测差异、地形高度扫描与本体输入设计、评估与 Sim2Real 真机部署工程组织。

---

## 5. P2 验收门槛

* **核心评测维度：** 通过率与环境适应。
* **建议记录指标：** 地形通过率、滑移率、足端落点误差、跌倒率、扰动恢复时间、感知延迟。
* **通过标准：** 覆盖平地、坡面、台阶和至少一类非规则地形，并与盲走/基础基线对比。
