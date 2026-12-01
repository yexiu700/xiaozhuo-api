# 01. 系统架构与三层混合路由设计

## 1. 「99% 客诉解决率」的全景拆解与 4 期演进

单靠大模型微调或提示词无法达到 99% 客诉解决率，必须通过**分层路由 + 工具化演进 + 数据飞轮**实现：

| 客诉桶 | 预估占比 | 典型场景 | 核心解法 | 落地分期 |
|---|---|---|---|---|
| **① 寒暄与轻交互** | ~5% | “你好”、“在吗”、“谢谢”、纯感谢/收尾 | L0-a 规则秒回 + L0-b 快模型拦截花式闲聊 | **一期** |
| **② 标准 FAQ / 操作 / 售后政策** | ~40% | 亮度变灰、配网步骤、导出照片、质保/退货政策 | L1 本地有效 `知识库表` FTS5 检索 + L2 AGY 多轮深搜 | **一期** |
| **③ 商品参数 / 订单 / 物流** | ~25% | 型号对比、发货进度、单号追踪、是否在质保期 | 接入只读 `product_tools` 与 `order_tools` | **二期** |
| **④ 设备/App 故障诊断** | ~20% | 离线/黑屏/P18 无信号、报错截图、铭牌 SN 识别 | 接入 `log_tools`（Logcat）与多模态图片解析 | **三期** |
| **⑤ 情绪投诉 / 退换审批 / 1% 盲区** | ~10% | 坚持退款、差评拒付风险、知识盲区 | 退换货 4 级提案 + 安全转人工 + `feedback` 补库飞轮 | **一期底座 + 四期闭环** |

---

## 2. 公用 API 的 4 条核心架构铁律

1. **渠道无关（Channel-Agnostic）**：API 不耦合飞书、千牛、Shopify、Amazon 或 App 工单后台；所有接入方统一传标准化请求体，并仅依赖 `reply`、`handoff`、`suggested_actions` 完成对客发送与内部流转。
2. **纯无状态（Stateless）**：容器内不落任何会话状态库；调用方通过 `history[]` 传入上下文，API 实时计算已建议过的排错动作并防重复。容器支持随时重启或无痛水平扩容。
3. **只读工具 + 提案化动作（Proposal-Only）**：查询工具只读执行；任何退款、退换、补发、建 Bug 等有状态写操作均以 `suggested_actions` 结构化提案输出（`requires_human_approval: true`），绝不越权自动执行。
4. **运行时零飞书查询与物理隔离**：在线路径只读本地 SQLite `knowledge` / `knowledge_fts`（且默认仅查 `status = '有效'`），容器内不装 `lark-cli`；每日离线同步任务与在线请求完全解耦。

---

## 3. 端到端系统架构图

```mermaid
flowchart LR
    subgraph Offline["离线单向同步 (每日 00:30 Asia/Shanghai)"]
        Bitable["飞书多维表格<br/>知识库表 (tbl9qxML1AAzgBer)"] -->|"飞书应用 OpenAPI<br/>tenant_access_token"| Sync["kb_sync.py<br/>非空校验 + 原子替换"]
        Sync -->|"SQLite WAL 写事务"| DB[("/data/kefu_faq.sqlite3<br/>仅在线读 knowledge (有效)")]
    end

    subgraph Container["美国云主机 Docker: xiaozhuo-api"]
        Client["各渠道调用方<br/>(独立站 / App / 客服台)"] -->|"HTTPS + Channel Bearer Key"| GW["FastAPI 网关<br/>auth + rate_limit + schemas"]

        GW -->|"/v1/kb/search & /records"| KB["kb_engine.py (mode=ro)<br/>FTS5 + 型号加权 (< 30 ms)"]
        KB --> DB

        GW -->|"/v1/chat/reply"| Router["三层路由引擎 (L0 -> L1 -> L2)"]
        Router -->|"L0-a/b"| L0["规则直出 & deepseek-flash 分类"]
        Router -->|"L1 strong"| L1["KB 检索 + deepseek-flash 生成"]
        Router -->|"L2 升级 (Semaphore=4)"| L2["HeavyRunner<br/>(agy_sdk_cpa / cpa_react)"]

        L2 -->|"LocalOpenAIAgentConfig<br/>无鉴权本地请求"| Bridge["本地薄鉴权桥接<br/>127.0.0.1:18080<br/>自动注入 CPA Bearer Token"]
        L2 -->|"只读工具白名单 (一期仅 KB)"| Tools["tools/registry.py<br/>kb_tools (一期启用)<br/>product/order/log (二三期插槽)"]
        Tools --> DB
        L1 -->|"HTTPS"| CPA["https://cpa.arzopa.com/v1<br/>(deepseek-flash / Gemini 4 Hydrogen)"]
        Bridge -->|"HTTPS"| CPA

        Router --> Gate["quality_gate.py<br/>5 条对客安全门禁 + 自动修正(≤1次)"]
        Gate --> Audit[("/logs/audit.jsonl<br/>脱敏审计日志")]
    end
```

---

## 4. L0 / L1 / L2 三层漏斗路由逻辑

```mermaid
flowchart TD
    In["POST /v1/chat/reply<br/>(message + history + context + options.mode)"] --> Pre["1. 前置检查: 历史动作账本 + 风险词检测"]

    Pre -->|"高危情绪(差评/拒付/投诉)且拒绝排查"| RiskOut["立即安抚 + 售后提案<br/>handoff=true, priority='urgent'"]
    Pre -->|"L0-a: 剥离标点/寒暄后无业务内容<br/>(如: 你好 / 在吗 / 谢谢 / 你是谁)"| L0aOut["L0-a 规则秒回 (< 5 ms)<br/>route='l0_rule', intent='chitchat'"]

    Pre -->|"含业务内容 或 混合句(你好, 屏幕黑屏)"| L1Search["2. L1 本地知识库检索 (< 30 ms)<br/>结合 history 补全最近产品型号<br/>WHERE status = '有效'"]

    L1Search -->|"match_quality == strong"| L1LLM["3a. L1 deepseek-flash 生成 (1.5-3.5 s)<br/>+ 质量门禁"]
    L1LLM -->|"confidence == high"| L1Out["返回对客回复<br/>route='l1_rag'"]
    L1LLM -->|"confidence == low<br/>(关键词命中但不能直接回答)"| EscCheck{"允许升级 L2?<br/>(mode == 'auto')"}

    L1Search -->|"match_quality == weak / none"| L0b["3b. L0-b deepseek-flash 快速意图判别 (< 1 s)"]
    L0b -->|"chitchat / 纯翻译润色 / 无关杂问"| L0bOut["L0-b 直接回复 (< 1 s)<br/>route='l0_fast_llm', 绝不进 L2"]
    L0b -->|"真实产品 / 故障 / 售后 / 退换问题"| EscCheck

    EscCheck -->|"否 (mode == 'lite')"| SafeOut["安全兜底话术<br/>handoff.required = true"]
    EscCheck -->|"是 (透传 L1 已搜词条避免重复)"| HeavyRun["4. L2 重编排通道<br/>wait_heavy=true 同步 / false 返回 task_id"]

    HeavyRun -->|"Semaphore(4) + 超时 60s"| AGY["AGY SDK (Gemini 4 Hydrogen)<br/>多轮改写深搜知识库表 (≤ 4 轮工具)"]
    AGY -->|"正常完成"| FinalGate["5 条对客安全门禁<br/>(失败最多自动修正 1 次)"]
    AGY -->|"超时 / 队列满 / 异常"| SafeOut
    FinalGate -->|"通过"| L2Out["返回结果<br/>route='l2_agy', escalated=true"]
    FinalGate -->|"修正后仍不通过"| SafeOut
```

### 关键路由细节说明

1. **防寒暄混句误杀**：用户输入“你好，Z1FC 亮度调不了怎么办”，L0-a 剥离“你好”和标点后剩余有效业务文本，不会触发寒暄直出，直接进入 L1 检索。
2. **多轮指代型号补全**：当本轮 `message.text` 未出现产品型号（例如追问“那它支持插 SD 卡吗？”），`kb_engine` 会回溯最近 2 轮 `history` 和 `context.product_model` 提取已知型号拼接到检索 query 中（仅用于本地召回，不篡改原始问题展示）。
3. **跳过无效 L1 LLM**：当 L1 本地检索为 `weak` 或 `none` 时，不把空/弱命中喂给 L1 生成模型，直接走 `L0-b`（极短 prompt `< 1s`）判断是否为花式闲聊，确认是业务问题再立即进 L2。
4. **`mode` 显式覆盖**：
   - `mode="auto"`（默认）：完整执行 `L0 → L1 → L2` 漏斗。
   - `mode="lite"`：严格停留在 `L0 / L1`，永远不触发 L2（适合要求 `< 4s` 强延迟保证的实时气泡场景）。
   - `mode="heavy"`：跳过 L1 LLM 生成（仍先做一次 `< 30ms` 初始检索供上下文参考），直接进 L2 AGY 深度编排。

---

## 5. L2 AGY（`Gemini 4 Hydrogen`）与 CPA 桥接架构

### 为什么需要容器内薄鉴权桥接（`cpa_auth_bridge.py`）？
经核查 `google-antigravity v0.1.24` SDK 源码（`local_openai_connection.py`）：
- `LocalAgentConfig` 默认校验 Google Gemini API Key 或 Vertex AI ADC；
- `LocalOpenAIAgentConfig` 支持通过 `base_url` 和 `model` 接入外部 OpenAI 兼容服务端，但底层 `GemmaEndpoint` **未暴露自定义 Bearer Token / API Key 注入字段**。

因此，在 Docker 容器内启动一个仅监听 `127.0.0.1:18080`（不对外暴露端口）的极简 aiohttp/FastAPI 异步本地桥接端点：
1. `LocalOpenAIAgentConfig(base_url="http://127.0.0.1:18080/v1", model="Gemini 4 Hydrogen", capabilities=..., policies=[deny("*")])` 向本地 `18080` 发请求；
2. `cpa_auth_bridge.py` 自动注入 `Authorization: Bearer <CPA_API_KEY>` 转发给 `https://cpa.arzopa.com/v1`（美国云主机直连，无海外代理握手抖动）；
3. **双驱动回退设计（`HeavyRunner` 抽象层）**：
   - 主驱动 `HEAVY_RUNNER_MODE=agy_sdk_cpa`：使用 `google-antigravity` Python SDK 跑 `Gemini 4 Hydrogen`；
   - 兼容回退 `HEAVY_RUNNER_MODE=cpa_react`：原生 `httpx` + OpenAI Tool-Calling 多步循环（同样调用 `Gemini 4 Hydrogen`）。若上线实测中遇到第三方网关对 `LocalOpenAIAgentConfig` 某项协议字段兼容异常，可通过修改一个环境变量瞬间无损切换，业务接口与工具层零改动。

---

## 6. 同步等待与异步任务降级（`wait_heavy`）

- **同步模式（`options.wait_heavy = true`，默认）**：L2 执行期间请求挂起等待（单任务硬超时 `60s`，配合反代 `proxy_read_timeout 120s`），完成后直接返回标准 `ChatReplyResponse`。
- **异步模式（`options.wait_heavy = false`）**：当路由决定升级 L2 时，API 立即返回 HTTP `202 Accepted` 及 `{ "accepted": true, "task_id": "task_xxx", "status": "queued" }`；调用方每 `1–2s` 轮询 `GET /v1/tasks/{task_id}` 获取最终 `ChatReplyResponse`。
- 一期任务状态存储在进程内 `TaskStore`（默认保留 `1800s` TTL，最多保留最近 1000 条已完结记录防内存膨胀）；多副本部署时如需异步轮询，需保证 Nginx 按 `task_id`/IP 粘性或四期升级为 Redis 存储。
