# Harness 文档索引

本文是 `.agents/harness` 的总索引。Agent 进入本仓库时先读根目录 `AGENTS.md`，只有需要更具体的工程上下文时才读取本文和对应专题文档。

## 文档目标

这组文档面向 AI Agent，而不是面向终端用户。文档要帮助 Agent 快速回答：

- LumiVoxel 当前是什么阶段。
- 某个研究、软件、硬件或实验资料应该放在哪个目录。
- 哪些技术边界不能被误写。
- 体素数据、扫描路径、校准资料和实验记录应该如何归属。
- 修改后应该如何验证。

## 推荐读取顺序

1. `.agents/harness/project-knowledge-graph.md`
2. `.agents/harness/architecture-boundaries.md`
3. 与任务相关的专题文档。
4. `.agents/harness/verification-and-git.md`

## 文档覆盖矩阵

| 任务类型 | 必读文档 | 重点确认 |
| --- | --- | --- |
| 更新项目定位或目录结构 | `project-knowledge-graph.md`、`architecture-boundaries.md` | 当前事实、目录职责、依赖方向 |
| 新增研究方案或实验记录 | `project-knowledge-graph.md`、`task-flows.md` | 研究资料归属、实验阶段、证据等级 |
| 新增软件模块规划 | `architecture-boundaries.md`、`implementation-design.md` | 模块边界、数据流、状态边界 |
| 新增 UI 或编辑器设计 | `common-components.md`、`implementation-design.md` | 组件分层、可视化边界 |
| 修改体素化或扫描算法 | `algorithms.md`、`verification-and-git.md` | 输入输出、稳定性、验证方式 |
| 提交或 push | `verification-and-git.md` | 命令、提交规范、禁止文件 |

## 当前核心事实

- 当前仓库是文档型研究档案，已有 `README.md` 和 `docs/lumivoxel-concept.md`。
- 核心方案是透明实体介质内部的动态体素显示，不是二维投影幻象。
- 未来系统应拆成 3D 内容层、体素化层、光路编译层、激光扫描硬件层和透明显示介质层。
- 早期原型应优先使用立方体或长方体透明样品，避免一开始处理玻璃球畸变。

## 关键约束摘要

- 不要把“投影玻璃块”写成普通玻璃；它必须是可被光激发的显示介质。
- 不要让 3D 建模软件直接控制激光；中间必须有体素化和光路编译层。
- 不要声称可以直接实现真实不透明遮挡；早期目标是发光点云、线框、粒子体或半透明体。
- 涉及 808 nm、980 nm 等红外激光时必须强调封闭光路和安全联锁。
