# Reference Backend Contract

## 1. 目的、适用范围与一致性要求

本文冻结 `payment-product-template` 的框架无关后端业务契约。WOW 与 CAP4K 后续分别实现时，必须对相同命令、查询、状态、错误、排序和可观察副作用给出相同业务结果；路由、序列化适配、进程模型、框架和内部存储不属于契约。

本文与 [Reference Learning Profile](reference-learning-profile.md) 共同构成学习版真源。Profile 规定范围、非目标与可配置的 `ReferencePolicy`，本文定义其对象、操作和业务效果；[生命周期](lifecycle.md) 只给出跨域推进视图；带编号的不变量以 [规则与不变量](rules.md) 为准，共同黑盒场景以 [Shared Backend Acceptance Scenarios](../acceptance/scenarios.md) 为准。

学习版可以在单进程内存中实现，但当前运行期间必须完整保留本文定义的幂等、外部结果收件、退款预算、对账阻断、结算冻结、人工处置和轨迹。本文不要求认证、真实授权、生产级隔离、持久化、重启恢复、跨进程 exactly-once、真实渠道或真实资金移动，也不把这些非目标描述为已具备的保证。

## 2. 共同数据与资源语义

### 2.1 稳定身份、时间与关联

- 所有业务 ID 均为不透明、稳定、非空字符串。实现不得把数据库主键格式、UUID 字面值、路由路径或内部消息 ID 变成业务语义。
- `merchantId` 是每个商户侧命令、资源和权威列表的业务字段及筛选维度；它不表示学习版已经实现生产级租户隔离。
- 外部事实和人工动作同时区分 `occurredAt`（业务发生时间）与 `recordedAt`（平台记录时间）。两者使用 RFC 3339。没有外部发生时间的内部事实至少具有 `recordedAt`。
- 业务日、支付到期与结算周期边界使用 `ReferencePolicy.businessTimezone`；本地默认 `Asia/Shanghai`。同一场景的两个后端必须使用相同 policy 与逻辑时钟。
- 跨对象通过稳定 ID 引用，例如 `paymentId`、`attemptId`、`refundId`、`runId`、`settlementId`、`reviewId` 和 `operationId`。关联数组使用资源类型加 ID 的引用，不以嵌套副本取代权威资源。

### 2.2 Money

金额固定使用下列 JSON 值对象：

```json
{ "currency": "CNY", "amountMinor": "10000" }
```

- `currency` 为大写 ISO 4217 代码；学习版实际启用的币种由 `ReferencePolicy.enabledCurrencies` 决定。
- `amountMinor` 是十进制整数字符串，所有比较、汇总、费率和舍入均在币种最小单位执行，禁止二进制浮点。
- 需要为正的支付、退款和结算执行金额必须大于零；构成项可以按其业务方向表达正负影响，但不得混淆 Money 的币种。
- 已形成事实的金额和币种不可改写。修正必须以新的业务意图、差异处置、确认事实或替代资源追加，并保留原始引用。

### 2.3 状态与资源最终性

每个可查询的领域资源返回领域 `status` 与独立 `finality`：

| `finality` | 含义 |
|---|---|
| `NON_FINAL` | 正常自动流程仍可推进资源。 |
| `FINAL` | 当前业务结果已确定；迟到结果只能追加证据，不能回退已形成事实。 |
| `REVIEW_REQUIRED` | 自动推进暂停，必须经过带责任字段的人工处置才能收敛。 |

领域状态描述事实本身，最终性描述是否仍能自动推进。例如支付已形成唯一成功事实后仍保持 `SUCCEEDED`；迟到失败或第二个有效成功可把其 `finality` 置为 `REVIEW_REQUIRED`，但不得把支付状态改回 `FAILED`。状态变化、外部收件、预算变化、处置和通知均为追加事实；权威资源不物理删除。

### 2.4 资源引用与通用审计字段

需要表达关联的对象使用如下概念性结构：

```text
ResourceRef { resourceType, resourceId }
EvidenceRef { evidenceType, evidenceId, uri? }
```

资源可以附带 `createdAt`、`updatedAt`、`correlationId`、`relatedResourceRefs` 和 `evidenceRefs`。这些字段的传输形态可适配，但字段含义、关联和稳定身份不可改变。人工处置还必须记录 `actorId`、非空 `reason`、至少一个证据引用和记录时间；学习版不验证 `actorId` 的真实身份、角色或双人授权。

## 3. 命令受理、Operation 与错误边界

### 3.1 命令幂等

每个可改变业务状态的商户或人工命令使用下列幂等范围：

```text
merchantId + commandType + idempotencyKey
```

命令携带稳定 `idempotencyKey`，以及可选的调用方 `correlationId`。实现对规范化业务 payload 比较：

- 相同范围且 payload 相同的重放不得产生新资源、副作用、预算变化、渠道提交或通知意图；返回原 `operationId` 与原资源引用。
- 相同范围而 payload 不同是同步 `IDEMPOTENCY_CONFLICT`；不得创建 operation、资源或副作用。
- 对不以商户为主体的渠道、账单、执行器收件，幂等身份由稳定 submission/result/bill/execution identity 定义；同一 identity 的重复收件仍作为可查询接收事实保留，并只产生一次业务效果。

### 3.2 同步拒绝、OperationReceipt 与 ApiError

同步参数校验、幂等冲突、资源不存在，以及当前可以判定的业务规则拒绝，统一返回 `ApiError`。此类响应不得同时返回 `OperationReceipt`，也不得创建 `Operation`。例如金额或币种非法、退款超期、退款预算不足、非法状态推进、冻结结算的范围冲突，都属于可同步判定的拒绝。

只有命令已经受理并进入业务处理时才返回：

```text
OperationReceipt {
  operationId,
  commandType,
  resourceType,
  resourceId?,
  acceptanceStatus,
  acceptedAt,
  idempotentReplay,
  correlationId,
  readAfter
}
```

`acceptanceStatus` 只允许：

- `ACCEPTED`：本次命令新近受理；
- `ALREADY_ACCEPTED`：同一幂等 operation 已经受理，当前响应是等价重放。

`OperationReceipt` 不包含 `REJECTED`。受理只表示命令进入处理，不表示 operation、支付、退款、对账或结算已经成功，更不能用 2xx receipt 伪装同步业务拒绝。

### 3.3 Operation 查询与收敛协议

receipt 对应一个从 receipt 返回时即可按 `operationId` 查询的 `Operation`：

```text
Operation {
  operationId,
  commandType,
  status,
  finality,
  acceptedAt,
  updatedAt,
  resourceType,
  resourceId?,
  resourceUrl?,
  result?,
  error?,
  reviewId?
}

ReadAfter {
  mode,
  operationUrl,
  resourceUrl?,
  retryAfterMs
}
```

`Operation.status` 与 operation 最终性固定如下：

| 状态 | `finality` | 收敛含义 |
|---|---|---|
| `ACCEPTED` | `NON_FINAL` | 已受理，尚未开始或尚未公开处理进度。 |
| `PROCESSING` | `NON_FINAL` | 已开始处理，仍可自动收敛。 |
| `SUCCEEDED` | `FINAL` | 本命令效果完成，`resourceUrl` 可读取；关联领域资源本身是否业务终态由其 `finality` 决定。 |
| `FAILED` | `FINAL` | 已受理命令在异步处理后失败，`error` 是稳定 `ApiError` 结构；这不是 rejected receipt。 |
| `REVIEW_REQUIRED` | `REVIEW_REQUIRED` | 自动处理停止，返回 `reviewId` 和当前资源引用。 |

`readAfter` 的规则：

- `READ_ONCE`：receipt 返回时 `resourceUrl` 必填、`retryAfterMs=0`；客户端可直接读取一次，也可读取 operation。
- `POLL`：`operationUrl` 必填，资源身份已分配时可提供 `resourceUrl`。客户端按 `retryAfterMs` 查询 operation，直到 `SUCCEEDED`、`FAILED` 或 `REVIEW_REQUIRED` 之一；这三个状态是本次轮询的唯一终止状态。
- `Operation` 本身不得因为领域 Projection 滞后而不可读。已受理 operation 的 `resourceUrl` 对应 Projection 暂不可见时，资源读取返回 `ApiError(code=RESOURCE_NOT_READY, retryable=true)`，其 `details` 至少包含 `operationId` 与 `retryAfterMs`；不得返回业务 `NOT_FOUND`。
- 本地演示的默认建议间隔由 `operationPollRetryAfterMs`（100 毫秒）提供。一次客户端或验收观察到达 `operationObservationTimeout`（默认 30 秒）时，仅报告 `OBSERVATION_TIMEOUT`；不得改写 operation、领域状态或资金事实为失败，客户端可以继续使用同一 `operationId` 查询。

### 3.4 ApiError

所有同步拒绝、读取失败和可恢复的 Projection 暂不可见统一表示为：

```text
ApiError { code, message, details, correlationId, retryable }
```

`code` 是稳定机器可读业务码，`details` 返回足以定位字段、资源、冲突 identity 或重试提示的稳定关键字段，`correlationId` 关联本次交互。至少必须支持：

```text
VALIDATION_ERROR
NOT_FOUND
RESOURCE_NOT_READY
IDEMPOTENCY_CONFLICT
BUSINESS_CONFLICT
INVALID_STATE_TRANSITION
REFUND_BUDGET_EXCEEDED
UNRESOLVED_RECONCILIATION_DIFFERENCE
SETTLEMENT_SCOPE_CONFLICT
RESULT_UNKNOWN_REEXECUTION_FORBIDDEN
INVALID_CURSOR
REFERENCE_EXECUTOR_UNAVAILABLE
```

`NOT_FOUND` 仅用于从未存在、调用方无权通过当前业务范围引用，或已明确不是已受理 operation 的资源。`RESOURCE_NOT_READY` 只用于可关联到既有 operation 的暂时 Projection 不可见。传输层 HTTP 或 RPC 映射可以不同，但两个后端必须一致地保留业务 code、关键 details、`retryable` 和副作用语义。

## 4. 领域对象、状态与关系

### 4.1 支付与渠道事实

| 对象 | 最小身份与内容 | 状态 |
|---|---|---|
| `PaymentIntent` | `paymentId, merchantId, merchantOrderId, amount, status, finality, expiresAt, createdAt, succeededAt?` | `PAYABLE | PROCESSING | RESULT_UNKNOWN | SUCCEEDED | FAILED | CLOSED` |
| `PaymentAttempt` | `attemptId, paymentId, channelId, status, channelTransactionId?, createdAt, submittedAt?, acceptedAt?, completedAt?` | `CREATED | SUBMITTED | ACCEPTED | RESULT_UNKNOWN | SUCCEEDED | FAILED | REJECTED` |
| `ChannelSubmissionReceipt` | `submissionId, attemptId, channelId, channelAcceptanceCode?, recordedAt` | 受理记录，不以受理状态替代 attempt 状态 |
| `ChannelResultReceipt` | `resultReceiptId, resultIdentity, attemptId?, channelId, outcome, verification, occurredAt, recordedAt, disposition` | `disposition` 见下文 |
| `PaymentSuccessFact` | `successFactId, paymentId, attemptId, channelTransactionId, amount, occurredAt, recordedAt` | 一笔支付至多一份被接受的事实 |

渠道结果 `outcome` 为 `SUCCESS | FAILURE | UNKNOWN`。每一份 `ChannelResultReceipt` 都保存原始结果与验真结论，其 `disposition` 为 `ACCEPTED | DUPLICATE | REJECTED_INVALID | UNKNOWN_REFERENCE | LATE | CONFLICTING`：

- `ACCEPTED` 是首次经验证、可推动该 attempt 和关联资源状态的结果；
- `DUPLICATE` 保留重复接收，但不再次产生业务效果；
- `REJECTED_INVALID` 表示验真、身份、金额、币种或关联约束无效，不推动状态；
- `UNKNOWN_REFERENCE` 表示无法关联已知 attempt 或资源，收件仍可查询并按需要建立人工核对；
- `LATE` 表示资源已关闭、已形成不兼容终态或已不允许自动推进，保留证据并按规则核对；
- `CONFLICTING` 表示与已接受事实矛盾，例如另一个 attempt 的有效成功、成功后失败，保留双方证据并停止受影响范围的自动处理。

### 4.2 退款与退款预算

| 对象 | 最小身份与内容 | 状态 |
|---|---|---|
| `Refund` | `refundId, paymentId, merchantId, merchantRefundId, amount, reason, status, finality, createdAt` | `REQUESTED | PROCESSING | RESULT_UNKNOWN | SUCCEEDED | FAILED | REJECTED` |
| `RefundAttempt` | `refundAttemptId, refundId, channelId, channelRefundId?, status, createdAt, submittedAt?, completedAt?` | `CREATED | SUBMITTED | ACCEPTED | RESULT_UNKNOWN | SUCCEEDED | FAILED | REJECTED` |
| `RefundBudget` | `paymentId, originalAmount, succeededAmount, reservedAmount, availableAmount` | 可查询汇总，不是可随意修改的余额 |

每个 `RefundAttempt` 具有独立的渠道提交回执和渠道结果收件，且适用支付相同的验真、去重、冲突、迟到和未知引用语义。`Refund.status=REJECTED` 只可表示命令已受理后渠道或异步业务处理明确拒绝；当前即可判定的退款不合法请求必须同步返回 `ApiError`，而非创建 `REJECTED` receipt。

退款预算始终满足：

```text
succeededAmount + reservedAmount <= originalAmount
availableAmount = originalAmount - succeededAmount - reservedAmount
```

### 4.3 权威账单、ReconciliationRun 与差异证据

| 对象 | 最小身份与内容 |
|---|---|
| `AuthoritativeBill` | `billId, channelId, businessDate, currency, currentRevision, createdAt`；当前权威 revision 的稳定指针。 |
| `BillRevision` | `(channelId, billId, revision)` 唯一，含账单范围、完整性、不可变记录、原始证据引用和发布时间。 |
| `ReconciliationRun` | `runId, channelId, billId, billRevision, scope, status, finality, effectiveRun, createdAt, completedAt?`。 |
| `ReconciliationDifference` | `differenceId, runId, category, blocking, paymentId?, refundId?, platformEvidenceRefs, billEvidenceRefs, status`。 |
| `DifferenceDisposition` | 追加式调查结论，含 `dispositionId, differenceId, actorId, reason, evidenceRefs, decidedAt, outcome`。 |
| `FactConfirmation` | 基于经核实账单证据的独立确认事实，含 `confirmationId, sourceDifferenceId, actorId, reason, evidenceRefs, recordedAt`。 |

`ReconciliationRun.status` 为 `PENDING | FETCHING_BILL | RUNNING | ACTION_REQUIRED | COMPLETED | FAILED`。`AuthoritativeBill` 和 `BillRevision` 可以独立读取其内容与 revision 链，但只是 run 的输入和证据。`ReconciliationRun` 是权威列表、详情、状态查询和重跑命令的唯一对账执行资源；“对账批次”仅是其中文展示称呼，不得另建并列 Batch API 或第二种执行身份。

### 4.4 结算、通知与人工核对

| 对象 | 最小身份与内容 | 状态 |
|---|---|---|
| `Settlement` | `settlementId, merchantId, currency, period, version, status, finality, grossAmount, refundAmount, feeAmount, adjustmentAmount, netAmount` | `PREPARING | READY_FOR_CONFIRMATION | CONFIRMED | EXECUTING | RESULT_UNKNOWN | EXECUTION_FAILED | SETTLED | VOIDED | REPLACED` |
| `SettlementItem` | `settlementItemId, settlementId, sourceRef, disposition, amountImpact, reasonCode, recordedAt` | `INCLUDED | EXCLUDED` |
| `SettlementExecution` | `executionId, settlementId, status, amount, submittedAt, occurredAt?, recordedAt, resultReceiptRefs` | `SUBMITTED | SUCCESS | FAILURE | UNKNOWN` |
| `SettlementReplacement` | `voidedSettlementId, replacementSettlementId, actorId, reason, evidenceRefs, recordedAt` | 双向关联事实 |
| `ManualReviewItem` | `reviewId, type, status, relatedResourceRefs, blockingScopes, evidenceRefs, actorId?, reason?, createdAt, resolvedAt?` | `OPEN | RESOLVED | DISMISSED` |
| `MerchantNotification` | `notificationId, paymentId?, settlementId?, contentIdentity, status, deliveryAttempts` | 通知及其当前运行期间的投递轨迹 |

`SettlementExecution.status` 描述执行器结果；`Settlement.status` 描述结算业务状态。每一次执行 identity 的同 identity 重放不得产生第二次资金效果。`MerchantNotification` 不承诺持久化 Outbox、重启恢复或跨进程 exactly-once，但结算首次成功事实和其通知意图必须在当前单进程运行期间原子可见。

## 5. 统一命令与查询

### 5.1 命令目录

所有命令先适用第 3 章的同步拒绝和幂等规则，再在受理后返回 `OperationReceipt`。命令名称是规范化业务名称，具体路由可由实现适配。

| 命令 | 必需业务输入 | 受理后的主要效果 |
|---|---|---|
| `CreatePaymentIntent` | `merchantId, merchantOrderId, amount, paymentMethod, idempotencyKey` | 创建 `PaymentIntent`，同订单活动或成功支付时同步拒绝。 |
| `CreatePaymentAttempt` | `merchantId, paymentId, channelId, idempotencyKey` | 创建独立 `PaymentAttempt`；成功支付后禁止新 attempt。 |
| `SubmitPaymentAttempt` | `merchantId, paymentId, attemptId, submissionId, idempotencyKey` | 向 reference channel 提交并记录 `ChannelSubmissionReceipt`。 |
| `ReceivePaymentChannelResult` | `channelId, resultIdentity, attemptRef?, outcome, amount, occurredAt` | 保留支付 `ChannelResultReceipt`，按 disposition 应用一次效果。 |
| `CloseExpiredPayment` | `merchantId, paymentId, idempotencyKey` | 仅在到期且无未决 attempt 时关闭支付。 |
| `RequestRefund` | `merchantId, paymentId, merchantRefundId, amount, reason, idempotencyKey` | 合法时创建 `Refund` 并只预占一次预算。 |
| `CreateRefundAttempt` / `SubmitRefundAttempt` | `merchantId, refundId, channelId, ... , idempotencyKey` | 创建独立退款 attempt 并提交，重试不重复预占。 |
| `ReceiveRefundChannelResult` | `channelId, resultIdentity, refundAttemptRef?, outcome, amount, occurredAt` | 保留退款结果收件，并驱动预算释放或确认一次。 |
| `RefreshAuthoritativeBill` | `channelId, billId? , businessDate, signalIdentity, idempotencyKey` | 从 reference bill provider 读取或重试账单 revision。 |
| `RunReconciliation` / `RerunReconciliation` | `channelId, billId, billRevision, scope, idempotencyKey` | 创建或返回同一 `ReconciliationRun`；重跑保留旧 run 与证据。 |
| `DisposeReconciliationDifference` | `merchantId, differenceId, actorId, reason, evidenceRefs, outcome, idempotencyKey` | 追加 `DifferenceDisposition`，按明确 outcome 收敛阻断。 |
| `ConfirmReconciliationFact` | `merchantId, differenceId, actorId, reason, evidenceRefs, idempotencyKey` | 追加 `FactConfirmation`，不改写原事实。 |
| `PrepareSettlement` | `merchantId, currency, period, idempotencyKey` | 枚举所有候选，生成 `SettlementItem` 的纳入/排除结论。 |
| `ConfirmSettlement` | `merchantId, settlementId, actorId, reason, evidenceRefs, idempotencyKey` | 冻结范围、构成、金额和版本。 |
| `ExecuteSettlement` | `merchantId, settlementId, executionId, idempotencyKey` | 使用稳定 execution identity 调用 reference executor。 |
| `ReceiveSettlementExecutionResult` | `executionId, resultIdentity, outcome, occurredAt` | 保留执行结果并一次性更新结算效果。 |
| `VoidSettlement` | `merchantId, settlementId, actorId, reason, evidenceRefs, idempotencyKey` | 在未形成成功资金事实且满足规则时作废。 |
| `CreateSettlementReplacement` | `merchantId, voidedSettlementId, actorId, reason, evidenceRefs, idempotencyKey` | 创建与作废单双向关联的替代单。 |
| `ResolveManualReview` | `merchantId, reviewId, actorId, reason, evidenceRefs, outcome, idempotencyKey` | 追加人工处置并解除、保持或转移明确阻断。 |
| `RetryMerchantNotification` | `merchantId, notificationId, idempotencyKey` | 使用同一通知身份和内容生成下一次 delivery attempt。 |

渠道、账单和结算执行器的收件命令也必须保留 `recordedAt`、外部 `occurredAt`、原始 identity 与证据。未知引用的外部结果虽然可能没有 `merchantId` 或目标资源，仍应以稳定外部 identity 去重、可查询，并在可判定时创建人工核对事项。

### 5.2 查询目录

查询不创建新的业务事实。每个详情查询返回资源本体、`status`、`finality`、关键关联摘要和稳定身份。

| 查询 | 必须提供的观察结果 |
|---|---|
| `GetOperation(operationId)` | 第 3.3 节完整 `Operation`，包括 resource、error 或 review 引用。 |
| `GetPayment(paymentId)` / `GetPaymentFinalStatus(paymentId)` | 支付详情、金额、attempt 摘要、唯一成功事实摘要、`status` 与 `finality`。 |
| `ListPaymentAttempts(paymentId)` / `ListPaymentChannelReceipts(paymentId)` | attempt、提交回执和所有渠道结果收件；未知引用结果可按外部 identity 查询。 |
| `ListPayments(filters, cursor, pageSize)` | 权威支付列表。 |
| `GetRefund(refundId)` / `ListRefundAttempts(refundId)` / `GetRefundBudget(paymentId)` | 退款、attempt/收件、预算四个金额和最终性。 |
| `ListRefunds(filters, cursor, pageSize)` | 权威退款列表。 |
| `GetAuthoritativeBill(billId)` / `ListBillRevisions(billId)` | 当前 revision 指针、revision 链和不可变证据。 |
| `GetReconciliationRun(runId)` / `ListReconciliationRuns(filters, cursor, pageSize)` | 唯一主执行资源、其输入 revision、差异摘要与 effective 结论。 |
| `ListReconciliationDifferences(runId)` / `GetDifferenceHistory(differenceId)` | 差异、阻断性、处置和确认事实的追加链。 |
| `GetSettlement(settlementId)` / `ListSettlements(filters, cursor, pageSize)` | 结算构成、冻结版本、执行与替代关系。 |
| `ListSettlementItems(settlementId)` / `ListSettlementExecutions(settlementId)` | 所有纳入/排除项、原因与执行结果收件。 |
| `GetManualReview(reviewId)` / `ListManualReviews(filters, cursor, pageSize)` | 核对事项、阻断范围、证据与处置历史。 |
| `ListMerchantNotifications(resourceRef)` | 通知意图、稳定通知身份和 delivery attempt。 |
| `GetPaymentTimeline(paymentId)` | 第 9 章定义的完整稳定时间线。 |

### 5.3 权威列表、筛选与无快照 keyset 分页

权威列表只包括 `PaymentIntent`、`Refund`、`ReconciliationRun`、`Settlement` 和 `ManualReviewItem`；账单、revision、attempt、收件、差异和结算项按其父资源或稳定身份查询。统一页面为：

```text
Page<T> { items, nextCursor, pageSize }
```

所有权威列表至少支持 `merchantId`、`status`、`finality`、稳定领域 ID、`createdFrom` 和 `createdTo`。按资源额外支持：

- 支付：`merchantOrderId, paymentId, channelId, currency`；
- 退款：`paymentId, refundId, merchantRefundId, channelId, currency`；
- `ReconciliationRun`：`runId, channelId, billId, billRevision, businessDate, currency, effectiveRun`；
- 结算：`settlementId, currency, period, executionStatus`；
- 人工核对：`reviewId, type, relatedResourceId, blockingScope, resolutionStatus`。

列表一致遵守下列学习版稳定性规则：

1. 每个列表的 `sortTime` 固定为该资源创建时的 `createdAt`，创建后不可变；次序为 `sortTime DESC, id DESC`。
2. `cursor` 为不透明字符串，绑定完整筛选、排序方向和上一页最后一项 `(sortTime, id)`。改变筛选、排序或试图解析伪造 cursor 必须返回 `INVALID_CURSOR`。
3. 默认页大小为 `ReferencePolicy.defaultPageSize`（20），最大为 `maxPageSize`（100）。资源不物理删除；关闭、完成、作废、替代或解决只改变状态并保留排序键。
4. 在相同筛选下，后续页仅返回复合键严格小于 cursor 边界的项目。cursor 生成前已存在且符合筛选的项目不得重复或遗漏。
5. 翻页期间新增且排序更靠前的项目不得回填到已有 cursor 的后续页；新一轮无 cursor 查询才会看到它们。
6. 学习版不要求跨请求数据库级快照，不定义 snapshot token，也不要求内存容器或数据库提供可重复读；保证来自不可变排序键、非物理删除和筛选绑定 cursor。

## 6. 支付流程

### 6.1 创建与 attempt

`CreatePaymentIntent` 接收商户订单号、金额、币种、支付方式和幂等键。创建后支付为 `PAYABLE/NON_FINAL`。同一商户订单号已有活动支付或已成功支付时，新建请求同步返回 `BUSINESS_CONFLICT`；前一支付已经 `FAILED` 或 `CLOSED` 时，可使用新幂等键创建新意图。

`CreatePaymentAttempt` 为同一支付创建独立 `PaymentAttempt`。`SubmitPaymentAttempt` 记录稳定 `ChannelSubmissionReceipt`；渠道受理可令 attempt 进入 `ACCEPTED`、支付进入 `PROCESSING`，但受理不等于资金成功。失败 attempt 本身不使支付整体失败：在未到期且允许重试时，支付可以回到 `PAYABLE`。支付成功后不得再发起 attempt。

存在在途或 `RESULT_UNKNOWN` attempt 时创建新的 attempt 必须有明确风险原因，并使受影响交易在结果收敛前不可自动结算。支付到期只有在没有未决 attempt 时才能从 `PAYABLE` 关闭；到期仍有在途或未知 attempt 时不得直接判定失败，而要保持待收敛并在 policy 期限到达后建立人工核对。

### 6.2 渠道结果与单一成功事实

经验证的首次成功渠道结果将其 attempt 置为 `SUCCEEDED`，创建唯一 `PaymentSuccessFact`，并将支付置为 `SUCCEEDED`。这份成功事实是收入、后续对账和结算的唯一支付成功来源。

- 第一个已接受成功之后，其他 attempt 的有效成功标记为 `CONFLICTING`，创建人工核对事项并阻断受影响结算；不得再创建成功事实或第二份收入。
- 重复同一结果标记为 `DUPLICATE`，保存收件但不重复更新 attempt、支付、通知或资金事实。
- `UNKNOWN` 结果将 attempt 和支付推进为 `RESULT_UNKNOWN`，自动流程仍可查询和收敛；达到 `unknownResultReviewAfter` 后创建核对事项并令资源 `REVIEW_REQUIRED`。
- 已关闭或已明确失败支付的有效成功为 `LATE`，不自动覆盖终态；只能经带责任字段的人工确认追加新事实。
- 已成功支付收到失败结果、金额/币种不一致结果或另一有效成功时，保存冲突证据而不撤销成功事实。
- 验真失败、关联不匹配或未知引用的收件不推动目标状态；未知引用仍保留可查询收件与必要的人工核对。

支付成功后生成商户通知意图；同一通知 identity 与相同内容的重试不应重复表示新的支付事实。

## 7. 退款流程与预算守恒

`RequestRefund` 只适用于已形成成功事实的支付，且须校验同币种、退款窗口、商户退款号和可退款预算。同步不满足条件时返回相应 `ApiError`。请求一旦受理并产生 `Refund`，预算只预占一次；相同幂等请求重放返回原 operation 与退款，不再次预占。

退款初始为 `REQUESTED`，可创建一个或多个独立 `RefundAttempt`。`CreateRefundAttempt`、`SubmitRefundAttempt` 和渠道结果处理遵循支付 attempt 的受理、结果、收件、验真、重复、冲突、迟到与未知引用原则。可重试失败在 policy 允许下一 attempt 时继续占用原预占额，不得通过每次 attempt 再次预占。

预算转换严格如下：

- 渠道明确失败或异步拒绝导致退款整体成为 `FAILED` 或 `REJECTED` 时，原预占只释放一次；
- 已接受成功时，预占只转换一次为 `succeededAmount`，退款为 `SUCCEEDED/FINAL`；
- `RESULT_UNKNOWN`、冲突或 `REVIEW_REQUIRED` 继续占用预算，直到有明确处置；
- 迟到或矛盾结果不回退成功退款，只追加收件、证据和人工核对。

并发退款的预算检查与预占必须作为一个业务原子动作，任何时刻均不能违反第 4.2 节公式。退款成功、未知和人工待核对的金额都会影响对账和结算候选，不能因为内存实现而被忽略。

## 8. 账单、ReconciliationRun 与差异处置流程

### 8.1 账单 revision

reference bill provider 按稳定账单身份发布 `AuthoritativeBill` 及其不可变 `BillRevision`。更高 revision 可成为 current revision；低 revision、重复信号或迟到到达不能使 current revision 回退，也不删除旧证据。账单暂不可读时保存可诊断读取结果，以同一 signal identity 按 `billReadMaxAttempts` 和逻辑 `billReadBackoff` 重试；这不是将账单执行资源命名为 Batch 的理由。

### 8.2 唯一的执行资源：ReconciliationRun

`RunReconciliation` 指定明确账单 revision 与业务范围，创建或返回稳定的 `ReconciliationRun`。run 可依次经历 `PENDING`、`FETCHING_BILL`、`RUNNING`、`ACTION_REQUIRED`、`COMPLETED` 或 `FAILED`：

- `PENDING`、`FETCHING_BILL`、`RUNNING` 为 `NON_FINAL`；
- 未决差异使 run 为 `ACTION_REQUIRED/REVIEW_REQUIRED`；
- 完成且拥有有效结论时为 `COMPLETED/FINAL`；
- `FAILED` 保留诊断，是否可用同一输入重跑由 policy 与明确命令决定，不能删除失败证据。

同一 revision 和相同范围的并发相同触发须复用稳定 identity 或返回 `ALREADY_ACCEPTED`。重跑产生可区分 run 或返回同一仍在处理的 run，但原始 run、账单证据和处置链均保留。每个范围/revision 在任一时刻只有一个 `effectiveRun` 作为当前权威结论；旧 run 不是被覆盖或删除的“批次”。

### 8.3 差异、处置与补录确认

差异至少可区分匹配、平台单边、渠道单边、金额差异、币种差异、状态差异、重复渠道记录和无法关联。影响状态、金额或币种且尚未收敛的差异必须标记 `blocking`，并阻断相关事实进入自动结算。

`DisposeReconciliationDifference` 只能追加 `DifferenceDisposition`；`ConfirmReconciliationFact` 只能追加 `FactConfirmation`。二者都必须带 `actorId`、原因、证据与时间，且不得改写原平台记录、账单 revision 或初始差异。渠道单边记录不得自动变成支付成功。只有明确且可追踪的处置或确认事实可以解除对应阻断，后续支付/退款效果也必须通过该独立事实产生。

## 9. 结算流程、执行与替代

### 9.1 准备与确认冻结

结算范围由 `merchantId + currency + period` 定义。同一范围任一时刻只允许一份有效 `Settlement`；范围冲突同步返回 `SETTLEMENT_SCOPE_CONFLICT`。`PrepareSettlement` 在 `PREPARING` 中枚举候选成功支付、成功退款、手续费和已确认调整，并对每一项创建 `SettlementItem`：

- 可结算事实标为 `INCLUDED`；
- 未决或阻断对账差异、未知支付/退款、已结算事实和不在范围的事实标为 `EXCLUDED`，并具有稳定 `reasonCode` 与来源引用；
- 净额仅由纳入项计算：支付收入减退款扣减和手续费，加已确认调整。

准备完成为 `READY_FOR_CONFIRMATION`。`ConfirmSettlement` 需带人工责任字段，确认后结算为 `CONFIRMED`，冻结 scope、items、金额和版本；后到事实只能进入后续周期或明确调整，不能改写已确认构成。负结算金额按照 `negativeSettlementPolicy` 进入人工核对，学习版默认不自动执行或自动抵扣。

### 9.2 执行结果、未知与重试

`ExecuteSettlement` 为确认的结算提交稳定 `executionId` 并进入 `EXECUTING`。reference settlement executor 返回以下结果：

- `SUCCESS`：形成一次结算成功事实，结算为 `SETTLED/FINAL`；同 identity 或重复成功结果不产生第二次结算。
- `FAILURE`：结算为 `EXECUTION_FAILED` 并保留诊断。仅在前次结果明确失败后，按 policy 和显式命令可创建新的执行 attempt identity；结算范围、冻结构成和已有关联不能伪造为另一份结算。
- `UNKNOWN`：结算为 `RESULT_UNKNOWN`；保持原 execution identity，建立或等待人工核对，禁止新 identity、新结算或替代单来重复付款。到达 review 期限后标为 `REVIEW_REQUIRED`。

迟到失败不回退已成功结算；成功与失败矛盾结果保留证据并暂停受影响的自动处理。

### 9.3 作废与替代

`VoidSettlement` 只可用于尚未形成成功资金事实、且不处于未知执行结果的结算。作废必须记录 `actorId`、原因、证据和时间，原单变为 `VOIDED/FINAL`。`CreateSettlementReplacement` 只能引用已作废单，创建一个在关系上双向可查询的替代单，并保持原范围没有两份有效结算。替代不能用于绕过 `RESULT_UNKNOWN` 或规避原 execution identity 的核对。

## 10. 人工核对、通知与 paymentId 时间线

### 10.1 人工核对

`ManualReviewItem` 用于未知结果、冲突、迟到成功、未知引用、未决差异、负结算以及其他无法自动收敛的情况。它记录关联资源、阻断范围、原始证据、创建时间、处理状态和全部追加处置。`ResolveManualReview` 的每次有效动作必须具有 `actorId`、非空原因和证据引用；缺失任一字段同步返回 `VALIDATION_ERROR` 或适当业务 `ApiError` 且无副作用。

解决人工核对不等于学习版已经进行了真实认证、RBAC、双人授权或长期审计。它只冻结业务责任字段和追加证据语义。

### 10.2 通知

支付、退款、对账和结算可创建面向商户的 `MerchantNotification`。通知以稳定 `notificationId` 与 `contentIdentity` 去重，并保留每次 delivery attempt。按 policy 重试时使用同一通知身份与相同内容；通知失败不得倒转对应资金或业务事实。学习版只要求当前运行期间可查询通知轨迹。

### 10.3 paymentId 全链路轨迹

`GetPaymentTimeline(paymentId)` 返回：

```text
TimelineEntry {
  eventId,
  category,
  occurredAt?,
  recordedAt,
  relatedResourceRefs,
  outcome?,
  actorId?,
  reason?,
  evidenceRefs
}
```

时间线按 `recordedAt ASC, eventId ASC` 稳定排序，并必须覆盖：

- 支付创建、幂等重放、每个 payment attempt、渠道提交回执与每次结果收件；
- 唯一支付成功事实、冲突或迟到证据、人工核对及其处置；
- 退款、退款 attempt、渠道结果、预算预占/释放/确认和退款成功事实；
- 商户通知及 delivery attempt；
- 关联账单/revision、`ReconciliationRun`、差异、处置和 `FactConfirmation`；
- 结算 item、执行、作废/替代和人工操作。

外部事实保留其 `occurredAt`，因此时间线的稳定记录顺序不会把平台接收顺序误写为真实业务发生顺序。

## 11. Reference/sandbox 本地闭环

reference/sandbox 执行器是确定性本地测试边界，不能被描述为真实支付基础设施：

- reference channel 支持 `REJECT_ON_SUBMIT`、`ACCEPT_THEN_SUCCESS`、`ACCEPT_THEN_FAILURE`、`ACCEPT_THEN_UNKNOWN`、`NO_RESULT`，以及重复、迟到、冲突、验真失败和未知引用结果的显式注入。相同 submission/result identity 重放返回同一 channel identity，且不产生第二份业务效果。
- reference bill provider 发布不可变 bill revision，可配置暂不可读次数和固定记录集；相同 fixture 返回相同 bill、revision 与记录 identity。
- reference settlement executor 按 execution identity 返回 `SUCCESS`、`FAILURE` 或 `UNKNOWN`，支持同 identity 重放与后续结果收敛；同 identity 不产生第二次资金效果，未知不自动变失败或允许新 identity 重付。
- 逻辑时钟、fixture 和 `ReferencePolicy` 共同决定观察结果。两个后端从干净运行时以相同输入运行，必须获得相同状态、错误码、关联、排序与副作用观察；运行间不要求数据持久化。

这些执行器不代表真实协议、网络、证书、银行、渠道合同、资金移动或生产可靠性。共同黑盒验收以 [Shared Backend Acceptance Scenarios](../acceptance/scenarios.md) 的 PAY-AC 场景、同一 fixture 和规范化断言执行；本模板中的所有追踪状态保持 `planned`，直到相应后端产生并审查独立实现证据。
