# 03. 对客安全、退换货决策树与质量门禁规范

## 1. 对客模式输出隔离原则

`xiaozhuo-api` 直接面向终端客户（`end_customer`），与飞书群内给内部客服看的「小卓三段式」存在严格区别：

| 内容项 | 对客正文 `reply.text` | 后台字段 `internal` / `suggested_actions` |
|---|---|---|
| **安抚话术、排错步骤、政策解答、缺失信息索取** | ✅ 允许输出 | — |
| **`record_id`、知识编号、`知识库`/`可信度` 字样** | ❌ 严禁出现 | ✅ 仅放 `internal.citations` |
| **故障原因判断（给坐席看）** | ❌ 不生硬拼段 | ✅ 放 `suggested_actions[].internal_note` |
| **【建议回复】【原因】【证据块】段落标记** | ❌ 严禁出现 | — |
| **退货/退款/补发/赔付审批提案** | ❌ 严禁承诺资金动作 | ✅ 放 `suggested_actions[]` + `handoff` |

---

## 2. 退货退款 4 级决策树

当识别到客户涉及退货、退款、换货、保修或升级投诉时，按以下 4 级策略路由并输出对应话术与结构化提案：

| 级别 | 触发条件 | 对客话术策略 (`reply.text`) | 后台动作 (`handoff` + `suggested_actions`) |
|---|---|---|---|
| **① 纯政策咨询** | 询问退换货时限、运费、质保期、无具体故障也未要求立刻退单 | 严格按 `知识库表(有效)` 官方售后口径作答，并礼貌询问具体产品情况 | `handoff.required = false` |
| **② 故障引发想退换（首轮挽单）** | 首次反馈故障并附带“不想用了/想退货”，且有效知识库有明确、1 分钟内可执行的排查方案 | **先致歉共情 + 给 1 步高把握快速排查** + **主动留出退换兜底**（“若试完仍未恢复或您更倾向直接退换，请发我订单号，马上为您登记办理”） | 输出 `action_type: "collect_info"`（`handoff.required = false`，若下轮仍无效立即转 ③） |
| **③ 排查无效 / 明确坚持退换** | `history` 显示客户已做过排查仍无效，或客户明确拒绝排查坚持退货/退款 | **立即停止再推荐重启/换线等排错步骤**；诚恳致歉 + **一次性收齐售后必备字段**（订单号、购买平台/渠道、故障照片或短视频），说明已转接售后专员处理 | `handoff.required = true`（`priority: "high"`, `queue: "after_sales_refund"`）+ 输出 `after_sales_proposal` |
| **④ 高风险投诉 / 情绪升级** | 出现“差评、12315、投诉平台、诉讼、信用卡拒付（chargeback）、骗子”等高危信号 | 立即降温安抚，**绝不争辩、绝不乱承诺补偿/免退货**，告知已升级加急专员对接 | `handoff.required = true`（`priority: "urgent"`, `queue: "escalation_risk"`）+ `risk_flags` |

### `suggested_actions` 标准结构

1. **`after_sales_proposal`（售后处理提案）**：
   - `recommended_resolution`: `"return_or_replace" | "replace" | "return_refund" | "repair" | "human_review"`
   - `requires_human_approval`: 恒为 `true`（公用 API 绝不越权自动退款）
   - `missing_fields`: 尚缺字段列表，如 `["order_no", "purchase_channel", "defect_media"]`
   - `collected_fields`: 已从本轮或 `history` / `context` 收集到的 `product_model`、`order_no`、`device_sn`、`symptom`、`troubleshooting_done`
   - `policy_basis`: 引用的有效知识条目 `{ "record_id": "...", "knowledge_no": "...", "summary": "..." }`
   - `internal_note`: 给人工坐席看的 1–2 句接管要点
   - *(二期接入 `order_tools` 后自动追加 `warranty_eligible` 与 `days_since_purchase` 计算字段)*
2. **`collect_info`（首轮挽单/信息收集）**：记录已建议步骤和期待客户补充的关键字段。

---

## 3. 低可信 / 知识盲区安全兜底规范

当 L1 + L2 AGY 均未命中有效知识，或触发超时/异常/门禁修正失败时，**严禁编造答案、严禁对客户说“知识库没有相关记录”或“AI 无法判断”**，统一按客户语言输出标准安全兜底话术并置 `handoff.required = true`、`confidence = "low"`：

- **中文兜底示例**：
  > “为了确保给您提供准确的处理方案，我这边需要请产品专员为您进一步核实确认，已经为您转接人工客服。方便的话可以先留一下您的设备型号和购买订单号，专员接手后会第一时间帮您处理。”
- **英文兜底示例**：
  > "To make sure we give you the most accurate solution, I am escalating your request to a specialist for verification. If convenient, please share your device model and order number so our team can assist you right away."

---

## 4. 5 条确定性质量门禁（`app/quality_gate.py`）

每次 `/v1/chat/reply` 在返回前，由独立于 LLM 的确定性 Python 代码执行以下 5 项检查（复用并加严自 `/Users/claw-1/kefu-workspace/scripts/reply_policy.py`）：

| 编号 | 门禁项 | 校验规则（代码示例级别） | 触发后的动作 |
|---|---|---|---|
| **G1** | **内部信息零泄露** | 扫描 `reply.text` 是否匹配 `/Users/`, `recv[A-Za-z0-9]+`, `knowledge_snapshot`, `productID`, `可信度`, `知识编号`, `知识库`, `record_id`, `【建议回复】`, `【原因】`, `【证据块】`, `需人工验证` | 拦截并提示模型重写（最多 1 次） |
| **G2** | **禁止越权承诺** | 扫描 `reply.text` 是否出现未经授权的资金/赔付承诺，如 `已为您退款`, `立刻给您全额退款`, `免费补发一台`, `无需退回直接退款`, `赔偿您.*元`, `full refund has been issued` | 拦截并提示模型重写（最多 1 次） |
| **G3** | **高可信引用真伪校验** | 若 `confidence == "high"` 且 `intent != "chitchat"`：要求 `citations` 非空，且每条 `record_id` 必须存在于本轮实际检索到的有效知识集合 `retrieved_ids` 中 | 清除虚假引用；若无有效引用则自动触发重写或降级 `confidence = "low"` |
| **G4** | **多轮防重复排查** | 解析 `history` 中过往 `assistant` 消息提取 `prior_actions`（复用 `reply_policy.ACTION_PATTERNS`），若客户最新消息命中 `FAILURE_MARKERS`（还是/试过了/没解决）或明确退换意愿，而新回复 `current_actions <= prior_actions` 且无新收口/转人工信号 | 拦截并强制改为收齐资料 + `handoff.required = true` |
| **G5** | **修正上限与失败安全降级** | 触发 G1–G4 时最多回炉让原通道模型修正 **1 次**；若修正后仍命中任何门禁，立即丢弃模型文本，替换为安全兜底话术并置 `handoff.required = true`, `quality_gate.downgraded = true` | 保证永远输出安全合规回复 |
