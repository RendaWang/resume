# 王百川 · 技术作品集

**大模型应用 / 驾驶仿真 / 算法与建模**

从车辆与设备联调，到检索生成、自动化评测和约束优化，展示个人开发工作与实验成果。

[驾驶仿真](#沉浸式驾驶仿真) · [ODD 测试](#自动驾驶-odd-测试) · [Text2SQL](#交通数据-text2sql) · [综述生成](#证据约束的综述生成) · [算法建模](#算法与建模)

## 沉浸式驾驶仿真

`CARLA` `UE4` `Blender` `Python` `MOZA` `Meta Quest 3`

[![车内驾驶与道路环境](assets/carla/driving-view.png)](assets/carla/driving-demo-web.mp4)

独立完成车辆建模与骨骼绑定、驾驶摄像头、方向盘按键映射和 VR 接入，实现驾驶视角、前进／倒车及 Autopilot 切换。

[项目详情 →](projects/carla-vr-driving.md) · [运行演示 · 23 秒](assets/carla/driving-demo-web.mp4)

## 自动驾驶 ODD 测试

`RoadRunner` `CARLA` `Python` `Traffic Manager`

<picture>
  <source media="(max-width: 600px)" srcset="assets/presentation/odd-maps-mobile.png">
  <img src="assets/presentation/odd-maps.png" alt="两个测试场的真实航拍与 CARLA 重建对照" width="1040">
</picture>

参与真实测试场重建、五类冲突场景与 Python 批量仿真。通过碰撞、停滞、TTC 与制动响应，分析控制器在不同条件下的安全表现。

[项目详情 →](projects/odd-simulation.md) · [建模过程 · 17.7 秒](assets/odd/map-modeling.mp4) · [五类场景演示](projects/odd-simulation.md#场景演示)

## 交通数据 Text2SQL

`DeepSeek` `SQL / SQLite` `Sentence-BERT` `Prompt Engineering`

<picture>
  <source media="(max-width: 600px)" srcset="assets/presentation/text2sql-flow-mobile.png">
  <img src="assets/presentation/text2sql-flow.png" alt="双路径 SQL 生成、候选选择与执行反馈" width="1040">
</picture>

在 RSL-SQL 基础上开展交通领域适配与提示校准。343 道问题的执行准确率为 **69.97%**，较同模型 DIN-SQL 提升 **5.54 个百分点**；成果以第一作者发表于 Transportation Safety and Environment。

[项目详情 →](projects/text2sql.md) · [已发表论文](https://doi.org/10.1093/tse/tdag025)

## 证据约束的综述生成

`BM25` `BGE / FAISS` `DeepSeek` `Semantic Scholar`

<picture>
  <source media="(max-width: 600px)" srcset="assets/presentation/review-flow-mobile.png">
  <img src="assets/presentation/review-flow.png" alt="检索、协议筛选、证据管理与写作流程" width="1040">
</picture>

独立实现三阶段研究系统，覆盖引用图回退、Protocol 筛选、证据追踪、缓存恢复与评测。检索 Macro R@200 从 **26.50% 到 36.78%**，筛选准确率从 **70.4% 到 81.6%**，分别对应独立模块实验。

[项目详情 →](projects/literature-review.md)

## 算法与建模

| 技能 | 实践 |
| --- | --- |
| 信号处理与迁移学习 | FFT / 小波包、特征筛选、MMD 域对齐与轴承诊断 |
| 数据评价与资源配置 | 质量指标校准、LightGBM、Scaling Law、预算约束优化 |
| 组合优化 | QUBO 编码、局部窗口重排与多车分层求解 |
| 图像处理与聚类 | 去噪、特征表征、MDS / K-Means 与 GAN 实验 |

[四项实践与关键技能 →](projects/modeling-and-algorithms.md)
