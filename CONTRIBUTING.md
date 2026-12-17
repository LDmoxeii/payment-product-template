# 贡献指南

本仓库是框架无关的支付产品方案模板。所有变更都应保持"产品真源与具体技术实现无关"这一核心约束。

## 文档分层约定

| 层 | 目录 | 性质 |
|---|---|---|
| 产品真源层 | `docs/business/`、`docs/acceptance/` | 业务事实真源，不描述实现方式 |
| 需求迭代 | `docs/iterations/` | 每版选一个业务问题，引用规则和场景，写清用户能做的决定与验收边界 |
| 业务故事 | `docs/journeys/` | 帮助理解的例子和练习，不代表版本计划 |
| 追踪层 | `docs/traceability.yaml` | 业务规则与验收场景的机器可读映射 |
| 框架投影层 | `docs/templates/` | 空白模板；框架验证方实例化后保存在自己的仓库 |

故事和迭代不指定技术选型、页面结构或开发顺序。已有项目提供的例子要能脱离项目独立理解。实现选择、项目对比和验证证据留在实现方仓库，分别使用 `PAY-CP-*` 标识投影条目、`PAY-EV-*` 标识测试证据。

## 变更流程

1. 从 `main` 拉出分支，命名 `docs/<topic>`（如 `docs/refund-dispute-rules`）；
2. 完成修改后以 Pull Request 方式合入 `main`（单人维护期同样建议走 PR 留痕）；
3. 提交信息使用 Conventional Commits 格式：`docs(business): ...`、`docs(acceptance): ...`、`docs(traceability): ...`、`docs(templates): ...`、`chore: ...`。

## 内容规则

- **编号不复用**：`PAY-BR-*`（业务规则）与 `PAY-AC-*`（验收场景）编号一经发布不复用。规则失效时保留编号并在正文中标注替代关系。
- **真源同步**：修改 `docs/business/rules.md` 或 `docs/acceptance/scenarios.md` 时，必须同步更新 `docs/traceability.yaml` 的对应映射条目。
- **禁止实现耦合**：真源层与追踪层不得引入具体技术栈、框架、库或部署环境的描述。框架相关内容一律写入投影模板的实例化副本。
- **状态晋升**：`docs/traceability.yaml` 中的 `verified` 状态必须给出可复核证据（测试、评审记录或验证报告）后才可标记；模板仓库初始状态一律为 `planned`。
- **语言**：文档使用中文，业务术语以 `docs/business/glossary.md` 为准，不得用技术词汇替代业务概念。

## 版本与发布

- 结构调整、新增模板：升 minor 版本（`v0.x.0`）；
- 业务规则、验收场景、编号体系变更：升 major 版本（`vX.0.0`）；
- 每次发布打标签 `vX.Y.Z` 并更新 `CHANGELOG.md`。
