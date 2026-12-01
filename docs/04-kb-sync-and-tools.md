# 04. 知识库镜像、每日同步与工具插件规范

## 1. SQLite 存储契约（`/data/kefu_faq.sqlite3`）

容器运行时以只读模式（`sqlite3.connect(f"file:{db_path}?mode=ro", uri=True, timeout=5)`）访问 SQLite WAL 数据库；仅离线同步进程在替换瞬间获取写事务锁，读写完全不阻塞。

### 核心表结构（严格兼容 `local_kb.py`）

- **`meta(key TEXT PRIMARY KEY, value TEXT NOT NULL)`**：记录 `knowledge_snapshot_at`、`knowledge_snapshot_source`、`knowledge_count`、`knowledge_effective_count`、`fts_schema_version`。
- **`knowledge`**：
  - `record_id TEXT PRIMARY KEY`
  - `knowledge_no TEXT`
  - `title TEXT`
  - `category TEXT`
  - `content TEXT`
  - `status TEXT`（取值示例：`有效`、`待优化`、`待完善`、`待处理`、`过期`）
  - `created_at TEXT`
  - `updated_at TEXT`
  - `search_text TEXT NOT NULL`
  - `fields_json TEXT NOT NULL`
- **`knowledge_fts`**（SQLite FTS5 虚表）：`record_id UNINDEXED`, `title_tokens`, `body_tokens`，使用 `tokenize='unicode61 remove_diacritics 2'`。

> **一期只读隔离**：即使开发机挂载的测试库中存在 `customer_cases`、`today_cases`、`product_specs`，`xiaozhuo-api` 的 `kb_engine.py` 也**绝不查询这些表**；由本服务自行创建的新库只初始化 `meta`、`knowledge`、`knowledge_fts` 三张表。

---

## 2. 检索算法与「严格仅有效」口径

`app/kb_engine.py` 独立复刻并精简自经过黄金用例集验证的 `local_kb.py` 纯函数检索逻辑（**不修改也不在运行时导入 `/Users/claw-1/kefu-workspace/` 中的硬链接文件**）：

1. **中英混排 + 型号 + 单位分词（`fts_tokenize`）**：
   - 自动展开单位变体（如 `15s ↔ 15秒`、`2min ↔ 2分钟`、`32gb ↔ 32g`）；
   - 提取精确型号实体（如 `z1c plus`、`a3c pro`、`d14`），避免 `a1` 误命中 `a1m`；
   - 结合领域词表 `TERM_LEXICON` 与中文 2-gram 切分构建 FTS5 查询 + `LIKE` 兜底召回。
2. **严格状态过滤**：
   - 当 `strict_valid_only=True`（所有在线接口与 L1/L2 工具的强制默认值）时，召回阶段直接追加 `WHERE status = '有效'`（参考当前基线：623 条全量中 **333 条有效**）；
   - 彻底防止 `待优化`（267 条）、`待完善`（19 条）、`过期`（1 条）进入终端客户视野。
3. **精准加权排序与 `match_quality` 判定**：
   - 综合 FTS5 `bm25(knowledge_fts, 3.0, 1.0)`、精确型号匹配（`+100/+120`）、同义词匹配、标题命中加分，以及「只匹配到型号但主题词不匹配（`-80`）」防串条惩罚；
   - 输出 `match_quality`（`strong` / `weak` / `none`），供 L0/L1/L2 路由引擎决定直接合成还是升级 L2。

---

## 3. 每日离线同步（飞书 OpenAPI 单向刷新，无 `lark-cli`）

- **同步对象**：飞书多维表格 `知识库表`
  - `FEISHU_BASE_TOKEN`: `KmyjbyKbfawbTHs945gcRpN5nlh`
  - `FEISHU_KNOWLEDGE_TABLE_ID`: `tbl9qxML1AAzgBer`
  - 拉取字段：`知识状态`、`知识编号`、`知识标题`、`知识分类`、`知识内容`、`创建时间`、`更新时间`
- **定时策略**：默认每天 `00:30`（Asia/Shanghai）由容器内异步调度器执行一次（支持 `SYNC_ENABLED=false` 关闭定时，或通过 `POST /v1/admin/kb/sync` 手动触发）。
- **执行流程（全量安全原子替换）**：
  1. 用 `FEISHU_APP_ID` + `FEISHU_APP_SECRET` 请求 `POST https://open.feishu.cn/open-apis/auth/v3/tenant_access_token/internal`；
  2. 循环分页请求 `POST https://open.feishu.cn/open-apis/bitable/v1/apps/{app_token}/tables/{table_id}/records/search`（`page_size=500`）直到 `has_more=false`；
  3. **保护校验**：
     - 全量记录为 0 时默认拒绝替换（防止空表误清库）；
     - 若有效记录数相对旧快照骤降超过 50%（可配置 `SYNC_MIN_RETENTION_RATIO=0.5`），拒绝替换并告警，保留上一份可用快照；
  4. 在单个 SQLite 事务内 `DELETE + INSERT` 替换 `knowledge` 与 `knowledge_fts`，并更新 `meta` 时间戳。

> **上线前飞书权限检查清单**：
> 1. 飞书开放平台为对应企业自建应用开通权限：`bitable:app:readonly`（查看多维表格）并发布版本；
> 2. 在目标多维表格 `客服中台管理系统`（`KmyjbyKbfawbTHs945gcRpN5nlh`）右上角「协作/权限」中将该应用添加为**可阅读**协作者。

---

## 4. 面向二三期的统一工具插件体系（`app/tools/`）

所有工具通过统一的 `ToolSpec` 注册表管理（同时导出为 **AGY SDK 可调用 Python 函数** 与 **OpenAI JSON Schema Tool**，并绑定每请求工具调用计数上限）：

| 工具名 | 所属模块 | 启用阶段 | 功能说明 |
|---|---|---|---|
| `search_knowledge_table` | `kb_tools.py` | **一期启用** | 按改写词/分类深搜本地有效 `knowledge` 表，自动记录命中到当前请求 `retrieved_hits` |
| `get_knowledge_record` | `kb_tools.py` | **一期启用** | 按 `record_id` 或 `knowledge_no` 读完整正文（仅 `有效`） |
| `list_knowledge_categories` | `kb_tools.py` | **一期启用** | 返回当前有效知识库分类列表及各分类条数 |
| `query_product_spec` | `product_tools.py` | **二期预留（关闭）** | 查询商品规格与型号差异 |
| `query_order_logistics` | `order_tools.py` | **二期预留（关闭）** | 查询订单状态、物流轨迹与质保期资格 |
| `query_device_log` | `log_tools.py` | **三期预留（关闭）** | 调用 `console.arzopa.com` 诊断设备/App 日志 |

- **一期安全锁**：L2 AGY 启动时通过 `CapabilitiesConfig(enabled_tools=[])` + `policies=[deny("*")]` 关闭所有内置文件/Shell/联网工具，仅向 `tools=[...]` 注入 `kb_tools.py` 中的 3 个只读工具，并硬限制单请求工具调用 ≤ `4` 次。
