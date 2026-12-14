# motion_data（P1 · 动作重定向与 Q1 动作数据集）

存放人体原始动作数据、GMR 重定向脚本及标准化后的 Q1 Motion Dataset。

## 建议组织

* `raw/`：原始人体动作参考（不直接入库大文件，建议独立存储或软链接）
* `gmr/`：适配 Q1 的 [GMR (General Motion Retargeting)](https://github.com/YanjieZe/GMR) 配置、骨架映射与转换脚本
* `datasets/`：经过限位、速度、足端接触与平滑检查后的 Q1 标准动作数据集

## 首批建议动作
站立 → 行走 → 蹲起 → 转身 → 跑跳。
