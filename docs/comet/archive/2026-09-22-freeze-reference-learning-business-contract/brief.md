# 目标

在 `payment-product-template` 内整理并冻结“支付参考项目学习版统一业务契约”，使本仓库成为 WOW 与 CAP4K 两个支付参考后端共同遵守的、框架无关的业务真源。目标不是复刻任一现有实现或取两者能力交集，而是先定义完整、一致、可本地运行和可黑盒验收的支付业务语义，再由两个后端分别完成一次完整迭代。

本 change 只交付产品真源、共同验收与追踪矩阵的规格整理，不交付 WOW/CAP4K 后端实现。归档时所有 PAY-BR/PAY-AC 状态仍为 `planned`，不得声称任一后端已经实现或通过验收。

# 范围

1. 新增 `docs/business/reference-learning-profile.md`，冻结 Reference Learning Profile：
   - 学习版定位、本次必须实现能力、后续生产强化、明确非目标；
   - 说明“内存实现不等于删除业务能力”，保留本次运行期间的幂等、并发约束、冲突处置和完整轨迹；
   - 定义可参数化的 reference policy 与确定性的本地演示默认值，并明确这些默认值不是生产政策。
2. 新增 `docs/business/reference-backend-contract.md`，冻结后端无关的统一契约：
   - 统一领域对象、稳定身份、状态、最终性、时间和关联关系；
   - 命令、查询、精确金额、业务幂等、`OperationReceipt`、`Operation`、`readAfter` 和 `ApiError`；
   - 支付、退款、权威账单与对账、结算、列表分页和 `paymentId` 全链路轨迹。
3. 整理现有产品真源：
   - `overview.md` 保留总览职责并链接 Learning Profile；
   - `glossary.md` 补齐 attempt、回执、账单 revision、对账运行、处置、确认事实、结算项、人工核对事项等术语；
   - `lifecycle.md` 补齐支付/退款独立 attempt、账单 revision 与 run、结算准备到替代、统一最终性；
   - `rules.md` 保留现有 PAY-BR 编号，修订与学习版边界冲突的表述，并为当前缺口增加新 PAY-BR。
4. 将 `docs/acceptance/scenarios.md` 继续作为唯一 Shared Backend Acceptance Scenarios 真源：
   - 保留现有 PAY-AC 编号与仍有效断言；
   - 修订把真实 RBAC、生产级租户隔离或持久化 Outbox 当成本次前提的场景；
   - 增加统一命令/查询、operation 读取与收敛、attempt、列表分页、账单 revision/run、结算完整流程、完整轨迹和 reference/sandbox 闭环场景；
   - 定义两个后端以相同输入、相同 reference policy 和相同业务观察结果执行同一套黑盒场景，允许传输层适配但不允许语义分叉。
5. 更新 `docs/traceability.yaml`：
   - 保留现有 PAY-BR/PAY-AC 关系并补充新增契约场景映射；
   - 所有现有及新增条目保持 `planned`；
   - 不登记 WOW、CAP4K 的实现路径或证据。
6. 更新 README 导航以及必要的未发布版本说明，不新增与现有 `business`、`acceptance`、`traceability` 平行的重复文档体系。

## 必须冻结的业务能力

- 支付意图创建、独立支付尝试、渠道受理、渠道结果、最终状态查询；
- 一笔支付的多次 attempt，以及重复、冲突、迟到、未知引用、未知结果和多个成功结果的处置；
- 退款申请、独立退款尝试、渠道退款结果、退款预算预占/保持/释放/确认；
- 支付、退款、`ReconciliationRun`、结算单、人工核对事项的权威列表、筛选和稳定分页；“对账批次”只作中文展示称呼；
- 权威账单、不可变 revision、对账运行与重跑、差异、处置、补录确认事实；
- 结算准备、纳入/排除项、确认冻结、执行、结果未知、失败、成功、作废与替代；
- 按 `paymentId` 查询支付、尝试、回执、退款、对账、结算、通知和人工操作完整轨迹；
- 精确金额、稳定身份、业务幂等、操作受理回执、operation 统一读取与收敛、统一错误和最终状态语义；
- reference/sandbox 渠道、账单提供器和结算执行器构成可重复本地闭环；
- WOW 与 CAP4K 后端使用同一套黑盒场景验收。

# 非目标

- 登录、JWT、OIDC、真实 RBAC、双人授权；
- 生产级商户租户隔离；保留 `merchantId` 业务字段、范围约束和筛选，但不声明已提供生产安全边界；
- 数据库持久化、重启恢复、历史数据迁移；
- 持久化 Outbox/Inbox、跨进程 exactly-once、多实例 scheduler lease；
- 生产 API Gateway、正式 CORS/CSRF、限流、TLS；
- Secret Manager、真实渠道证书、真实资金移动；
- 生产监控、SLA、长期审计留存、数据脱敏体系；
- 旧 API 兼容、弃用周期、迁移 facade；
- 修改 WOW、CAP4K、前端项目或宣称它们已经实现当前契约。

# 验收示例

- Scenario: A1 学习版范围与生产强化清晰分层。给定读者进入产品真源，当查看 Learning Profile 时，能够逐项找到本次十类必须能力、明确非目标和后续生产强化；内存实现边界不会被误写成删除幂等、冲突、预算、阻断、冻结或轨迹能力。
- Scenario: A2 支付多 attempt 与渠道异常具有单一语义。给定一笔支付存在多个独立 attempt，当出现受理、成功、失败、未知、重复、迟到、未知引用或多个成功结果时，契约给出稳定对象、状态、结果处置和最终性；最多形成一个被接受的支付成功事实，其余冲突可查询并进入人工核对。
- Scenario: A3 退款 attempt 与预算守恒。给定成功支付存在可退款预算，当并发退款、退款 attempt 重试、明确失败、未知结果或成功结果发生时，预算只预占一次，失败只释放一次，成功只确认一次，未知和待核对继续占用，任意时刻不得超退。
- Scenario: A4 权威列表支持一致筛选和稳定分页。给定支付、退款、`ReconciliationRun`、结算单或人工核对事项集合，当按商户、状态、时间和领域身份筛选并翻页时，两个后端使用不可变 `sortTime + id` 的 keyset cursor；同一筛选下不重复或遗漏游标之前已存在的项目，新增且排序更靠前的记录不回填后续页；不要求数据库级跨请求快照或 snapshot token。
- Scenario: A5 权威账单 revision 与对账重跑不改写事实。给定同一账单存在多个不可变 revision，当账单到达、暂不可读、重试、重跑、产生差异、追加处置或补录确认时，较低 revision 不回退当前权威版本，各个 `ReconciliationRun` 可区分且只有一个有效结论，原始平台和渠道证据均保留；`AuthoritativeBill/BillRevision` 是运行输入与证据，不构成另一种运行资源。
- Scenario: A6 结算从准备到替代完整可观察。给定一个结算范围，当准备候选、记录纳入/排除、确认冻结、执行并得到成功、失败或未知结果，以及作废和替代时，范围唯一、构成可追溯、未知结果禁止换身份重付，作废和替代保留原因、操作人和证据。
- Scenario: A7 paymentId 轨迹覆盖全部关联事实。给定一笔支付经历多次尝试、渠道回执/结果、退款、通知、对账、结算和人工处置，当按 `paymentId` 查询轨迹时，返回稳定时间序列，包含业务发生时间、平台记录时间、关联身份、结果和证据引用。
- Scenario: A8 通用 API 契约可跨后端复用。给定相同命令或查询，当分别请求两个后端时，Money、身份、幂等重放/冲突、`OperationReceipt`、`Operation`、`ApiError`、最终性、列表页面和资源表示遵循相同字段与枚举语义；同步校验或业务规则拒绝只返回 `ApiError`，只有已受理命令才返回 receipt。
- Scenario: A9 reference/sandbox 闭环可重复。给定同一 fixture、逻辑时钟和 reference policy，当驱动渠道、账单和结算执行器返回成功、失败、未知、重复或冲突结果时，重复运行从干净运行时得到相同业务观察结果，且文档明确不代表真实资金移动或生产可靠性。
- Scenario: A10 同一黑盒场景约束两个后端。给定 Shared Backend Acceptance Scenarios，当 WOW 与 CAP4K 后端各自完成实现后，必须运行相同场景 ID、fixture 和断言；本模板只登记 `planned` 目标映射，不把文档完成视为后端实现证据。
- Scenario: A11 既有追踪关系被保留并扩展。给定现有 PAY-BR/PAY-AC 编号，当新增统一契约场景时，旧编号不复用、不复制，仍有效的旧场景继续映射，新场景补充当前缺口，`traceability.yaml` 中所有 source 与 acceptance ID 可解析且状态均为 `planned`。
- Scenario: A12 学习版人工处置保留责任证据但不伪装生产授权。给定迟到成功、补录确认、解除阻断、结算作废或替代，当执行人工动作时，必须记录 `actorId`、原因、证据和时间；本次不要求登录、角色校验或双人授权，相关生产安全能力明确列入后续强化。
- Scenario: A13 已受理命令通过统一 Operation 协议收敛。给定命令已返回 `ACCEPTED` 或 `ALREADY_ACCEPTED` receipt，但资源 Projection 暂不可见，当客户端按 `readAfter` 查询 operation 时，资源读取不得返回业务 `NOT_FOUND`，而应返回可重试的 `RESOURCE_NOT_READY`；轮询在 operation 到达 `SUCCEEDED`、`FAILED` 或 `REVIEW_REQUIRED` 时结束，观察超时只表示暂未收敛，不等于支付、退款或结算失败，并可继续使用同一 `operationId` 查询。

# 约束与不变量

- 本仓库是统一业务真源；WOW 与 CAP4K 都不能作为规格标准，亦不能用当前实现交集缩减能力。
- 支付、退款、对账、结算和外部结果是追加式业务事实；不得通过覆盖或删除纠错。
- 一笔支付最多只有一个被平台接受的成功事实；后续有效成功形成冲突证据和核对事项，不形成第二份收入。
- 退款预算满足：`成功退款 + 已预占退款 <= 支付成功金额`；重放与并发不得重复占用、释放或确认。
- 未决且影响资金事实的对账差异阻断结算；已确认结算冻结构成；执行未知禁止换身份重付。
- 所有人工处置均携带操作人、原因、证据与记录时间；真实性认证与授权机制属于生产强化。
- 金额使用币种与最小单位整数串表达，不使用二进制浮点；时间同时保留业务发生时间与平台记录时间。
- 列表资源不物理删除，采用创建后不可变的 `sortTime + id` 与 opaque keyset cursor；不要求跨请求数据库快照或 snapshot token，分页不得依赖实现容器的天然顺序。
- 同步参数校验和业务规则拒绝统一返回 `ApiError`，不返回 `OperationReceipt`；receipt 只表达命令已受理或已被同一幂等 operation 受理。
- 已受理 operation 在资源 Projection 暂不可见时仍可按 `operationId` 查询；观察超时只结束本次观察，不形成业务失败事实。
- 对账权威列表和查询主资源统一为 `ReconciliationRun`；`AuthoritativeBill` 与 `BillRevision` 只作为输入和证据，“对账批次”不成为并列 API 资源。
- 本地 reference/sandbox 行为使用可控逻辑时钟和确定性结果脚本；测试替身不等于真实渠道、银行或商户服务。
- 所有追踪状态保持 `planned`，直到各后端在自己的验证仓库产生并审查实现证据。

# 决策

- 使用单个 Native change，不拆 Supervisor children：产品真源、验收 ID 与追踪矩阵高度耦合，需要一次一致性整理和一次整体确认。
- 新增两份聚焦真源：`reference-learning-profile.md` 与 `reference-backend-contract.md`；现有 `scenarios.md` 直接承担 Shared Backend Acceptance Scenarios，不创建平行场景文件。
- 保留所有现有 PAY-BR/PAY-AC 编号；修订与 Learning Profile 冲突的安全/原子性表述，并从未占用区间新增规则与场景。
- 统一最终性为 `NON_FINAL`、`FINAL`、`REVIEW_REQUIRED`；领域状态描述业务事实，最终性描述是否仍可自动推进或必须人工处置。
- JSON 金额使用 `{ currency, amountMinor }`，其中 `amountMinor` 为十进制整数串；时间使用 RFC 3339，日界线由业务时区决定。
- 命令幂等作用域为 `merchantId + commandType + idempotencyKey`；相同语义重放返回同一 operation 与 `ALREADY_ACCEPTED` receipt，冲突返回稳定 `IDEMPOTENCY_CONFLICT`。
- `OperationReceipt.acceptanceStatus` 只包含 `ACCEPTED`、`ALREADY_ACCEPTED`；同步拒绝使用 `ApiError`。receipt 携带 `readAfter`，统一查询 `Operation` 的状态为 `ACCEPTED | PROCESSING | SUCCEEDED | FAILED | REVIEW_REQUIRED`。
- `readAfter.mode` 为 `READ_ONCE` 或 `POLL`；`POLL` 提供 operation/resource 链接和建议重试间隔。Projection 暂不可见返回可重试 `RESOURCE_NOT_READY`，轮询只在 operation 的三个终态结束；本地观察超时为 30 秒且不等于业务失败。
- 列表默认按 `sortTime DESC, id DESC`，cursor 不透明；默认页大小 20、最大 100。`sortTime` 与 `id` 创建后不可变、列表资源不物理删除；不要求数据库 snapshot token，新增且排序更靠前的记录不回填后续页。
- `ReconciliationRun` 是对账权威列表、详情和重跑的唯一主资源；`AuthoritativeBill/BillRevision` 是其输入与证据，“对账批次”仅为中文展示称呼。
- 同商户订单号在支付仍活动或已成功时禁止新支付；前一支付已明确失败或关闭后，允许使用新的幂等键创建新支付意图。
- reference policy 的本地默认值为：业务时区 `Asia/Shanghai`；启用币种 `CNY`；支付有效期 30 分钟；支付/退款/结算未知结果在逻辑时间 5 分钟后建立人工核对事项；operation 建议轮询间隔 100 毫秒、单次观察窗口 30 秒；退款期限 30 天；退款最多 2 次渠道 attempt；账单读取最多 3 次、逻辑退避 1 分钟；手续费 0.60%、按最小单位 `HALF_UP`；通知使用同一通知身份最多尝试 3 次；负结算额只进入人工处理且不自动执行；大额退款额外复核阈值默认关闭。所有值可配置，且不声称为生产政策。
- 现有最小权限/敏感动作规则在学习版中改写为业务范围与操作留痕；真实身份认证、授权判断、双人复核列入后续生产强化。
- 现有“结算事实与通知同事务”场景在本次解释为当前单进程运行期间的原子可见业务效果；不承诺持久化 Outbox、跨进程 exactly-once 或重启恢复。

# 待解决问题

无。上述范围、状态语义、文档落点和本地 reference policy 默认值将在本次完整 Shape 摘要中一次性请用户确认；若用户调整其中任何一项，将先更新本 brief 与完整目标 Spec，再重新准备确认。

# 验证预期

- 静态检查所有新增/修订 PAY-BR、PAY-AC anchor 唯一且编号未复用。
- 检查 `traceability.yaml` 中每个 requirement 的 source 可解析、acceptance ID 存在，每个新增场景有 source，所有状态均为 `planned`。
- 检查 README、Learning Profile、Backend Contract、术语、生命周期、规则、场景之间的职责边界和链接，不出现平行重复真源。
- 逐项审查本 brief 的 A1-A13 与完整目标 Spec，确认覆盖十类必须能力、operation 读取与收敛、明确非目标、内存实现仍必须保留的业务语义，以及 reference policy 的非生产声明。
- 检查真源中不出现 WOW/CAP4K 特定框架、代码路径、实现状态或生产能力声明。
- 由于本 change 只整理规格且仓库没有构建/测试入口，最终验证以文档结构、编号、YAML 解析、交叉引用和独立语义审查为主。
