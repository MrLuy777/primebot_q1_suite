# Q1 研发环境需求总指南

具身人形运控跨越 **仿真训练（GPU 并行）**、**经典动力学求解（C++/Python 优化库）** 与 **真机实时通信（ROS2 / DDS）**，**强烈建议不要把所有工具塞进同一个 Python 环境**（极易因 PyTorch / CUDA / Pinocchio / ROS2 系统 Python 版本冲突导致崩溃）。

推荐按以下 **4 个隔离层级** 配置环境：

---

## 0. 基础系统与硬件前提

| 项 | 推荐配置 | 说明 |
| :--- | :--- | :--- |
| **操作系统** | Ubuntu 22.04 LTS（原生安装） | 对 ROS2 Humble、Isaac Lab、MuJoCo、Pinocchio 兼容性最好 |
| **GPU（训练端）** | NVIDIA RTX 4090 / A6000 等（建议 $\ge 24\text{GB}$ 显存） | 用于 Isaac Lab / MJLab 并行强化学习训练与深度蒸馏 |
| **驱动与 CUDA** | 与目标 PyTorch / Isaac Lab 官方矩阵对齐的 NVIDIA Driver & CUDA | 以所选 Isaac Lab / PyTorch 官方版本要求为准 |
| **包管理工具** | `mamba` / `conda` + `pip` | 隔离不同论文仓库的 Python 与 CUDA 依赖 |
| **真机端通信** | ROS2（推荐 Humble，对应 Ubuntu 22.04） | 用于 `q1_sdk_adapter/` 与实机状态/控制收发 |

---

## 1. 分层环境清单

### 环境 A：基础仿真、GMR 验证与评测（轻量通用）
* **用途：** P0 `q1_sim/` 模型核验、MuJoCo 回放与 Sim2Sim 基础测试、`motion_data/` 轨迹检查、`evaluation/` 指标统计。
* **依赖文件：** [requirements-base-sim.txt](./requirements-base-sim.txt)
* **安装示例：**
  ```bash
  conda create -n q1_sim python=3.10 -y
  conda activate q1_sim
  pip install -r env/requirements-base-sim.txt
  ```

### 环境 B：Model-based WBC 环境（Pinocchio + TSID + Crocoddyl）
* **用途：** P3 `wbc/pinocchio/`、`wbc/tsid/`、`wbc/crocoddyl/` 逆动力学、QP-WBC 与轨迹优化开发。
* **依赖文件：** [environment-wbc.yml](./environment-wbc.yml)
* **为什么用 Conda-Forge：** `tsid`、`crocoddyl` 和 `pinocchio` 涉及大量 C++ 绑定与 Eigen/Boost 依赖，通过 `conda-forge` 预编译二进制安装最稳，尽量避免和带 PyTorch 的环境混装。
* **安装示例：**
  ```bash
  conda env create -f env/environment-wbc.yml
  conda activate q1_wbc
  ```

### 环境 C：GPU 并行 RL 训练环境（按具体开源项目隔离）
P1/P2/P3 的强化学习项目通常强绑定特定版本的 **Isaac Lab / Isaac Sim / Isaac Gym / MJLab** 以及 **PyTorch + CUDA**：
* **重要原则：** 每个主力外部仓库建议建独立环境（如 `q1_opentrack`、`q1_supermimic`、`q1_rpl`、`q1_hover`、`q1_gmr`），安装前**务必先核对对应官方仓库当前的 `README` / `environment.yml` / `pyproject.toml`**。
* **主力仿真后端：**
  * **Isaac Lab：** 用于大规模并行策略训练（OpenTrack / RPL / HOVER 等主流基线）
  * **MuJoCo / MJLab：** 用于 Sim2Sim 交叉验证及 BeyondMimic 新版生态
* **常用通用支撑包（供参考，以各项目官方清单为准）：**
  * `torch`（CUDA 版本匹配驱动）、`rsl-rl` / RL 训练框架、`tensorboard` / `wandb`、`hydra-core`、`einops`、`mujoco`

### 环境 D：真机部署与硬件适配环境（ROS2 + 低延迟推理）
* **用途：** P0 `q1_sdk_adapter/` 与 `deploy/` 策略真机推理。
* **依赖文件：** [requirements-deploy.txt](./requirements-deploy.txt)
* **核心组件：**
  * **ROS2（推荐 Humble）+ 启元 Q1 官方 SDK / 消息包：** 尽量使用系统 Python（Ubuntu 22.04 为 Python 3.10）运行 ROS2 节点，避免 Conda 的 `libstdc++` 与系统 DDS/ROS2 冲突。
  * **推理引擎：** `onnxruntime` / `onnxruntime-gpu` 或 **TensorRT**（确保 50–100Hz+ 推理周期稳定低抖动）。
  * **系统调优（真机阶段按需）：** 实时优先级（`SCHED_FIFO` / `rt` 权限）、DDS QoS（`Best Effort` + `Keep Last 1`）、CPU 绑核与看门狗超时配置。

---

## 2. 建议起步安装顺序（先轻后重）

1. **先装环境 A（`q1_sim`）** —— 只需要几分钟，立刻可以做 P0 的 URDF/MJCF 核验与 MuJoCo 站立验证；
2. **确认 Q1 真机 SDK 文档后配环境 D（ROS2 + `q1_sdk_adapter`）** —— 打通真机读写与安全链路；
3. **启动 P1 时再按 GMR 和 OpenTrack 官方 README 配环境 C**；
4. **进入 P3 传统控制阶段时再配环境 B（`q1_wbc`）**。
