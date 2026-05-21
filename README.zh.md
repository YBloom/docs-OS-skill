# docs-OS-skill

> 为 AI 协作仓库设计的文档操作系统。

[English](README.md) | 中文

---

**问题**：AI agent 反复重读同一批过时文件，猜测 issue 放在哪里，决策消失进聊天记录。几轮实现迭代之后，文档漂移，agent 也跟着漂移。

**解法**：一套薄而分层的文档系统，告诉 agent 读什么、跳过什么、什么时候必须更新文档——不生成文档站，不产生冗余文件。

---

## 什么是 Docs OS？

Docs OS 把通常混在同一个 README 里的五类知识分开放：

| 层级 | 默认路径 | 放什么 |
| --- | --- | --- |
| Agent 路由 | `AGENTS.md` | 读什么、跳什么、什么改动触发文档更新 |
| 工作流配置 | `docs/agents/` | issue tracker、triage labels、domain layout、Doc Impact 规则 |
| 共享语言 | `LANGUAGE.md` | 项目词汇和命名约束 |
| 当前事实 | `docs/facts/` | 已验证的行为，帮助 agent 跳过重复探索 |
| 长期决策 | `docs/decisions/` | 跨重构仍然有效的选择 |

可选层：本地 markdown issue 的 `.work/issues/`，以及 `docs/architecture/`、`docs/ops/`、`docs/terminology.md`。

## 有 Docs OS 和没有 Docs OS

| 没有 Docs OS | 有 Docs OS |
| --- | --- |
| 每个 agent 都重新扫描 README、`AGENTS.md`、`CLAUDE.md`、旧上下文文件和记忆 | `AGENTS.md` 按任务把 agent 路由到正确的文件 |
| 事实、决策、术语、工作项混在同一个地方 | 每类知识有固定的一个位置 |
| 文档是否更新取决于 agent 有没有记住要更新 | Doc Impact 是 docs-only 闸门，文档改动时自动触发 |
| 本地 solo 项目被迫套 GitHub 式工作流 | 本地 `.work/issues/` 是一等选项 |
| `CONTEXT.md`、`docs/adr/`、`.scratch/` 等旧约定持续扩散 | repair 模式合并旧设置，不破坏已有内容 |

## 安装

```bash
npx skills add docs-os-init
```

然后在任意项目里调用：

```text
/docs-os-init 初始化这个项目
/docs-os-init audit
/docs-os-init repair
```

## 典型流程

1. Skill 扫描仓库——技术栈、现有文档、git remote、领域术语。
2. 一次性呈现**决策面板**，不逐条追问。
3. 你确认：issue tracker 位置、文档形态、commit workflow。
4. Skill 写入最小必要文件。
5. 完成前校验路径、重复入口和 Doc Impact 规则。

## 决策面板示例

```md
## Docs OS Decisions

1. Issue tracker
Why it matters: agent skills 需要一个固定的地方读写工作项。
Detected: 未找到 git remote。
Recommendation: 本地 `.work/issues/`。
Choices: GitHub Issues / GitLab Issues / 本地 `.work/issues/` / 其他。
If accepted: 写入 `docs/agents/issue-tracker.md`。

2. Documentation shape
Why it matters: 决定仓库是只得到路由文档，还是一套长期知识库。
Detected: 没有长期决策存储。
Recommendation: Core。
Choices: Router / Core / Full / Repair。
If accepted: 创建 `LANGUAGE.md`、`docs/facts/`、`docs/decisions/` 和工作流文档。

3. Commit workflow
Why it matters: 部分仓库需要通过本地日志而非临时消息生成 commit。
Detected: 未找到 commit-log 工作流。
Recommendation: 暂时跳过。
Choices: 启用 / 跳过 / 记录已有自定义工作流。
```

## 文档库形态

| 形态 | 适合场景 | 生成内容 |
| --- | --- | --- |
| **Router** | 仓库只需要 agent 入口 | `AGENTS.md` + `docs/agents/` |
| **Core** | 大多数项目 | Router + `LANGUAGE.md` + `docs/facts/` + `docs/decisions/` |
| **Full** | 有服务边界、部署轨迹、领域术语或架构约束 | Core + architecture / ops / terminology / ADR |
| **Repair** | 已有混杂约定的旧设置 | 合并重复入口，保留有用内容 |

## Doc Impact

Doc Impact 是 docs-only 更新闸门。

需要声明的场景：
- 文档被创建、修改或删除
- 某次改动影响文档，但本轮选择不更新
- agent 工作流规则、issue 规则、术语、事实或决策发生变化

不需要声明：纯代码改动、样式、测试、不影响文档的内部实现细节。

## 与工程类 Agent 工作流的兼容性

`docs-os-init` 可以和工程类 agent 工作流一起使用，例如 issue 拆分、triage、diagnose、TDD、架构审查和 zoom-out planning。这类工作流通常需要三个仓库级答案：

- issue 放在哪里
- triage label 分别是什么意思
- domain context 和 decisions 放在哪里

Docs OS 通过 `docs/agents/issue-tracker.md`、`docs/agents/triage-labels.md` 和 `docs/agents/domain.md` 提供恰好这三个接口。

**独立声明**：这个项目是独立的。如果你基于 Docs OS 发布自己的设置，建议把其他工程 skills 当作兼容的工作流模式，而不是内置的上游代码。自己写 `docs/agents/*.md`，不要在 license 不明确时直接复制上游模板，也不要暗示官方关联。

## 设计原则

- 默认使用 `AGENTS.md` 作为 agent 入口
- 文档要薄——不编造事实、术语或决策，不创建空洞的面向未来的指南
- 所有配置决策一次性问清楚（决策面板）
- Doc Impact 只绑定文档相关改动，代码改动不触发
- 启用 commit-log workflow 前必须先问
- 旧文档初始化约定当作迁移来源，不当作竞争格式

## License

MIT © [Ybloom / Yaobii](https://github.com/yaobii)
