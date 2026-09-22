---
generated_from_state_version: 15
---

# 验证

## 当前结果

- 结果: **已归档**
- 验证情况: **已完成检查，验证结果已确认**
- 目标周期: 3
- 迭代: 1
- 验证器尝试次数: 2
- 完成时间: 2026-09-22T06:33:02.170Z
- 摘要: 独立 Verifier 已核对正式 brief、完整 Spec、候选业务文档、共享场景与 Runtime 检查；A1-A13 全部满足，四项契约歧义已消除，追踪矩阵与链接静态证据通过，未发现阻塞或失败项。

## 验收

| 编号 | 结果 | 来源 | 验收项 | 原因 |
| --- | --- | --- | --- | --- |
| A1 | passed | brief.md | Scenario: A1 学习版范围与生产强化清晰分层。给定读者进入产品真源，当查看 Learning Profile 时，能够逐项找到本次十类必须能力、明确非目标和后续生产强化；内存实现边界不会被误写成删除幂等、冲突、预算、阻断、冻结或轨迹能力。 | Reference Learning Profile 完整区分十类必须能力、明确非目标与后续生产强化，并保留内存运行期业务约束。 |
| A2 | passed | brief.md | Scenario: A2 支付多 attempt 与渠道异常具有单一语义。给定一笔支付存在多个独立 attempt，当出现受理、成功、失败、未知、重复、迟到、未知引用或多个成功结果时，契约给出稳定对象、状态、结果处置和最终性；最多形成一个被接受的支付成功事实，其余冲突可查询并进入人工核对。 | 支付意图、多独立 attempt、渠道受理与结果 disposition 覆盖重复、冲突、迟到、未知引用、未知结果及多个成功，且最多接受一份成功事实。 |
| A3 | passed | brief.md | Scenario: A3 退款 attempt 与预算守恒。给定成功支付存在可退款预算，当并发退款、退款 attempt 重试、明确失败、未知结果或成功结果发生时，预算只预占一次，失败只释放一次，成功只确认一次，未知和待核对继续占用，任意时刻不得超退。 | 退款申请、独立 attempt、预算预占/保持/释放/确认及并发守恒语义完整且有共享场景覆盖。 |
| A4 | passed | brief.md | Scenario: A4 权威列表支持一致筛选和稳定分页。给定支付、退款、`ReconciliationRun`、结算单或人工核对事项集合，当按商户、状态、时间和领域身份筛选并翻页时，两个后端使用不可变 `sortTime + id` 的 keyset cursor；同一筛选下不重复或遗漏游标之前已存在的项目，新增且排序更靠前的记录不回填后续页；不要求数据库级跨请求快照或 snapshot token。 | 五类权威列表统一使用不可变 sortTime+id keyset cursor、非物理删除与筛选绑定，不要求 snapshot token。 |
| A5 | passed | brief.md | Scenario: A5 权威账单 revision 与对账重跑不改写事实。给定同一账单存在多个不可变 revision，当账单到达、暂不可读、重试、重跑、产生差异、追加处置或补录确认时，较低 revision 不回退当前权威版本，各个 `ReconciliationRun` 可区分且只有一个有效结论，原始平台和渠道证据均保留；`AuthoritativeBill/BillRevision` 是运行输入与证据，不构成另一种运行资源。 | AuthoritativeBill/BillRevision 作为输入证据，ReconciliationRun 作为唯一运行主资源；revision、重跑、差异、处置和确认事实均为追加式。 |
| A6 | passed | brief.md | Scenario: A6 结算从准备到替代完整可观察。给定一个结算范围，当准备候选、记录纳入/排除、确认冻结、执行并得到成功、失败或未知结果，以及作废和替代时，范围唯一、构成可追溯、未知结果禁止换身份重付，作废和替代保留原因、操作人和证据。 | 结算准备、纳入/排除、确认冻结、执行成功/失败/未知、作废与替代流程完整，并保持范围与执行身份约束。 |
| A7 | passed | brief.md | Scenario: A7 paymentId 轨迹覆盖全部关联事实。给定一笔支付经历多次尝试、渠道回执/结果、退款、通知、对账、结算和人工处置，当按 `paymentId` 查询轨迹时，返回稳定时间序列，包含业务发生时间、平台记录时间、关联身份、结果和证据引用。 | paymentId 时间线覆盖支付、attempt、回执、退款预算、通知、账单/对账、结算和人工动作，并定义稳定排序。 |
| A8 | passed | brief.md | Scenario: A8 通用 API 契约可跨后端复用。给定相同命令或查询，当分别请求两个后端时，Money、身份、幂等重放/冲突、`OperationReceipt`、`Operation`、`ApiError`、最终性、列表页面和资源表示遵循相同字段与枚举语义；同步校验或业务规则拒绝只返回 `ApiError`，只有已受理命令才返回 receipt。 | Money、稳定身份、幂等、OperationReceipt、Operation/readAfter、ApiError 与最终性语义统一；同步拒绝和受理边界明确。 |
| A9 | passed | brief.md | Scenario: A9 reference/sandbox 闭环可重复。给定同一 fixture、逻辑时钟和 reference policy，当驱动渠道、账单和结算执行器返回成功、失败、未知、重复或冲突结果时，重复运行从干净运行时得到相同业务观察结果，且文档明确不代表真实资金移动或生产可靠性。 | reference channel、bill provider、settlement executor、逻辑时钟与 fixture 定义可重复本地闭环，且明确不代表生产能力。 |
| A10 | passed | brief.md | Scenario: A10 同一黑盒场景约束两个后端。给定 Shared Backend Acceptance Scenarios，当 WOW 与 CAP4K 后端各自完成实现后，必须运行相同场景 ID、fixture 和断言；本模板只登记 `planned` 目标映射，不把文档完成视为后端实现证据。 | 共同黑盒协议要求两个后端使用相同 PAY-AC、fixture、ReferencePolicy、逻辑时钟和规范化观察结果。 |
| A11 | passed | brief.md | Scenario: A11 既有追踪关系被保留并扩展。给定现有 PAY-BR/PAY-AC 编号，当新增统一契约场景时，旧编号不复用、不复制，仍有效的旧场景继续映射，新场景补充当前缺口，`traceability.yaml` 中所有 source 与 acceptance ID 可解析且状态均为 `planned`。 | 62 个 PAY-BR、67 个 PAY-AC 锚点唯一；113 条正反向映射一致；source 均可解析，129 个状态全部 planned。 |
| A12 | passed | brief.md | Scenario: A12 学习版人工处置保留责任证据但不伪装生产授权。给定迟到成功、补录确认、解除阻断、结算作废或替代，当执行人工动作时，必须记录 `actorId`、原因、证据和时间；本次不要求登录、角色校验或双人授权，相关生产安全能力明确列入后续强化。 | 人工处置要求 actorId、原因、证据和时间，同时明确不宣称真实身份、RBAC 或双人授权。 |
| A13 | passed | brief.md | Scenario: A13 已受理命令通过统一 Operation 协议收敛。给定命令已返回 `ACCEPTED` 或 `ALREADY_ACCEPTED` receipt，但资源 Projection 暂不可见，当客户端按 `readAfter` 查询 operation 时，资源读取不得返回业务 `NOT_FOUND`，而应返回可重试的 `RESOURCE_NOT_READY`；轮询在 operation 到达 `SUCCEEDED`、`FAILED` 或 `REVIEW_REQUIRED` 时结束，观察超时只表示暂未收敛，不等于支付、退款或结算失败，并可继续使用同一 `operationId` 查询。 | 已受理命令可通过 Operation/readAfter 收敛；Projection 未就绪返回 RESOURCE_NOT_READY，轮询终态和观察超时非业务失败语义明确。 |

## 检查

| 检查 | 命令 | 工作目录 | 状态 | 退出码 | 耗时 |
| --- | --- | --- | --- | ---: | ---: |
| Git whitespace validation | diff --check | . | passed | 0 | 522 ms |
| Traceability, anchors, planned states and local links | -c from pathlib import Path from collections import Counter from urllib.parse import unquote import re import yaml root = Path.cwd() trace = yaml.safe_load((root / "docs/traceability.yaml").read_text(encoding="utf-8")) rules = (root / "docs/business/rules.md").read_text(encoding="utf-8") scenarios = (root / "docs/acceptance/scenarios.md").read_text(encoding="utf-8") br = re.findall(r'<a\s+id="(pay-br-\d{3})"\s*></a>', rules, flags=re.I) ac = re.findall(r'<a\s+id="(pay-ac-\d{3})"\s*></a>', scenarios, flags=re.I) requirements = trace["requirements"] acceptance = trace["acceptance"] reverse = trace["acceptance_to_requirements"] assert trace["schema_version"] == 2 assert not [value for value, count in Counter(br).items() if count != 1] assert not [value for value, count in Counter(ac).items() if count != 1] assert set(requirements) == {value.upper() for value in br} assert set(acceptance) == {value.upper() for value in ac} assert set(reverse) == set(acceptance) assert all(entry["status"] == "planned" for entry in requirements.values()) assert all(entry["status"] == "planned" for entry in acceptance.values()) forward_pairs = {(br_id, ac_id) for br_id, entry in requirements.items() for ac_id in entry["acceptance_ids"]} reverse_pairs = {(br_id, ac_id) for ac_id, br_ids in reverse.items() for br_id in br_ids} assert forward_pairs == reverse_pairs for item_id, entry in {**requirements, **acceptance}.items(): path_text, _, fragment = entry["source"].partition("#") target = root / path_text assert target.is_file(), (item_id, path_text) assert not fragment or f'id="{fragment}"' in target.read_text(encoding="utf-8"), (item_id, fragment) markdown_files = [ root / "README.md", *(root / "docs/business").glob("*.md"), root / "docs/acceptance/scenarios.md", root / "docs/comet/changes/freeze-reference-learning-business-contract/brief.md", root / "docs/comet/changes/freeze-reference-learning-business-contract/specs/reference-learning-business-contract/spec.md", ] for source in markdown_files: text = source.read_text(encoding="utf-8") for raw in re.findall(r'!?\[[^\]]*\]\(([^)]+)\)', text): target = raw.strip().split()[0].strip("<>") if not target or target.startswith(("#", "http://", "https://", "mailto:")): continue path_text = unquote(target.partition("#")[0]) assert (source.parent / path_text).resolve().exists(), (source, target) print(f"traceability ok: {len(requirements)} requirements, {len(acceptance)} acceptance scenarios, {len(forward_pairs)} mapping pairs; all planned") | . | passed | 0 | 456 ms |

### Builder 报告的证据

以下为 Builder 报告，不等同于 Runtime 检查凭据或独立验收结果。

- development-static-audit: passed — PyYAML 解析成功；62 个 PAY-BR 与 67 个 PAY-AC 锚点唯一；129 个条目全部 planned；113 对正反向映射一致；129 个 source 和 53 个本地 Markdown 链接有效。
- git-diff-check: passed — git diff --check 退出码 0；仅输出 Windows 工作区的 LF 到 CRLF 提示。
- independent-read-only-pre-review: passed — 独立只读审查确认四项契约歧义及核心业务范围一致；发现的默认 policy 隐含输入问题已修复为全局显式验收输入。
- 已知限制: 本 change 只整理文档规格，仓库没有可识别的运行时代码构建或测试入口；最终命令检查以 YAML、锚点、映射、链接和 diff 静态验证为主。
- 已知限制: WOW、CAP4K 与前端项目未修改；全部 PAY-BR/PAY-AC 仍为 planned，文档冻结不构成后端实现或验收证据。

## 阻塞项

_无。_

## 风险与跳过的工作

- 本 change 验证的是统一业务契约文档、场景与追踪矩阵；WOW、CAP4K 的实际实现和黑盒运行证据仍按约束保持 planned，需在后续两个后端迭代中分别产生。

## 之前的迭代

| 目标周期 | 迭代 | 尝试 | 结果 | 未解决项 | 摘要 | 完成时间 |
| ---: | ---: | ---: | --- | --- | --- | --- |
| 1 | 0 | 0 | recovery | — | Native confirmed acceptance criteria changed | 2026-09-22T04:55:37.189Z |
| 2 | 1 | 0 | recovery | — | Native Shape artifacts changed | 2026-09-22T06:22:34.688Z |
| 3 | 1 | 1 | execution-error | — | 正式 Verifier 子代理首次动作提交 verifier-started 时被 Codey 能力门禁拒绝：该只读角色未声明 command.execute，禁止执行 comet CLI。Verifier 未读取候选、未提交启动回执或验收结果。下一次将改用具备命令执行能力但明确禁止修改候选文件的独立 Verifier。 | 2026-09-22T06:25:53.577Z |
| 3 | 1 | 2 | pass | — | 独立 Verifier 已核对正式 brief、完整 Spec、候选业务文档、共享场景与 Runtime 检查；A1-A13 全部满足，四项契约歧义已消除，追踪矩阵与链接静态证据通过，未发现阻塞或失败项。 | 2026-09-22T06:33:02.170Z |



## 结论

独立 Verifier 已核对正式 brief、完整 Spec、候选业务文档、共享场景与 Runtime 检查；A1-A13 全部满足，四项契约歧义已消除，追踪矩阵与链接静态证据通过，未发现阻塞或失败项。
