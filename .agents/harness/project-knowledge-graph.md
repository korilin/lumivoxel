# 项目知识图谱

需要了解项目目标、目录职责、核心概念和当前事实时读取本文。

## 项目目标

LumiVoxel 研究透明实体介质内的动态 3D 体积显示。系统目标是把 3D 内容实时转换成可被激光系统扫描的体素指令，并在稀土掺杂玻璃或其他透明发光介质内部形成动态 3D 发光结构。

## 当前运行形态

当前仓库没有可运行代码、构建系统或硬件控制程序。它目前是研究档案和未来原型的项目骨架。

未来可能出现三类运行形态：

- 软件模拟器：验证模型体素化、扫描路径和刷新率限制。
- 控制软件：向激光、振镜、可调焦模块或控制器输出扫描指令。
- 实验记录库：保存材料样品、光路参数、校准表和实验结果。

## Harness 文档索引

| 文件 | 责任 |
| --- | --- |
| `AGENTS.md` | Agent 入口和路由规则 |
| `.agents/harness/README.md` | harness 总索引 |
| `.agents/harness/project-knowledge-graph.md` | 项目事实、目录和概念关系 |
| `.agents/harness/architecture-boundaries.md` | 目录边界和依赖方向 |
| `.agents/harness/common-components.md` | 未来 UI、编辑器和可视化组件规则 |
| `.agents/harness/implementation-design.md` | 系统实现模型和数据流 |
| `.agents/harness/task-flows.md` | 研究、原型、实验任务流程 |
| `.agents/harness/algorithms.md` | 体素化、扫描路径、校准算法 |
| `.agents/harness/verification-and-git.md` | 验证与 Git 规范 |

## 概念关系

```mermaid
flowchart LR
  "3D 内容" --> "体素化引擎"
  "体素化引擎" --> "光路编译器"
  "光路编译器" --> "激光体素扫描模块"
  "激光体素扫描模块" --> "透明显示介质"
  "透明显示介质" --> "内部 3D 发光结构"
  "校准系统" --> "体素化引擎"
  "校准系统" --> "光路编译器"
  "安全系统" --> "激光体素扫描模块"
```

## 目录职责

| 路径 | 当前状态 | 责任 |
| --- | --- | --- |
| `README.md` | 已存在 | 面向项目浏览者的简短入口和方案索引 |
| `docs/lumivoxel-concept.md` | 已存在 | 用户构思、系统架构、技术路线和原型路线 |
| `AGENTS.md` | 已存在 | Agent 入口、读取策略和全局底线 |
| `.agents/harness/` | 已存在 | AI-facing 工程规则和知识库 |

计划目录在真正需要前不要创建：

| 计划路径 | 责任 |
| --- | --- |
| `docs/research/` | 文献笔记、材料路线、光学路线对比 |
| `docs/experiments/` | 实验方案、参数表、观察结果、风险记录 |
| `software/` | 未来模拟器、体素化、扫描路径和控制软件 |
| `hardware/` | 未来光路、控制板、结构件和安全联锁设计 |
| `samples/` | 小型示例模型、体素帧、模拟输入数据 |

## 核心数据对象

| 对象 | 含义 | 典型字段 |
| --- | --- | --- |
| 3D content | 模型、动画、粒子或点云输入 | mesh、material、animation、timestamp |
| voxel frame | 某一帧可显示体素集合 | x、y、z、color、brightness、duration |
| scan path | 硬件扫描序列 | time、x_ctrl、y_ctrl、z_ctrl、laser_power、dwell_time |
| calibration map | 目标空间到硬件控制量的映射 | coordinate map、color map、brightness compensation |
| safety state | 光学系统安全状态 | enclosure、interlock、temperature、beam status |

## 常见 Agent 错误

- 把 LumiVoxel 写成普通投影仪项目。
- 省略体素化和光路编译层，让建模软件直接输出硬件控制。
- 把透明显示介质称为普通玻璃块，忽略掺杂、荧光或上转换发光要求。
- 过早承诺照片级真实遮挡和不透明表面。
- 给出危险激光或高温材料实验步骤时没有安全边界。
