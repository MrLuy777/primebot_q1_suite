# docs（架构、实验报告与安全文档）

存放研发过程中的工程沉淀文档（**每个项目必须交付复现文档、架构图、评测报告与失败分析**）。

## 建议子目录

* `q1_roadmap/`：基于启元 Q1 的运控学习规划拆解、快速入门讲解稿与学练 Checklist（入口：[q1_roadmap/README.md](./q1_roadmap/README.md)）
* `architecture/`：系统架构图、控制流与接口定义说明
* `experiments/`：每次实验的配置文件快照、代码版本/Commit、随机种子、Baseline vs 消融对比结果
* `safety_reports/`：真机测试安全检查单（吊架、急停、Watchdog、限位测试记录）与故障复盘
