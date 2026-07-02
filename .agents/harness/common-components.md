# 通用组件规则

未来新增 UI、编辑器、模拟器视图或可视化组件时读取本文。当前仓库没有前端代码，本文件先定义组件分层原则，避免后续原型长成不可维护的演示页面。

## 组件分层

未来如果创建 UI，按以下层次组织：

| 层级 | 责任 | 示例 |
| --- | --- | --- |
| Base components | 通用控件，不含 LumiVoxel 业务语义 | button、slider、tabs、panel、toolbar |
| Domain components | 与体素、扫描、校准相关的业务控件 | voxel frame inspector、scan path timeline、laser channel control |
| Visualization components | 3D/2D 可视化 | voxel volume preview、scan path viewer、calibration heatmap |
| Page or workflow views | 组合业务流程 | model import view、simulation view、experiment setup view |

## UI 设计原则

- 工具型软件优先信息密度、可读性和稳定布局，不做营销落地页。
- 数值参数使用输入框、slider 或 stepper，并显示单位。
- 模式切换使用 tabs 或 segmented control。
- 激光、安全、硬件连接状态必须用明确状态组件显示，不只用颜色暗示。
- 3D 预览必须保留坐标轴、尺度或边界框，避免无法判断体素位置。

## 可视化约定

未来 3D 预览应至少支持：

- 显示体素点位置、颜色和亮度。
- 显示显示介质边界，例如透明立方体体积。
- 显示扫描路径顺序或时间轴。
- 标记超出硬件能力的点，例如刷新率过高、功率过高、越界坐标。

## 安全相关 UI

任何硬件控制 UI 都必须把安全状态作为一级信息：

- enclosure closed
- interlock enabled
- emergency stop state
- laser armed
- beam output
- temperature status
- device fault

不要提供“一键发射激光”这种绕过确认和安全状态检查的入口。

## 禁止事项

- 不要把硬件控制按钮藏在纯视觉演示页中。
- 不要在 UI 里硬编码设备极限；设备能力应来自配置或校准文件。
- 不要让显示效果参数和激光安全参数共用一个无语义的数字字段。
- 不要在没有模拟器或安全状态检查的情况下默认连接真实硬件。
