# 项目作品集

**大模型应用 / 驾驶仿真 / 算法与建模**

从车辆与设备联调，到检索生成、自动化评测和约束优化，展示个人开发工作与实验成果。

[驾驶仿真](#沉浸式驾驶仿真平台) · [ODD 测试](#自动驾驶-odd-仿真测试) · [Text2SQL](#大模型智能数据查询) · [综述生成](#自动化文献综述生成) · [算法建模](#算法与建模能力)

## 沉浸式驾驶仿真平台

`CARLA` `UE4` `Blender` `Python` `MOZA` `Meta Quest 3`

[![车内驾驶与道路环境](assets/carla/driving-view.png)](assets/carla/driving-demo-web.mp4)

独立完成车辆建模与骨骼绑定、驾驶摄像头、方向盘按键映射和 VR 接入，实现驾驶视角、前进／倒车及 Autopilot 切换。

[项目详情 →](projects/carla-vr-driving.md) · [运行演示 · 23 秒](assets/carla/driving-demo-web.mp4)

## 自动驾驶 ODD 仿真测试

`RoadRunner` `CARLA` `Python` `Traffic Manager`

<picture>
  <source media="(max-width: 600px)" srcset="assets/presentation/odd-maps-mobile.png">
  <img src="assets/presentation/odd-maps.png" alt="两个测试场的真实航拍与 CARLA 重建对照" width="1040">
</picture>

参与真实测试场重建、五类冲突场景与 Python 批量仿真。通过碰撞、停滞、TTC 与制动响应，分析控制器在不同条件下的安全表现。

[项目详情 →](projects/odd-simulation.md) · [建模过程 · 17.7 秒](assets/odd/map-modeling.mp4) · [五类场景演示](projects/odd-simulation.md#场景演示)

## 大模型智能数据查询

`DeepSeek` `SQL / SQLite` `Sentence-BERT` `Prompt Engineering`

[![自然语言到 SQL 的上下文增强框架](assets/text2sql/framework.jpg)](assets/text2sql/framework.jpg)

围绕复杂数据库的结构理解与 SQL 可靠生成，结合双向模式链接、上下文增强、候选选择和执行反馈完成多阶段查询。BIRD 交通子集的执行准确率为 **69.97%**，较同模型 DIN-SQL 提升 **5.54 个百分点**；成果以第一作者发表于 Transportation Safety and Environment。

[项目详情 →](projects/text2sql.md) · [已发表论文](https://doi.org/10.1093/tse/tdag025)

## 自动化文献综述生成

`BM25` `BGE / FAISS` `DeepSeek` `Semantic Scholar`

[![任务分解、检索筛选、证据组织与综述生成](assets/literature-review/legacy-workflow.png)](assets/literature-review/legacy-workflow.png)

独立实现三阶段研究系统，覆盖引用图回退、Protocol 筛选、证据追踪、缓存恢复与评测。检索 Macro R@200 从 **26.50% 到 36.78%**，筛选准确率从 **70.4% 到 81.6%**，分别对应独立模块实验。

[项目详情 →](projects/literature-review.md)

## 算法与建模能力

| 技能 | 实践 | 竞赛 / 经历 |
| --- | --- | --- |
| 信号处理、特征工程与迁移学习 | 多采样率统一、滑窗、FFT / 小波包；互信息筛选与 MMD 域对齐，完成轴承诊断分析 | 2025 华为杯 |
| 数据评价、预测与资源优化 | 22 项质量信号校准；LightGBM 配比预测、Scaling Law 拟合及预算约束求解 | 2026 华为杯 |
| 数学规划与组合优化 | MILP / MIQP 到 QUBO 编码；处理时间窗、容量及变量规模限制，设计局部窗口与分层混合求解 | MathorCup |
| 图像处理、聚类与生成建模 | 表格清洗、图像去噪、特征距离与 MDS / K-Means；开展 GAN 训练与生成结果分析 | 本科科研（非竞赛） |

[四项实践与关键技能 →](projects/modeling-and-algorithms.md)
