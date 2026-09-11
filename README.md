# payment-product-template

框架无关的支付产品方案模板。本仓库从支付业务需求文档集中解耦抽取，只描述**业务应当如何运作**（范围、术语、规则、可判定结果），不预设任何实现方式，可用作验证各类技术框架可行性的通用产品方案底稿。

## 仓库结构（三层文档模型）

```
docs/
├── business/            # 层1：产品真源 —— 与任何框架无关的业务事实
│   ├── overview.md      #    业务愿景、首期范围、参与者、上下文边界、待确认假设
│   ├── glossary.md      #    统一语言（业务术语表）
│   ├── lifecycle.md     #    支付到结算生命周期（状态机与主路径）
│   └── rules.md         #    业务规则与不变量（PAY-BR-*）
├── acceptance/          # 层1：业务断言
│   └── scenarios.md     #    验收场景（PAY-AC-*，Given/When/Then）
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
| 追踪层 | 模板维护者建映射；验证方更新状态 | 仅状态列 |
| 框架投影层 | 框架验证方 | 是（每个框架一份实例化副本） |

## 如何用本模板验证一个框架

1. **复制**：将 `docs/` 复制到验证仓库（或以本仓库为 submodule/模板引用），业务真源层内容保持不变；
2. **实现**：按 `docs/business/` 的规则与 `docs/acceptance/` 的场景在目标框架上实现功能；
3. **投影**：复制 [框架实现投影模板](docs/templates/framework-projection.md)，逐条填写该框架下各领域概念、流程入口与能力面的实现状态和未完成边界；
4. **验收**：复制 [人工验收指南模板](docs/templates/acceptance-guide.md) 执行场景验收，复制 [测试证据目录模板](docs/templates/test-evidence-catalog.md) 记录"证明了什么 / 没有证明什么"；
5. **追踪**：实现并取得可复核证据后，将 `docs/traceability.yaml` 中对应条目的状态从 `planned` 更新为 `verified`。

多个框架验证的结果可以在各自投影文档间横向对比，从而评估每个框架在同一套业务约束下的表达力、成本与缺口。

## 编号约定

- `PAY-BR-*`：业务规则（Business Rule），见 [rules.md](docs/business/rules.md)；
- `PAY-AC-*`：验收场景（Acceptance Case），见 [scenarios.md](docs/acceptance/scenarios.md)；
- `PAY-CP-*`：框架实现投影条目（Capability Projection），由验证方在投影文档中定义；
- `PAY-EV-*`：测试证据条目（Evidence），由验证方在证据目录中定义。

编号一经发布不复用；规则失效时保留编号并标注替代关系。编号到状态的权威映射见 [traceability.yaml](docs/traceability.yaml)。

## 文档导航

- [业务总览](docs/business/overview.md) —— 从这里开始
- [统一语言](docs/business/glossary.md)
- [支付到结算生命周期](docs/business/lifecycle.md)
- [业务规则与不变量](docs/business/rules.md)
- [验收场景](docs/acceptance/scenarios.md)
- [需求追踪矩阵](docs/traceability.yaml)
- [框架投影 / 验收指南 / 证据目录模板](docs/templates/)

## 参与贡献

变更流程、提交信息格式与分支策略见 [CONTRIBUTING.md](CONTRIBUTING.md)；版本记录见 [CHANGELOG.md](CHANGELOG.md)。本仓库以 [MIT](LICENSE) 协议开源。
