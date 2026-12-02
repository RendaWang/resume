# 项目作品集

围绕大模型应用、驾驶仿真与优化建模的项目展示。

本作品集展示大模型应用、驾驶仿真与优化建模项目的方法、技术实现和实验成果。

[驾驶仿真平台](#沉浸式驾驶仿真平台) · [ODD 仿真测试](#自动驾驶-odd-仿真测试) · [NL2SQL](#大模型智能数据查询) · [文献综述生成](#自动化文献综述生成) · [算法与建模能力](#算法与建模能力)

## 精选项目

| 项目 | 技术与工具 | 主要内容 |
| --- | --- | --- |
| [沉浸式驾驶仿真平台](projects/carla-vr-driving.md) | CARLA · UE4 · MOZA · VR | 驾驶设备接入、实时渲染与 VR 交互 |
| [自动驾驶 ODD 仿真测试](projects/odd-simulation.md) | RoadRunner · CARLA · Python | 2 张高保真地图、5 类冲突、2,268 次仿真与安全评估 |
| [大模型智能数据查询](projects/text2sql.md) | NL2SQL · DeepSeek · SQL | 交通子集 EX 69.97%，第一作者已发表论文 |
| [自动化文献综述生成](projects/literature-review.md) | LLM · BM25 / BGE · FAISS | 检索召回 26.50% → 36.78%，筛选准确率 70.4% → 81.6% |
| [算法与建模能力](projects/modeling-and-algorithms.md) | 信号处理 · 机器学习 · 组合优化 | 四项实践：特征工程、迁移学习、资源优化与 QUBO 混合求解 |

## 沉浸式驾驶仿真平台

**从车辆建模到实体驾驶设备与 VR 接入，完成沉浸式驾驶仿真平台的相关开发。**

[![CARLA 车内驾驶画面](assets/carla/driving-view.png)](projects/carla-vr-driving.md)

- **技术栈：** CARLA、Unreal Engine 4、Blender、Python、MOZA、Meta Quest 3。
- **个人完成：** 车辆建模与骨骼绑定、车辆蓝图与摄像头配置、方向盘运动与按键映射、VR 接入及 XR 配置。
- **交互功能：** 驾驶视角切换、前进／倒车切换、CARLA Autopilot 启停控制。

**[查看项目详情与实机照片 →](projects/carla-vr-driving.md)** · **[运行演示（约 23 秒）](assets/carla/driving-demo-web.mp4)**

## 自动驾驶 ODD 仿真测试

**重建两个真实封闭测试场，通过五类交通冲突与参数化批量测试，分析 CARLA Autopilot 的动态 ODD 边界。**

**场地 A：真实航拍 → CARLA 重建**

[![场地 A：左侧为真实航拍，右侧为 CARLA 重建结果](assets/odd/map-a-comparison.png)](projects/odd-simulation.md)

**场地 B：真实航拍 → CARLA 重建**

![场地 B：等大并排展示真实航拍与 CARLA 重建结果](assets/odd/map-b-comparison.png)

- **技术栈：** RoadRunner、CARLA、Python。
- **个人参与：** 地图重建、五类冲突场景开发、Python 批量仿真、风险指标计算与结果分析。
- **实验规模：** 论文报告执行 2,268 次仿真，2,171 次进入分析，2,042 次具有有效 TTC。
- **研究结果：** 无保护左转碰撞率为 55.3%，最小 TTC 中位数为 0.59 秒；结果适用于论文测试条件，属于团队研究成果。

**[查看地图、场景视频与实验结果 →](projects/odd-simulation.md)** · **[实验来源与口径](projects/odd-sources.md)**

## 大模型智能数据查询

**基于上下文增强，将自然语言问题转化为 SQL；在 RSL-SQL 基础上开展交通领域适配、实验分析与提示校准。**

[![交通 Text2SQL 方法架构](assets/text2sql/framework.jpg)](projects/text2sql.md)

- **技术栈：** Python、SQL / SQLite、DeepSeek-Chat、Sentence-BERT。
- **实验结果：** 343 道交通领域问题，EX 69.97%，较同模型 DIN-SQL 提升 5.54 个百分点；完整 BIRD 开发集 EX 65.51%。
- **评估边界：** 人工复核后语义正确率 68.51%；区分执行一致与语义正确，明确上游方法来源。
- **科研成果：** 第一作者发表于 Transportation Safety and Environment（2026）。

**[查看方法、实验结果与个人工作 →](projects/text2sql.md)** · **[论文原文](https://doi.org/10.1093/tse/tdag025)**

## 自动化文献综述生成

**从智能座舱领域研究框架，发展为覆盖检索、筛选、证据管理与综述生成的三阶段系统。新版各模块独立完成。**

- **技术栈：** Python、DeepSeek、BM25、BGE / FAISS、Semantic Scholar。
- **关键实现：** 引用图缺失回退、Protocol 三分类筛选、证据 ID 与摘句校验、输入哈希检查、缓存与断点恢复。
- **检索与筛选：** 1,358 查询的 Macro R@200 从 26.50% 到 36.78%；250 对人工 Gold 的筛选准确率从 70.4% 到 81.6%，分别为独立模块实验。
- **生成评估：** 两题短稿盲评中，证据控制组的宏平均发现覆盖为 76.19%；完整长稿质量收益仍需进一步验证。

**[查看版本演进、工程实现与实验结果 →](projects/literature-review.md)**


## 算法与建模能力

结合两届华为杯、MathorCup 与本科科研，展示数据处理、机器学习和优化求解的综合能力。

| 技能方向 | 代表实践 |
| --- | --- |
| 信号处理与迁移学习 | 轴承振动信号重采样、FFT / 小波包特征、特征筛选与 MMD 域对齐 |
| 数据评价与资源优化 | 质量指标校准、LightGBM 损失预测、Scaling Law、预算约束优化 |
| 约束建模与混合求解 | QUBO 编码、惩罚项、局部窗口重排与多车分层优化 |
| 图像处理与聚类 | 去噪、图像表征、MDS / K-Means、聚类约束与 GAN 实验 |

**[查看四项实践中的关键实现与结果 →](projects/modeling-and-algorithms.md)**

---

项目详情见各项目页面。
