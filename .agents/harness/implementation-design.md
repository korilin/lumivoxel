# 实现设计

需要理解未来系统如何实现、数据如何流动、状态如何分层时读取本文。当前仓库尚无实现代码，本文件定义未来实现的目标模型。

## 总体实现模型

LumiVoxel 的实现应拆为五层：

```mermaid
sequenceDiagram
  participant User as 创作者
  participant Editor as 3D 制作/动画软件
  participant Vox as 体素化引擎
  participant Scan as 光路编译器
  participant Ctrl as 硬件控制器
  participant Medium as 透明显示介质

  User->>Editor: 导入模型或创建动画
  Editor->>Vox: 输出当前帧 3D 状态
  Vox->>Scan: 输出 voxel frame
  Scan->>Ctrl: 输出 scan path
  Ctrl->>Medium: 控制激光和扫描器
  Medium-->>User: 内部 3D 发光结构
```

## 数据流

```text
mesh / point cloud / particles
  -> frame state
  -> voxel frame
  -> scan path
  -> hardware command stream
  -> optical excitation
```

## 关键接口

未来代码应优先稳定这些接口：

### VoxelFrame

```text
frame_id
timestamp
medium_bounds
voxels: [
  x, y, z,
  r, g, b,
  brightness,
  duration
]
```

### ScanPath

```text
frame_id
device_profile
commands: [
  time,
  x_ctrl,
  y_ctrl,
  z_ctrl,
  laser_808_power,
  laser_980_power,
  dwell_time
]
```

### CalibrationProfile

```text
medium_id
device_id
coordinate_map
color_map
brightness_compensation
depth_focus_map
safety_limits
```

## 状态模型

未来硬件控制软件至少区分这些状态：

- disconnected：未连接设备。
- simulated：仅模拟，不输出真实硬件信号。
- connected_safe：设备连接但激光未 armed。
- armed：安全条件满足，准备输出。
- emitting：正在输出激光扫描序列。
- fault：过温、联锁断开、设备异常或扫描失控。

从 `fault` 回到其他状态必须经过明确 reset，不要自动恢复输出。

## 配置与存储

未来配置应分为：

- device profile：设备能力、控制通道、扫描范围。
- medium profile：显示介质尺寸、材料、激发波长、样品编号。
- calibration profile：坐标、颜色、亮度、深度校准表。
- render profile：体素密度、最大体素数、目标帧率、采样策略。

不要把实验校准结果写死进算法代码。

## 错误处理

- 输入模型超出显示介质边界时，应裁剪、缩放或报错，策略必须显式。
- 体素数量超过目标帧率能力时，应降采样或拒绝输出。
- 校准文件缺失时，只允许模拟模式或低风险测试模式。
- 安全状态未知时，硬件输出必须保持关闭。
