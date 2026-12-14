# SmartVoyage —— 基于 A2A + MCP 的智能旅行助手

> Multi-Agent 旅行规划系统，采用 **A2A（Agent2Agent）** 协议实现多代理协作，**Planning + ReAct** 架构完成复杂任务拆解，**启发式路由** 优化减少不必要的 LLM 调用，结合 **MCP（Model Context Protocol）** 工具调用、**MySQL** 持久化记忆和 **Milvus** 向量检索，打造一个可扩展的智能旅行助手。

---

## 目录

- [项目简介](#项目简介)
- [系统架构](#系统架构)
- [技术栈](#技术栈)
- [目录结构](#目录结构)
- [核心模块详解](#核心模块详解)
- [快速开始](#快速开始)
- [API 接口](#api-接口)
- [数据库设计](#数据库设计)
- [配置说明](#配置说明)

---

## 项目简介

SmartVoyage 是一个面向旅行场景的多智能体协作系统。它将天气查询、票务查询（机票/高铁/演唱会）、行程管家（租车/旅游团/保险）等能力拆分为独立的子代理，主助手通过 A2A 协议统一调度，结合 Planning + ReAct 架构处理复杂的多步骤请求。

### 核心特性

| 特性 | 说明 |
|---|---|
| **多代理协作** | 主助手 + 3 个子代理（天气 / 票务 / 行程管家），通过 A2A 协议通信 |
| **Planning + ReAct** | 复杂任务自动拆解为有序步骤，支持并行执行 |
| **启发式路由** | 简单任务跳过规划阶段，省去 1 次 LLM 调用 |
| **MCP 工具调用** | 子代理内部通过 MCP Server 提供参数化工具，避免 SQL 注入 |
| **对话记忆持久化** | MySQL 持久化短期对话、用户偏好、查询历史，服务重启自动恢复 |
| **流式响应（SSE）** | 支持逐字流式返回，提升用户体验 |
| **RAG 向量检索** | Milvus + Qwen Embedding 实现旅游团语义匹配 |
| **天气双数据源** | 支持 MySQL 数据库 / 和风天气 API 两种模式，可配置切换 |

### 支持的意图类型

- `weather` —— 天气查询
- `flight` —— 机票查询
- `train` —— 高铁/火车票查询
- `concert` —— 演唱会票查询
- `order` —— 票务预定
- `car_rental` —— 租车查询
- `tour_group` —— 旅游团查询（RAG 语义检索）
- `insurance` —— 旅行保险查询
- `trip_order` —— 行程预订
- `attraction` —— 景点推荐（直连 LLM，不走子代理）

---

## 系统架构

### 整体架构图

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                           用户 / 前端 (index.html)                           │
└────────────────────────────────┬────────────────────────────────────────────┘
                                 │ HTTP / SSE
                                 ▼
┌─────────────────────────────────────────────────────────────────────────────┐
│                          FastAPI 后端 (api_server.py)                        │
│                                   :8080                                     │
│  ┌───────────────┐  ┌───────────────┐  ┌───────────────┐                    │
│  │  /api/chat    │  │/api/chat/stream│  │  /api/memory  │  ...              │
│  └──────┬────────┘  └──────┬────────┘  └───────────────┘                    │
│         └────────┬─────────┘                                                │
│                  ▼                                                          │
│  ┌───────────────────────────────────────────────────────────────────────┐  │
│  │                    ChatService (chat_service.py)                       │  │
│  │                                                                       │  │
│  │  1. 意图识别 intent_agent()        ─── LLM                            │  │
│  │  2. 启发式路由 _should_skip_planning()  ─── 规则判断                    │  │
│  │  3a. 简单任务 → 直接 _call_agent_intent()                               │  │
│  │  3b. 复杂任务 → planning_agent() → ReAct 循环 → execute_step()         │  │
│  │  4. 结果汇总 → LLM 生成连贯回复                                        │  │
│  │                                                                       │  │
│  │  ┌────────────────┐  ┌────────────────┐                               │  │
│  │  │ ConversationMem│  │   AgentNetwork   │                               │  │
│  │  │ (memory.py)    │  │  (python_a2a)    │                               │  │
│  │  └───────┬────────┘  └────────┬─────────┘                               │  │
│  │          │ MySQL               │ A2A 协议                                │  │
│  └──────────┼─────────────────────┼───────────────────────────────────────┘  │
└─────────────┼─────────────────────┼──────────────────────────────────────────┘
              │                     │
              │     A2A :5005       │     A2A :5006       A2A :5007
              ▼                     ▼                     ▼
┌─────────────────────┐ ┌─────────────────────┐ ┌─────────────────────────────┐
│ WeatherQueryAssistant│ │   TicketAssistant   │ │       TripAssistant          │
│   weather_server.py  │ │  ticket_server.py   │ │     trip_server.py           │
│      :5005           │ │       :5006        │ │        :5007                 │
│                      │ │                     │ │                              │
│  LangChain Agent     │ │  LangChain Agent    │ │  LangChain Agent             │
│  (Tool Calling)      │ │  (Tool Calling)     │ │  (Tool Calling)              │
│       │              │ │       │             │ │       │                      │
│       │ MCP          │ │       │ MCP         │ │       │ MCP                    │
│       ▼              │ │       ▼             │ │       ▼                      │
│  ┌────────────────┐  │ │  ┌──────────────┐  │ │  ┌──────────────────────┐   │
│  │ MCP Server     │  │ │  │ MCP Server   │  │ │  │ MCP Server           │   │
│  │ (天气工具)     │  │ │  │ (票务工具)   │  │ │  │ (行程工具)           │   │
│  │    :8002       │  │ │  │    :8003     │  │ │  │    :8004             │   │
│  └───────┬────────┘  │ │  └──────┬───────┘  │ │  └───────┬──────────────┘   │
│          │           │ │         │          │ │         │                    │
│          ▼           │ │         ▼          │ │         ▼                    │
│   ┌─────────────┐    │ │  ┌─────────────┐   │ │  ┌────────────────┐         │
│   │ MySQL /     │    │ │  │  MySQL      │   │ │  │ MySQL          │         │
│   │ 和风天气API │    │ │  │ 票务数据     │   │ │  │ 租车/保险数据  │         │
│   └─────────────┘    │ │  └─────────────┘   │ │  └───────┬────────┘         │
└─────────────────────┘ └─────────────────────┘ └──────────┼──────────────────┘
                                                              │
                                                              ▼
                                                     ┌────────────────┐
                                                     │    Milvus     │
                                                     │  (旅游团 RAG)  │
                                                     └────────────────┘
```

### 请求处理流程

```
用户输入
   │
   ▼
┌──────────────┐
│ 1. 写入记忆   │  memory.add_message("user", input)
└──────┬───────┘
       ▼
┌──────────────────────┐
│ 2. 意图识别           │  intent_agent() → LLM
│    输出: intents,      │    → ["weather", "flight"]
│    user_queries,       │    → {"weather": "北京明天天气", "flight": "..."}
│    follow_up_message   │    → 追问消息（意图不明确时）
└──────┬───────────────┘
       ▼
┌──────────────────────┐
│ 3. 特殊情况判断        │
│    out_of_scope? → 追问│
│    follow_up?    → 追问│
└──────┬───────────────┘
       ▼
┌───────────────────────────────────────────┐
│ 4. 启发式路由 _should_skip_planning()      │
│                                            │
│    单意图 / 独立多意图?  ── YES ──▶ 跳过    │
│         │                                  │
│        NO                                  │
│         ▼                                  │
│    planning_agent() ── LLM 生成执行计划      │
└──────┬────────────────────────────────────┘
       │
       ▼
┌───────────────────────────────────────────┐
│ 5. 执行                                    │
│                                            │
│    need_plan=false?                        │
│    ├─ YES → 遍历 intents                   │
│    │        每个 → _call_agent_intent()     │
│    │        拼接回复                        │
│    │                                        │
│    └─ NO  → react_loop()                   │
│            按 depends_on 分组                │
│            组内并行 execute_step()          │
│            → asyncio.gather()               │
│            汇总 → LLM 生成连贯回复          │
└──────┬────────────────────────────────────┘
       ▼
┌──────────────┐
│ 6. 写入记忆   │  memory.add_message("assistant", response)
└──────┬───────┘
       ▼
    返回回复
```

### A2A 子代理调用链路

```
ChatService (主助手)
   │
   ├── intent 映射 ──→ agent_name
   │   conf.intent = {
   │     "weather":    "WeatherQueryAssistant",
   │     "flight":     "TicketAssistant",
   │     "train":      "TicketAssistant",
   │     "concert":    "TicketAssistant",
   │     "order":      "TicketAssistant",
   │     "car_rental": "TripAssistant",
   │     "tour_group": "TripAssistant",
   │     "insurance":  "TripAssistant",
   │     "trip_order": "TripAssistant",
   │   }
   │
   └── A2A Task ──→ 子代理
                      │
                      ▼
                   LangChain Tool Calling Agent
                      │
                      ▼
                   MCP 工具 (参数化)
                      │
                      ▼
                   MySQL / API / Milvus
```

### 关键优化策略

| 优化 | 说明 | 收益 |
|---|---|---|
| 启发式路由 | 单意图或独立多意图跳过 planning_agent | 省 1 次 LLM 调用 |
| 省略 Thought | ReAct 循环跳过 Thought 推理步骤 | 每步省 1 次 LLM 调用 |
| 并行执行 | 无依赖步骤通过 `asyncio.gather()` 并发 | 降低多步骤总耗时 |
| 参数化 MCP | LLM 提取参数 → MCP 内部拼 SQL | 规避 SQL 注入，统一管控 |
| 工具缓存 | `_available_tools_text` 缓存 agent card | 避免重复查询 |
| 流式 SSE | `/api/chat/stream` 逐字返回 | 提升感知速度 |

---

## 技术栈

| 分类 | 技术 | 版本 | 用途 |
|---|---|---|---|
| 后端框架 | FastAPI | 0.116.1 | REST API + SSE 流式响应 |
| 大模型 | LangChain | 0.3.26 | Agent 编排、Tool Calling |
| | qwen-plus (DashScope) | — | 主模型（意图识别/规划/总结） |
| 代理协议 | python-a2a | 0.5.4 | A2A 协议客户端 & 服务端 |
| 工具协议 | mcp | 1.18.0 | MCP Model Context Protocol |
| | langchain-mcp-adapters | 0.1.11 | MCP 工具 → LangChain 适配 |
| 关系数据库 | MySQL | 8.x | 票务/天气/行程数据 + 记忆持久化 |
| 向量数据库 | Milvus | 最新 | 旅游团 RAG 语义检索 |
| 向量模型 | text-embedding-v3 (Qwen) | — | 1024 维 Embedding |
| 数据处理 | pymilvus | — | Milvus Python SDK |
| | mysql-connector-python | 9.4.0 | MySQL 驱动 |
| | httpx | 0.28.1 | HTTP 客户端 |
| 其他 | uvicorn | 0.35.0 | ASGI Server |
| | pytz | 2025.2 | 时区处理 (Asia/Shanghai) |
| | schedule | 1.2.2 | 天气定时更新 |

---

## 目录结构

```
SmartVoyage/
│
├── api_server.py                  # FastAPI 后端主入口
├── chat_service.py                # 核心对话服务（意图/规划/ReAct）
├── memory.py                      # 对话记忆管理（MySQL 持久化）
├── main_prompts.py                # 所有 Prompt 模板集中管理
├── config.py                      # 全局配置（模型/数据库/意图映射）
├── create_logger.py               # 日志配置
│
├── a2a_server/                    # A2A 子代理层
│   ├── weather_server.py          #   天气查询子代理   :5005
│   ├── ticket_server.py           #   票务查询子代理   :5006
│   └── trip_server.py             #   行程管家子代理   :5007
│
├── mcp_server/                    # MCP 工具服务层
│   ├── mcp_weather_server.py      #   天气查询 MCP   :8002
│   ├── mcp_ticket_server.py       #   票务查询 MCP   :8003
│   └── mcp_trip_server.py         #   行程管家 MCP   :8004
│
├── sql/                           # 数据库脚本
│   ├── create_all_tables.sql      #   全量建表
│   ├── insert_may01_data.sql      #   测试数据
│   └── init_tour_group_rag.py     #   旅游团 Embedding + Milvus 初始化
│
├── utils/                         # 工具模块
│   ├── spider_weather.py          #   天气数据爬虫
│   └── format.py                  #   数据格式化
│
├── static/                        # 前端静态文件
│   └── index.html                 #   聊天界面
│
├── tests/                         # 测试用例
│   ├── test_weather_server.py
│   ├── test_ticket_server.py
│   ├── test_trip_server.py
│   └── test_mcp_servers.py
│
├── requirements.txt               # Python 依赖清单
└── README.md
```

---

## 核心模块详解

### 1. ChatService（核心对话服务）

**文件**：`chat_service.py`

整个系统的中枢，采用 **Planning + ReAct 架构**。

#### 方法分层

```
[入口层]
  chat()                → 标准对话
  chat_stream()         → 流式对话（SSE）

[智能决策层]
  intent_agent()        → 意图识别（LLM）
  _should_skip_planning() → 启发式规则判断
  planning_agent()      → 任务规划（LLM）

[执行层]
  react_loop()          → ReAct 循环（按依赖分组 + 并行）
  execute_step()        → 执行单个计划步骤

[代理调用层]
  _call_agent_intent()   → 统一 agent 路由 + 调用
  _fetch_weather_for_attraction() → 景点天气辅助查询

[辅助层]
  get_available_tools() → 动态获取 agent card
  get_agent_cards()     → 获取所有 agent 卡片
  update_user_profile() → 更新用户偏好
  get_memory_state()     → 记忆状态摘要
  clear_memory()         → 清空记忆
```

#### 意图识别输出格式

```json
{
  "intents": ["weather", "flight"],
  "user_queries": {
    "weather": "北京明天天气怎么样",
    "flight": "北京到上海2025-07-31机票"
  },
  "follow_up_message": ""
}
```

#### 规划输出格式

```json
{
  "need_plan": true,
  "reason": "多意图需要分步执行",
  "steps": [
    {"step": 1, "action": "查询北京明天天气", "intent": "weather", "depends_on": 0},
    {"step": 2, "action": "查询北京到上海机票", "intent": "flight", "depends_on": 0},
    {"step": 3, "action": "推荐上海景点", "intent": "attraction", "depends_on": 2}
  ]
}
```

### 2. ConversationMemory（记忆管理）

**文件**：`memory.py`

三层记忆架构，支持 MySQL 持久化，服务重启后自动恢复。

| 记忆类型 | 存储 | 上限 | 说明 |
|---|---|---|---|
| 短期对话 | `short_term_messages` | 10 条 | 意图识别时注入上下文 |
| 用户偏好 | `user_profiles` (KV) | 无 | 座位类型/舱位偏好等 |
| 查询实体 | `query_history` | 20 条 | 历史查询意图 + 内容 |
| 任务上下文 | `current_task` | 1 个 | 当前多轮任务的状态 |

**持久化策略**：
- `user_profiles` → `INSERT ... ON DUPLICATE KEY UPDATE`（UPSERT）
- `query_history` → 单条 `INSERT`
- `short_term_messages` → `DELETE` + 批量 `INSERT`（覆盖式）

### 3. A2A 子代理

运行在独立进程中，通过 A2A 协议与主助手通信。每个子代理内部采用 **LangChain Tool Calling Agent** 架构。

#### WeatherQueryAssistant（天气查询）

| 项目 | 值 |
|---|---|
| 端口 | `:5005` |
| MCP 服务 | `mcp_server/mcp_weather_server.py` → `:8002` |
| 数据源 | `weather_source` 配置：`api`（和风天气）/ `database`（MySQL） |
| 核心工具 | `query_weather(city, start_date, end_date)` |

#### TicketAssistant（票务查询）

| 项目 | 值 |
|---|---|
| 端口 | `:5006` |
| MCP 服务 | `mcp_server/mcp_ticket_server.py` → `:8003` |
| 业务表 | `train_tickets`、`flight_tickets`、`concert_tickets` |
| 核心工具 | `query_train_tickets()`、`query_flight_tickets()`、`query_concert_tickets()` |

#### TripAssistant（行程管家）

| 项目 | 值 |
|---|---|
| 端口 | `:5007` |
| MCP 服务 | `mcp_server/mcp_trip_server.py` → `:8004` |
| 业务 | 租车 / 保险 / 旅游团（Milvus RAG） |
| 核心工具 | `query_car_rentals()`、`query_insurances()`、`search_tour_groups()` |

### 4. Prompt 模板体系

**文件**：`main_prompts.py`

| 模板 | 用途 | 输入变量 |
|---|---|---|
| `intent_prompt` | 意图识别 | `query`, `conversation_history`, `user_profile`, `task_context`, `current_date` |
| `planning_prompt` | 任务规划 | `query`, `conversation_history`, `intents`, `user_queries` |
| `attraction_prompt` | 景点推荐（直连 LLM） | `query`, `weather_info` |
| `summarize_weather_prompt` | 天气结果友好化 | `query`, `raw_response` |
| `summarize_ticket_prompt` | 票务结果友好化 | `query`, `raw_response` |
| `react_summary_prompt` | 多步骤结果汇总 | `query`, `all_observations` |

### 5. RAG 旅游团检索

**文件**：`sql/init_tour_group_rag.py`

```
旅游团文本（名称 + 亮点 + 描述）
        │
        ▼  Qwen text-embedding-v3
    1024 维向量
        │
        ▼
    Milvus Collection: tour_groups
        │
        ▼  余弦相似度搜索
    匹配的 Top-K 旅游团
```

---

## 快速开始

### 环境要求

| 依赖 | 版本 |
|---|---|
| Python | ≥ 3.12 |
| MySQL | 8.x |
| Milvus | 最新（Docker Quickstart） |
| 和风天气 API Key | 可选（天气数据源切换为 api 时需要） |
| DashScope API Key | 必需（大模型 + Embedding） |

### Step 1: 克隆项目

```bash
git clone <repo-url>
cd SmartVoyage
```

### Step 2: 创建虚拟环境 & 安装依赖

```bash
python3.13 -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
```

### Step 3: 配置环境变量

```bash
export DASHSCOPE_API_KEY="sk-xxxxxxxxxxxxxxxxxxxxxxxx"
```

或在 `config.py` 中直接修改 `api_key`（开发环境）。

### Step 4: 初始化 MySQL

```bash
# 登录 MySQL
mysql -u smart_yoyage -p123456

# 执行建表脚本
source sql/create_all_tables.sql;

# 插入测试数据（票务/天气/租车/保险）
source sql/insert_may01_data.sql;
```

### Step 5: 启动 Milvus（可选，旅游团 RAG）

```bash
# Docker 一键启动
docker run -d --name milvus-standalone -p 19530:19530 -p 9091:9091 \
  -e ETCD_AUTO_COMPACTION_MODE=revision \
  -e ETCD_AUTO_COMPACTION_RETENTION=1000 \
  -e ETCD_QUOTA_BACKEND_BYTES=4294967296 \
  -e MINIO_BUCKET_NAME=milvus-bucket \
  -d milvusdb/milvus:v2.5.0
```

初始化旅游团向量数据：

```bash
python sql/init_tour_group_rag.py
```

### Step 6: 启动所有服务

按以下顺序启动（每个在独立终端）：

```bash
# ① MCP 工具层
python mcp_server/mcp_weather_server.py    # :8002
python mcp_server/mcp_ticket_server.py     # :8003
python mcp_server/mcp_trip_server.py       # :8004

# ② A2A 子代理层
python a2a_server/weather_server.py        # :5005
python a2a_server/ticket_server.py         # :5006
python a2a_server/trip_server.py           # :5007

# ③ FastAPI 主服务
python api_server.py                       # :8080
```

### Step 7: 访问

- 前端页面：http://127.0.0.1:8080
- API 文档：http://127.0.0.1:8080/docs

---

## API 接口

### REST API

| 方法 | 路径 | 说明 |
|---|---|---|
| `POST` | `/api/chat` | 标准对话，返回完整回复 |
| `POST` | `/api/chat/stream` | 流式对话（SSE），逐字返回 |
| `GET` | `/api/memory` | 获取当前记忆状态 |
| `POST` | `/api/memory/clear` | 清空所有记忆 |
| `POST` | `/api/memory/profile` | 更新用户偏好 |
| `GET` | `/api/agents` | 获取所有可用代理卡片 |

### 请求/响应示例

**标准对话**

```bash
curl -X POST http://127.0.0.1:8080/api/chat \
  -H "Content-Type: application/json" \
  -d '{"message": "北京明天天气怎么样？"}'
```

```json
{
  "status": "success",
  "message": "根据最新数据，北京2025-08-15的天气预报为晴..."
}
```

**流式对话（SSE）**

```bash
curl -N -X POST http://127.0.0.1:8080/api/chat/stream \
  -H "Content-Type: application/json" \
  -d '{"message": "帮我查北京到上海的机票"}'
```

```
data: {"chunk": "根据"}

data: {"chunk": "最新"}

data: {"chunk": "数据"}

data: {"chunk": "..."}

data: [DONE]
```

**更新用户偏好**

```bash
curl -X POST http://127.0.0.1:8080/api/memory/profile \
  -H "Content-Type: application/json" \
  -d '{"profile": {"seat_type": "二等座", "cabin_type": "经济舱"}}'
```

---

## 数据库设计

### 业务表

| 表名 | 说明 | 关键字段 |
|---|---|---|
| `train_tickets` | 火车票 | `departure_city`, `arrival_city`, `departure_time`, `train_number`, `seat_type`, `remaining_seats`, `price` |
| `flight_tickets` | 航班机票 | `departure_city`, `arrival_city`, `departure_time`, `flight_number`, `cabin_type`, `remaining_seats`, `price` |
| `concert_tickets` | 演唱会票 | `artist`, `city`, `venue`, `start_time`, `ticket_type`, `price` |
| `weather_data` | 天气数据 | `city`, `fx_date`, `temp_max`, `temp_min`, `text_day`, `humidity` |
| `car_rentals` | 租车信息 | `company`, `pickup_city`, `return_city`, `pickup_date`, `car_type`, `price_per_day` |
| `insurances` | 旅行保险 | `insurance_type`, `name`, `coverage`, `price`, `duration_days` |

### 记忆表

| 表名 | 说明 | 主键 |
|---|---|---|
| `user_profiles` | 用户偏好（KV） | `profile_key` |
| `query_history` | 查询历史 | `id` |
| `short_term_messages` | 短期对话 | `id` |

### 唯一索引约束

```sql
train_tickets:   UNIQUE (departure_time, train_number, seat_type)
flight_tickets:  UNIQUE (departure_time, flight_number, cabin_type)
concert_tickets: UNIQUE (start_time, artist, ticket_type)
weather_data:    UNIQUE (city, fx_date)
car_rentals:     UNIQUE (company, car_model, pickup_date)
insurances:      UNIQUE (name)
```

---

## 配置说明

### config.py 关键配置

```python
class Config:

    # 大模型 —— 兼容 OpenAI API 格式
    self.base_url   = "https://dashscope.aliyuncs.com/compatible-mode/v1"
    self.api_key    = os.getenv("DASHSCOPE_API_KEY")
    self.model_name = "qwen-plus"
    self.temperature = 0.1

    # MySQL —— 业务数据 + 记忆持久化
    self.host     = "localhost"
    self.user     = "smart_yoyage"
    self.password = "123456"
    self.database = "travel_rag"

    # 天气数据源切换
    self.weather_source = "api"          # "api" | "database"
    self.weather_api_key = "..."         # 和风天气 API Key
    self.weather_city_codes = {
        "北京": "101010100",
        "成都": "101270101"
    }

    # Milvus 向量数据库
    self.milvus_host = "localhost"
    self.milvus_port = 19530
    self.tour_group_collection = "tour_groups"

    # Embedding API（1024 维）
    self.embedding_url = "https://dashscope.aliyuncs.com/compatible-mode/v1/embeddings"
    self.embedding_dim = 1024

    # 意图 → 子代理 路由映射
    self.intent = {
        "weather":    "WeatherQueryAssistant",
        "flight":     "TicketAssistant",
        "train":      "TicketAssistant",
        "concert":    "TicketAssistant",
        "order":      "TicketAssistant",
        "car_rental": "TripAssistant",
        "tour_group": "TripAssistant",
        "insurance":  "TripAssistant",
        "trip_order": "TripAssistant",
    }
```

### 端口总览

| 服务 | 模块 | 端口 |
|---|---|---|
| FastAPI 主服务 | `api_server.py` | `:8080` |
| WeatherQueryAssistant | `a2a_server/weather_server.py` | `:5005` |
| TicketAssistant | `a2a_server/ticket_server.py` | `:5006` |
| TripAssistant | `a2a_server/trip_server.py` | `:5007` |
| MCP Weather | `mcp_server/mcp_weather_server.py` | `:8002` |
| MCP Ticket | `mcp_server/mcp_ticket_server.py` | `:8003` |
| MCP Trip | `mcp_server/mcp_trip_server.py` | `:8004` |
| Milvus | — | `:19530` |
| MySQL | — | `:3306` |

---

## 架构设计理念

### 为什么用 A2A + MCP 双层协议？

```
A2A —— 代理间通信
├── 解决"多智能体怎么协作"
├── 角色：主助手 ↔ 子代理
├── 数据：Task / Message / Artifact
└── 价值：解耦、独立扩缩容、可插拔

MCP —— 工具调用协议
├── 解决"智能体怎么用工具"
├── 角色：Agent ↔ Tool Service
├── 数据：Tool / 参数化 Function Call
└── 价值：统一工具接口、安全性（参数化 SQL）、可发现性
```

### Planning + ReAct 为什么要优化？

标准 ReAct 每步都要 `Thought → Action → Observation`，N 步骤 = N 次 LLM 调用 Thought。SmartVoyage 的做法：

```
标准 ReAct     = 意图(1) + 规划(1) + Thought(N) + Action(N) + 汇总(1)
SmartVoyage   = 意图(1) + [跳过规划] + Action(N) + 汇总(1)
                  ↑ 启发式路由省掉
```

**原因**：Planning 已经把 Action 确定了，ReAct 里 Thought 不会再改变 Action 的选择（没有工具失败回退的场景），所以每步 Thought 是纯粹的浪费。

### 参数化 MCP vs Text-to-SQL

| 对比 | Text-to-SQL（旧） | 参数化 MCP（新） |
|---|---|---|
| LLM 输出 | SQL 语句 | 参数（city, date） |
| SQL 执行 | LLM 原始输出拼 SQL | MCP Server 内部统一管理 |
| 安全性 | 有 SQL 注入风险 | 参数化查询，安全 |
| 容错性 | SQL 可能带 ```json``` 标记容易炸 | 参数校验，容错好 |
| 可控性 | 不可控 | MCP 统一管控 SQL 逻辑 |

---

## 日志与调试

日志文件输出到 `logs/logs/app.log`（见 `config.py` 中的 `log_file` 配置），由 `create_logger.py` 统一管理。关键日志点：

| 位置 | 内容 |
|---|---|
| `intent_agent()` | 意图识别原始响应 + 清理后响应 + intents/user_queries |
| `_should_skip_planning()` | 是否跳过规划 + 原因 |
| `planning_agent()` | 规划 JSON 响应 |
| `react_loop()` | 每步执行结果（前 100 字） |
| `_call_agent_intent()` | 子代理原始响应 + 调用异常 |
| `_init_db_and_load_memory()` | 记忆加载统计 |

---

## 常见问题

**Q: 子代理连不上怎么办？**
A: 检查 A2A Server 是否已在对应端口启动（`:5005`/`:5006`/`:5007`），MCP Server 是否已在对应端口启动（`:8002`/`:8003`/`:8004`），以及 `timeout=120` 秒是否足够。

**Q: 天气数据从哪来？**
A: 两种模式。`weather_source="api"` 时直接调用和风天气 API；`weather_source="database"` 时读 MySQL 中的 `weather_data` 表（通过 `utils/spider_weather.py` 爬虫定时写入）。

**Q: 为什么景点推荐不走向子代理？**
A: 景点推荐是内容生成类能力，大模型本身有足够的参数知识，不需要查外部数据库。但会先查目的地天气，确保推荐中提到天气时基于真实数据。

**Q: 如何添加新的意图类型？**
A: 1. 在 `config.py` 的 `intent` 字典中添加意图→子代理映射；2. 在 `main_prompts.py` 的 `intent_prompt` 支持意图列表中添加；3. 在对应 MCP Server 中实现工具。

---

## License

MIT
