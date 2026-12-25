# payment-product-template

这是一份技术无关的支付产品需求模板。从商户遇到的具体问题开始，逐版写清楚**谁要做什么决定、依据是什么、怎样判断结果正确**。不同团队可以用不同的方式实现同一份需求。

## 从[第一笔收款](docs/iterations/01-first-sale.md)开始

一份软件卖 100 元。顾客说已经付了，店主只看到了「已受理」。现在能发授权码吗？如果随后收到一条金额为 80 元的成功消息呢？

打开[收款练习](docs/journeys/first-payment.html)走完收款、查询和交付判断。再试试[店铺断网](docs/iterations/02-missing-notice.md)：平台已经收足款，店里却没收到消息。后续问题按[需求迭代](docs/iterations/README.md)逐版查阅。

## 按需要查阅

| 我想知道 | 去哪里看 |
|---|---|
| 这次要交付什么，怎样验收？ | [需求迭代](docs/iterations/README.md)只列已选定的问题。 |
| 怎样从上一版实现走到下一版需求？ | [双仓迭代约定](CONTRIBUTING.md#双仓迭代约定)说明选题、实现、回归、复盘和合并顺序。 |
| 支付业务为什么会变复杂？ | [商户故事与练习](docs/journeys/README.md)提供例子，故事顺序不代表版本计划。 |
| 哪些约束在不同实现中都成立？ | [业务总览](docs/business/overview.md)说明责任边界；[术语](docs/business/glossary.md)、[生命周期](docs/business/lifecycle.md)和[规则](docs/business/rules.md)给出判断依据。 |
| 怎么核对业务结果？ | [验收场景](docs/acceptance/scenarios.md)列出前提、动作和结果；[追踪矩阵](docs/traceability.yaml)关联规则与场景。 |

## 验收完整参考实现时

[学习版范围](docs/business/reference-learning-profile.md)和[后端契约](docs/business/reference-backend-contract.md)定义从支付到结算的完整参考标准，便于不同实现用相同输入对照结果。**完整验收范围不是当前迭代的任务单。**

实现方可将[投影、验收与证据模板](docs/templates/)复制到自己的仓库，记录技术选择、界面、验证证据和复盘。若发现业务规则需要改变，按[贡献指南](CONTRIBUTING.md)更新业务真源，不能只改某一版的说明。

[更新日志](CHANGELOG.md) · [MIT 许可证](LICENSE)
