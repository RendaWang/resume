# 自动驾驶动态 ODD 边界仿真测试

[作品集](../README.md) / 驾驶仿真

**仿真开发与实验分析 · 第二作者** · RoadRunner / CARLA / Python / Traffic Manager

重建两个真实封闭测试场，开发五类交通冲突，通过批量实验测量 CARLA Autopilot 在不同条件下的安全余量与失效区域。

| 地图 | 冲突场景 | 执行规模 | 分析样本 |
| --- | --- | --- | --- |
| **2 张** | **5 类** | **2,268 次** | **2,171 次** |

## 真实场地与仿真重建

<picture>
  <source media="(max-width: 600px)" srcset="../assets/presentation/odd-maps-mobile.png">
  <img src="../assets/presentation/odd-maps.png" alt="两个场地的真实航拍与 CARLA 重建对照" width="1040">
</picture>

| 场地 | 环境特点 | 场景覆盖 |
| --- | --- | --- |
| A · 综合测试场 | 规整道路、宽阔多车道、受控路口较少 | 急刹、静态障碍物、加塞 |
| B · 城市道路测试区 | 密集路口、较窄车道、不规则路缘 | 全部五类；左转与行人仅在 B 测试 |

从航拍和道路资料建立 RoadRunner 路网，配置车道拓扑、标线与信号，再导入 CARLA 完成环境、资产和通行测试。B 的重建图为局部街景。

## 场景演示

<table>
<tr>
<td width="50%" valign="top"><a href="../assets/odd/map-modeling.mp4"><img src="../assets/odd/roadrunner-modeling.png" width="450" alt="道路建模演示"/></a><br/><b>道路建模</b> · <a href="../assets/odd/map-modeling.mp4">播放 17.7 秒</a></td>
<td width="50%" valign="top"><a href="../assets/odd/static-obstacle.mp4"><img src="../assets/odd/static-obstacle.png" width="450" alt="静态障碍物演示"/></a><br/><b>静态障碍物</b> · <a href="../assets/odd/static-obstacle.mp4">播放 7.1 秒</a></td>
</tr>
<tr>
<td width="50%" valign="top"><a href="../assets/odd/sudden-braking.mp4"><img src="../assets/odd/sudden-braking.png" width="450" alt="前车急刹演示"/></a><br/><b>前车急刹</b> · <a href="../assets/odd/sudden-braking.mp4">播放 9.1 秒</a></td>
<td width="50%" valign="top"><a href="../assets/odd/cut-in.mp4"><img src="../assets/odd/cut-in.png" width="450" alt="车辆加塞演示"/></a><br/><b>车辆加塞</b> · <a href="../assets/odd/cut-in.mp4">播放 7.6 秒</a></td>
</tr>
<tr>
<td width="50%" valign="top"><a href="../assets/odd/pedestrian-crossing.mp4"><img src="../assets/odd/pedestrian-crossing.png" width="450" alt="行人横穿演示"/></a><br/><b>行人横穿</b> · <a href="../assets/odd/pedestrian-crossing.mp4">播放 7.2 秒</a></td>
<td width="50%" valign="top"><a href="../assets/odd/unprotected-left-turn.mp4"><img src="../assets/odd/unprotected-left-turn.png" width="450" alt="无保护左转演示"/></a><br/><b>无保护左转</b> · <a href="../assets/odd/unprotected-left-turn.mp4">播放 7.7 秒</a></td>
</tr>
</table>

背景车辆由 Traffic Manager 控制，冲突参与者由专用控制器驱动。加塞限定多车道路段，左转与行人使用路口几何。

## 我的工作

| 模块 | 个人工作与关键实现 |
| --- | --- |
| 地图与环境 | 收集航拍影像、分析道路布局；RoadRunner 路网建模、车道拓扑与标线信号配置；导入 CARLA；UE4 三维资产、材质光照调整与通行测试 |
| 冲突场景 | 开发五类交通冲突；选择测试点位、配置初始状态、场景触发和参与者控制；使用 Traffic Manager 生成背景交通流 |
| 自动化仿真 | CARLA Python API、参数网格与批量脚本；同步模式与步长配置；排查 Actor 残留和崩溃、实现断点续跑与异常恢复、运行批量实验 |
| 数据与风险计算 | 记录轨迹和控制状态；配置碰撞传感器；计算 TTC、峰值纵向减速度；进行结果分类与异常数据清洗 |
| 结果分析 | 分析各场景碰撞率、车速与触发距离敏感性；参与动态 ODD 边界识别、热力图和实验结果可视化 |
| 研究协作 | 参与研究方案讨论，制作场景示意图与地图图片 |


## 批量仿真的关键设计

- **参数化：** 改变自车速度、触发距离、参与者强度和背景车流，并按道路类别与候选位置分层。
- **同步采集：** 固定 0.05 秒步长，每步记录轨迹与控制状态，配置碰撞检测。
- **状态隔离：** 使用持久客户端，每轮显式销毁 Actor，排查残留状态引发的崩溃。
- **中断恢复：** 保存进度检查点，恢复时跳过已完成组合。
- **风险评价：** 同时计算碰撞、成功与停滞分类、最小 TTC 和峰值纵向减速度。

## 实验结果

| 场景 | 碰撞 | 停滞 | 成功 |
| --- | --- | --- | --- |
| 前车急刹 | 3.1% | 17.3% | 79.6% |
| 静态障碍 | 0.0% | 0.0% | 100.0% |
| 车辆加塞 | 7.4% | 12.1% | 80.5% |
| 无保护左转 | **55.3%** | 4.4% | 40.3% |
| 行人横穿 | 4.3% | 27.5% | 68.2% |

静态障碍物场景将安全停车计为成功；停滞属于未碰撞，但未完成任务。

**无保护左转是主要失效场景：碰撞率 55.3%，最小 TTC 中位数 0.59 秒。** 触发距离为 3 / 5 / 10 / 20 m 时，碰撞率分别为 71.3% / 74.1% / 44.4% / 31.5%。增大空间余量降低了部分风险，20 m 条件下仍存在明显失效。

左转目标速度为 15 / 30 / 45 km/h 时，最小 TTC 中位数为 0.76 / 0.64 / 0.29 秒，显示速度增加时安全余量收缩。结论限定于本次地图、参数与控制器。

<details>
<summary>展开参数设置与风险分布</summary>

| 场景 | 道路 | 速度 km/h | 距离 m |
| --- | --- | --- | --- |
| 前车急刹 | 单 / 多车道 | 20 / 40 / 60 | 3 / 8 / 13 |
| 静态障碍 | 单 / 多车道 | 20 / 40 / 60 | 10 / 20 / 30 |
| 车辆加塞 | 多车道 | 30 / 50 / 70 | 1 / 3 / 6 |
| 无保护左转 | 路口 | 15 / 30 / 45 | 3 / 5 / 10 / 20 |
| 行人横穿 | 路口 | 15 / 30 / 45 | 3 / 5 / 10 |

参与者强度为 0.30 / 0.65 / 1.00，静态障碍物不适用；背景车辆数为 5 / 15 / 25。

| 场景 | TTC 中位数 s | 峰值减速度中位数 m/s² |
| --- | --- | --- |
| 前车急刹 | 1.99 | 26.89 |
| 静态障碍 | 1.69 | 26.87 |
| 车辆加塞 | 5.04 | 9.07 |
| 无保护左转 | **0.59** | 26.86 |
| 行人横穿 | 1.80 | 26.78 |

连续指标先对每轮取极值，再计算组内中位数。

触发距离为释放参与者时自车到冲突点的距离。强度为归一化控制量，在不同场景映射为制动力、换道速率或参与者速度。

[![速度、距离与参与者强度下的碰撞分布](../assets/odd/collision-heatmaps.png)](../assets/odd/collision-heatmaps.png)

上排为左转、下排为加塞；三列强度分别为 0.30、0.65、1.00。单元格百分数为碰撞率，n 为样本量。点击可放大。

[![左转和加塞的最小 TTC 分布](../assets/odd/ttc-distribution.png)](../assets/odd/ttc-distribution.png)

两幅图纵轴范围不同；虚线为 1.5 秒。有效 TTC 共 2,042 次，排除无穷大及大于 100 秒的值。

</details>

## 技术说明

研究：*Analyzing Dynamic Operational Design Domain Boundaries for Autonomous Driving Using High-Fidelity Closed-Test-Field Simulation*。结果为团队研究成果，个人职责见上方分工。

[指标定义与实验条件](odd-sources.md)
