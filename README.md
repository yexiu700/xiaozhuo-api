# xiaozhuo-api — 公用客诉 Agent API 服务（轻量混合模式）

面向终端客户（`end_customer`）的渠道无关、纯无状态智能客服 HTTP API 服务，基于现有「小卓」客服知识资产重构，专为美国 Linux 云主机 **Docker Compose** 独立部署设计。

> **当前状态**：已完成文档与架构契约初始化（`AGENTS.md` + `docs/`），业务代码与 Docker 构建文件待进入实施阶段后生成。

## 核心特性

- **L0 / L1 / L2 三层漏斗混合路由**：
  - **L0（极速门控）**：纯打招呼/致谢规则秒回（`< 5 ms`），`deepseek-flash` 拦截花式闲聊（`< 1 s`），避免无意义唤醒重引擎。
  - **L1（轻量直连）**：进程内 SQLite FTS5 检索（`< 30 ms`）+ `deepseek-flash` 直连生成（`1.5–3.5 s`），覆盖高频标准 FAQ。
  - **L2（AGY 重编排）**：未命中或复杂多步推理自动升级 **AGY SDK（`Gemini 4 Hydrogen`）** 深度编排（并发限流 + 超时保护 + 同步/异步双模式）。
- **严格知识边界与运行时零飞书查询**：
  - 运行时仅以只读模式读取本地 SQLite `knowledge` / `knowledge_fts` 表（对应飞书 `知识库表`），**强制只返回 `知识状态 = "有效"`** 的条目；
  - 容器内不安装 `lark-cli`，在线请求**零飞书接口调用**；每日 `00:30` 通过飞书应用凭证（`tenant_access_token`）离线原子刷新。
- **直面终端客户的安全与退换货提案**：
  - 同语种直出纯净 `reply.text`，内部编号/原因/引用明细隔离在 `internal`；
  - 内置 5 条确定性对客质量门禁（防泄露、防越权承诺、引用真伪、防重复排查、安全降级）；
  - 退货退款诉求按 4 级决策树输出结构化 `suggested_actions`（`requires_human_approval: true`）与 `handoff` 转人工信号。
- **纯无状态 & 插件化扩展**：调用方传 `history` 实现多轮记忆，容器可无痛水平扩展；预留二三期 `product` / `order` / `log` 工具插件插槽，接入方无需修改接口契约。

## 4 期演进路线

| 分期 | 核心能力 | 预计覆盖客诉比例 | 状态 |
|---|---|---|---|
| **一期（当前基线）** | 公用 API 底座 + L0/L1/L2（AGY）混合路由 + 本地有效知识库表 + 每日同步 + 退换货提案 + Docker Compose | ~50%–65%（含寒暄、标准 FAQ、政策与首轮挽单） | 文档已对齐 |
| **二期** | 接入只读商品参数工具、订单/物流/质保期查询工具 | ~75%–85% | 已预留接口与插件插槽 |
| **三期** | 接入 `console.arzopa.com` 设备/App 日志诊断 + 故障截图/铭牌多模态识图 | ~90%–95% | 已预留 `attachments` 与插槽 |
| **四期** | 接入 `POST /v1/feedback` 结案回流 + 激活 `待优化` 知识库 + 高频盲区周迭代飞轮 | **逼近 99%** | 已预埋审计与反馈契约 |

## 文档导航

- **[AGENTS.md](AGENTS.md)** — 项目开发契约、隔离红线、数据源边界与 5 条对客安全硬门禁（开发/Agent 必读）
- **[docs/01-architecture.md](docs/01-architecture.md)** — 99% 客诉拆解、三层漏斗架构、L2 AGY SDK 接 CPA 桥接方案、异步任务机制
- **[docs/02-api-contract.md](docs/02-api-contract.md)** — 10 个 HTTP 端点的完整请求/响应 Schema、错误码、鉴权与无状态多轮规范
- **[docs/03-after-sales-and-quality-gate.md](docs/03-after-sales-and-quality-gate.md)** — 退货退款 4 级决策树、`suggested_actions` 规范、低可信安全兜底与 5 条质量门禁
- **[docs/04-kb-sync-and-tools.md](docs/04-kb-sync-and-tools.md)** — SQLite 只读镜像契约、FTS5 检索算法、`有效` 过滤口径、每日 OpenAPI 同步与二三期 Tool 插件规范
- **[docs/05-deployment-and-flywheel.md](docs/05-deployment-and-flywheel.md)** — 美国云主机 Docker Compose 部署拓扑、环境变量清单、容器安全基线、审计与数据飞轮

## 规划中的代码目录结构

```text
xiaozhuo-api/
├── AGENTS.md                        # [已初始化] 项目契约与安全红线
├── README.md                        # [已初始化] 项目入口与文档索引
├── docs/                            # [已初始化] 完整架构、接口、门禁、同步与运维文档
│   ├── 01-architecture.md
│   ├── 02-api-contract.md
│   ├── 03-after-sales-and-quality-gate.md
│   ├── 04-kb-sync-and-tools.md
│   └── 05-deployment-and-flywheel.md
├── app/                             # [待实施] FastAPI 应用、路由引擎、AGY 适配、门禁与同步器
│   ├── main.py
│   ├── config.py
│   ├── schemas.py
│   ├── auth.py
│   ├── kb_engine.py
│   ├── kb_sync.py
│   ├── router.py
│   ├── l0_gate.py
│   ├── l1_service.py
│   ├── l2_agy_runner.py
│   ├── cpa_auth_bridge.py
│   ├── quality_gate.py
│   ├── task_store.py
│   ├── audit.py
│   └── tools/
├── tests/                           # [待实施] 单元测试、集成测试与五类场景回归用例
├── deploy/                          # [待实施] Nginx/Caddy 反代示例与运维脚本
├── Dockerfile                       # [待实施]
├── docker-compose.yml               # [待实施]
├── requirements.txt                 # [待实施]
└── .env.example                     # [待实施]
```
