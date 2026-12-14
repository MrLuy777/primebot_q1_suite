# imitation/opentrack（P1.2 · 主训练项目）

* **官方仓库：** [GalaxyGeneralRobotics/OpenTrack](https://github.com/GalaxyGeneralRobotics/OpenTrack)
* **论文：** [arXiv:2509.13833](https://arxiv.org/abs/2509.13833)
* **工作内容：** 单动作 Specialist → 多动作 DAgger / Distillation → AnyAdapter 动力学适应 → 导出推理模型。
* **环境建议：** 独立创建 GPU 训练环境（按 OpenTrack 官方 README 安装），第三方源码建议以 `submodule` 或独立目录挂载，Q1 配置单独管理。
