# Reference Learning Profile

## 1. 定位与使用方式

`payment-product-template` 是支付参考项目学习版的统一业务真源。它规定两个后续参考后端必须实现和共同验收的业务语义，不规定框架、进程模型、数据库、传输协议或内部代码结构。

本 Profile 的目标是让学习者最终可以用同一套完整业务流程比较不同后端实现方式：支付、退款、对账、结算和人工处置的业务结果必须一致，技术投影可以不同。它不是任一现有后端的抽象，也不以多个实现当前共同具备的能力为上限。完整目标通过 docs/iterations/ 中的垂直切片逐步交付，不要求第一版一次实现本文全部能力。

阅读和维护时按以下职责分工：

| 文档 | 负责回答的问题 |
|---|---|
| [业务总览](overview.md) | 业务愿景、上下文边界和真源导航是什么？ |
| 本文 | 学习版本次必须实现什么，哪些不做，以及本地演示的可配置 policy 是什么？ |
| [Reference Backend Contract](reference-backend-contract.md) | 领域对象、状态、命令、查询和流程如何统一？ |
| [生命周期](lifecycle.md) | 支付到结算的状态与跨域推进如何发生？ |
| [规则与不变量](rules.md) | 带 `PAY-BR-*` 编号的不可违背规则是什么？ |
| [Shared Backend Acceptance Scenarios](../acceptance/scenarios.md) | 两个后端共同执行哪些 `PAY-AC-*` 黑盒业务场景？ |
| [追踪矩阵](../traceability.yaml) | 规则与场景如何映射、目前处于什么状态？ |

本文和 [Reference Backend Contract](reference-backend-contract.md) 共同组成学习版契约。本文不重复字段和状态机全文；具体对象与操作以 Backend Contract 为准。

## 2. 本次必须实现

以下十类能力是学习版本次完整迭代的最低业务范围。它们可在单进程、内存运行时完成，但不得因不做生产可靠性而删减业务语义。

1. 创建支付意图，建立独立支付尝试，记录渠道受理和渠道结果，并查询支付最终状态。
2. 对同一支付支持多个 attempt；为重复、冲突、迟到、未知引用、未知结果和多个成功结果提供可查询的稳定处置。多个成功结果最多只接受一个支付成功事实。
3. 申请退款，建立独立退款尝试，处理渠道退款结果，并执行退款预算的预占、保持、释放和确认。
4. 为支付、退款、`ReconciliationRun`、结算单和人工核对事项提供权威列表、筛选和稳定分页。中文“对账批次”只是 `ReconciliationRun` 的展示称呼，不是并列 API 资源。
5. 保存权威账单、不可变账单 revision、对账运行和重跑、差异、差异处置及补录确认事实。
6. 完成结算准备、纳入/排除项、确认冻结、执行、结果未知、失败、成功、作废和替代的完整流程。
7. 可通过 `paymentId` 查询支付、attempt、渠道回执和结果、退款、对账、结算、通知与人工操作的完整轨迹。
8. 统一精确金额、稳定身份、业务幂等、`OperationReceipt`、`Operation`、`readAfter`、`ApiError` 和资源最终性语义。
9. 通过 reference/sandbox 渠道、账单提供器、结算执行器、逻辑时钟和固定 fixture，形成可重复的本地业务闭环。
10. 两个后续参考后端可以用相同场景 ID、fixture、reference policy 和规范化观察结果，执行同一套黑盒验收。

### 2.1 内存学习版仍必须保留的业务约束

运行时不持久化不等于可以忽略下列事实和约束。只要一次本地运行仍在继续，就必须可以观察并验证：

- 相同幂等命令的重放返回原 operation，冲突 payload 不产生新副作用；
- 渠道通知会被去重，且冲突、迟到、未知引用和未知结果保留为可查询收件或人工核对事项；
- 一笔支付的多个成功结果只产生一次被接受的支付成功事实；
- 并发退款受可退款预算约束，预占、释放与确认各只发生一次；
- 未决且影响资金事实的对账差异阻断结算；
- 结算范围唯一，确认后冻结构成，执行未知时禁止换身份重复执行；
- 每次人工处置都保留 `actorId`、原因、证据与记录时间；
- 当前运行期间，按 `paymentId` 可查询完整业务轨迹。

## 3. 明确非目标

本次不交付下列能力，也不得将未交付误写为已经具备生产保证：

- 登录、JWT、OIDC、真实 RBAC、双人授权；
- 生产级商户租户隔离。学习版仍保留 `merchantId` 作为业务字段、范围约束和筛选条件；
- 数据库持久化、重启恢复、历史数据迁移；
- 持久化 Outbox/Inbox、跨进程 exactly-once、多实例 scheduler lease；
- 生产 API Gateway、正式 CORS/CSRF、限流和 TLS 配置；
- Secret Manager、真实渠道证书、真实资金移动；
- 生产监控、SLA、长期审计留存和数据脱敏体系；
- 旧 API 版本兼容、弃用周期和迁移 facade；
- 对任一后端、前端或外部系统的实现、部署或验收状态作出声明。

## 4. 后续生产强化

生产强化是在不改变本契约业务语义的前提下增加能力。它至少包括真实身份认证、权限判断和双人授权；生产级租户隔离；持久化与重启恢复；持久化消息可靠性、跨进程幂等和多实例调度；生产网络与安全配置；密钥和渠道证书管理；真实资金执行；可观测性、SLA、长期审计与脱敏；以及 API 演进和迁移策略。

学习版已要求保留的 `merchantId`、`actorId`、原因、证据、幂等身份和完整轨迹，是生产强化可以建立其上的业务输入与事实，不表示学习版已经提供认证、授权或持久化保证。

## 5. Reference Policy

`ReferencePolicy` 集中提供期限、阈值、费率、重试次数、业务时区与分页限制。每个共享验收场景必须显式使用或覆盖 policy；未声明覆盖时，完整采用下列本地演示默认值，并把这组默认值作为场景的显式验收输入记录。两个后端在同一场景中使用相同值和逻辑时钟，不得各自选择隐含默认值。参数化让学习者能够验证边界条件，不意味着下列默认值是生产政策、风险政策或真实渠道政策。

| 参数 | 本地演示默认值 | 本地行为 |
|---|---:|---|
| `businessTimezone` | `Asia/Shanghai` | 计算支付到期、对账日和结算周期边界 |
| `enabledCurrencies` | `[CNY]` | 契约使用 ISO 4217；演示仅启用人民币 |
| `paymentExpiry` | `PT30M` | 无未决 attempt 的支付到期后可关闭 |
| `unknownResultReviewAfter` | `PT5M` | 支付、退款、结算未知结果在逻辑时间到达后建立人工核对事项 |
| `operationPollRetryAfterMs` | `100` | `POLL` 的建议查询间隔（毫秒） |
| `operationObservationTimeout` | `PT30S` | 限制一次观察；超时不改变 operation 或领域结果 |
| `refundWindow` | `P30D` | 超期退款申请默认同步拒绝 |
| `maxRefundAttempts` | `2` | 仅限制演示中的渠道退款重试次数，不改变预算守恒 |
| `billReadMaxAttempts` | `3` | 用同一账单/信号身份读取的最大次数 |
| `billReadBackoff` | `PT1M` | 账单重试的逻辑时钟间隔，不要求真实等待 |
| `feeRate` | `0.006` | 支付成功时快照的手续费率 |
| `roundingMode` | `HALF_UP` | 金额按币种最小单位舍入 |
| `merchantNotificationMaxAttempts` | `3` | 同一通知身份和内容的最大尝试次数 |
| `negativeSettlementPolicy` | `MANUAL_REVIEW_NO_AUTO_EXECUTION` | 负结算额进入人工核对，不自动执行或抵扣 |
| `largeRefundReviewThreshold` | `null` | 演示默认不启用金额阈值复核 |
| `defaultPageSize` / `maxPageSize` | `20` / `100` | 所有权威列表的默认值与上限 |

同商户订单号使用固定学习版策略：支付仍活动或已经成功时，拒绝创建新支付；前一支付已经明确失败或关闭后，可以使用新的幂等键创建新的支付意图。

任何后端都可以为本地实验覆盖上述值，但必须将实际使用的 policy 与 fixture 一起纳入验收输入。不得把 policy 覆盖后的局部行为推断为生产适用性。

## 6. 本地闭环与共同验收

reference/sandbox 执行器是业务确定性的测试边界，不是真实支付基础设施：

- reference channel 按固定脚本受理、成功、失败或未知，并可注入重复、迟到、冲突、验真失败和未知引用结果；
- reference bill provider 发布不可变 revision、可模拟暂不可读，并为相同 fixture 返回相同账单身份和记录；
- reference settlement executor 按稳定 execution identity 返回成功、失败或未知；同 identity 重放不得产生第二次资金效果；
- 逻辑时钟、policy 和 fixture 共同决定可观察的本地结果，干净运行时的重复执行必须得到相同结果。

[Shared Backend Acceptance Scenarios](../acceptance/scenarios.md) 是唯一的共同黑盒场景集。两个后续参考后端允许适配自己的路由和序列化，但不得改变规范化命令、查询、状态、错误码、关联、排序或副作用。比较使用场景别名而非随机内部 ID 的字面值。

本模板的 [追踪矩阵](../traceability.yaml) 当前所有条目都保持 `planned`：本文档冻结不构成任一后端已经实现或通过验收的证据。实现证据应保存在相应后端的验证环境中，待审查后再按受控流程更新追踪状态。
