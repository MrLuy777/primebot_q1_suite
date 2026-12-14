# terrain/rpl（P2.1 · 感知地形专家与蒸馏）

* **官方仓库：** [amazon-far/RPL](https://github.com/amazon-far/RPL) · [论文 (arXiv:2602.03002)](https://arxiv.org/abs/2602.03002)
* **工程对照：** [nvidia-isaac/WBC-AGILE](https://github.com/nvidia-isaac/WBC-AGILE)
* **适用条件：** Q1 具备可用的深度相机 / LiDAR 输入。
* **工作内容：** 构建楼梯、斜坡、稀疏落脚地形 → 训练 Per-Terrain Experts → 多视角深度观测 Student 蒸馏 → MuJoCo Sim2Sim 与 Q1 适配。
