# 验证与 Git 规范

需要验证、提交、push 或撰写交付说明时读取本文。

## 基础验证

当前仓库没有构建系统或测试框架。文档类改动的最低验证是：

```bash
rg --files -uu
git diff --check
git diff -- README.md docs .agents AGENTS.md .gitignore
```

如果未来新增代码，必须在本文件补充对应语言和框架的验证命令。

## 按改动类型选择验证

| 改动类型 | 最低验证 |
| --- | --- |
| 仅文档 | `git diff --check`，检查路径引用 |
| `.gitignore` | `git status --short`，确认没有误忽略需要提交的源文件 |
| 未来软件代码 | 类型检查、单元测试或最小运行示例 |
| 未来 UI | 类型检查、构建、必要时截图或手工检查 |
| 未来硬件控制 | 模拟模式测试、安全状态测试，不得直接要求真实激光输出 |
| 未来实验记录 | 检查参数、样品编号、安全条件和结果证据是否完整 |

## Git 规则

- 保持提交聚焦，不混入无关重排或格式化。
- 不要提交依赖目录、构建产物、日志、本地缓存、`.env` 或大体积原始实验数据。
- 修改或删除已有文件前先确认是否是用户未提交改动。
- 不要使用破坏性命令，例如 `git reset --hard` 或 `git checkout --`，除非用户明确要求。

## Commit message

建议使用简短祈使句，可带范围：

```text
docs: record LumiVoxel concept
harness: add agent documentation
ignore: add local generated files
```

## PR / 交付说明

交付时说明：

- 修改摘要。
- 影响范围。
- 已执行验证命令和结果。
- 未验证项或剩余风险。

## Push 规范

- push 前先检查当前分支和状态。
- 如需同步远端，优先使用 rebase，避免无意义 merge commit。
- rebase 或 push 准备过程中出现冲突时，停止并让用户确认。
