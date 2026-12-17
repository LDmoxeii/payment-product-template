# payment-product-template

框架无关的支付参考项目学习版统一业务真源。本仓库只描述**业务应当如何运作**（范围、术语、规则、统一契约与可判定结果），不预设框架、数据库、传输协议或内部实现方式。后续参考后端应以同一份业务契约完成完整迭代，并用同一套黑盒场景验证业务观察结果。

## 初次来这里？先经营一家小店

凌晨两点，顾客买了一份 100 元的软件授权。店主睡着了。渠道说「已受理」，店铺现在能发码吗？

**[从第一笔生意开始](docs/journeys/01-first-sale.md)** · [故事索引](docs/journeys/README.md)

店主练习（下载 HTML 后用浏览器打开）：[什么时候能发码？](docs/journeys/first-payment.html) · [充值没回音，能再加一次吗？](docs/journeys/top-up.html) · [换一家再试？](docs/journeys/channel-choice.html) · [还能退多少？](docs/journeys/refund.html) · [对一份日账单](docs/journeys/reconciliation.html) · [准备结算](docs/journeys/settlement.html)

故事从商户遇到的问题出发，每次只增加一个困难。它们是当前契约的阅读入口，不是另一套规则或已发布版本。要核验完整实现，直接看下方的契约和验收场景。

## 仓库结构（三层文档模型与阅读入口）

```
docs/
├── journeys/            # 商户故事与交互练习，引用现有业务真源
├── business/            # 层1：产品真源 —— 与任何框架无关的业务事实
│   ├── overview.md      #    业务愿景、上下文边界与真源导航
│   ├── reference-learning-profile.md
│   │                    #    学习版范围、非目标、生产强化与 reference policy
│   ├── reference-backend-contract.md
│   │                    #    统一对象、命令、查询、流程和 API 语义
│   ├── glossary.md      #    统一语言（业务术语表）
│   ├── lifecycle.md     #    支付到结算生命周期（状态机与主路径）
│   └── rules.md         #    业务规则与不变量（PAY-BR-*）
├── acceptance/          # 层1：业务断言
│   └── scenarios.md     #    Shared Backend Acceptance Scenarios（PAY-AC-*，Given/When/Then）
├── traceability.yaml    # 层2：追踪矩阵 —— BR↔AC 机器可读映射与状态
└── templates/           # 层3：框架投影模板 —— 由验证方实例化
    ├── framework-projection.md
    ├── acceptance-guide.md
    └── test-evidence-catalog.md
```

各层职责：

| 层 | 谁维护 | 是否随框架变化 |
|---|---|---|
| 产品真源层 | 模板维护者 | 否（业务演进时才变更） |
| 追踪层 | 模板维护者维护映射；后续参考后端在审查证据后受控更新状态 | 仅状态列 |
| 框架投影层 | 框架验证方 | 是（每个框架一份实例化副本） |

## 如何用本模板验证后端实现

1. **理解契约**：先阅读 [Reference Learning Profile](docs/business/reference-learning-profile.md) 和 [Reference Backend Contract](docs/business/reference-backend-contract.md)，确认学习版范围、非目标、policy 和统一语义；
2. **实现**：按 `docs/business/` 的规则、生命周期和契约实现完整业务能力，不以现有实现或能力交集缩减范围；
3. **投影**：复制 [框架实现投影模板](docs/templates/framework-projection.md)，逐条填写该后端中领域概念、流程入口、技术投影和未完成边界；
4. **验收**：以 [Shared Backend Acceptance Scenarios](docs/acceptance/scenarios.md) 的相同 `PAY-AC-*`、fixture、reference policy 和逻辑时钟执行黑盒验收；复制 [人工验收指南模板](docs/templates/acceptance-guide.md) 与 [测试证据目录模板](docs/templates/test-evidence-catalog.md) 记录证据；
5. **追踪**：本模板当前所有 `docs/traceability.yaml` 条目保持 `planned`。文档冻结或单个后端本地运行都不构成已实现声明；实现证据应在对应验证环境中审查后，才按受控流程更新状态。

多个后端实现的结果可以在各自投影文档间横向对比，从而评估不同技术方案在同一套业务约束下的表达力、成本与缺口。

## 编号约定

- `PAY-BR-*`：业务规则（Business Rule），见 [rules.md](docs/business/rules.md)；
- `PAY-AC-*`：验收场景（Acceptance Case），见 [scenarios.md](docs/acceptance/scenarios.md)；
- `PAY-CP-*`：框架实现投影条目（Capability Projection），由验证方在投影文档中定义；
- `PAY-EV-*`：测试证据条目（Evidence），由验证方在证据目录中定义。

编号一经发布不复用；规则失效时保留编号并标注替代关系。编号到状态的权威映射见 [traceability.yaml](docs/traceability.yaml)。

## 文档导航

- [Reference Learning Profile](docs/business/reference-learning-profile.md) —— 学习版范围与本地 policy
- [Reference Backend Contract](docs/business/reference-backend-contract.md) —— 统一领域与 API 语义
- [业务总览](docs/business/overview.md) —— 业务愿景和文档地图
- [统一语言](docs/business/glossary.md)
- [支付到结算生命周期](docs/business/lifecycle.md)
- [业务规则与不变量](docs/business/rules.md)
- [Shared Backend Acceptance Scenarios](docs/acceptance/scenarios.md)
- [需求追踪矩阵](docs/traceability.yaml)
- [框架投影 / 验收指南 / 证据目录模板](docs/templates/)

## 参与贡献

变更流程、提交信息格式与分支策略见 [CONTRIBUTING.md](CONTRIBUTING.md)；版本记录见 [CHANGELOG.md](CHANGELOG.md)。本仓库以 [MIT](LICENSE) 协议开源。
