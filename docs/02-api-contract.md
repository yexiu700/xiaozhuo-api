# 02. 公用 HTTP API 契约规范

## 1. 通用约定

- **协议与编码**：HTTP/1.1 or HTTP/2，请求与响应均为 `application/json; charset=utf-8`。
- **链路追踪**：支持调用方传入 `X-Request-ID` 请求头；未传时服务端自动生成 `req_<12位hex>` 并在响应头与响应体 `request_id` 字段原样回传。
- **鉴权方式**：
  - `/healthz`：免鉴权（供 Docker `HEALTHCHECK` 与负载均衡探活，不返回任何敏感业务数据）。
  - 业务接口（`/v1/kb/*`、`/v1/chat/*`、`/v1/tasks/*`、`/v1/feedback`）：使用 `Authorization: Bearer <CHANNEL_API_KEY>`。密钥按渠道分配（配置格式 `channel:key`），鉴权层自动解析出 `channel` 用于审计归因与渠道级限流。
  - 管理接口（`/v1/admin/*`）：使用独立的 `Authorization: Bearer <ADMIN_API_KEY>`，业务渠道 Key 无权访问。
- **统一错误响应格式**：

```json
{
  "ok": false,
  "error_code": "INVALID_ARGUMENT",
  "message": "message.text must not be empty",
  "request_id": "req_9f3a2c10e8b1"
}
```

| HTTP 状态码 | `error_code` | 说明 |
|---|---|---|
| `200` | — | 请求同步成功 |
| `202` | — | `wait_heavy=false` 且已进入 L2 异步排队 |
| `400` / `422` | `INVALID_ARGUMENT` | 参数校验失败（空问题、超长文本、非法枚举值） |
| `401` | `UNAUTHORIZED` | 缺少或错误的 Bearer Token |
| `403` | `FORBIDDEN` | 业务 Key 试图调用 `/v1/admin/*` |
| `404` | `NOT_FOUND` | 知识记录或异步 `task_id` 不存在/已过期 |
| `429` | `RATE_LIMITED` | 触发渠道级并发或速率限制 |
| `503` | `KB_NOT_READY` | 本地 SQLite 知识镜像尚未初始化或不可读 |
| `500` | `INTERNAL_ERROR` | 未预期服务端异常 |

---

## 2. 端点清单

### 2.1 `GET /healthz`（健康检查）

**响应示例（`200`）**：
```json
{
  "ok": true,
  "service": "xiaozhuo-api",
  "version": "1.0.0",
  "kb": {
    "initialized": true,
    "effective_count": 333,
    "total_count": 623,
    "snapshot_at": "2026-12-01T00:30:04+08:00",
    "snapshot_age_hours": 11.5,
    "snapshot_stale": false
  },
  "heavy_runner": {
    "mode": "agy_sdk_cpa",
    "model": "Gemini 4 Hydrogen",
    "max_concurrency": 4,
    "active": 0
  }
}
```

---

### 2.2 `POST /v1/kb/search`（纯知识库表检索，无 LLM）

仅检索本地 `knowledge` / `knowledge_fts` 表，默认强制过滤 `status = '有效'`，预期耗时 `< 30 ms`。

**请求体**：
```json
{
  "query": "便携显示器亮度选项变灰色怎么解决",
  "limit": 5,
  "category": null,
  "strict_valid_only": true
}
```
- `query`（必填，1–1000 字符）：查询词或客户原话。
- `limit`（可选，默认 `5`，范围 `1–20`）：最大返回条数。
- `category`（可选）：按 `知识分类` 精确过滤（如 `"便携显示器"`、`"云相框"`）。
- `strict_valid_only`（可选，默认 `true`）：严格只检索 `status == "有效"` 的记录（生产渠道建议保持默认 `true`）。

**响应体（`200`）**：
```json
{
  "ok": true,
  "request_id": "req_a1b2c3d4e5f6",
  "query": "便携显示器亮度选项变灰色怎么解决",
  "terms": ["显示器", "亮度", "便携显示器亮度选项变灰色", "解决"],
  "match_quality": "strong",
  "evidence_available": true,
  "snapshot_at": "2026-12-01T10:16:39+08:00",
  "snapshot_age_hours": 1.67,
  "snapshot_stale": false,
  "hits": [
    {
      "record_id": "reczz28XVOwVHGMt",
      "knowledge_no": "600",
      "title": "便携显示器无法调节亮度排查（情景模式与HDR锁定/OSD重置）",
      "category": "便携显示器",
      "status": "有效",
      "content": "...",
      "score": 167.97,
      "matched_terms": ["显示器", "亮度"],
      "updated_at": ""
    }
  ],
  "timing_ms": 14.8
}
```

---

### 2.3 `GET /v1/kb/records`（分页浏览知识库表）

**Query 参数**：
- `category`（可选）：分类过滤
- `keyword`（可选）：标题或正文子串过滤
- `strict_valid_only`（默认 `true`）：仅返回 `有效` 记录
- `offset`（默认 `0`）、`limit`（默认 `20`，最大 `100`）

**响应体（`200`）**：返回 `total`、`offset`、`limit`、`items[]`、`snapshot_at`。

---

### 2.4 `GET /v1/kb/records/{id_or_no}`（单条知识详情）

支持传入 `record_id`（如 `reczz28XVOwVHGMt`）或 `knowledge_no`（如 `600`）。当 `strict_valid_only=true`（默认）时，非 `有效` 状态记录返回 `404`。

---

### 2.5 `POST /v1/chat/reply`（核心对客自动回复）

**请求体**：
```json
{
  "conversation_id": "conv_shopify_90812",
  "channel": "shopify_web",
  "message": {
    "text": "亮度调不了，选项是灰色的，而且我已经重置过 OSD 了还是不行，我要退货",
    "attachments": []
  },
  "history": [
    {
      "role": "customer",
      "text": "我的便携屏亮度变灰调不了怎么办？",
      "timestamp": "2026-12-01T18:20:00+08:00"
    },
    {
      "role": "assistant",
      "text": "您好，亮度选项变灰通常是因为开启了 HDR 或情景模式，麻烦打开显示器 OSD 菜单进入系统设置选择重置后再试一下。",
      "timestamp": "2026-12-01T18:20:03+08:00"
    }
  ],
  "context": {
    "language": "auto",
    "region": "CN",
    "product_model": "Z1FC",
    "order_no": null,
    "device_sn": null
  },
  "options": {
    "mode": "auto",
    "wait_heavy": true
  }
}
```

**字段说明**：
- `conversation_id`：仅透传与审计关联，**服务端不存储历史记录**。
- `history[]`：无状态多轮上下文（建议最近 ≤ 10 轮，每条含 `role: "customer" | "assistant"`、`text`）。
- `message.attachments[]`：三期多模态预留字段（结构 `{ "type": "image|file", "url": "...", "mime_type": "..." }`），一期安全忽略文本外附件。
- `context.language`：`"auto"`（默认，按客户输入语种直接回复）、`"zh"`、`"en"`、`"ja"` 等，**绝不输出额外的 `zh_summary`**。
- `options.mode`：`"auto"`（默认，L0→L1→L2 混合）、`"lite"`（仅 L0/L1）、`"heavy"`（直走 L2 AGY）。
- `options.wait_heavy`：`true`（默认同步等待）或 `false`（进入 L2 时立即返回 `202` + `task_id`）。

**同步响应体（`200`）**：
```json
{
  "ok": true,
  "request_id": "req_e5f6g7h8i9j0",
  "conversation_id": "conv_shopify_90812",
  "reply": {
    "text": "非常抱歉给您带来不便。您已经尝试重置 OSD 仍未恢复，为了尽快帮您办理退换货，麻烦提供一下您的订单号、购买渠道以及屏幕故障现象的照片或短视频，我马上为您转接售后专员加急处理。",
    "language": "zh"
  },
  "intent": "after_sales_return_refund",
  "sentiment": "frustrated",
  "confidence": "high",
  "route": "l1_rag",
  "escalated": false,
  "handoff": {
    "required": true,
    "priority": "high",
    "queue": "after_sales_refund",
    "reason": "客户反馈 OSD 重置无效并明确要求退货，需人工核验订单后办理退换"
  },
  "suggested_actions": [
    {
      "action_type": "after_sales_proposal",
      "recommended_resolution": "return_or_replace",
      "requires_human_approval": true,
      "missing_fields": ["order_no", "purchase_channel", "defect_media"],
      "collected_fields": {
        "product_model": "Z1FC",
        "symptom": "亮度选项变灰无法调节",
        "troubleshooting_done": ["重置"]
      },
      "policy_basis": {
        "record_id": "reczz28XVOwVHGMt",
        "knowledge_no": "600",
        "summary": "已排查 OSD 重置仍异常，按售后流程核验订单与故障凭证后办理退换"
      },
      "internal_note": "客户已做过 OSD 重置且表达退货意愿，禁止重复引导重置。"
    }
  ],
  "internal": {
    "match_quality": "strong",
    "citations": [
      {
        "record_id": "reczz28XVOwVHGMt",
        "knowledge_no": "600",
        "title": "便携显示器无法调节亮度排查（情景模式与HDR锁定/OSD重置）",
        "category": "便携显示器",
        "score": 167.97
      }
    ],
    "evidence_gap": null,
    "quality_gate": {
      "passed": true,
      "retried": false,
      "downgraded": false,
      "warnings": []
    },
    "timings_ms": {
      "l0": 1.2,
      "retrieval": 16.4,
      "llm": 2180.0,
      "gate": 0.9,
      "total": 2201.5
    }
  }
}
```

**异步入队响应体（`202`，仅当 `wait_heavy=false` 且触发 L2 时）**：
```json
{
  "ok": true,
  "accepted": true,
  "request_id": "req_112233445566",
  "task_id": "task_8a7b6c5d4e3f",
  "status": "queued",
  "poll_url": "/v1/tasks/task_8a7b6c5d4e3f"
}
```

---

### 2.6 `GET /v1/tasks/{task_id}`（异步 L2 任务结果轮询）

**响应体（`200`）**：
- 进行中：`{ "ok": true, "task_id": "...", "status": "queued" | "running", "created_at": "..." }`
- 已完成：`{ "ok": true, "task_id": "...", "status": "completed", "result": <与 /v1/chat/reply 相同的响应体> }`
- 失败/超时：`{ "ok": true, "task_id": "...", "status": "failed", "error": "...", "result": <安全降级兜底回复> }`

---

### 2.7 `POST /v1/feedback`（四期数据飞轮回流接口）

供接入方在工单结案或人工接管修改后回传真实结果，用于驱动每周知识补库与口径校准。

**请求体**：
```json
{
  "request_id": "req_e5f6g7h8i9j0",
  "conversation_id": "conv_shopify_90812",
  "channel": "shopify_web",
  "resolved_by_ai": false,
  "human_edited": true,
  "human_final_reply": "人工最终发给客户的回复正文",
  "customer_satisfied": true,
  "tags": ["missing_kb", "after_sales"]
}
```
**响应体（`200`）**：`{ "ok": true, "recorded": true, "request_id": "..." }`

---

### 2.8 管理接口（需 `ADMIN_API_KEY`）

1. **`POST /v1/admin/kb/sync`**：立即触发一次从飞书 `知识库表` 拉取全量数据并原子替换本地 SQLite（支持 `?dry_run=true` 仅拉取校验不落盘）。返回同步条数、`effective_count` 与耗时。
2. **`POST /v1/admin/kb/import`**：直接提交 JSON 记录数组（格式同飞书导出/测试集），校验非空后原子替换本地 `knowledge` 表（适用于无飞书凭证的离线环境或 CI 测试）。
3. **`GET /v1/admin/metrics/summary`**：按时间窗口（默认 `hours=24`）汇总 `/logs/audit.jsonl` 中的指标：总请求量、各渠道占比、`L0/L1/L2` 路由分布、高可信闭环率、转人工率、门禁拦截率、P50/P95 延迟与低可信未命中问题聚类样本。
