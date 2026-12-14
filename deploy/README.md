# deploy（策略推理与 Q1 真机部署）

负责把训练好的策略（P1 / P2 / P3）与控制器导出并部署到启元 Q1 真机闭环中运行。

## 核心职责

* **模型导出与加速：** PyTorch → ONNX / TensorRT（核对算子兼容性与单步推理耗时）
* **观测与动作对齐：** 严格匹配 `q1_description/config/` 关节映射表，校验观测归一化、历史帧缓存与 Action Scale
* **控制闭环对接：** 调用 `q1_sdk_adapter/` 订阅状态、下发指令，并集成急停 / Watchdog / 安全退场逻辑
* **部署环境：** 参考 [../env/requirements-deploy.txt](../env/requirements-deploy.txt)
