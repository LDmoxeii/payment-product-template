# 支付参考项目学习版统一业务契约

## 1. 能力定位

本能力定义 `payment-product-template` 作为 WOW 与 CAP4K 两个支付参考后端共同遵守的业务真源。目标是让两个后端在不同框架中实现同一套完整支付业务，并由同一套黑盒业务场景验证等价结果。

该契约是 Reference Learning Profile，不是生产部署基线：允许后端在单进程内存中实现，但不得因此删除业务幂等、并发退款预算、渠道结果去重与冲突、多 attempt 单一成功、对账阻断、结算冻结和完整轨迹。数据库可靠性、跨进程消息可靠性、安全基础设施和生产运维能力属于后续生产强化。

归档该 change 只表示契约已冻结；WOW、CAP4K 及任何前端的实现状态仍未知。`traceability.yaml` 中所有目标均保持 `planned`。

Scenario: Profile 明确学习版与生产强化边界

- GIVEN 读者查看 Reference Learning Profile
- WHEN 比较本次必须实现、明确非目标和后续生产强化
- THEN 十类必须业务能力均有归属，内存边界不会被解释为删除业务语义，且任何本地默认值都标明不是生产政策

## 2. 真源布局与追踪

### 2.1 权威文档职责

- `docs/business/reference-learning-profile.md`：学习版定位、范围、非目标、后续生产强化和 reference policy。
- `docs/business/reference-backend-contract.md`：统一领域对象、状态、命令、查询、通用数据类型和完整业务流程。
- `docs/business/overview.md`：业务愿景、上下文边界和文档导航概览，不重复两份新契约全文。
- `docs/business/glossary.md`：统一术语。
- `docs/business/lifecycle.md`：支付到结算的跨域流程和状态变化。
- `docs/business/rules.md`：带稳定 PAY-BR 编号的不变量。
- `docs/acceptance/scenarios.md`：唯一 Shared Backend Acceptance Scenarios 真源，包含全部 PAY-AC。
- `docs/traceability.yaml`：PAY-BR 与 PAY-AC 的唯一机器可读映射和状态词表。

不得新增另一套与 `business`、`acceptance`、`traceability` 平行的业务文档树。现有编号不得重用；改变规则或场景时必须同步追踪矩阵。

Scenario: 既有编号与新增契约共同可追踪

- GIVEN 仓库已有 PAY-BR 与 PAY-AC
- WHEN 统一契约补充新规则与场景
- THEN 旧编号保持稳定、有效映射被保留并扩展、新编号具有唯一 anchor 和 source，全部状态保持 `planned`

## 3. Reference Learning Profile

### 3.1 本次必须实现

1. 支付意图创建、独立支付尝试、渠道受理、渠道结果和最终状态查询。
2. 支付多 attempt，以及重复、冲突、迟到、未知引用、未知结果和多个成功结果的明确处置。
3. 退款申请、独立退款尝试、渠道退款结果及退款预算的预占、保持、释放和确认。
4. 支付、退款、`ReconciliationRun`、结算单、人工核对事项的权威列表、筛选和稳定分页；“对账批次”只作中文展示称呼。
5. 权威账单、不可变 revision、`ReconciliationRun` 与重跑、差异、处置和补录确认事实。
6. 结算准备、纳入/排除项、确认冻结、执行、未知、失败、成功、作废和替代。
7. 通过 `paymentId` 查询支付、尝试、回执、退款、对账、结算、通知和人工操作完整轨迹。
8. 精确金额、稳定身份、业务幂等、`OperationReceipt`、`Operation`、`readAfter`、`ApiError` 和统一最终性。
9. reference/sandbox 渠道、账单提供器和结算执行器完成可重复本地闭环。
10. 两个后端能够运行同一套黑盒业务验收场景。

### 3.2 明确非目标与后续生产强化

本次不要求登录、JWT、OIDC、真实 RBAC、双人授权、生产级租户隔离、数据库持久化、重启恢复、历史迁移、持久化 Outbox/Inbox、跨进程 exactly-once、多实例 lease、生产网关与安全配置、Secret Manager、真实渠道证书、真实资金移动、生产监控与 SLA、长期审计/脱敏、旧 API 兼容与迁移 facade。

后续生产强化必须在不改变本契约业务语义的前提下补充上述能力。`merchantId`、`actorId`、原因、证据、幂等身份和业务轨迹在学习版仍是必需字段；“不做生产安全/可靠性”不得用于删除它们。

### 3.3 Reference policy

所有期限、阈值、费率和重试次数均通过 `ReferencePolicy` 提供，不固化为生产政策。黑盒场景显式读取或覆盖 policy，两个后端在同一场景中使用相同值。

本地演示默认值：

| 参数 | 默认值 | 学习版行为 |
|---|---:|---|
| `businessTimezone` | `Asia/Shanghai` | 决定支付到期、对账日和结算周期边界 |
| `enabledCurrencies` | `[CNY]` | 契约仍支持 ISO 4217 表达，本地仅启用人民币 |
| `paymentExpiry` | `PT30M` | 仅无未决 attempt 的支付在到期后可关闭 |
| `unknownResultReviewAfter` | `PT5M` | 支付、退款、结算的未知结果创建人工核对事项；使用逻辑时钟 |
| `operationPollRetryAfterMs` | `100` | `POLL` 模式的本地建议轮询间隔 |
| `operationObservationTimeout` | `PT30S` | 只限制一次客户端/验收观察，不改变 operation 或领域结果 |
| `refundWindow` | `P30D` | 超期申请默认拒绝 |
| `maxRefundAttempts` | `2` | 仅控制本地演示重试，不改变预算守恒 |
| `billReadMaxAttempts` | `3` | 每次使用同一账单/信号身份 |
| `billReadBackoff` | `PT1M` | 使用逻辑时钟，不要求真实等待 |
| `feeRate` | `0.006` | 支付成功时快照 |
| `roundingMode` | `HALF_UP` | 舍入到币种最小单位 |
| `merchantNotificationMaxAttempts` | `3` | 使用同一通知身份和内容 |
| `negativeSettlementPolicy` | `MANUAL_REVIEW_NO_AUTO_EXECUTION` | 保留完整构成，不自动执行或自动抵扣 |
| `largeRefundReviewThreshold` | `null` | 本地默认不启用金额阈值复核；真实风险政策属于生产强化 |
| `defaultPageSize` / `maxPageSize` | `20 / 100` | 所有权威列表一致 |

同商户订单号策略固定为：存在活动或成功支付时拒绝新支付；前一支付明确失败或关闭后，允许使用新的幂等键创建新的支付意图。

Scenario: Reference policy 可覆盖且结果确定

- GIVEN 两个后端获得相同 policy、fixture 与逻辑时钟
- WHEN 覆盖任一期限、阈值、费率或重试参数并执行同一场景
- THEN 两端按覆盖值产生相同业务观察结果，文档不把默认值描述为生产政策

## 4. 通用数据与 API 语义

### 4.1 Money、身份与时间

`Money` 的 JSON 表示固定为：

```json
{ "currency": "CNY", "amountMinor": "10000" }
```

- `currency` 为大写 ISO 4217 代码；`amountMinor` 为十进制整数串。
- 所有计算在最小单位完成，不得使用二进制浮点。
- 金额修改必须创建新业务意图，不能改写既有事实。

所有领域 ID 都是不透明、稳定、非空字符串。跨对象只使用稳定 ID 引用。时间使用 RFC 3339；外部事实同时保留 `occurredAt` 与 `recordedAt`，业务日期按 `businessTimezone` 计算。

### 4.2 幂等与 OperationReceipt

命令幂等作用域为 `merchantId + commandType + idempotencyKey`。规范化业务 payload 相同的重放返回同一资源和同一 `operationId`，并将 `idempotentReplay` 置为 `true`；payload 冲突返回 `IDEMPOTENCY_CONFLICT`，不得产生新资源或副作用。

同步参数校验、幂等冲突和当前即可判定的业务规则拒绝统一返回 `ApiError`，不得同时返回 `OperationReceipt`，也不得创建 operation。只有命令已进入业务处理时才返回：

```text
OperationReceipt {
  operationId, commandType, resourceType, resourceId?,
  acceptanceStatus, acceptedAt, idempotentReplay,
  correlationId, readAfter
}
```

`acceptanceStatus` 只包含 `ACCEPTED`、`ALREADY_ACCEPTED`。相同幂等命令重放返回原 `operationId` 和 `ALREADY_ACCEPTED`；受理只说明命令进入业务处理，不等于 operation 成功，也不等于支付、退款或结算的最终业务成功。`OperationReceipt` 不包含 `REJECTED`。

### 4.3 Operation 读取与收敛

每个 receipt 对应一个可通过 `operationId` 稳定查询的 `Operation`：

```text
Operation {
  operationId, commandType, status, finality,
  acceptedAt, updatedAt, resourceType, resourceId?,
  resourceUrl?, result?, error?, reviewId?
}

ReadAfter {
  mode, operationUrl, resourceUrl?, retryAfterMs
}
```

`Operation.status` 为 `ACCEPTED | PROCESSING | SUCCEEDED | FAILED | REVIEW_REQUIRED`：

- `ACCEPTED`、`PROCESSING` 的 operation finality 为 `NON_FINAL`，客户端按 `readAfter.retryAfterMs` 查询 `operationUrl`；
- `SUCCEEDED`、`FAILED`、`REVIEW_REQUIRED` 是 operation 查询的轮询终止状态；
- `SUCCEEDED` 表示本次命令效果已经完成且 `resourceUrl` 可读，不代表关联支付、退款或结算已经达到业务终态；资源自己的 `finality` 仍单独返回；
- `FAILED` 只表示命令受理后异步处理失败，`error` 保存符合 `ApiError` 结构的稳定业务原因；它不是 rejected receipt；
- `REVIEW_REQUIRED` 表示 operation 已停止自动收敛，并返回稳定 `reviewId` 与当前资源引用。

`readAfter.mode`：

- `READ_ONCE`：receipt 返回时资源已经可读，`resourceUrl` 必填、`retryAfterMs=0`；客户端可以直接读取一次，也可查询 operation；
- `POLL`：`operationUrl` 必填，`resourceUrl` 在资源身份已分配时提供；客户端先按建议间隔查询 operation，直到三个终止状态之一。

已受理 operation 对应的资源 Projection 暂不可见时，读取 `resourceUrl` 必须返回 `ApiError(code=RESOURCE_NOT_READY, retryable=true)`，并在 details 中提供 `operationId` 与 `retryAfterMs`；不得返回业务 `NOT_FOUND`。本地共享验收以 `operationObservationTimeout=PT30S` 结束一次观察并报告 `OBSERVATION_TIMEOUT`，该观察结果不修改 operation 或领域资源、不等于支付/退款/结算失败，之后仍可用同一 `operationId` 继续查询。

### 4.4 ApiError

错误统一表示为：

```text
ApiError { code, message, details, correlationId, retryable }
```

稳定错误码至少包含：`VALIDATION_ERROR`、`NOT_FOUND`、`RESOURCE_NOT_READY`、`IDEMPOTENCY_CONFLICT`、`BUSINESS_CONFLICT`、`INVALID_STATE_TRANSITION`、`REFUND_BUDGET_EXCEEDED`、`UNRESOLVED_RECONCILIATION_DIFFERENCE`、`SETTLEMENT_SCOPE_CONFLICT`、`RESULT_UNKNOWN_REEXECUTION_FORBIDDEN`、`INVALID_CURSOR`、`REFERENCE_EXECUTOR_UNAVAILABLE`。

业务拒绝使用可判定错误码，不通过 2xx receipt 伪装为成功；传输层状态码可由投影适配，但两个后端的业务 code、details 关键字段和副作用必须一致。

### 4.5 最终性

所有可查询资源同时提供 `status` 与：

- `NON_FINAL`：仍可由正常自动流程推进；
- `FINAL`：业务结果已确定，迟到结果只能追加证据，不能回退事实；
- `REVIEW_REQUIRED`：自动推进暂停，必须通过带操作人、原因和证据的人工处置收敛。

领域状态与最终性分离。例如支付保持 `SUCCEEDED`，迟到失败可把最终性标记为 `REVIEW_REQUIRED`，但不得把状态回退为失败。

Scenario: 通用命令契约区分受理与最终结果

- GIVEN 相同的创建命令和幂等键
- WHEN 首次执行、相同 payload 重放、冲突 payload 重放及可同步判定的业务规则拒绝
- THEN 首次返回 `ACCEPTED`，相同重放引用同一 operation 并返回 `ALREADY_ACCEPTED`；冲突和同步业务拒绝只返回 `ApiError` 且不创建 operation；receipt 不得被当作 operation 或领域最终成功

Scenario: 已受理 operation 通过统一协议收敛

- GIVEN 命令已经返回 `POLL` readAfter，但资源 Projection 暂不可见
- WHEN 客户端直接读取资源并随后按 operationUrl 轮询
- THEN 资源读取返回可重试 `RESOURCE_NOT_READY` 而不是业务 `NOT_FOUND`；operation 最终返回 `SUCCEEDED`、`FAILED` 或 `REVIEW_REQUIRED`，并提供资源、错误或 review 引用

Scenario: Operation 观察超时不产生业务失败

- GIVEN operation 在本次观察窗口内持续为 `ACCEPTED` 或 `PROCESSING`
- WHEN 客户端达到 `operationObservationTimeout`
- THEN 只报告 `OBSERVATION_TIMEOUT`，operation 和领域资源不被改为失败，客户端可继续使用同一 `operationId` 查询

Scenario: Money、ApiError 与最终性跨后端一致

- GIVEN 相同金额、状态冲突和非法 cursor 输入
- WHEN 分别请求两个后端
- THEN 两端使用相同 Money 表示、业务错误码与最终性语义，且不产生未声明副作用

## 5. 权威查询、筛选与稳定分页

权威列表必须覆盖支付、退款、`ReconciliationRun`、结算单和人工核对事项。各列表至少支持 `merchantId`、状态/最终性、稳定领域 ID、`createdFrom/createdTo`；领域列表再支持相应的订单号、paymentId、渠道、币种、对账日、周期和 review type。“对账批次”只可作为 `ReconciliationRun` 的中文展示称呼，不得定义并列的 Batch API 资源。

统一页面：

```text
Page<T> { items, nextCursor, pageSize }
```

- 默认按 `sortTime DESC, id DESC`；`sortTime` 在各列表中明确定义且创建后不可变。
- cursor 为不透明字符串，绑定查询筛选、排序和最后一项复合键；改变筛选使用旧 cursor 返回 `INVALID_CURSOR`。
- 默认页大小 20、最大 100；列表资源不物理删除，逻辑关闭、作废或替代只改变状态并保留稳定排序键。
- 相同筛选下，后续页只读取复合键严格小于上一页末项 `(sortTime,id)` 的项目；这些在游标生成前已存在的项目不得重复或遗漏。
- 翻页期间新增且排序更靠前的记录不回填 cursor 后续页；新一次无 cursor 查询才能看到这些记录。
- 学习版不要求跨请求保持数据库级快照，也不定义或要求 snapshot token；稳定性只依赖不可变 keyset、非物理删除和筛选绑定 cursor。
- 详情查询返回资源、关联 attempt/结果摘要和最终性；列表不是从事件日志临时猜测当前状态。

Scenario: 权威列表筛选和游标稳定

- GIVEN 至少跨两个商户、多个状态和相同时间戳的记录
- WHEN 按筛选条件以小页大小遍历列表，并在首屏之后新增更靠前记录
- THEN 既有结果按 `sortTime,id` 稳定遍历且无重复遗漏，新增更靠前记录不回填后续页，跨筛选复用 cursor 被拒绝，且不需要 snapshot token

## 6. 支付契约

### 6.1 领域对象

- `PaymentIntent`：`paymentId, merchantId, merchantOrderId, amount, status, finality, expiresAt, createdAt, succeededAt?`。
- `PaymentAttempt`：`attemptId, paymentId, channelId, status, channelTransactionId?, createdAt, submittedAt?, acceptedAt?, completedAt?`。
- `ChannelSubmissionReceipt`：一次向渠道提交的稳定回执，记录 submission identity、渠道受理码和接收时间；受理不等于成功。
- `ChannelResultReceipt`：每次原始结果收件，包含 notification/result identity、验真结论、业务结果、发生/接收时间和 disposition。
- `PaymentSuccessFact`：一笔支付最多一份被接受的成功事实。
- `ManualReviewItem`：迟到、冲突、未知引用、多个成功等需处置事项。

`PaymentIntent.status`：`PAYABLE | PROCESSING | RESULT_UNKNOWN | SUCCEEDED | FAILED | CLOSED`。

`PaymentAttempt.status`：`CREATED | SUBMITTED | ACCEPTED | RESULT_UNKNOWN | SUCCEEDED | FAILED | REJECTED`。

渠道结果 disposition：`ACCEPTED | DUPLICATE | REJECTED_INVALID | UNKNOWN_REFERENCE | LATE | CONFLICTING`；结果 outcome：`SUCCESS | FAILURE | UNKNOWN`。所有收件保留，只有 `ACCEPTED` 可产生一次正常状态效果。

### 6.2 命令与查询

统一命令至少包含：创建支付意图、创建支付 attempt、提交 attempt 到 reference channel、接收/注入渠道结果、关闭到期支付、处置人工核对。统一查询至少包含支付详情、attempt/回执/结果集合、最终状态和权威支付列表。

允许一笔支付有多次独立 attempt；支付成功后禁止创建新 attempt。失败 attempt 不自动使支付整体失败；仍有可重试条件时支付回到 `PAYABLE`。存在在途或未知 attempt 时再次创建 attempt 必须显式记录风险原因，并让相关交易在结果收敛前不可自动结算。

第一个可接受成功创建唯一 `PaymentSuccessFact`。第二个不同 attempt 的有效成功不创建第二份收入，结果标为 `CONFLICTING`，创建人工核对事项并阻断结算。关闭/失败后的迟到成功不自动覆盖原终态；经人工补录确认后才能追加新的确认事实。

Scenario: 多支付 attempt 最多形成一次成功事实

- GIVEN 同一支付存在两个独立在途 attempt
- WHEN 两个 attempt 分别返回经验证的成功结果
- THEN 第一个形成唯一成功事实，第二个标记冲突并创建人工核对事项，支付收入只计算一次且结算被阻断

Scenario: 重复、未知、迟到和未知引用结果均可查询

- GIVEN 支付已存在已知 attempt 或已进入终态
- WHEN 收到重复结果、`UNKNOWN` 结果、关闭后的成功、无法关联 attempt 的结果或验真失败结果
- THEN 每次收件均保留且具有明确 disposition，只有合法首次结果产生状态效果，其余按契约进入等待、拒绝或人工核对

## 7. 退款契约

### 7.1 领域对象与预算

- `Refund`：稳定退款申请，关联 `paymentId`、商户退款号、Money、状态和最终性。
- `RefundAttempt`：一次独立渠道退款过程，拥有 attempt ID、渠道退款号、提交回执和结果收件。
- `RefundBudget`：`originalAmount, succeededAmount, reservedAmount, availableAmount`，四者同币种且可查询。

`Refund.status`：`REQUESTED | PROCESSING | RESULT_UNKNOWN | SUCCEEDED | FAILED | REJECTED`。

`RefundAttempt.status`：`CREATED | SUBMITTED | ACCEPTED | RESULT_UNKNOWN | SUCCEEDED | FAILED | REJECTED`。

接受退款申请时原子预占一次预算；命令重放不得重复预占。attempt 的可重试失败在仍允许重试时不释放预算；退款整体 `FAILED/REJECTED` 时只释放一次；`SUCCEEDED` 时预占只转换为成功金额一次；`RESULT_UNKNOWN` 或 `REVIEW_REQUIRED` 继续占用。

始终满足：

```text
succeededAmount + reservedAmount <= originalAmount
availableAmount = originalAmount - succeededAmount - reservedAmount
```

渠道退款结果使用与支付相同的验真、去重、迟到、冲突、未知引用和收件留痕语义。成功退款不可回退；后到冲突结果创建核对事项。

Scenario: 并发退款只预占可用预算

- GIVEN 可退款余额 60.00 元
- WHEN 两笔 40.00 元退款并发申请
- THEN 最多一笔被受理和预占，另一笔返回 `REFUND_BUDGET_EXCEEDED`，预算任意时刻不为负

Scenario: 退款 attempt 结果驱动预算一次性转换

- GIVEN 一笔退款已预占预算并产生独立 attempt
- WHEN attempt 依次经历相同结果重放、未知、明确失败或成功
- THEN 重放无重复效果，未知继续占用，整体失败释放一次，成功从预占转成功一次，冲突结果只追加证据和核对事项

## 8. 权威账单与对账契约

### 8.1 领域对象

- `AuthoritativeBill`：渠道账单稳定身份与当前权威 revision 指针。
- `BillRevision`：以 `(channelId, billId, revision)` 唯一、内容不可变，包含账单范围、完整性、记录与原始证据引用。
- `ReconciliationRun`：一次针对明确 bill revision 和范围的运行实例，可重跑、可查询。
- `ReconciliationDifference`：稳定差异，包含类别、阻断性、关联 payment/refund 与双方证据。
- `DifferenceDisposition`：追加式处置，包含 `actorId, reason, evidenceRefs, decidedAt, outcome`。
- `FactConfirmation`：基于已核实账单证据形成的补录确认事实，不改写原平台或渠道记录。

`ReconciliationRun.status`：`PENDING | FETCHING_BILL | RUNNING | ACTION_REQUIRED | COMPLETED | FAILED`。同一 revision 的并发相同触发使用稳定 identity 或返回 `ALREADY_ACCEPTED`；不同 run 均保留，但每个范围/revision 只有一个 `effectiveRun`。

`ReconciliationRun` 是对账权威列表、详情、状态查询和重跑命令的唯一主资源。`AuthoritativeBill` 与 `BillRevision` 是 run 的输入和证据，可独立查询其内容与 revision 链，但不代表另一种对账执行资源；“对账批次”只作为 `ReconciliationRun` 的中文展示称呼。

更高 revision 可成为当前权威版本；较低或迟到 revision 不得回退。账单暂不可读产生可诊断失败并使用同一信号身份按 policy 重试。对账重跑不得复制有效差异；原始平台事实、账单 revision、run 结果和处置分别保存。

影响状态、金额或币种的未决差异阻断结算。补录确认必须携带操作人、原因和证据，先形成独立确认事实，再按规则影响支付/退款；渠道单边不得自动变成支付成功。

Scenario: 账单 revision 单调收敛且 run 可重跑

- GIVEN 同一 billId 的 revision 1 已完成对账
- WHEN revision 2 到达并重跑，随后 revision 1 的信号迟到
- THEN revision 2 保持当前权威版本，各 run 可区分且只有一个当前有效结论，旧版本不回退也不被删除

Scenario: 差异处置与补录确认追加事实

- GIVEN 渠道单边或状态差异阻断结算
- WHEN 人工动作提交 actor、原因和证据并确认补录或不影响结算
- THEN 原始双方记录和初始差异保持不变，新增处置及可追踪确认事实，阻断只按明确结论解除

## 9. 结算契约

### 9.1 领域对象与状态

- `Settlement`：按 `merchantId + currency + period` 唯一的有效结算聚合。
- `SettlementItem`：对每个候选事实记录 `INCLUDED` 或 `EXCLUDED`、金额影响、reasonCode 与来源引用。
- `SettlementExecution`：稳定 execution ID、提交回执、结果收件与最终性。
- `SettlementReplacement`：作废单与替代单的双向引用、原因、操作人和证据。

`Settlement.status`：`PREPARING | READY_FOR_CONFIRMATION | CONFIRMED | EXECUTING | RESULT_UNKNOWN | EXECUTION_FAILED | SETTLED | VOIDED | REPLACED`。

准备阶段枚举候选事实并对每项明确纳入或排除。未决阻断差异、未确认支付/退款、已被结算的事实必须排除并给 reasonCode。确认后冻结 scope、items、金额和版本；后到事实进入后续周期调整。

执行使用稳定 execution ID。明确失败可在同一结算单上按 policy 和显式命令重试并创建新的 attempt identity，但不得伪造新结算范围；结果未知时禁止新 identity 或替代单重复付款，必须先核对原执行。成功只形成一次结算事实；迟到失败不回退成功。

作废只能发生在尚未形成成功资金事实且满足明确规则时，必须记录 actor、原因和证据。替代单只能引用已作废单，保持范围唯一和双向关系；不得用替代规避未知执行结果。

Scenario: 结算准备记录所有纳入与排除

- GIVEN 周期内同时存在合格交易、未决差异交易和已结算交易
- WHEN 准备结算
- THEN 每个候选事实均形成 included/excluded item，排除项有稳定原因，净额只由纳入项计算且可回溯

Scenario: 结算确认冻结并处理成功失败未知

- GIVEN 结算已确认并冻结
- WHEN reference executor 返回成功、明确失败或未知
- THEN 成功只形成一次事实，失败保留诊断并允许受控重试，未知创建核对事项且禁止换身份重付，冻结构成不被改写

Scenario: 作废与替代保持范围唯一

- GIVEN 未成功执行的结算满足作废条件
- WHEN 带 actor、原因和证据作废并创建替代单
- THEN 原单与替代单双向可查，同一范围仍只有一份有效结算，未知执行中的单据不能被替代

## 10. 人工核对、通知与完整轨迹

`ManualReviewItem` 至少包含 `reviewId, type, status, relatedResourceRefs, blockingScopes, actorId?, reason?, evidenceRefs, createdAt, resolvedAt?`。学习版不验证 actor 的真实身份或权限，但所有处置命令必须提交 `actorId`、非空原因和证据引用；真实 RBAC、双人授权和长期审计留存属于生产强化。

`MerchantNotification` 与每次 delivery attempt 可查询，使用稳定 notification ID 和相同内容重试。学习版只要求当前运行期间的通知意图、尝试和结果轨迹；不承诺持久化 Outbox、重启恢复或跨进程 exactly-once。结算首次成功事实与通知意图在当前单进程运行期间必须原子可见。

按 `paymentId` 的 `TimelineEntry`：

```text
TimelineEntry {
  eventId, category, occurredAt, recordedAt,
  relatedResourceRefs, outcome, actorId?, reason?, evidenceRefs
}
```

轨迹必须覆盖：支付创建与幂等重放、每个 payment attempt、渠道提交回执与每次结果收件、退款及 refund attempt、退款预算变化、商户通知、权威账单/revision、对账 run/差异/处置/确认事实、结算 item/execution、人工核对和人工动作。按 `recordedAt ASC, eventId ASC` 稳定排序，同时保留外部 `occurredAt`。

Scenario: 人工动作有责任字段但不伪装授权能力

- GIVEN 迟到成功、补录确认、解除结算阻断或结算作废待处理
- WHEN 未提供 actor、原因或证据，或完整提交处置
- THEN 缺字段时业务拒绝且无副作用，完整提交时追加处置记录；契约不宣称已验证真实权限或双人授权

Scenario: paymentId 轨迹覆盖完整闭环

- GIVEN 一笔支付经历多个 attempt、退款、通知、账单/对账、结算和人工处置
- WHEN 按 paymentId 查询轨迹
- THEN 所有关联回执、结果、预算变化、处置与执行按稳定记录时间排序可见，金额和身份可端到端核算

## 11. Reference/sandbox 执行器

### 11.1 Reference channel

reference channel 接受确定性的场景脚本：`REJECT_ON_SUBMIT`、`ACCEPT_THEN_SUCCESS`、`ACCEPT_THEN_FAILURE`、`ACCEPT_THEN_UNKNOWN`、`NO_RESULT`，并允许显式注入重复、迟到、冲突、验真失败和未知引用结果。相同 submission/result identity 重放返回相同 channel identity，不产生第二份业务效果。

### 11.2 Reference bill provider

bill provider 允许发布不可变 bill revision、声明可用、配置暂不可读次数、返回确定记录集及发布更高 revision。相同 fixture 产生相同 bill/revision/record identity。

### 11.3 Reference settlement executor

settlement executor 按 execution identity 返回 `SUCCESS`、`FAILURE` 或 `UNKNOWN`，并支持同 identity 重放与后续结果收敛。同一 identity 的重放不得产生第二次资金效果；UNKNOWN 不得自动变为失败或允许新 identity 重付。

三类执行器、逻辑时钟和 fixture 只用于本地学习与黑盒验收，不代表真实协议、证书、网络、资金移动或生产可靠性。

Scenario: 相同 sandbox fixture 可重复闭环

- GIVEN 干净运行时、固定逻辑时钟、相同 policy 和相同执行器脚本
- WHEN 完成支付、退款、账单对账和结算闭环两次
- THEN 每次运行产生相同业务状态、错误码、关联结构和断言结果，同时运行间数据不要求持久化

## 12. Shared Backend Acceptance Scenarios

现有 `docs/acceptance/scenarios.md` 是唯一共同场景集。每个新增场景使用稳定 PAY-AC ID，描述 Given/When/Then 的业务输入与可观察结果，不包含框架、数据库、类名或内部架构。

共同执行协议要求：

- WOW 与 CAP4K 使用相同场景 ID、fixture、reference policy、逻辑时钟和 reference executor 脚本；
- 允许各后端用 adapter 映射自己的路由和序列化，但规范化命令、查询和观察模型相同；
- 比较稳定业务字段、状态、错误码、关联、排序和副作用，不比较随机内部 ID 的字面值；通过场景别名引用建立对应关系；
- 每个场景从干净运行时开始，或使用契约定义的隔离 fixture；
- 验收输出必须逐场景记录 pass/fail 与证据，但这些证据保存在各后端验证仓库，不写回本模板作为已实现声明。

至少新增覆盖：通用 receipt/error/finality；operation readAfter、Projection 暂不可见和观察超时；支付 attempt 与异常结果；退款 attempt 与预算；五类权威列表稳定分页且不要求 snapshot token；账单 revision/`ReconciliationRun`/处置/确认；结算准备、纳入排除、执行失败/未知/成功、作废替代；完整 paymentId 轨迹；sandbox 可重复闭环；两后端共同执行协议。

Scenario: 两个后端执行同一场景而不分叉语义

- GIVEN WOW 与 CAP4K 各自完成本契约实现
- WHEN 使用相同场景包执行共同黑盒验收
- THEN 相同 PAY-AC 的规范化业务观察结果一致；框架适配差异不改变状态、错误、排序、不变量或副作用

## 13. PAY-BR/PAY-AC 演进要求

实现阶段应：

1. 保留现有 PAY-BR-001..064 与 PAY-AC-001..088 的编号和仍有效断言；
2. 修订 PAY-BR-060/061、PAY-AC-080/086，使其在学习版只要求 merchant 业务范围与人工责任字段，不宣称真实认证授权或双人复核；
3. 修订 PAY-AC-088，使其只要求当前单进程运行期间成功事实与通知意图原子可见及稳定身份重试，不承诺持久化 Outbox/Inbox；
4. 从未占用区间新增规则，覆盖 Learning Profile、通用 API/operation 收敛/最终性、无 snapshot token 的权威列表分页、支付/退款 attempt 细化、账单 revision/`ReconciliationRun`、结算全流程、完整轨迹、reference sandbox 和共同验收；
5. 从 PAY-AC-090 起新增对应黑盒场景，并把现有仍有效 BR 追加映射到新的场景，而不是复制或替换旧场景；
6. 更新 `traceability.yaml` 的 requirements 与 acceptance，两类条目全部保持 `planned`。

Scenario: 文档冻结不被误报为后端实现

- GIVEN 统一契约、PAY-BR/PAY-AC 与追踪矩阵已经完成整理
- WHEN 查看 traceability 和 README
- THEN 所有目标仍为 `planned`，文档明确后续需由两个后端分别实现并在各自仓库提交证据
