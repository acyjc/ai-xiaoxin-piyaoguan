# AI 孝心辟谣官 · 技术设计文档

> **文档版本**：v1.0  
> **最后更新**：2026-07-08  
> **文档负责人**：技术负责人  
> **文档状态**：待评审  
> **关联文档**：[需求文档.md](./需求文档.md)

---

## 0. 设计原则

1. **MVP 优先**：P0 功能必须可独立部署验证，不依赖 P1/P2
2. **合规先行**：隐私红线一票否决，任何设计不得持久化聊天文本
3. **可降级**：每个核心环节都有降级方案，单点故障不阻断服务
4. **高内聚低耦合**：Agent 间标准 JSON 通信，可独立替换升级
5. **成本可控**：优先开源方案，LLM 仅用于摘要提取，控制 API 调用量

---

## 1. 技术栈选择

### 1.1 整体选型

| 层级 | 技术 | 选型理由 |
|------|------|----------|
| **后端框架** | Python 3.10 + FastAPI | 异步高性能，适合 IO 密集型（抓取+检索+LLM 调用） |
| **机器人接入** | 企业微信官方 API + wechatpy | 合规优先，规避个人号封禁风险 |
| **内容抓取** | Playwright (Python) | 无头浏览器，绕过动态加载，PRD 已指定 |
| **向量化模型** | Sentence BERT (BAAI/bge-small-zh) | 中文语义匹配效果好，本地部署零成本 |
| **向量数据库** | Chroma（MVP）→ Milvus（规模化） | MVP 用 Chroma 轻量起步，后续无缝迁移 |
| **LLM 基座** | DeepSeek API (deepseek-v4-flash) | 仅做摘要提取，成本低、响应快 |
| **关系型数据库** | PostgreSQL 16 | 存储结构化数据，支持 JSONB 灵活字段 |
| **缓存** | Redis 7 | 查证结果缓存、限流、会话管理 |
| **任务队列** | Celery + Redis | 异步处理抓取与查证，解耦机器人响应 |
| **B 端看板前端** | Vue 3 + Element Plus + ECharts | 快速搭建 SaaS 后台，图表生态成熟 |
| **部署** | Docker + Docker Compose | 一键部署，环境一致 |

### 1.2 选型说明

#### 为什么选 FastAPI 而非 Flask/Django？

- **异步支持**：抓取、RAG、LLM 调用都是 IO 密集型，asyncio 天然适合
- **性能**：基于 Starlette，性能远超 Flask
- **类型提示**：Pydantic 自动校验，减少 Agent 间通信的 JSON 格式错误
- **文档自动生成**：Swagger UI 开箱即用，方便 B 端 API 对接

#### 为什么 MVP 用 Chroma 而非 Milvus？

- Chroma 嵌入式部署，零运维成本，单机支持百万级向量
- Milvus 需独立集群，运维复杂，适合 M3 规模化阶段
- 两者 API 接口相似，迁移成本低

#### 为什么选 DeepSeek 而非 Qwen？

- 成本更低（deepseek-v4-flash 定价仅为 GPT-4 的 1/100）
- 中文摘要能力满足需求
- API 兼容 OpenAI 格式，切换成本低

---

## 2. 项目结构

```
ai-xiaoxin-piyaoguan/
├── README.md
├── docker-compose.yml              # 一键部署
├── .env.example                    # 环境变量模板
├── requirements.txt                # Python 依赖
├── TECH_DESIGN.md                  # 本文档
├── 需求文档.md                      # PRD
├── AI孝心辟谣官-创意展示.html        # 创意展示
│
├── bot/                            # 机器人接入层
│   ├── __init__.py
│   ├── wecom_bot.py                # 企业微信机器人主入口
│   ├── message_router.py           # 消息路由（含 Triage Agent 逻辑）
│   └── handlers/
│       ├── link_handler.py         # 链接消息处理
│       ├── mention_handler.py      # @ 消息处理
│       └── default_handler.py      # 默认（不响应纯文本）
│
├── agents/                         # MCP 多智能体层
│   ├── __init__.py
│   ├── base_agent.py               # Agent 基类（标准 JSON IO）
│   ├── triage_agent.py             # 意图识别分发
│   ├── scraper_agent.py            # Playwright 抓取
│   ├── rag_agent.py                # 向量检索匹配
│   ├── risk_agent.py               # 被动风险链接分析
│   └── summary_agent.py            # 摘要输出（调用 DeepSeek）
│
├── core/                           # 核心业务逻辑
│   ├── __init__.py
│   ├── verification_pipeline.py    # 查证流水线编排
│   ├── cache_manager.py            # 查证结果缓存（5分钟去重）
│   ├── rate_limiter.py             # 限流（刷屏防护）
│   └── degrader.py                 # 降级策略管理
│
├── data/                           # 数据访问层
│   ├── __init__.py
│   ├── models.py                   # SQLAlchemy ORM 模型
│   ├── database.py                 # 数据库连接
│   ├── vector_store.py             # Chroma 向量库封装
│   └── seed/
│       ├── authoritative_sources.json   # 权威信源白名单
│       ├── domain_blacklist.json        # 域名黑名单
│       └── sensitive_words.json         # 敏感词库
│
├── api/                            # B 端 API 层
│   ├── __init__.py
│   ├── main.py                     # FastAPI 应用入口
│   ├── routes/
│   │   ├── auth.py                 # B 端登录认证
│   │   ├── dashboard.py            # 数据看板
│   │   ├── sources.py              # 信源白名单管理
│   │   └── blacklist.py            # 黑名单管理
│   └── schemas/                    # Pydantic 响应模型
│
├── web/                            # B 端看板前端
│   ├── package.json
│   ├── vite.config.ts
│   ├── src/
│   │   ├── views/
│   │   │   ├── Dashboard.vue       # 数据看板
│   │   │   ├── Sources.vue         # 信源管理
│   │   │   └── Blacklist.vue       # 黑名单管理
│   │   ├── api/
│   │   └── App.vue
│
├── tasks/                          # Celery 异步任务
│   ├── __init__.py
│   ├── celery_app.py
│   ├── scrape_task.py              # 异步抓取
│   └── verify_task.py              # 异步查证流水线
│
├── scripts/                        # 运维脚本
│   ├── init_db.py                  # 数据库初始化
│   ├── load_vector_db.py           # 向量库灌入
│   └── health_check.py             # 健康检查
│
└── tests/                          # 测试
    ├── test_agents/
    ├── test_core/
    └── test_api/
```

### 2.1 分层说明

```
┌─────────────────────────────────────────────────┐
│  bot/          机器人接入层（消息收发）           │
├─────────────────────────────────────────────────┤
│  core/         业务编排层（流水线、缓存、降级）    │
├─────────────────────────────────────────────────┤
│  agents/       智能体层（MCP 路由，标准 JSON IO）  │
├─────────────────────────────────────────────────┤
│  data/         数据访问层（ORM + 向量库）         │
├─────────────────────────────────────────────────┤
│  api/ + web/   B 端服务层（FastAPI + Vue）        │
└─────────────────────────────────────────────────┘
```

---

## 3. 数据模型

### 3.1 ER 关系概览

```
chat_groups 1───* verifications *───1 authoritative_sources
                                          │
organizations 1───* chat_groups           │
                  │                       │
audit_logs *───1 chat_groups              │
                                          │
domain_blacklist（独立） ─────────────────┘
sensitive_words（独立）
```

### 3.2 核心表结构

#### chat_groups（家庭群）

```sql
CREATE TABLE chat_groups (
    id              BIGSERIAL PRIMARY KEY,
    group_wecom_id  VARCHAR(100) UNIQUE NOT NULL,  -- 企业微信群 ID
    group_name      VARCHAR(200),                   -- 群名（脱敏存储）
    organization_id BIGINT REFERENCES organizations(id),
    deployed_by     VARCHAR(100),                   -- 部署者（子女）用户标识
    status          VARCHAR(20) DEFAULT 'active',   -- active / kicked / disabled
    privacy_confirmed BOOLEAN DEFAULT FALSE,        -- 群主是否确认隐私声明
    created_at      TIMESTAMPTZ DEFAULT NOW(),
    updated_at      TIMESTAMPTZ DEFAULT NOW()
);
```

#### verifications（查证记录）

```sql
CREATE TABLE verifications (
    id              BIGSERIAL PRIMARY KEY,
    group_id        BIGINT REFERENCES chat_groups(id),
    url             TEXT NOT NULL,                  -- 被查证的链接
    url_hash        VARCHAR(64) NOT NULL,           -- URL 的 SHA256，用于缓存去重
    source_content  TEXT,                           -- 抓取到的正文（查证后即删，不持久化）
    match_status    VARCHAR(20) NOT NULL,           -- hit / miss / error
    matched_source_id BIGINT REFERENCES authoritative_sources(id),
    similarity_score FLOAT,                         -- 匹配相似度
    response_text   TEXT,                           -- 机器人回复的话术
    risk_level      VARCHAR(20),                    -- high / medium / low / unknown
    triggered_by    VARCHAR(20),                    -- auto / mention
    created_at      TIMESTAMPTZ DEFAULT NOW(),
    
    INDEX idx_url_hash (url_hash, created_at DESC)  -- 缓存查询索引
);
```

> **隐私合规**：`source_content` 字段仅在查证过程中使用，**24 小时后自动清除**（定时任务），仅保留 `response_text`。

#### authoritative_sources（权威信源白名单）

```sql
CREATE TABLE authoritative_sources (
    id              BIGSERIAL PRIMARY KEY,
    source_name     VARCHAR(100) NOT NULL,          -- 如"丁香医生"
    source_type     VARCHAR(50) NOT NULL,           -- official / media / medical
    source_url      TEXT NOT NULL,                  -- 信源主页
    authority_level INT DEFAULT 1,                  -- 1=官方机构 2=权威媒体 3=专业平台
    status          VARCHAR(20) DEFAULT 'active',
    last_crawled_at TIMESTAMPTZ,
    created_at      TIMESTAMPTZ DEFAULT NOW()
);
```

#### domain_blacklist（域名黑名单）

```sql
CREATE TABLE domain_blacklist (
    id              BIGSERIAL PRIMARY KEY,
    domain          VARCHAR(255) UNIQUE NOT NULL,
    risk_type       VARCHAR(50) NOT NULL,           -- fraud / spam / phishing
    source          VARCHAR(100),                   -- 录入来源
    created_at      TIMESTAMPTZ DEFAULT NOW()
);
```

#### sensitive_words（敏感词库）

```sql
CREATE TABLE sensitive_words (
    id              BIGSERIAL PRIMARY KEY,
    word            VARCHAR(100) UNIQUE NOT NULL,
    category        VARCHAR(50),                    -- investment / health / fraud
    risk_weight     INT DEFAULT 1,                  -- 风险权重，累计触发阈值
    created_at      TIMESTAMPTZ DEFAULT NOW()
);
```

#### organizations（B 端机构）

```sql
CREATE TABLE organizations (
    id              BIGSERIAL PRIMARY KEY,
    name            VARCHAR(200) NOT NULL,
    org_type        VARCHAR(50),                    -- community / insurance / elderly_care
    contact_name    VARCHAR(100),
    contact_phone   VARCHAR(20),
    jurisdiction    TEXT,                           -- 辖区描述
    created_at      TIMESTAMPTZ DEFAULT NOW()
);
```

#### audit_logs（审计日志）

```sql
CREATE TABLE audit_logs (
    id              BIGSERIAL PRIMARY KEY,
    group_id        BIGINT REFERENCES chat_groups(id),
    event_type      VARCHAR(50) NOT NULL,           -- verify / risk_alert / deploy / kick
    url             TEXT,                           -- 仅记录链接，不含聊天上下文
    detail          JSONB,                          -- 结构化详情
    created_at      TIMESTAMPTZ DEFAULT NOW()
);
```

### 3.3 向量库结构（Chroma）

```python
# Collection: authoritative_articles
{
    "id": "src_001_doc_042",           # 信源 ID + 文档序号
    "embedding": [...],                 # 768 维向量（bge-small-zh）
    "metadata": {
        "source_id": 1,
        "source_name": "丁香医生",
        "title": "食物能清理血管？不靠谱",
        "publish_date": "2026-01-15",
        "url": "https://...",
        "authority_level": 2
    }
}
```

---

## 4. 关键技术点

### 4.1 企业微信机器人接入（最大技术风险）

**难点**：企业微信群机器人 API 能力有限，**不支持自动监听群内所有消息**。

**应对方案**：

| 方案 | 能力 | 限制 | MVP 采用 |
|------|------|------|---------|
| **A. 企业微信自建应用** | 可接收群消息回调 | 需企业认证，配置回调域名 | ✅ |
| **B. 微信客服 API** | 用户转发链接给客服 | 需主动转发，非群内自动 | 备选 |
| **C. 公众号被动回复** | 用户发链接到公众号 | 同上，非群内场景 | 备选 |

**MVP 推荐方案 A**：通过企业微信自建应用 + 回调接口，接收群消息事件，识别含 URL 的消息后触发查证。

**降级**：若方案 A 审核不通过，走方案 B（用户把链接转发给客服号查证）。

### 4.2 RAG 命中率优化

**难点**：养生谣言话术多变，直接向量匹配可能命中率低。

**优化策略**：

1. **多路召回**：
   - 语义向量召回（Sentence BERT）
   - 关键词倒排召回（PostgreSQL full-text）
   - 取并集后重排序

2. **查询扩展**：对抓取的正文先做关键词提取（jieba），用"标题 + 关键词"组合检索

3. **相似度阈值调优**：MVP 阶段设 0.70（宁多勿少），人工标注 100 条数据调优

4. **持续灌库**：每周定时爬取白名单信源的新文章，增量更新向量库

### 4.3 Playwright 抓取稳定性

**难点**：公众号文章、低质内容站反爬策略多样。

**应对**：

```python
# 抓取降级链
Playwright 无头浏览器
    ↓ 失败
requests + readability-lxml（纯 HTTP + 正文提取）
    ↓ 失败
仅提取 <title> 和 <meta description>
    ↓ 失败
返回"无法访问"，触发被动风险分析
```

**关键配置**：
- 随机 User-Agent 轮换
- 请求超时 8 秒（PRD 要求 P95 ≤ 15 秒）
- 禁止加载图片/CSS/JS，仅保留 DOM
- 单次抓取内存占用 < 50MB

### 4.4 隐私合规实现

**红线**：不持久化聊天文本。

**技术实现**：

1. **消息处理即焚**：企业微信回调收到的消息，处理完成后立即从内存释放
2. **verifications 表的 source_content 字段**：仅临时存储，定时任务每小时清理超过 24 小时的记录
3. **审计日志**：只记录 URL + 事件类型，**绝不记录消息上下文**
4. **B 端看板数据**：均为聚合统计（COUNT/GROUP BY），禁止查询个人维度

```python
# 隐私合规中间件示例
async def privacy_middleware(handler, message):
    # 1. 仅处理含 URL 或被 @ 的消息
    if not (has_url(message) or is_mentioned(message)):
        return None  # 纯文本闲聊不处理
    
    # 2. 内存中处理
    result = await handler(message)
    
    # 3. 处理完立即清理消息体（不落库）
    del message
    
    return result
```

### 4.5 并发与缓存

**难点**：节假日谣言爆发时并发查证请求激增。

**方案**：

1. **查证结果缓存**：同一 URL 5 分钟内不重复查证（Redis，key=url_hash）
2. **Celery 任务队列**：抓取与 RAG 异步执行，机器人先回"查证中…"，完成后再发结果
3. **限流**：单群每分钟最多响应 5 条链接，超出提示"检测到频繁发图"

```python
# 缓存策略
CACHE_KEY = f"verify:{url_hash}"
CACHE_TTL = 300  # 5 分钟

async def verify_with_cache(url: str):
    cached = await redis.get(CACHE_KEY)
    if cached:
        return json.loads(cached)
    
    result = await verification_pipeline.run(url)
    await redis.setex(CACHE_KEY, CACHE_TTL, json.dumps(result))
    return result
```

### 4.6 LLM 摘要的提示词工程

**难点**：LLM 容易"自由发挥"编造结论。

**应对**：严格约束 Prompt，只做摘要不做判定。

```python
SUMMARY_PROMPT = """你是一个严谨的科普摘要助手。

任务：根据以下权威信源内容，生成一段中立摘要。

严格要求：
1. 只能基于提供的信源内容，禁止编造任何信息
2. 禁止使用"假的""骗局""谣言"等绝对判定词
3. 语气客观温和，不指责任何人
4. 字数控制在 100 字以内
5. 如果信源内容不足以摘要，直接回复"信息不足"

信源内容：
{source_content}

可疑文章核心观点：
{suspected_content}

请输出摘要："""
```

### 4.7 降级策略总表

| 故障点 | 检测方式 | 降级方案 |
|--------|----------|----------|
| Playwright 抓取失败 | 超时/异常捕获 | 回退至 requests + readability |
| RAG 服务不可用 | 健康检查 | 仅走被动风险链接分析 |
| DeepSeek API 超时 | 3 秒超时 | 使用信源原文前 100 字作为摘要 |
| Redis 缓存故障 | 连接异常 | 直接查证，跳过缓存（性能降级但可用） |
| PostgreSQL 故障 | 连接异常 | 查证照常（仅内存），日志暂存本地文件 |
| 企业微信回调延迟 | 心跳检测 | 切换为"用户主动 @ 触发"模式 |

---

## 5. 部署架构

### 5.1 Docker Compose 编排

```yaml
# docker-compose.yml（简化版）
version: '3.8'
services:
  api:
    build: .
    ports: ["8000:8000"]
    depends_on: [postgres, redis, chroma]
    env_file: .env

  bot:
    build: .
    command: python -m bot.wecom_bot
    depends_on: [api, redis]
    env_file: .env

  worker:
    build: .
    command: celery -A tasks.celery_app worker -l info
    depends_on: [redis, postgres]

  postgres:
    image: postgres:16
    volumes: ["pgdata:/var/lib/postgresql/data"]
    environment:
      POSTGRES_DB: piaoyao
      POSTGRES_PASSWORD: ${DB_PASSWORD}

  redis:
    image: redis:7-alpine
    volumes: ["redisdata:/data"]

  chroma:
    image: chromadb/chroma:latest
    volumes: ["chromadata:/chroma/chroma"]
    ports: ["8001:8000"]

  web:
    build: ./web
    ports: ["3000:80"]
    depends_on: [api]

volumes:
  pgdata:
  redisdata:
  chromadata:
```

### 5.2 环境变量

```bash
# .env.example
# 数据库
DB_HOST=postgres
DB_PASSWORD=your_secure_password

# Redis
REDIS_URL=redis://redis:6379/0

# Chroma
CHROMA_URL=http://chroma:8000

# DeepSeek
DEEPSEEK_API_KEY=your_api_key
DEEPSEEK_MODEL=deepseek-v4-flash

# 企业微信
WECOM_CORP_ID=your_corp_id
WECOM_AGENT_ID=your_agent_id
WECOM_SECRET=your_secret
WECOM_TOKEN=your_callback_token
WECOM_ENCODING_AES_KEY=your_aes_key

# 业务配置
CACHE_TTL=300
SIMILARITY_THRESHOLD=0.70
MAX_VERIFY_PER_MINUTE=5
```

---

## 6. 开发计划对齐

| 里程碑 | 技术交付物 | 对应 PRD |
|--------|-----------|----------|
| **M1 第 1-2 周** | 企业微信回调 + Triage Agent + Playwright 抓取 | P0：机器人接入 |
| **M1 第 3-4 周** | RAG 流水线 + Summary Agent + 被动风控 | P0：查证流水线 |
| **M1 第 5-6 周** | 缓存 + 限流 + 降级 + 联调测试 | P0：非功能性 |
| **M2 第 7-8 周** | B 端 API + Vue 看板 + 数据脱敏 | P1：数据看板 |
| **M2 第 9-10 周** | 适老化卡片渲染 + B 端试点部署 | P1：适老化 |
| **M3 第 11-12 周** | 性能优化 + Chroma→Milvus 评估 + 反诈直连探索 | P2：规模化 |

---

## 7. 开放问题（待技术评审）

| 编号 | 问题 | 负责人 | 截止 |
|------|------|--------|------|
| T1 | 企业微信自建应用能否接收群内所有消息？需实测验证 | 后端 | M1 W1 |
| T2 | bge-small-zh vs bge-base-zh 命中率差异？需标注 100 条测试 | 算法 | M1 W2 |
| T3 | DeepSeek API 在高峰期的延迟与可用性？需压测 | 后端 | M1 W3 |
| T4 | Playwright 在 Docker 内的内存占用？需限制防止 OOM | 运维 | M1 W2 |
