# 51 · 交班时，账单观察能沿原回执继续吗？

**作为交班的核账人，我要区分“这次观察等候结束”和“平台已经读失败”，把同一账单版本的两条通知分别沿原操作号交给接班人继续查。**

沿[账单读取观察](30-bill-observation.md)再走一遍真实入口：渠道为同一份第 2 版更正账单先后发来两条可用信号。第一条对应的读取连续 3 次都没拿到原件，第二条在第 2 次就读到了。核账人等 30 秒后交班，不能把观察超时当成账单失败；接班后应继续第一条原操作，且第二条成功不能抹掉第一条最终耗尽次数的失败。

## 按回执交班而不是重开读取

| 处境 | 核账人能作出的判断 |
|---|---|
| 原件暂不可见，回执返回 `POLL` | 沿回执的 `operationUrl` 查询 `PROCESSING`，沿 `resourceUrl` 得到带原 `operationId` 和 `retryAfterMs` 的 `RESOURCE_NOT_READY`；不能当作 `NOT_FOUND`，也不能凭另一条通知代查本次操作。 |
| 观察窗口 30 秒结束 | 只报告 `OBSERVATION_TIMEOUT`，保留原操作号；重复观察不改变账单读取次数、款项或权威版本。接班人可以继续同一操作。 |
| 第二条同版通知先读成功 | 第二条操作进入 `SUCCEEDED`，能够沿该操作查到第 2 版原件；第一条仍保持自己的 `PROCESSING`，不能被成功通知串改。 |
| 第一条后来用尽读取次数 | 第一条操作明确 `FAILED / REFERENCE_EXECUTOR_UNAVAILABLE`，原件仍可沿第二条已成功的操作查到；失败不是观察超时，不能用另一条信号的成功改写原操作。 |

## 验收依据

[按回执观察](../acceptance/scenarios.md#pay-ac-091) · [观察超时](../acceptance/scenarios.md#pay-ac-092) · [账单可用信号与权威账单收敛](../acceptance/scenarios.md#pay-ac-087) · [操作与资源](../business/reference-backend-contract.md#33-operation-查询与收敛协议) · [操作终态](../business/rules.md#pay-br-066) · [账单重试](../business/reference-backend-contract.md#81-账单-revision) · [通知和版本](../business/rules.md#pay-br-070)

## 到哪里为止

只验证 reference backend 的 HTTP 黑盒入口能记录实际 policy，沿同一账单读取回执观察、交班和区分最终失败；不启动对账、不改变账单或资金事实、不把操作成功解释为退款已计入结算，也不宣称两个后端已完成 PAY-AC-103 对照。

[返回需求迭代](README.md)
