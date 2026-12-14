# primebot_q1_suite

以**启元 Q1** 为主平台的人形机器人运动智能研发仓库，围绕 **动作模仿（Imitation）**、**复杂地形运动（Terrain）** 与 **全身控制（WBC）** 构建可复现、可迁移、可真机验证的工程体系。

> 配套学习路线与新手讲解文档请见：[./docs/q1_roadmap/README.md](./docs/q1_roadmap/README.md)  
> 完整环境搭建与依赖清单请见：[./env/README.md](./env/README.md)

---

## 目录架构

```text
primebot_q1_suite/
├── env/                  # 分层环境依赖与搭建指南（仿真 / RL / WBC / 部署）
├── q1_description/       # URDF / MJCF / Mesh / 关节映射表 (joint_map)
├── q1_sdk_adapter/       # ROS2 状态观测 / 控制指令 / 安全保护与 Watchdog
├── q1_sim/               # MuJoCo 模型与仿真对齐验证脚本
├── motion_data/          # GMR 重定向脚本 / 转换后动作数据集
├── imitation/
│   ├── opentrack/        # Specialist / Generalist / AnyAdapter 复现与 Q1 适配
│   ├── supermimic/       # 可微动力学世界模型与训练效率对比实验
│   └── beyondmimic/      # 高动态动作与接触切换专项
├── terrain/
│   ├── blind_locomotion/ # HT-2 风格盲行走实验
│   ├── rpl/              # 多地形专家与深度蒸馏实验
│   └── foothold/         # BeamDojo 风格稀疏落脚实验
├── wbc/
│   ├── learning_based/   # HOVER / SONIC 等学习型全身控制研究
│   ├── pinocchio/        # Q1 刚体运动学 / 动力学计算与核验
│   ├── tsid/             # 任务空间逆动力学与 QP-WBC（实验 1–3）
│   └── crocoddyl/        # DDP / FDDP 最优控制与 MPC 轨迹优化
├── deploy/               # 策略导出 (ONNX/TensorRT)、推理节点与 Q1 真机部署
├── evaluation/           # 统一评测指标、离线回放与失败样本归因
└── docs/                 # 架构设计、实验对比报告、安全测试记录与学习路线 (q1_roadmap/)
```

---

## 仓库管理原则

1. **本体资产与第三方论文解耦：** `q1_description/`、`q1_sdk_adapter/`、`q1_sim/`、`deploy/`、`evaluation/` 作为团队长期核心资产维护；第三方研究仓库尽量以 `git submodule` 或独立 fork 管理，避免把某个开源仓库直接改成大杂烩。
2. **许可证核查：** 商业使用前需逐项核对第三方仓库及预训练模型权重的开源许可证。
3. **实验可复现：** 每次实验需在 `evaluation/` 和 `docs/` 中留存配置、代码版本、随机种子、模型权重以及仿真/真机分开统计的评测日志。
