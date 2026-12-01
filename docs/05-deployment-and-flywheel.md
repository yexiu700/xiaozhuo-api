# 05. 美国云主机 Docker 部署、安全与数据飞轮

## 1. 部署拓扑（美国 Linux 云主机 + Docker Compose）

```text
外部渠道 (Shopify / App / 千牛 / 客服台)
        │ HTTPS (TLS)
        ▼
云主机 Nginx / Caddy (proxy_read_timeout 120s)
        │ HTTP 127.0.0.1:8787
        ▼
Docker 容器: xiaozhuo-api (python:3.11-slim, non-root, 2C 2G-4G)
  ├── FastAPI + Uvicorn (单 worker 或配 Redis 后多 worker)
  ├── 容器内薄代理 127.0.0.1:18080 ──▶ https://cpa.arzopa.com/v1 (美区直连)
  ├── 每日 00:30 同步器 ──▶ https://open.feishu.cn/open-apis/... (仅拉知识库表)
  ├── ./data:/data   (宿主机本地盘持久化 SQLite WAL，严禁放 NFS)
  └── ./logs:/logs   (宿主机本地盘持久化 JSONL 审计日志)
```

### 关键部署要点

1. **反代超时**：同步等待 L2 AGY（`wait_heavy=true`）最长可达 60 秒，Nginx 必须设置 `proxy_read_timeout 120s;` 与 `proxy_send_timeout 120s;`。
2. **SQLite 卷要求**：`./data:/data` 必须挂载云主机**本地磁盘**（NVMe/SSD），严禁挂载 NFS/SMB 网络盘，避免 SQLite WAL 文件锁异常。
3. **容器内不嵌套二层沙箱**：由 Docker 本身提供隔离（非 root 用户 `appuser`、镜像内代码只读、资源配额 `cpus: 2.0`、`mem_limit: 2g`、禁用多余系统能力 `cap_drop: [ALL]`），避免在无特权容器内再启二层内核沙箱导致权限报错。
4. **冷启动首包保障**：首次部署可在启动容器前将一份现成的 `kefu_faq.sqlite3` 拷入 `./data/`，或启动后立即调一次 `POST /v1/admin/kb/sync` 初始化镜像。

---

## 2. 完整环境变量清单

| 变量名 | 默认值 / 示例 | 说明 |
|---|---|---|
| `API_HOST` / `API_PORT` | `0.0.0.0` / `8787` | 服务监听地址与端口 |
| `CHANNEL_API_KEYS` | `shopify:sk-xxx,app:sk-yyy` | 多渠道 Bearer Key（逗号分隔 `channel:key`） |
| `ADMIN_API_KEY` | `admin-sk-xxx` | 管理端接口专用 Key（必须与业务 Key 隔离） |
| `CHANNEL_RATE_LIMIT_RPM` | `120` | 单渠道每分钟最大请求数 |
| `KB_DB_PATH` | `/data/kefu_faq.sqlite3` | 本地 SQLite 镜像路径 |
| `KB_STRICT_VALID_ONLY` | `true` | 是否严格仅查 `status='有效'` |
| `KB_MAX_SNAPSHOT_AGE_HOURS` | `36.0` | 快照过期告警阈值 |
| `CPA_BASE_URL` | `https://cpa.arzopa.com/v1` | 公司统一模型网关地址 |
| `CPA_API_KEY` | `cpa_napi_...` | CPA 上游鉴权 Key |
| `L1_MODEL` | `deepseek-flash` | L0-b 意图判别与 L1 轻量回答模型 |
| `L1_TIMEOUT_SECONDS` | `15.0` | L1 单次生成超时 |
| `HEAVY_RUNNER_MODE` | `agy_sdk_cpa` | L2 引擎驱动：`agy_sdk_cpa`（默认）或 `cpa_react`（兼容回退） |
| `L2_MODEL` | `Gemini 4 Hydrogen` | L2 AGY 重编排模型 |
| `CPA_BRIDGE_PORT` | `18080` | 容器内本地无鉴权桥接端口（仅绑定 `127.0.0.1`） |
| `L2_MAX_CONCURRENCY` | `4` | L2 AGY 最大并发数（`asyncio.Semaphore`） |
| `L2_TIMEOUT_SECONDS` | `60.0` | L2 单次任务硬超时 |
| `L2_MAX_TOOL_CALLS` | `4` | L2 单请求工具调用次数上限 |
| `SYNC_ENABLED` | `true` | 是否开启容器内每日定时同步 |
| `SYNC_CRON_HOUR` / `SYNC_CRON_MINUTE` | `0` / `30` | 每日定时同步时间（Asia/Shanghai） |
| `FEISHU_APP_ID` / `FEISHU_APP_SECRET` | `cli_xxx` / `xxx` | 飞书自建应用凭证（仅用于拉取 `知识库表`） |
| `FEISHU_BASE_TOKEN` | `KmyjbyKbfawbTHs945gcRpN5nlh` | 客服中台 Base Token |
| `FEISHU_KNOWLEDGE_TABLE_ID` | `tbl9qxML1AAzgBer` | `知识库表` ID |
| `AUDIT_LOG_PATH` | `/logs/audit.jsonl` | 脱敏审计日志路径 |

---

## 3. 审计日志与「70% → 99%」数据飞轮

### 3.1 脱敏审计日志（`/logs/audit.jsonl`）
每条 `/v1/chat/reply` 和 `/v1/feedback` 请求写入一行 JSON，严禁写入 API Key 或隐私凭证：
- 核心字段：`ts`、`request_id`、`conversation_id`、`channel`、`route`（`l0_rule`/`l0_fast_llm`/`l1_rag`/`l2_agy`/`fallback`）、`escalated`、`intent`、`sentiment`、`confidence`、`handoff_required`、`match_quality`、`cited_nos`、`quality_gate_passed`、`downgraded`、`timings_ms`、`question_preview`（截断至 200 字）。

### 3.2 每周数据飞轮 SOP（把解决率从 ~60% 拉向 99%）
1. **每周盘点 `GET /v1/admin/metrics/summary` 与 `/v1/feedback`**：
   - 提取「`confidence == "low"` 且 `handoff == true`」的高频问题 Top 20；
   - 提取人工修改率最高的回复模式。
2. **两项低成本高回报动作**：
   - **激活存量**：当前飞书 `知识库表` 还有 **267 条 `待优化` + 19 条 `待完善`** 条目被严格门禁隔离；运营按高频顺序清洗并改为 `有效`，即可快速解锁存量覆盖率；
   - **增量补库 + 工具迭代**：缺知识补写进 `知识库表`（次日 `00:30` 自动同步生效）；需查商品/查订单/查日志的诉求按二期、三期规划解锁对应只读工具插件。
3. **上线前回归守门（`tests/eval_cases.json`）**：
   - 必须覆盖 5 类基准用例：① L0 寒暄与混句防误杀、② L1 强命中 FAQ、③ L2 AGY 多轮深搜、④ 退货退款 4 级决策（不越权 + 防重复）、⑤ 知识盲区安全降级；每次调 Prompt 或换模型前先跑全量回归。
