# 统一语言

本表中的术语在所有业务文档、fixture 和验收讨论中保持同义。不得以框架、数据库或消息中间件的技术词汇替代业务概念；对象的字段、状态和命令定义以 [Reference Backend Contract](reference-backend-contract.md) 为准。

| 术语 | 定义 | 边界说明 |
|---|---|---|
| 稳定身份 | 可跨命令、查询、回执、轨迹和关联对象引用的不透明非空字符串 ID | 不把数据库主键格式、随机值字面量或传输路径当作业务语义 |
| 商户 | 使用平台收取客户款项并接受结算的经营主体 | `merchantId` 是必须业务字段与筛选维度，不表示生产级隔离已经实现 |
| 付款人 | 实际完成付款的自然人或组织 | 平台仅保留完成业务所需的最少身份信息 |
| 商户订单号 | 商户侧一笔业务订单的稳定标识 | 平台不拥有订单内容或履约状态 |
| Money | 带币种和最小单位金额的值对象 | JSON 固定为 `{ currency, amountMinor }`，其中 `amountMinor` 是十进制整数串，禁止二进制浮点 |
| 幂等键 | 商户为一次命令意图提供的稳定去重标识 | 幂等作用域是 `merchantId + commandType + idempotencyKey`；相同 payload 重放与冲突 payload 有不同语义 |
| Operation | 已受理命令的统一处理记录 | 可按 `operationId` 查询；`ACCEPTED`、`PROCESSING` 尚未收敛，`SUCCEEDED`、`FAILED`、`REVIEW_REQUIRED` 结束本次轮询 |
| OperationReceipt | 命令已经受理或由同一幂等 operation 受理的回执 | 只使用 `ACCEPTED` 或 `ALREADY_ACCEPTED`；不是命令或领域资源最终成功，不能用来表达同步拒绝 |
| readAfter | receipt 提供的资源读取提示 | `READ_ONCE` 表示资源已可读；`POLL` 要按 `operationUrl` 和 `retryAfterMs` 观察收敛 |
| ApiError | 同步拒绝或读取失败的统一错误表示 | 包含稳定 `code`、`details`、`correlationId` 与 `retryable`；同步校验和当前可判定业务规则拒绝只返回它，不创建 operation |
| 资源最终性 | 资源是否还能由自动流程推进的语义 | `NON_FINAL` 可继续自动推进；`FINAL` 结果确定；`REVIEW_REQUIRED` 必须人工处置；它与领域 `status` 分离 |
| 支付意图（PaymentIntent） | 商户针对一个订单和确定金额创建的收款意图 | 金额和币种创建后不可更改；一个支付可关联多个 payment attempt |
| 支付尝试（PaymentAttempt） | 针对同一支付向某个渠道发起的一次独立付款过程 | 渠道受理、结果未知、成功、失败等均发生在具体 attempt；支付成功后不得新增 attempt |
| 渠道提交回执（ChannelSubmissionReceipt） | 一次向渠道提交的稳定受理记录 | 记录 submission identity、渠道受理码和接收时间；受理不等于成功 |
| 渠道结果收件（ChannelResultReceipt） | 每次支付或退款渠道结果的原始收件 | 包含通知/结果 identity、验真结论、发生与接收时间以及 `ACCEPTED`、`DUPLICATE`、`LATE`、`CONFLICTING` 等 disposition |
| 支付成功事实（PaymentSuccessFact） | 平台接受的支付成功记录 | 一笔支付最多一份；第二个有效成功只形成冲突证据和人工核对，不形成第二份收入 |
| 渠道 | 实际受理支付或退款的外部支付服务 | 渠道内部状态不等于平台确认状态；学习版使用 reference/sandbox 渠道 |
| 渠道交易号 | 渠道赋予一次支付或退款的稳定标识 | 在对应渠道内唯一 |
| 结果待确认 | 已知操作发生，但尚不能确定最终成功或失败的业务状态 | 必须通过通知、查询、对账或人工核对收敛；观察超时本身不等于业务失败 |
| 迟到结果 | 在平台已关闭或已形成不同终态后到达的有效外部结果 | 不得静默忽略；保留收件、证据和处置 |
| 冲突结果 | 同一业务身份出现相互矛盾的有效结果 | 不改写已形成事实；进入人工核对并保留双方证据 |
| 未知引用结果 | 无法关联到已知 attempt 或资源的外部结果 | 原始收件仍保留并可查询，必要时建立人工核对事项 |
| 退款（Refund） | 针对一笔成功支付申请退回确定金额的业务记录 | 一笔支付可有多笔退款；每笔退款有独立最终性 |
| 退款尝试（RefundAttempt） | 一次独立渠道退款过程 | 拥有 attempt ID、渠道退款号、提交回执和结果收件；与支付 attempt 使用同一外部结果处置语义 |
| 退款预算（RefundBudget） | 一笔成功支付可退、已预占和已成功金额的可查询汇总 | 满足“成功退款 + 已预占退款不超过原支付成功金额”；未知与待核对继续占用预算 |
| 对账日 | 渠道账单所覆盖的业务日期 | 使用 `businessTimezone` 计算 |
| 权威账单（AuthoritativeBill） | 渠道账单的稳定身份和当前权威 revision 指针 | 是对账运行的输入与证据，不是另一种对账执行资源 |
| 账单 revision（BillRevision） | 对特定账单版本的不可变内容与证据引用 | 由 `(channelId, billId, revision)` 唯一标识；更高 revision 可成为当前权威版本，低 revision 不回退 |
| 对账运行（ReconciliationRun） | 针对明确账单 revision 与范围执行的一次对账实例 | 是权威列表、详情、状态查询和重跑的唯一主资源；“对账批次”仅为中文展示称呼 |
| 对账差异（ReconciliationDifference） | 平台事实与账单证据比较后形成的稳定差异 | 包含类别、阻断性、关联支付/退款和双方证据；未决资金差异阻断结算 |
| 差异处置（DifferenceDisposition） | 对对账差异追加的调查结论 | 必须包含 `actorId`、原因、证据、时间和 outcome；不删除或改写初始差异 |
| 补录确认事实（FactConfirmation） | 基于已核实账单证据形成的独立确认事实 | 不改写原平台或渠道记录；只有明确规则允许时影响支付或退款 |
| 人工核对事项（ManualReviewItem） | 对未知、冲突、迟到或其他自动流程无法收敛情况的待处置记录 | 记录关联资源、阻断范围、证据和处理状态；学习版不验证操作人真实身份或权限 |
| 人工操作人 | 对人工处置提交责任字段的业务主体 | 每次处置均须提供 `actorId`、非空原因和证据引用；不等同于已完成认证、RBAC 或双人授权 |
| 结算周期 | 汇总商户可结算交易的时间范围 | 以业务时区计算，不跨商户或币种合并 |
| 结算单（Settlement） | 对一个商户、一个币种、一个周期形成的有效结算聚合 | `merchantId + currency + period` 范围唯一；确认后冻结构成、金额和版本 |
| 结算项（SettlementItem） | 记录候选事实是否纳入结算及其金额影响的条目 | 每个候选事实明确为 `INCLUDED` 或 `EXCLUDED`，排除项有 `reasonCode` 与来源引用 |
| 手续费 | 根据支付成功事实和已生效费率计算的商户成本 | 费率在支付成功时快照，按 policy 的舍入方式在最小单位计算 |
| 净结算金额 | 成功支付收入减去退款扣减、手续费及已确认调整后的金额 | 负金额遵循 `negativeSettlementPolicy`，学习版默认进入人工核对而不自动执行 |
| 结算执行（SettlementExecution） | 将已确认结算交付给执行器的一次稳定过程 | 用稳定 execution identity 提交；未知结果禁止换身份重付，成功只形成一次结算事实 |
| 结算替代（SettlementReplacement） | 已作废结算单与其替代单之间的双向关系 | 必须记录原因、操作人和证据；不得用替代规避未知执行结果 |
| 商户通知（MerchantNotification） | 面向商户的业务结果通知及其 delivery attempt | 使用稳定通知身份和相同内容重试；学习版只保证当前运行期间可查询的通知轨迹 |
| TimelineEntry | 由 `paymentId` 聚合查询返回的时间线条目 | 按 `recordedAt ASC, eventId ASC` 稳定排序，同时保留外部 `occurredAt`、关联、结果与证据 |
| 业务时区 | 计算到期、对账日和结算周期边界的统一时区 | 本地默认 `Asia/Shanghai`，可由 reference policy 覆盖，不是生产政策 |
| ReferencePolicy | 共同验收和本地演示使用的期限、阈值、费率、重试、时区与分页参数集合 | 可显式覆盖；默认值不是生产风险、资金或渠道政策 |
| reference/sandbox 执行器 | 用确定性脚本驱动渠道、账单和结算结果的本地测试边界 | 与逻辑时钟和 fixture 一起形成可重复闭环，不代表真实协议、网络、证书或资金移动 |
