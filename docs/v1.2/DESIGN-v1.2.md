# 量化交易系统 — 系统设计文档 v1.2

## 1. 文档信息

| 字段 | 内容 |
|------|------|
| 文档名称 | 量化交易系统设计文档 |
| 版本 | v1.2 |
| 前版本 | v1.1 (2026-06-04) |
| 对应需求 | PRD v1.1 |
| 最后更新 | 2026-06-04 |

### 版本变更

| 版本 | 核心变更 |
|------|---------|
| v1.0 | 初始设计：TimescaleDB 多超表，Python 4 微服务，Vue + Spring Boot |
| v1.1 | 废弃 TimescaleDB，统一 `market_kline` 表，指标异步回填，resample 合成 |
| v1.2 | 完整设计文档（无省略）。新增策略引擎、安全、部署章节。Review 独立重评 |

---

## 2. 系统架构总览

### 2.1 架构分层

```
┌─────────────────────────────────────────────────────────────────────┐
│                       Client Layer                                   │
│  ┌──────────┐  ┌──────────┐  ┌──────────┐  ┌──────────────────┐   │
│  │  Vue 3   │  │ ECharts  │  │ Pinia    │  │  WebSocket       │   │
│  │  SPA     │  │  5.x     │  │ Store    │  │  Client          │   │
│  └────┬─────┘  └──────────┘  └──────────┘  └────────┬─────────┘   │
└───────┼──────────────────────────────────────────────┼─────────────┘
        │ HTTPS (REST)                                 │ WSS
        ▼                                              ▼
┌─────────────────────────────────────────────────────────────────────┐
│                    Gateway Layer (Nginx)                             │
│  路由转发 / SSL 终止 / 限流 / 静态资源                                │
└───────────────────────────┬─────────────────────────────────────────┘
                            │
                            ▼
┌─────────────────────────────────────────────────────────────────────┐
│               Application Layer (Spring Boot 3)                      │
│  ┌──────────┐  ┌──────────┐  ┌──────────┐  ┌──────────────────┐   │
│  │ Market   │  │Selection │  │ Trading  │  │ Strategy Service │   │
│  │ Service  │  │ Service  │  │ Service  │  │                  │   │
│  └────┬─────┘  └────┬─────┘  └────┬─────┘  └────────┬─────────┘   │
│  ┌────┴──────┬───────┴──────┬───────┴──────────────────┴─────────┐  │
│  │ Auth │ Risk Control │ Order Engine │ WebSocket Manager        │  │
│  └──────────────────────────────────────────────────────────────┘  │
└────────────────────────────┬────────────────────────────────────────┘
                             │
              ┌──────────────┼──────────────┐
              │              │              │
              ▼              ▼              ▼
┌──────────────────┐ ┌──────────────┐ ┌──────────────────────┐
│  Python Services │ │  Databases   │ │  External APIs       │
│  ┌────────────┐  │ │  ┌────────┐  │ │  东方财富 / 新浪     │
│  │ Indicator  │  │ │  │ MySQL  │  │ │  券商 API            │
│  │ Calculator │  │ │  │  8.0   │  │ └──────────────────────┘
│  │ :5001      │  │ │  └────────┘  │
│  └────────────┘  │ │  ┌────────┐  │
│  ┌────────────┐  │ │  │ Redis  │  │
│  │ Backtest   │  │ │  │  7.x   │  │
│  │ Engine     │  │ │  └────────┘  │
│  │ :5002      │  │ │  ┌────────┐  │
│  └────────────┘  │ │  │RabbitMQ│  │
│  ┌────────────┐  │ │  │  3.x   │  │
│  │ Feature    │  │ │  └────────┘  │
│  │ Analyzer   │  │ │  ┌────────┐  │
│  │ :5003      │  │ │  │ MinIO  │  │
│  └────────────┘  │ │  └────────┘  │
│  ┌────────────┐  │ └──────────────┘
│  │ AI / ML    │  │
│  │ :5004      │  │
│  └────────────┘  │
│  ┌────────────┐  │
│  │ Data       │  │
│  │ Collector  │  │
│  └────────────┘  │
└──────────────────┘
```

### 2.2 分层职责

| 层 | 技术 | 职责 |
|----|------|------|
| 客户端 | Vue 3 + TS | 界面渲染、用户交互、图表可视化、WebSocket 消费 |
| 网关 | Nginx | 反向代理、SSL 终止、限流、静态资源 |
| 应用层 | Spring Boot 3 | REST API、业务逻辑、认证授权、WS 管理、风控、订单引擎 |
| 计算层 | Python 微服务 | 指标计算、策略回测、特征分析、AI/ML 推理 |
| 数据采集 | Python 常驻 | 多粒度 K 线拉取、resample 合成、写入 MySQL、发布 Redis |
| 数据层 | MySQL 8.0 + Redis 7.x | 业务数据 + 时序数据统一存储、缓存与消息 |


## 3. 技术选型

### 3.1 前端

| 技术 | 版本 | 用途 |
|------|------|------|
| Vue | 3.4+ | 主框架，Composition API |
| TypeScript | 5.x | 类型安全 |
| Vite | 5.x | 构建工具 |
| Pinia | 2.x | 状态管理 |
| Vue Router | 4.x | 前端路由 |
| ECharts | 5.x | K 线图、指标图、统计图 |
| Axios | 1.x | HTTP 请求 |
| Day.js | 1.x | 日期处理 |
| Element Plus | 2.x | UI 组件库 |

### 3.2 后端

| 技术 | 版本 | 用途 |
|------|------|------|
| Spring Boot | 3.2+ | 主应用框架 |
| Spring Security | 6.x | 认证与授权 |
| Spring WebSocket | — | WebSocket 管理 |
| MyBatis-Plus | 3.5+ | ORM |
| Flyway | 9.x | 数据库迁移 |
| Resilience4j | 2.x | 熔断降级 |

### 3.3 Python 服务

| 技术 | 版本 | 用途 |
|------|------|------|
| Flask | 3.x | Indicator Calculator / Feature Analyzer |
| FastAPI | 0.110+ | Backtest Engine / AI-ML Service |
| Pandas | 2.x | 数据处理与 resample |
| NumPy | 1.26+ | 数值计算 |
| TA-Lib | 0.6+ | 技术指标计算 |
| scikit-learn | 1.4+ | 机器学习 |
| akshare | — | A 股数据源 |
| Celery | 5.x | 异步任务队列 |
| Redis-py | 5.x | Redis 客户端 |

### 3.4 基础设施

| 技术 | 用途 |
|------|------|
| MySQL 8.0 | 全部数据统一存储 |
| Redis 7.x | 行情缓存、会话、消息、服务注册 |
| RabbitMQ 3.x | 异步任务（回测/指标批量计算） |
| MinIO | 文件存储 |
| Docker + Compose | 容器化编排 |
| Nginx | 反向代理 + 静态资源 |


## 4. 数据库设计

### 4.0 表清单

| 表名 | 说明 | 唯一键 |
|------|------|--------|
| `market_kline` | 统一 K 线 + 指标表（11 类粒度） | `(stock_code, kline_type, trade_time)` |
| `stock_basic` | 股票基础信息 | `stock_code` |
| `stock_fundamental` | 基本面数据 | `(stock_code, report_date)` |
| `industry_info` | 行业信息 | `(industry_code, info_date)` |
| `trade_order` | 委托单 | — |
| `trade_execution` | 成交记录 | — |
| `sys_user` | 用户 | `username` |
| `sys_role` | 角色 | `role_code` |
| `sys_user_role` | 用户-角色关联 | `(user_id, role_id)` |
| `selection_feature_result` | 特征分析结果 | `(stock_code, calc_date)` |
| `strategy_definition` | 策略定义 | — |
| `strategy_backtest_report` | 回测报告 | — |
| `trade_virtual_account` | 虚拟账户 | `user_id` |
| `trade_evaluation` | 交易评估 | `(user_id, eval_date)` |
| `market_favorite` | 自选股 | `(user_id, stock_code)` |
| `sys_broker_account` | 券商账户 | — |

### 4.1 `market_kline` — 统一 K 线 + 指标表

```sql
CREATE TABLE market_kline (
    id            BIGINT PRIMARY KEY AUTO_INCREMENT,
    stock_code    VARCHAR(20)   NOT NULL COMMENT 'sh600000',
    kline_type    VARCHAR(10)   NOT NULL COMMENT '1m/3m/5m/10m/15m/30m/60m/3h/1d/1w/1M',
    trade_time    DATETIME      NOT NULL COMMENT 'bar 截止时间。日/周/月线 00:00:00',

    open          DECIMAL(10,3) NOT NULL,
    high          DECIMAL(10,3) NOT NULL,
    low           DECIMAL(10,3) NOT NULL,
    close         DECIMAL(10,3) NOT NULL,
    volume        BIGINT        NOT NULL,
    amount        DECIMAL(18,2) NOT NULL,
    amplitude     DECIMAL(8,4)  DEFAULT NULL,
    pct_change    DECIMAL(8,4)  DEFAULT NULL,
    turnover      DECIMAL(8,4)  DEFAULT NULL,
    adj_factor    DECIMAL(10,6) DEFAULT NULL COMMENT '前复权因子',

    rsi           DECIMAL(10,4) DEFAULT NULL COMMENT 'RSI(14)',
    kdj_k         DECIMAL(10,4) DEFAULT NULL,
    kdj_d         DECIMAL(10,4) DEFAULT NULL,
    kdj_j         DECIMAL(10,4) DEFAULT NULL,
    macd_dif      DECIMAL(10,4) DEFAULT NULL,
    macd_dea      DECIMAL(10,4) DEFAULT NULL,
    macd_hist     DECIMAL(10,4) DEFAULT NULL,
    ma_5          DECIMAL(10,3) DEFAULT NULL,
    ma_10         DECIMAL(10,3) DEFAULT NULL,
    ma_20         DECIMAL(10,3) DEFAULT NULL,
    ma_60         DECIMAL(10,3) DEFAULT NULL,
    ma_120        DECIMAL(10,3) DEFAULT NULL,
    ma_250        DECIMAL(10,3) DEFAULT NULL,

    created_at    DATETIME      DEFAULT CURRENT_TIMESTAMP,
    updated_at    DATETIME      DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP,

    UNIQUE KEY uk_stock_kline_type_time (stock_code, kline_type, trade_time),
    INDEX idx_stock_type (stock_code, kline_type),
    INDEX idx_trade_time (trade_time)
) COMMENT '统一K线+指标表';
```

**kline_type 枚举与数据来源：**

| kline_type | 说明 | 来源 | trade_time 示例 |
|------------|------|------|----------------|
| `1m` | 1 分钟 | 东方财富直接提供 | `2026-06-04 10:32:00` |
| `3m` | 3 分钟 | 从 1m resample(3T) | `2026-06-04 10:30:00` |
| `5m` | 5 分钟 | 东方财富直接提供 | `2026-06-04 10:30:00` |
| `10m` | 10 分钟 | 从 1m resample(10T) | `2026-06-04 10:30:00` |
| `15m` | 15 分钟 | 东方财富直接提供 | `2026-06-04 10:30:00` |
| `30m` | 30 分钟 | 东方财富直接提供 | `2026-06-04 10:30:00` |
| `60m` | 60 分钟 | 东方财富直接提供 | `2026-06-04 10:00:00` |
| `3h` | 3 小时 | 从 60m resample(3H) | `2026-06-04 09:00:00` |
| `1d` | 日线 | 东方财富直接提供 | `2026-06-04 00:00:00` |
| `1w` | 周线 | 东方财富直接提供 | `2026-06-01 00:00:00` |
| `1M` | 月线 | 东方财富直接提供 | `2026-06-01 00:00:00` |

**三级数据流转：**

```
阶段 1 — OHLCV 入库 (Data Collector)
  东方财富 → 各直接粒度 OHLCV → INSERT market_kline（指标列 NULL）
  合成粒度 → 从相邻粒度读数据 → resample → INSERT

阶段 2 — 指标回填 (Indicator Calculator)
  market_kline WHERE rsi IS NULL → 读近 250 根 bar → TA-Lib
  → UPDATE SET rsi=.., kdj_k=.., macd_dif=.. WHERE (stock_code, kline_type, trade_time)

阶段 3 — 分位数计算 (Feature Analyzer)
  market_kline 各粒度指标值 → 历史分布 → 分位数 → INSERT selection_feature_result
```

**1m volume 差分处理：**

```python
df['volume'] = df['volume'].diff().fillna(df['volume'])
```

### 4.2 `stock_basic` — 股票基础信息

```sql
CREATE TABLE stock_basic (
    id              BIGINT PRIMARY KEY AUTO_INCREMENT,
    stock_code      VARCHAR(20)   NOT NULL,
    stock_name      VARCHAR(50)   NOT NULL,
    market          VARCHAR(5)    NOT NULL COMMENT 'SH/SZ/BJ',
    industry_code   VARCHAR(20)   DEFAULT NULL,
    list_date       DATE          DEFAULT NULL,
    delist_date     DATE          DEFAULT NULL,
    is_active       TINYINT       DEFAULT 1,
    created_at      DATETIME      DEFAULT CURRENT_TIMESTAMP,
    updated_at      DATETIME      DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP,
    UNIQUE KEY uk_stock_code (stock_code),
    INDEX idx_industry (industry_code)
) COMMENT '股票基础信息';
```

### 4.3 `stock_fundamental` — 基本面

```sql
CREATE TABLE stock_fundamental (
    id              BIGINT PRIMARY KEY AUTO_INCREMENT,
    stock_code      VARCHAR(20)   NOT NULL,
    report_date     DATE          NOT NULL,

    pe              DECIMAL(10,2) DEFAULT NULL,
    pb              DECIMAL(10,2) DEFAULT NULL,
    ps              DECIMAL(10,2) DEFAULT NULL,
    peg             DECIMAL(10,2) DEFAULT NULL,
    ev_ebitda       DECIMAL(10,2) DEFAULT NULL,

    roe             DECIMAL(10,4) DEFAULT NULL,
    gross_margin    DECIMAL(10,4) DEFAULT NULL,
    net_margin      DECIMAL(10,4) DEFAULT NULL,
    revenue_yoy     DECIMAL(10,4) DEFAULT NULL,
    profit_yoy      DECIMAL(10,4) DEFAULT NULL,

    total_assets    DECIMAL(18,2) DEFAULT NULL,
    total_liability DECIMAL(18,2) DEFAULT NULL,
    operating_cf    DECIMAL(18,2) DEFAULT NULL,

    market_share    DECIMAL(10,4) DEFAULT NULL,
    industry_rank   INT           DEFAULT NULL,
    tech_barrier    TEXT          DEFAULT NULL,
    fundamental_score DECIMAL(5,2) DEFAULT NULL,

    created_at      DATETIME      DEFAULT CURRENT_TIMESTAMP,
    updated_at      DATETIME      DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP,
    UNIQUE KEY uk_code_report (stock_code, report_date)
) COMMENT '股票基本面';
```

### 4.4 `industry_info` — 行业信息

```sql
CREATE TABLE industry_info (
    id              BIGINT PRIMARY KEY AUTO_INCREMENT,
    industry_code   VARCHAR(20)   NOT NULL,
    industry_name   VARCHAR(100)  NOT NULL,
    parent_code     VARCHAR(20)   DEFAULT NULL,
    level           TINYINT       DEFAULT 1 COMMENT '1=一级 2=二级',
    info_date       DATE          NOT NULL,

    cycle_stage     VARCHAR(20)   DEFAULT NULL COMMENT '导入/成长/成熟/衰退',
    catalyst        TEXT          DEFAULT NULL,
    leading_stocks  JSON          DEFAULT NULL,
    latest_tech     TEXT          DEFAULT NULL,

    created_at      DATETIME      DEFAULT CURRENT_TIMESTAMP,
    updated_at      DATETIME      DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP,
    UNIQUE KEY uk_industry_date (industry_code, info_date)
) COMMENT '行业信息（按日期版本化）';
```

### 4.5 `trade_order` / `trade_execution`

```sql
CREATE TABLE trade_order (
    id              BIGINT PRIMARY KEY AUTO_INCREMENT,
    user_id         BIGINT        NOT NULL,
    broker_account_id BIGINT      DEFAULT NULL,
    account_type    VARCHAR(10)   NOT NULL COMMENT 'VIRTUAL/REAL',
    stock_code      VARCHAR(20)   NOT NULL,
    direction       VARCHAR(5)    NOT NULL COMMENT 'BUY/SELL',
    order_type      VARCHAR(10)   NOT NULL COMMENT 'LIMIT/MARKET/STOP_LOSS/TAKE_PROFIT',
    order_price     DECIMAL(10,3) DEFAULT NULL,
    order_qty       INT           NOT NULL,
    filled_qty      INT           DEFAULT 0,
    status          VARCHAR(20)   DEFAULT 'PENDING',
    strategy_id     BIGINT        DEFAULT NULL,
    reject_reason   VARCHAR(200)  DEFAULT NULL,
    order_time      DATETIME      DEFAULT CURRENT_TIMESTAMP,
    update_time     DATETIME      DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP,
    INDEX idx_user (user_id),
    INDEX idx_stock (user_id, stock_code)
) COMMENT '委托表';

CREATE TABLE trade_execution (
    id              BIGINT PRIMARY KEY AUTO_INCREMENT,
    order_id        BIGINT        NOT NULL,
    stock_code      VARCHAR(20)   NOT NULL,
    direction       VARCHAR(5)    NOT NULL,
    exec_price      DECIMAL(10,3) NOT NULL,
    exec_qty        INT           NOT NULL,
    exec_amount     DECIMAL(18,2) NOT NULL,
    fee_commission  DECIMAL(10,3) DEFAULT 0,
    fee_stamp_tax   DECIMAL(10,3) DEFAULT 0,
    fee_transfer    DECIMAL(10,3) DEFAULT 0,
    exec_time       DATETIME      DEFAULT CURRENT_TIMESTAMP,
    INDEX idx_order (order_id),
    INDEX idx_stock (stock_code)
) COMMENT '成交表';
```

### 4.6 用户与权限

```sql
CREATE TABLE sys_user (
    id              BIGINT PRIMARY KEY AUTO_INCREMENT,
    username        VARCHAR(50)   NOT NULL,
    password_hash   VARCHAR(255)  NOT NULL COMMENT 'BCrypt',
    nickname        VARCHAR(50)   DEFAULT NULL,
    email           VARCHAR(100)  DEFAULT NULL,
    phone           VARCHAR(20)   DEFAULT NULL,
    trade_password  VARCHAR(255)  DEFAULT NULL,
    status          TINYINT       DEFAULT 1,
    created_at      DATETIME      DEFAULT CURRENT_TIMESTAMP,
    updated_at      DATETIME      DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP,
    UNIQUE KEY uk_username (username)
) COMMENT '用户表';

CREATE TABLE sys_role (
    id              BIGINT PRIMARY KEY AUTO_INCREMENT,
    role_code       VARCHAR(30)   NOT NULL COMMENT 'USER/ANALYST/ADMIN',
    role_name       VARCHAR(50)   NOT NULL,
    created_at      DATETIME      DEFAULT CURRENT_TIMESTAMP,
    UNIQUE KEY uk_role_code (role_code)
) COMMENT '角色表';

CREATE TABLE sys_user_role (
    id              BIGINT PRIMARY KEY AUTO_INCREMENT,
    user_id         BIGINT NOT NULL,
    role_id         BIGINT NOT NULL,
    UNIQUE KEY uk_user_role (user_id, role_id)
) COMMENT '用户角色关联';
```

### 4.7 `sys_broker_account` — 券商账户

```sql
CREATE TABLE sys_broker_account (
    id              BIGINT PRIMARY KEY AUTO_INCREMENT,
    user_id         BIGINT        NOT NULL,
    broker_name     VARCHAR(50)   NOT NULL,
    account_id      VARCHAR(200)  NOT NULL COMMENT 'AES-256加密',
    api_key         VARCHAR(500)  DEFAULT NULL COMMENT 'AES-256加密',
    api_secret      VARCHAR(500)  DEFAULT NULL COMMENT 'AES-256加密',
    status          TINYINT       DEFAULT 1,
    created_at      DATETIME      DEFAULT CURRENT_TIMESTAMP,
    INDEX idx_user (user_id)
) COMMENT '券商账户';
```

### 4.8 `selection_feature_result` — 特征分析结果

```sql
CREATE TABLE selection_feature_result (
    id                      BIGINT PRIMARY KEY AUTO_INCREMENT,
    stock_code              VARCHAR(20) NOT NULL,
    calc_date               DATE        NOT NULL,

    price_percentile        DECIMAL(5,4) DEFAULT NULL,
    amplitude_percentile    DECIMAL(5,4) DEFAULT NULL,
    up_down_days_percentile DECIMAL(5,4) DEFAULT NULL,
    volume_ratio_percentile DECIMAL(5,4) DEFAULT NULL,
    kdj_percentile          DECIMAL(5,4) DEFAULT NULL,
    rsi_percentile          DECIMAL(5,4) DEFAULT NULL,
    macd_percentile         DECIMAL(5,4) DEFAULT NULL,

    indicator_percentiles   JSON         DEFAULT NULL COMMENT '多周期分位数快照',
    divergence              JSON         DEFAULT NULL COMMENT '背离检测结果 {"rsi":{"detected":true,...}}',

    composite_score         DECIMAL(6,2) DEFAULT NULL,
    feature_snapshot        JSON         DEFAULT NULL,
    created_at              DATETIME     DEFAULT CURRENT_TIMESTAMP,

    UNIQUE KEY uk_code_date (stock_code, calc_date),
    INDEX idx_score (calc_date, composite_score DESC)
) COMMENT '特征分析结果';
```

### 4.9 策略、回测、账户、评估、自选

```sql
CREATE TABLE strategy_definition (
    id              BIGINT PRIMARY KEY AUTO_INCREMENT,
    user_id         BIGINT        NOT NULL,
    name            VARCHAR(100)  NOT NULL,
    description     TEXT,
    strategy_type   VARCHAR(30)   NOT NULL COMMENT 'TEMPLATE/CUSTOM_CODE/VISUAL',
    category        VARCHAR(30)   NOT NULL COMMENT 'TREND/MEAN_REVERSION/MOMENTUM/MULTI_FACTOR',
    config_json     JSON          NOT NULL,
    code_content    TEXT          DEFAULT NULL,
    version         INT           DEFAULT 1,
    status          VARCHAR(20)   DEFAULT 'DRAFT',
    created_at      DATETIME      DEFAULT CURRENT_TIMESTAMP,
    updated_at      DATETIME      DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP,
    INDEX idx_user (user_id)
) COMMENT '策略定义';

CREATE TABLE strategy_backtest_report (
    id              BIGINT PRIMARY KEY AUTO_INCREMENT,
    strategy_id     BIGINT        NOT NULL,
    version         INT           NOT NULL,
    kline_type      VARCHAR(10)   NOT NULL,
    start_date      DATE          NOT NULL,
    end_date        DATE          NOT NULL,
    total_return    DECIMAL(10,4),
    annual_return   DECIMAL(10,4),
    max_drawdown    DECIMAL(10,4),
    sharpe_ratio    DECIMAL(8,4),
    win_rate        DECIMAL(5,4),
    profit_loss_ratio DECIMAL(8,4),
    trade_count     INT,
    equity_curve    JSON,
    summary_report  JSON,
    created_at      DATETIME      DEFAULT CURRENT_TIMESTAMP,
    INDEX idx_strategy (strategy_id)
) COMMENT '回测报告';

CREATE TABLE trade_virtual_account (
    id              BIGINT PRIMARY KEY AUTO_INCREMENT,
    user_id         BIGINT        NOT NULL,
    initial_capital DECIMAL(18,2) DEFAULT 100000.00,
    available_cash  DECIMAL(18,2) DEFAULT 100000.00,
    frozen_cash     DECIMAL(18,2) DEFAULT 0.00,
    market_value    DECIMAL(18,2) DEFAULT 0.00,
    total_asset     DECIMAL(18,2) DEFAULT 100000.00,
    created_at      DATETIME      DEFAULT CURRENT_TIMESTAMP,
    updated_at      DATETIME      DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP,
    UNIQUE KEY uk_user (user_id)
) COMMENT '虚拟交易账户';

CREATE TABLE trade_evaluation (
    id              BIGINT PRIMARY KEY AUTO_INCREMENT,
    user_id         BIGINT        NOT NULL,
    eval_date       DATE          NOT NULL,
    win_rate        DECIMAL(5,4),
    profit_loss_ratio DECIMAL(8,4),
    max_drawdown    DECIMAL(8,4),
    sharpe_ratio    DECIMAL(8,4),
    annual_return   DECIMAL(8,4),
    calmar_ratio    DECIMAL(8,4),
    alpha           DECIMAL(8,4),
    beta            DECIMAL(8,4),
    suggestion      JSON          DEFAULT NULL,
    detail_report   JSON          DEFAULT NULL,
    created_at      DATETIME      DEFAULT CURRENT_TIMESTAMP,
    UNIQUE KEY uk_user_date (user_id, eval_date)
) COMMENT '交易评估';

CREATE TABLE market_favorite (
    id              BIGINT PRIMARY KEY AUTO_INCREMENT,
    user_id         BIGINT        NOT NULL,
    stock_code      VARCHAR(20)   NOT NULL,
    group_name      VARCHAR(50)   DEFAULT '默认',
    sort_order      INT           DEFAULT 0,
    created_at      DATETIME      DEFAULT CURRENT_TIMESTAMP,
    UNIQUE KEY uk_user_stock (user_id, stock_code)
) COMMENT '自选股';
```

### 4.10 ER 关系

```
sys_user ──1:N── sys_user_role ──N:1── sys_role
sys_user ──1:1── trade_virtual_account
sys_user ──1:N── trade_order ──1:N── trade_execution
sys_user ──1:N── trade_evaluation
sys_user ──1:N── strategy_definition ──1:N── strategy_backtest_report
sys_user ──1:N── market_favorite
sys_user ──1:N── sys_broker_account

stock_basic ──N:1── industry_info
stock_basic ──1:N── market_kline
stock_basic ──1:N── stock_fundamental
stock_basic ──1:N── selection_feature_result
```

### 4.11 Redis 数据结构

| Key | 类型 | 用途 | TTL |
|-----|------|------|-----|
| `realtime:{code}` | Hash | 最新行情 | 无 |
| `kline:{code}:{type}:latest` | String(JSON) | 最新 bar 快照 | 24h |
| `indicator:lock:{code}:{type}:{time}` | String | 指标计算防重锁 | 60s |
| `session:{token}` | String | 用户会话 | 7d |
| `ws:conn:{userId}` | String | WS 连接 ID | 无 |
| `rate:{userId}:{api}` | String | API 限流 | 1min |
| `service:{name}` | Hash | Python 服务注册 | 30s 心跳 |
| `queue:backtest` | List | 回测任务队列 | 无 |
| `lock:order:{userId}` | String | 下单分布式锁 | 10s |

### 4.12 数据保留策略

| kline_type | 保留时长 | 原因 |
|------------|---------|------|
| `1m` | 3 个月 | 数据量最大（240行/股/天 × 5000股 = 120万行/天） |
| `3m`/`5m`/`10m` | 6 个月 | — |
| `15m`/`30m`/`60m`/`3h` | 1 年 | — |
| `1d`/`1w`/`1M` | 永久 | 回测核心数据 |

清理：MySQL Event Scheduler 每日凌晨执行 `DELETE FROM market_kline WHERE kline_type=? AND trade_time < DATE_SUB(NOW(), INTERVAL ? DAY)`


## 5. REST API 设计

### 5.1 设计原则

- 统一响应格式：`{ "code": 0, "message": "success", "data": {...}, "timestamp": 1717084800000 }`
- 认证：`Authorization: Bearer <JWT>`
- 错误码：0=成功, 1000=参数, 2000=业务, 3000=外部, 9000=系统
- 版本：`/api/v1`

### 5.2 行情模块 `/api/v1/market`

| 方法 | 路径 | 说明 |
|------|------|------|
| GET | `/search?keyword=&page=&size=` | 股票搜索 |
| GET | `/realtime/{stockCode}` | 实时行情 (Redis) |
| GET | `/kline/{stockCode}?type=1d&from=&to=&limit=200` | K 线 + 指标 |
| GET | `/depth/{stockCode}` | 盘口 |
| POST | `/favorite` | 添加自选 |
| DELETE | `/favorite/{stockCode}` | 移除自选 |
| GET | `/favorite/list` | 自选列表 |

### 5.3 选股模块 `/api/v1/selection`

| 方法 | 路径 | 说明 |
|------|------|------|
| GET | `/industry/list?level=` | 行业列表 |
| GET | `/industry/{code}` | 行业详情 |
| GET | `/industry/{code}/stocks?sort=` | 成分股 |
| GET | `/stock/{code}/valuation` | 估值 |
| GET | `/stock/{code}/fundamental` | 基本面 |
| GET | `/stock/{code}/technical` | 技术面 |
| POST | `/feature/analyze` | 触发特征计算 |
| GET | `/feature/result?date=&top=` | 特征排名 |
| GET | `/feature/{code}?date=` | 单股特征（含 indicator_percentiles + divergence） |

### 5.4 交易模块 `/api/v1/trading`

| 方法 | 路径 | 说明 |
|------|------|------|
| GET | `/account/virtual` | 虚拟账户 |
| GET | `/account/virtual/position` | 持仓 |
| POST | `/order` | 下单 |
| POST | `/order/{id}/cancel` | 撤单 |
| GET | `/order/list` | 委托列表 |
| GET | `/execution/list` | 成交明细 |
| GET | `/evaluation/daily` | 当日评估 |
| GET | `/evaluation/history` | 历史评估 |
| GET | `/history` | 交易历史 |

### 5.5 策略模块 `/api/v1/strategy`

| 方法 | 路径 | 说明 |
|------|------|------|
| GET | `/template/list` | 模板 |
| POST | `/create` | 新建 |
| PUT | `/{id}` | 更新 |
| DELETE | `/{id}` | 删除 |
| GET | `/{id}` | 详情 |
| GET | `/list` | 列表 |
| POST | `/{id}/backtest` | 回测 |
| GET | `/{id}/backtest/result` | 回测报告 |
| POST | `/{id}/apply` | 应用策略 |
| POST | `/{id}/stop` | 停止策略 |

### 5.6 账户模块 `/api/v1/account`

| 方法 | 路径 | 说明 |
|------|------|------|
| GET | `/overview` | 总览 |
| GET | `/position` | 持仓 |
| GET | `/asset/curve` | 资产曲线 |
| GET | `/profit/analysis` | 盈亏分析 |
| GET | `/capital/flow` | 资金流水 |


## 6. 前端设计

### 6.1 路由

```
/login                   → LoginView
/                        → MainLayout
  /market                → MarketView
  /market/:stockCode     → MarketDetail        (K线 + 分时 + 指标 + 盘口)
  /selection
    /selection/industry  → IndustryView        (行业树 + 详情)
    /selection/stock     → StockResearch       (估值 + 基本面 + 技术面)
    /selection/feature   → FeatureView         (评分表 + 热力图 + 雷达图)
  /trading
    /trading/order       → OrderView           (下单 + 风控)
    /trading/history     → HistoryView
    /trading/evaluation  → EvaluationView      (评估 + 复盘)
  /strategy
    /strategy/list       → StrategyList
    /strategy/create     → StrategyCreate      (模板 + 参数)
    /strategy/:id        → StrategyDetail
    /strategy/:id/backtest → BacktestView      (报告 + 曲线 + 明细)
  /account
    /account/position    → PositionView
    /account/asset       → AssetView           (资产曲线 + 基准对比)
    /account/analysis    → AnalysisView        (盈亏分布)
```

### 6.2 核心组件

```
AppHeader → SearchBar + UserMenu
AppSidebar → NavMenu (行情/选股/交易/策略/账户)

MarketDetail → StockHeader + TimeSharingChart + KlineChart(含MAOverlay+Crosshair)
             + IndicatorPanel(RSI/KDJ/MACD) + VolumeChart + DepthPanel

FeatureView → FeatureScoreTable + MultiPeriodIndicatorPanel(热力图) + DivergenceBadge + RadarChart

EvaluationView → DailyReport + ReviewChart(复盘K线标注) + SuggestionPanel

BacktestView → BacktestReport + EquityCurve + TradeList
```

### 6.3 TypeScript 类型

```typescript
type KlineType = '1m' | '3m' | '5m' | '10m' | '15m' | '30m'
               | '60m' | '3h' | '1d' | '1w' | '1M'

interface MarketKline {
  stock_code: string
  kline_type: KlineType
  trade_time: string
  open: number; high: number; low: number; close: number
  volume: number; amount: number
  rsi: number | null
  kdj_k: number | null; kdj_d: number | null; kdj_j: number | null
  macd_dif: number | null; macd_dea: number | null; macd_hist: number | null
  ma_5: number | null; ma_10: number | null; ma_20: number | null
}
```

---

## 7. Python 服务设计

### 7.1 服务注册

每个 Python 微服务启动后向 Redis 注册心跳：

```
SET service:indicator-calculator '{"host":"indicator-calc","port":5001,"status":"UP"}' EX 30
```

Spring Boot 读取 `service:*` Key 发现可用服务。心跳每 30s 刷新，超时自动剔除。

### 7.2 Data Collector — OHLCV 入库 + resample 合成

```python
DIRECT_SOURCE_TYPES = ['1m','5m','15m','30m','60m','1d','1w','1M']

SYNTHESIZED_TYPES = {
    '3m':  {'source': '1m',  'rule': '3T'},
    '10m': {'source': '1m',  'rule': '10T'},
    '3h':  {'source': '60m', 'rule': '3H'},
}

async def collect_and_store(stock_codes: list[str]):
    """
    1. 直接拉取各粒度 OHLCV → INSERT market_kline（指标列 NULL）
    2. 合成 3m/10m/3h → INSERT market_kline
    3. 1m 做 volume 差分
    4. 1m / 1d 发布 Redis Pub/Sub
    """
    for stock in stock_codes:
        for ktype in DIRECT_SOURCE_TYPES:
            df = await fetch_from_source(stock, ktype)
            if df is not None:
                if ktype == '1m':
                    df['volume'] = df['volume'].diff().fillna(df['volume'])
                insert_market_kline(stock, ktype, df)
                if ktype in ('1m', '1d'):
                    publish_realtime(stock, ktype, df.iloc[-1])

        for synth_type, cfg in SYNTHESIZED_TYPES.items():
            source_df = load_from_market_kline(stock, cfg['source'], lookback=500)
            if source_df is not None and len(source_df) >= 3:
                synth_df = resample_ohlcv(source_df, cfg['rule'])
                insert_market_kline(stock, synth_type, synth_df)
```

### 7.3 Indicator Calculator — 异步指标回填

```python
def compute_and_backfill(stock_code: str, kline_type: str, trade_time: datetime):
    """
    market_kline WHERE rsi IS NULL → 近 250 根 bar → TA-Lib → UPDATE 回填。
    """
    df = load_klines(stock_code, kline_type, lookback=250)
    if len(df) < 50:
        return

    close = df['close'].values
    hl = df['high'].values
    lo = df['low'].values

    rsi = talib.RSI(close, timeperiod=14)
    kdj_k, kdj_d = talib.STOCH(hl, lo, close, fastk_period=9, slowk_period=3, slowd_period=3)
    kdj_j = 3 * kdj_k - 2 * kdj_d
    dif, dea, hist = talib.MACD(close, fastperiod=12, slowperiod=26, signalperiod=9)
    ma5 = talib.MA(close, timeperiod=5)

    update_market_kline(stock_code, kline_type, trade_time, {
        'rsi': rsi[-1], 'kdj_k': kdj_k[-1], 'kdj_d': kdj_d[-1], 'kdj_j': kdj_j[-1],
        'macd_dif': dif[-1], 'macd_dea': dea[-1], 'macd_hist': hist[-1],
        'ma_5': ma5[-1],
    })
```

### 7.4 Feature Analyzer — 多周期分位数计算

```python
def compute_daily_feature(stock_code: str, calc_date: date):
    """
    从 market_kline 读取各 kline_type 指标值 → 历史分位数 → selection_feature_result。
    """
    indicator_types = ['1m','3m','5m','10m','15m','30m','60m','3h','1d']
    indicator_percentiles = {}

    for ktype in indicator_types:
        df = load_klines(stock_code, ktype, lookback=250)
        if df is None or len(df) < 50:
            continue
        latest = df.iloc[-1]

        if latest.get('rsi') is not None:
            hist = df['rsi'].dropna().values
            indicator_percentiles.setdefault('rsi', {})[ktype] = \
                sum(1 for v in hist if v <= latest['rsi']) / len(hist)

        if latest.get('kdj_j') is not None:
            hist = df['kdj_j'].dropna().values
            indicator_percentiles.setdefault('kdj', {})[ktype] = \
                sum(1 for v in hist if v <= latest['kdj_j']) / len(hist)

        if latest.get('macd_hist') is not None:
            hist = df['macd_hist'].dropna().values
            indicator_percentiles.setdefault('macd', {})[ktype] = \
                sum(1 for v in hist if v <= latest['macd_hist']) / len(hist)

    divergence = detect_divergence(indicator_percentiles)
    ...


def detect_divergence(percentiles: dict) -> dict:
    """多周期背离：max-min 分位数差 > 60% 触发。"""
    result = {}
    for indicator in ['rsi', 'kdj', 'macd']:
        vals = list(percentiles[indicator].values())
        if not vals:
            continue
        spread = max(vals) - min(vals)
        if spread > 0.6:
            short = sum(vals[:3]) / 3    # 1m,3m,5m
            long = sum(vals[3:]) / 3     # 30m...1d
            if short > 0.7 and long < 0.3:
                result[indicator] = {'detected': True, 'type': 'short_term_overheat', 'adjustment': -10}
            elif short < 0.3 and long > 0.7:
                result[indicator] = {'detected': True, 'type': 'short_term_oversold', 'adjustment': 10}
            else:
                result[indicator] = {'detected': False}
        else:
            result[indicator] = {'detected': False}
    return result
```

### 7.5 Backtest Engine

```python
class StrategyInterface(ABC):
    @abstractmethod
    def init(self, context): pass
    @abstractmethod
    def on_bar(self, bar, context) -> Signal | None: pass

class BacktestEngine:
    def run(self, strategy: StrategyInterface,
            kline_type: str, start_date: date, end_date: date,
            universe: list[str], initial_capital: float) -> BacktestReport:
        """从 market_kline 按 kline_type 加载历史数据，逐 bar 执行策略。"""
        ...
```


## 8. 实时数据推送

### 8.1 推送链路

```
东方财富 API → Data Collector → INSERT market_kline
              → Redis PUBLISH realtime:{code}
              → Spring Boot WS Manager (subscribe)
              → 前端 WebSocket (push)
```

### 8.2 消息协议

```json
{
  "type": "REALTIME",
  "stock_code": "sh600000",
  "kline_type": "1m",
  "trade_time": "2026-06-04T10:32:00",
  "price": 12.58, "change_pct": 2.86, "volume": 45678900,
  "rsi": 62.5, "kdj": {"k": 72.1, "d": 65.4, "j": 85.5}
}
```

### 8.3 订阅与重连

- 订阅：前端 WS 发送 `{"type":"SUBSCRIBE","codes":["sh600000"]}`
- 过滤：WS Manager 维护 `{userId→Set<stockCode>}` + `{stockCode→Set<WS conn>}` 双向映射
- 重连：指数退避 1s→2s→4s→8s→max 30s，重连后自动重新订阅


## 9. 策略引擎

### 9.1 策略生命周期

```
新建/编辑 → 回测验证 → 保存版本 → 模拟运行 → 评估优化 → 实盘部署
    ↑                                                         │
    └──────────────── 反馈迭代 ────────────────────────────────┘
```

### 9.2 策略描述

```json
{
  "id": "strat-xxx",
  "name": "双均线突破策略",
  "category": "TREND",
  "strategy_type": "TEMPLATE",
  "config": {
    "indicators": { "ma_fast": {"period": 5}, "ma_slow": {"period": 20} },
    "rules": [
      {"condition": "ma5 crosses above ma20", "action": "BUY", "allocation": 0.3},
      {"condition": "ma5 crosses below ma20", "action": "SELL", "allocation": 1.0}
    ],
    "risk": { "stop_loss": -0.05, "take_profit": 0.15, "max_position": 0.3 }
  },
  "universe": { "type": "index", "value": "hs300" }
}
```


## 10. 安全设计

### 10.1 认证

```
登录 → AccessToken(15min) + RefreshToken(7d)
实盘操作 → 额外验证 X-Trade-Password
```

### 10.2 权限矩阵

| 角色 | 行情 | 选股 | 模拟交易 | 实盘 | 策略 | 管理 |
|------|:---:|:---:|:-------:|:---:|:---:|:---:|
| USER | ✓ | ✓ | ✓ | ✓ | ✓ | ✗ |
| ANALYST | ✓ | ✓ | ✓ | ✗ | ✓ | ✗ |
| ADMIN | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ |

### 10.3 加固清单

| 项 | 措施 |
|----|------|
| SQL 注入 | MyBatis 参数化 |
| XSS | 输入转义，禁止裸 `v-html` |
| 密码 | BCrypt 10round |
| 密钥 | AES-256 加密存储 |
| 限流 | Redis 令牌桶 100 QPS/用户 |
| 策略沙箱 | Docker 隔离：只读 FS，网络仅 Redis+MySQL，CPU 2核/1GB/300s |
| 审计 | 登录/下单/策略修改记录审计表 |
| 传输 | 全链路 TLS 1.3 |


## 11. 部署架构

### 11.1 Docker Compose 服务

```yaml
services:
  nginx spring-boot(x2)
  indicator-calc:5001 backtest-engine:5002 feature-analyzer:5003 ai-ml:5004
  data-collector celery-worker
  mysql redis rabbitmq minio
```

### 11.2 CI/CD

```
GitHub Push → Actions (Build+Test) → Docker Build → Deploy
```

---

*文档结束*
