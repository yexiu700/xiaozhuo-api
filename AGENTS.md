# xiaozhuo-api Project Memory & Engineering Contract

## 1. 项目定位

- **项目名称**：`xiaozhuo-api`（公用客诉 Agent HTTP API 服务）
- **服务对象**：直接面向终端客户（`end_customer`）的自动化客服与客诉处理引擎，供独立站、App、电商客服台等各业务渠道通过统一 REST API 接入。
- **部署目标**：美国 Linux 云主机（推荐 2C4G+）通过 **Docker Compose** 独立运行。
- **核心架构模式**：
  - **纯无状态 API**：服务端不持久化会话历史；调用方通过请求体传入 `history`，API 实时计算已排查动作账本以防重复建议；`conversation_id` 仅用于日志与链路追踪透传。
  - **同语种直出**：自动识别或按 `context.language` 用客户同语种直接生成 `reply.text`，**不额外生成 `zh_summary` 中文摘要**。
  - **L0 / L1 / L2 三层漏斗路由**（详见 [docs/01-architecture.md](docs/01-architecture.md)）。

---

## 2. 零影响隔离红线

1. **完全独立自包含**：`/Users/claw-1/xiaozhuo-api/` 严禁耦合、修改或破坏 `/Users/claw-1/kefu-workspace/` 下现有飞书 `kefu-bot`、`/Users/claw-1/kefu-workspace/AGENTS.md`、`/Users/claw-1/kefu-workspace/.agents/skills/` 或 `~/.cc-connect/` 配置。
2. **禁止修改硬链接脚本**：`/Users/claw-1/kefu-workspace/.agents/skills/kefu-faq/scripts/local_kb.py` 与 `~/.codex/skills/kefu-faq/scripts/local_kb.py` 为同一 inode 硬链接。`xiaozhuo-api` 必须在内部独立维护精简检索模块（如 `app/kb_engine.py`），**禁止直接修改 `local_kb.py`**。
3. **渠道无关**：服务内严禁包含任何飞书群消息推送、飞书话题合并转发、禅道写单等渠道副作用逻辑。

---

## 3. 数据源与查询硬门禁

1. **唯一数据源**：飞书多维表格 `知识库表`（Base token：`KmyjbyKbfawbTHs945gcRpN5nlh`，Table ID：`tbl9qxML1AAzgBer`）每日离线同步至本地 SQLite 镜像（默认 `/data/kefu_faq.sqlite3`）的 `knowledge` 与 `knowledge_fts` 表。
2. **严格状态过滤**：**所有在线检索、API 列表/详情查询、L1/L2 工具调用，默认必须强制过滤 `status = '有效'`**（参考基线：623 条全量记录中 333 条为 `有效`）。严禁将 `待优化`、`待完善`、`待处理`、`过期` 状态记录用于终端客户自动回复。
3. **运行时零飞书查询**：
   - 在线请求链路（`/v1/kb/*`、`/v1/chat/reply`、`/v1/tasks/*`）**严禁**调用任何飞书 Wiki、云文档、电子表格或 Base 实时接口；
   - Docker 容器内**严禁安装 `lark-cli`**；
   - 每日离线同步（默认 `00:30` Asia/Shanghai）仅通过飞书应用凭证（`FEISHU_APP_ID` + `FEISHU_APP_SECRET` → `tenant_access_token`）调用 Bitable OpenAPI 单向拉取 `知识库表`，全量校验非空后原子替换本地镜像。
4. **一期表范围限制**：一期严禁查询 `customer_cases`、`today_cases`、`product_specs`（即使挂载的 SQLite 文件中存在这些表，代码层面也必须完全屏蔽）。

---

## 4. 对客安全红线（5 条硬门禁）

面向终端客户的 `reply.text` 在返回前必须经过 `app/quality_gate.py` 确定性校验，详见 [docs/03-after-sales-and-quality-gate.md](docs/03-after-sales-and-quality-gate.md)：

1. **内部信息零泄露**：`reply.text` 严禁出现 `record_id`（如 `recv...`）、知识编号、`可信度`、`知识库`、本地路径、API 名称、`【建议回复】`/`【原因】`/`【证据块】` 等内部标识或段落头。
2. **严禁越权承诺**：`reply.text` 严禁出现未经授权的退款、免退货、补发新机、赔付金额等承诺性措辞（如“已为您退款”“免费补发一台”）。退换货诉求一律以结构化 `suggested_actions`（`requires_human_approval: true`）+ `handoff` 交给接入方系统审批。
3. **强引用真伪核验**：当 `confidence == "high"` 时，模型输出的 `citations` 中至少包含 1 个真实存在于本轮有效知识命中列表的 `record_id`，严禁编造或引用未命中的条目。
4. **多轮防重复排查**：根据请求传入的 `history` 实时提取已执行/已建议动作（重启、换线、重置、升级等），当客户本轮反馈方案无效或明确坚持退换时，禁止重复推荐相同动作，必须转入一次性资料收齐并输出 `handoff.required = true`。
5. **自动修正与安全降级**：触发任一门禁时，最多允许回炉让模型修正 **1 次**；若仍不通过或发生超时/异常，强制降级为预设安全对客安抚话术并置 `handoff.required = true`，**宁可转人工，绝不发错话**。

---

## 5. 三层路由、模型与工具约定

1. **L0 极速门控**：
   - **L0-a 规则直出（`< 5 ms`）**：仅当剥离寒暄/标点/表情后无业务词汇时（纯打招呼、致谢、身份询问）直接回复；混合句（如“你好，屏幕黑屏怎么办”）必须放行进 L1。
   - **L0-b 快模型意图防误升（`< 1 s`）**：L1 未命中（`weak`/`none`）时，调用 `deepseek-flash` 做极简分类；确认为纯闲聊/无关杂问则当场回复，**绝不唤醒 L2**。
2. **L1 轻量通道**：
   - 本地 SQLite 只读检索（`mode=ro`，`< 30 ms`），支持结合 `history` 补全最近提及的产品型号；
   - `strong` 命中时调用 `deepseek-flash`（直连 `https://cpa.arzopa.com/v1`）合成纯净对客话术（`1.5–3.5 s`）；若模型自评为 `confidence == "low"` 且 `mode == "auto"`，升级至 L2。
   - `weak` / `none` 命中时**直接跳过 L1 LLM**，进入 L0-b 分类后按需升级 L2。
3. **L2 重编排通道（AGY + `Gemini 4 Hydrogen`）**：
   - 默认驱动 `agy_sdk_cpa`：使用 `google-antigravity` Python SDK（`LocalOpenAIAgentConfig`）通过容器内本地薄鉴权转发代理（自动补齐 CPA Bearer Token）调用 `https://cpa.arzopa.com/v1` 的 `Gemini 4 Hydrogen`；
   - 同时保留 `cpa_react`（基于 `httpx` 的原生 OpenAI Tool-Calling 循环）作为兼容回退/热切驱动，通过 `HEAVY_RUNNER_MODE` 控制；
   - 资源护栏：容器级并发上限 `Semaphore(4)`，单任务硬超时 `60s`，单请求最多 `4` 轮工具调用；支持 `wait_heavy=true` 同步等待与 `wait_heavy=false` 异步任务（`GET /v1/tasks/{task_id}`，30 分钟内存 TTL）。
   - **一期工具白名单**：物理禁用一切内置 Shell、文件读写、联网搜索工具，仅注入 3 个只读本地知识库表工具（`search_knowledge_table`、`get_knowledge_record`、`list_knowledge_categories`）。

---

## 6. 分期演进与开发验收纪律

1. **分期范围**：
   - **一期（当前设计基线）**：公用 API 底座 + L0/L1/L2 混合路由 + 仅有效知识库表 + 每日离线同步 + Docker Compose + 退换货提案与质量门禁。
   - **二期**：启用 `product_tools`、`order_tools`（商品参数、订单与质保期校验）。
   - **三期**：启用 `log_tools`（`console.arzopa.com` Logcat）与多模态图片附件诊断。
   - **四期**：基于 `POST /v1/feedback` 与审计日志的数据飞轮闭环（覆盖 `待优化` 条目激活与高频未命中补库）。
2. **开发与验收纪律**：
   - 任何接口、字段、门禁或配置变更，必须同步更新 `docs/` 对应文档；
   - 任何代码提交前必须通过单元测试与 `tests/eval_cases.json` 五类场景回归测试；
   - `API_KEY`（多渠道 `channel:key`）、`ADMIN_API_KEY`、`FEISHU_APP_SECRET`、`CPA_API_KEY` 一律通过环境变量注入，严禁硬编码进代码或镜像层。
