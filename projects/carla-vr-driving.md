# 沉浸式驾驶仿真平台

[作品集](../README.md) / 驾驶仿真

**独立开发** · CARLA / UE4 / Blender / Python / MOZA / Meta Quest 3

将虚拟车辆、实体方向盘与 VR 头显连接为可操作的驾驶仿真平台。驾驶者通过方向盘和踏板控制车辆，通过头部转动观察车内外环境。

[![车内驾驶画面，点击播放](../assets/carla/driving-view.png)](../assets/carla/driving-demo-web.mp4)

[播放运行演示 · 约 23 秒](../assets/carla/driving-demo-web.mp4)

## 我完成的工作

| 模块 | 实现 |
| --- | --- |
| 车辆制作 | Blender 车辆建模与骨骼绑定，配置 CARLA 车辆蓝图 |
| 驾驶视角 | 驾驶摄像头、VR 追踪摄像头及方向盘运动配置 |
| 设备交互 | MOZA 方向盘按键映射与操作联调 |
| 功能控制 | 驾驶视角切换、前进／倒车、Autopilot 启停 |
| VR / XR | Meta Quest 3 接入；OVRPlugin + OpenXR、Persistent Passthrough 与 Underlay 配置 |

## 车辆制作与设备联调

<picture>
  <source media="(max-width: 600px)" srcset="../assets/presentation/carla-build-mobile.png">
  <img src="../assets/presentation/carla-build.png" alt="车辆制作画面及方向盘、头显实机联调" width="1040">
</picture>

车辆制作、驾驶视角和实体设备控制形成连续开发流程：模型进入仿真环境后，配置观察视角与方向盘运动，再通过按键映射把常用功能整合到实体操作中。

## 交互设计

- **视角与观察：** 驾驶摄像头用于常规观察，VR 摄像头用于头部跟踪。
- **驾驶与控制：** 实体按键承担视角切换、档位方向切换和 Autopilot 控制，减少驾驶时的键盘操作。
- **软硬件联调：** 联合检查车辆响应、设备输入与头显显示，使各部分能在同一仿真环境运行。

视频展示交互效果，画面中的瞬时帧率不作为性能基准。
