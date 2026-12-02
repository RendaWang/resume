# 沉浸式驾驶仿真平台

[返回项目作品集](../README.md)

**CARLA · Unreal Engine 4 · Blender · Python · MOZA · Meta Quest 3**

结合虚拟车辆、实体驾驶设备与 VR 头显，搭建沉浸式驾驶仿真平台。下述车辆制作、仿真配置、设备交互和 VR 接入工作均由本人完成。

[查看或下载运行演示（约 23 秒）](../assets/carla/driving-demo-web.mp4) · [项目实现概览](#项目实现概览)

## 驾驶画面

[![CARLA 车内驾驶视角：车辆内饰、道路场景及车辆状态面板](../assets/carla/driving-view.png)](../assets/carla/driving-demo-web.mp4)

*车内驾驶视角截图。点击图片可打开演示视频文件；若浏览器未直接播放，可下载后观看。*

## 项目简介

项目将车辆模型、驾驶控制和 VR 观察体验连接起来：在 CARLA 中配置车辆及驾驶视角，通过 MOZA 驾驶设备进行交互，并接入 Meta Quest 3 头显。

展示重点包括车辆建模与骨骼绑定、车辆蓝图和摄像头配置、方向盘按键映射，以及 XR 相关配置。

## 个人完成的工作

| 模块 | 具体实现 |
| --- | --- |
| 车辆建模 | 使用 Blender 进行车辆建模与骨骼绑定 |
| 车辆与视角配置 | 配置 CARLA 车辆蓝图中的摄像头、VR 追踪摄像头及方向盘运动 |
| 驾驶设备交互 | 接入 MOZA 驾驶设备，并设置方向盘按键映射 |
| 功能控制 | 实现驾驶视角切换、前进／倒车切换和 CARLA Autopilot 启停控制 |
| VR 设备接入 | 接入 Meta Quest 3，配置相关 XR 功能 |
| XR 配置 | 将 XR API 调整为 OVRPlugin + OpenXR，创建 Persistent Passthrough 并设置为 Underlay |

## 项目实现概览

![车辆建模、MOZA 控制配置、方向盘按键映射与 Meta Quest 3 实机使用情况](../assets/carla/platform-overview.png)

*原始项目汇报图，包含车辆制作、驾驶画面、设备配置及实机使用照片。*

## 关键实现

### 车辆与驾驶视角

使用 Blender 完成车辆建模和骨骼绑定，并在 CARLA 车辆蓝图中配置驾驶摄像头、VR 追踪摄像头及方向盘运动，让车辆模型与驾驶观察视角共同服务于仿真交互。

### 方向盘交互

为 MOZA 方向盘设置功能按键，将驾驶视角切换、前进／倒车和 CARLA Autopilot 启停整合到实体设备操作中。具体按键位置见上方实现概览图。

### VR 与透视配置

接入 Meta Quest 3，并完成 OVRPlugin + OpenXR、Persistent Passthrough 与 Underlay 配置。该部分依据现有项目配置记录整理；具体实现细节可在后续技术说明中展开。

## 演示文件

- [运行演示 MP4（网页播放版）](../assets/carla/driving-demo-web.mp4)：约 23 秒，1280 × 720。
- [车内驾驶画面](../assets/carla/driving-view.png)。
- [项目实现概览图](../assets/carla/platform-overview.png)。

视频与截图用于展示项目效果；截图中的瞬时帧率不作为性能测试结论。
