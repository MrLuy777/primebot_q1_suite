# terrain/blind_locomotion（P2.2 · HT-2 风格盲行走）

* **参考项目：** [HT-2](https://humanoid-challenging-terrain.github.io/)
* **适用条件：** Q1 暂无可用深度相机 / LiDAR 时优先启动。
* **工作内容：** 基于 IMU、关节状态与历史动作观测（时序建模 / Transformer），从平地过渡到斜坡、台阶与随机高度地形。
