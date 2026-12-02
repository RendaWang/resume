# 项目作品集

围绕大模型应用、驾驶仿真与优化建模的项目展示。

本仓库用于整理项目介绍、技术方案与成果展示，方便从求职简历进一步了解各项工作。

[驾驶仿真平台](#沉浸式驾驶仿真平台) · [ODD 仿真测试](#自动驾驶-odd-仿真测试) · [NL2SQL](#大模型智能数据查询) · [文献综述生成](#自动化文献综述生成) · [数学建模](#数学建模与优化)

## 精选项目

| 项目 | 技术与工具 | 主要内容 |
| --- | --- | --- |
| [沉浸式驾驶仿真平台](projects/carla-vr-driving.md) | CARLA · UE4 · MOZA · VR | 驾驶设备接入、实时渲染与 VR 交互 |
| [自动驾驶 ODD 仿真测试](projects/odd-simulation.md) | RoadRunner · CARLA · Python | 2 张高保真地图、5 类冲突、2,268 次仿真与安全评估 |
| [大模型智能数据查询](projects/text2sql.md) | NL2SQL · DeepSeek · SQL | 交通子集 EX 69.97%，第一作者已发表论文 |
| 自动化文献综述生成 | LLM · 检索 · 重排序 | 文献检索、证据组织与证据约束生成 |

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

**结合文献检索、重排序与大模型生成，围绕检索证据组织综述内容。**

- **技术栈：** 大语言模型、检索、重排序。
- **项目内容：** 文献检索、证据组织、证据约束生成。
- **后续展示：** 最新系统架构、运行界面、生成样例，以及改进前后的对比。

> 展示材料整理中：后续以最新实现为准，补充个人开发模块与改进效果。

## 数学建模与优化

| 方向 | 主题 |
| --- | --- |
| 资源优化 | 大模型训练资源优化 |
| 故障诊断 | 高速列车轴承故障诊断 |
| 路径规划 | QUBO 物流路径规划 |

后续从已有竞赛论文中选取建模流程、算法图表和结果图，分别说明问题、方法与结论。

---

本页目前为项目概览。真实截图、技术细节和可公开代码将随材料整理逐步补充。
