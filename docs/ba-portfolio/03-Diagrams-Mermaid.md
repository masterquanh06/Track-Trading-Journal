# 03. System & UML Diagrams (Mermaid) — TrackDailyTrade

> **Ghi chú kỹ thuật:** Toàn bộ 5 biểu đồ dưới đây sử dụng cú pháp **Mermaid** chuẩn (tương thích trực tiếp với GitHub Markdown, Mermaid Live Editor, Notion, Obsidian và Draw.io Import Mermaid). Mọi tên bảng, cột, kiểu dữ liệu, endpoint và thành phần đều trích xuất chính xác 100% từ codebase hiện tại.

---

## 1. System Architecture / Context Diagram

Biểu đồ kiến trúc tổng thể thể hiện luồng dữ liệu giữa Trader, MetaTrader 5 Terminal (EA v1.20), Frontend Next.js 15, Backend NestJS 11, Shared Monorepo Package và PostgreSQL.

```mermaid
flowchart TB
    Trader["Trader (Web Browser / MT5 User)"]
    Broker["Broker Server (MT5 Trade & History Feed)"]

    subgraph MT5Env["MetaTrader 5 Terminal (Client Machine / VPS)"]
        EA["TrackDailyTrade.mq5 EA v1.20"]
        RiskFile["MQL5/Files/TrackDailyTrade_risk_login.csv (Initial SL & 1R Cache)"]
        ReportFile["MT5 Trade History Report (HTML UTF-16/UTF-8 or CSV)"]
        EA <--> RiskFile
    end

    subgraph WebApp["Frontend — apps/web (Next.js 15 + React 19, Port 3000)"]
        Shell["AppShell & GlobalTopbar (FilterContext, PreferencesContext)"]
        Pages["5 App Routes: /, /calendar, /trades, /import, /accounts"]
        Overlays["Overlays: TradeDetailDrawer, ShareTradeDialog, Account Modals"]
        ApiClient["API Client (apps/web/src/lib/api.ts)"]
        Shell --> Pages
        Pages --> Overlays
        Pages --> ApiClient
        Overlays --> ApiClient
    end

    subgraph SharedPkg["Monorepo Shared — packages/shared"]
        ZodSchemas["Zod Schemas (webhook, trade, analytics, enums)"]
        CapitalUtil["Pure Decimal Engine (capital.util.ts, decimal.js)"]
    end

    subgraph BackendApi["Backend — apps/api (NestJS 11 + Prisma 6, Port 3005, Prefix /api)"]
        WebhookCtrl["WebhooksController (/webhooks/mt5/trade, /batch)"]
        ImportCtrl["ImportsController (/imports/mt5, /logs)"]
        AccountsCtrl["AccountsController (/accounts) & TagsController (/tags)"]
        TradesCtrl["TradesController (/trades)"]
        AnalyticsCtrl["AnalyticsController (/analytics/*)"]
        Adapters["Adapters: Mt5WebhookAdapter & Mt5StatementImportAdapter"]
        IngestSvc["TradeIngestionService (Idempotent Upsert & Reconciliation)"]
        DomainSvcs["Domain Services: Accounts, Trades, Tags, Analytics"]
        CommonUtils["Common: ZodValidationPipe, decimal.util, timezone.util (Luxon)"]

        WebhookCtrl --> Adapters
        ImportCtrl --> Adapters
        Adapters --> IngestSvc
        AccountsCtrl --> DomainSvcs
        TradesCtrl --> DomainSvcs
        AnalyticsCtrl --> DomainSvcs
        IngestSvc --> CommonUtils
        DomainSvcs --> CommonUtils
    end

    subgraph Database["Database Layer"]
        Postgres[("PostgreSQL (Prisma ORM — 7 Models, Decimal Precision)")]
    end

    Broker --> EA
    Broker --> ReportFile
    Trader --> Shell
    Trader -. "Upload HTML/CSV" .-> Pages
    EA -- "HTTP POST /api/webhooks/mt5/batch (Chunk 100)" --> WebhookCtrl
    ApiClient -- "REST JSON / Multipart (max 25MB)" --> BackendApi
    SharedPkg -. "Shared Validation & Capital Math" .-> WebApp
    SharedPkg -. "Shared Validation & Capital Math" .-> BackendApi
    IngestSvc --> Postgres
    DomainSvcs --> Postgres
```

---

## 2. Use Case Diagram

Phân rã các Use Case theo 3 nhóm Actor chính (`Trader`, `MT5 EA`, `System Admin`) và 5 phân hệ nghiệp vụ trong MVP.

```mermaid
flowchart LR
    Trader(["Actor: Trader"])
    MT5EA(["Actor: MT5 Terminal / EA v1.20"])
    Admin(["Actor: System Admin"])

    subgraph UC_Accounts["Module 1: Accounts & Tags"]
        UC1["UC-01: CRUD Trading Accounts"]
        UC2["UC-02: Auto-Register MT5 Account"]
        UC3["UC-03: CRUD Strategy Tags"]
    end

    subgraph UC_Sync["Module 2: Trade Sync & Ingestion"]
        UC4["UC-04: Real-time Close & Partial Close Sync"]
        UC5["UC-05: Backfill 7d History & Sync Now"]
        UC6["UC-06: Sync Live Balance/Equity (DEAL_TYPE_BALANCE)"]
        UC7["UC-07: Import MT5 HTML/CSV (Dry-Run Preview & Confirm)"]
        UC8["UC-08: View Sync Logs"]
    end

    subgraph UC_Journal["Module 3: Trade Journal & Risk Review"]
        UC9["UC-09: Search, Filter & Paginate Trades"]
        UC10["UC-10: Edit Pre-Trade Plan, Review, Note & Screenshot"]
        UC11["UC-11: Edit Initial SL / 1R & Recalculate R-Multiple"]
        UC12["UC-12: Assign / Quick-Create Tags on Trade"]
        UC13["UC-13: Export Share PNG Card (Privacy Mode)"]
    end

    subgraph UC_Analytics["Module 4 & 5: Analytics & Calendar PnL"]
        UC14["UC-14: View KPIs, Equity Curve & Underwater Drawdown"]
        UC15["UC-15: View Zella Score & Session/Time/Tag Breakdowns"]
        UC16["UC-16: View Monthly Calendar PnL & Drill-down to Trades"]
    end

    subgraph UC_Ops["System Operations"]
        UC17["UC-17: Monitor API Health (/api/health)"]
        UC18["UC-18: Download EA (.ex5 / .mq5) & Copy Webhook URL"]
    end

    Trader --> UC1
    Trader --> UC3
    Trader --> UC7
    Trader --> UC8
    Trader --> UC9
    Trader --> UC10
    Trader --> UC11
    Trader --> UC12
    Trader --> UC13
    Trader --> UC14
    Trader --> UC15
    Trader --> UC16
    Trader --> UC18

    MT5EA --> UC2
    MT5EA --> UC4
    MT5EA --> UC5
    MT5EA --> UC6

    Admin --> UC17
    Admin --> UC8
```

---

## 3. Activity / Swimlane Diagram (Auto-Sync + Partial Close + Capital Reconciliation)

Mô tả chi tiết luồng hoạt động xuyên suốt 4 lane (`Trader`, `MT5 EA`, `NestJS API`, `PostgreSQL`) khi phát sinh giao dịch trên MT5, bao gồm xử lý Partial Close, lọc `DEAL_TYPE_BALANCE`, chuyển múi giờ và đối soát vốn.

```mermaid
flowchart TD
    subgraph Lane_Trader["Lane 1: Trader"]
        T1(["Mở lệnh / Đặt SL / Chốt lệnh hoặc Nạp-Rút trên MT5"])
        T2(["Xem số dư & nhật ký cập nhật trên Web App"])
    end

    subgraph Lane_EA["Lane 2: MT5 EA (TrackDailyTrade.mq5 v1.20)"]
        E1["OnTradeTransaction nhận DEAL_ADD hoặc POSITION"]
        E2{"Deal là BUY/SELL hay BALANCE/CREDIT/BONUS?"}
        E3["LockInitialRiskIfMissing: gọi OrderCalcProfit() & lưu CSV Cache"]
        E4{"IsPositionStillOpen(posId) == true? (Partial Close)"}
        E5["PostAccountStateOnly: gửi trades=[] kèm live Balance, Equity, initialCapital"]
        E6["BuildClosedPositionJson: gom toàn bộ deals theo positionId (weighted Open/Close, sum PnL/Comm/Swap)"]
        E7["POST /api/webhooks/mt5/batch (Chunk 100 lệnh)"]
    end

    subgraph Lane_API["Lane 3: NestJS API"]
        A1["ZodValidationPipe chuẩn hóa số qua normalizeDecimalString"]
        A2["AccountsService.findOrCreateByMt5AccountNumber()"]
        A3["Mt5WebhookAdapter.parse(): lọc NON_TRADE_SYMBOLS & parseBrokerTimeToUtc (Luxon)"]
        A4["TradeIngestionService.ingestTrades(): khử trùng lặp theo externalId"]
        A5{"Trade (accountId, externalId) đã tồn tại?"}
        A6["Tính R-Multiple & INSERT Trade mới (isManualRisk=false)"]
        A7["UPDATE số liệu sàn; giữ nguyên Note/Tags/Screenshot; nếu isManualRisk=true giữ SL/1R gốc"]
        A8["resolveSyncAccountCapitalUpdate(): đối soát initialBalance, currentBalance, currentEquity"]
        A9["Tạo SyncLog (SUCCESS / PARTIAL / FAILED) & trả HTTP 201"]
    end

    subgraph Lane_DB["Lane 4: PostgreSQL"]
        D1[("Transaction: Upsert Trade & Update TradingAccount")]
        D2[("Insert SyncLog")]
    end

    T1 --> E1
    E1 --> E2
    E2 -- "BALANCE / CREDIT / BONUS" --> E5
    E2 -- "BUY / SELL (DEAL_ENTRY_IN)" --> E3
    E2 -- "BUY / SELL (DEAL_ENTRY_OUT)" --> E4
    E4 -- "Có (còn volume mở)" --> E5
    E4 -- "Không (đóng 100%)" --> E6
    E6 --> E7
    E5 --> E7

    E7 --> A1
    A1 --> A2
    A2 --> A3
    A3 --> A4
    A4 --> A5
    A5 -- "Chưa có" --> A6
    A5 -- "Đã có (Idempotent)" --> A7
    A6 --> A8
    A7 --> A8
    A8 --> D1
    D1 --> A9
    A9 --> D2
    D2 --> T2
```

---

## 4. Sequence Diagrams

### 4A. Luồng `POST /api/webhooks/mt5/batch` (MT5 EA Batch Sync)

```mermaid
sequenceDiagram
    autonumber
    participant EA as MT5 EA (TrackDailyTrade.mq5)
    participant WC as WebhooksController
    participant Pipe as ZodValidationPipe
    participant AccSvc as AccountsService
    participant Adp as Mt5WebhookAdapter
    participant IngSvc as TradeIngestionService
    participant DB as PostgreSQL (Prisma)

    EA->>WC: POST /api/webhooks/mt5/batch (accountNumber, live Balance/Equity, initialCapital, trades[])
    WC->>Pipe: Validate payload bằng Mt5BatchWebhookSchema
    Pipe-->>WC: Payload đã chuẩn hóa (Decimal strings)

    WC->>AccSvc: findOrCreateByMt5AccountNumber(params)
    AccSvc->>DB: findUnique(userId, MT5, accountNumber)
    alt Tài khoản đã tồn tại
        AccSvc->>DB: update(currentBalance, currentEquity, initialBalance, currency)
    else Tài khoản chưa tồn tại
        AccSvc->>DB: create(TradingAccount mới, initialBalance = initialCapital hoặc 0)
    end
    AccSvc-->>WC: account entity

    WC->>Adp: parse(payload.trades, { brokerTimezone })
    Note over Adp: Lọc NON_TRADE_SYMBOLS, volume/price <= 0; quy đổi openTimeServer/closeTimeServer sang UTC (Luxon)
    Adp-->>WC: { trades[], skippedRows, warnings[] }

    WC->>IngSvc: ingestTrades(parsed.trades, options)
    IngSvc->>DB: findMany Trade theo (accountId, externalId IN [...])
    IngSvc->>DB: BEGIN $transaction
    loop Mỗi trade duy nhất theo externalId
        alt Chưa tồn tại trong DB
            IngSvc->>DB: tx.trade.create (kèm calculateRiskAndRMultiple)
        else Đã tồn tại (Idempotent Update)
            Note over IngSvc: Bảo toàn note, preTradePlan, postTradeReview, screenshotUrl, tags; giữ SL/1R nếu isManualRisk=true
            IngSvc->>DB: tx.trade.update
        end
    end
    opt Có dữ liệu vốn (initialCapital / accountBalance / accountEquity / currency)
        IngSvc->>DB: tx.trade.aggregate(_sum: { netPnl })
        Note over IngSvc: Gọi resolveSyncAccountCapitalUpdate(); suy ngược initialBalance nếu tài khoản mới thiếu initialCapital
        IngSvc->>DB: tx.tradingAccount.update
    end
    IngSvc->>DB: COMMIT $transaction

    IngSvc->>DB: syncLog.create(status, insertedCount, updatedCount, skippedCount, errorMessage)
    IngSvc-->>WC: IngestSummary JSON
    WC-->>EA: HTTP 201 Created (IngestSummary)
```

### 4B. Luồng `PATCH /api/trades/:id` (Cập nhật Initial SL / Risk 1R / Tags / Notes)

```mermaid
sequenceDiagram
    autonumber
    participant Trader as Trader (Browser)
    participant Drawer as TradeDetailDrawer (Next.js)
    participant TC as TradesController
    participant Pipe as ZodValidationPipe
    participant TS as TradesService
    participant Calc as decimal.util (calculateRiskAndRMultiple)
    participant DB as PostgreSQL (Prisma)
    participant AnCtrl as AnalyticsController

    Trader->>Drawer: Sửa Initial SL / Risk 1R, chọn Tags, nhập Plan/Review/Note, bấm Lưu
    Note over Drawer: Client tính previewR tức thì; chỉ gửi initialStopLoss/initialRiskAmount nếu có thay đổi
    Drawer->>TC: PATCH /api/trades/:id (UpdateTradeJournalInput)
    TC->>Pipe: Validate bằng UpdateTradeJournalSchema
    Pipe-->>TC: Validated body

    TC->>TS: updateJournal(id, body)
    TS->>DB: trade.findUnique({ where: { id } })
    alt Không tìm thấy lệnh
        TS-->>TC: Throw NotFoundException (HTTP 404)
    end

    opt initialStopLoss hoặc initialRiskAmount có trong payload
        alt Cả 2 đều bị xóa trống (null)
            Note over TS: Reset initialStopLoss=null, initialRiskAmount=null, rMultiple=null, isManualRisk=false
        else Có ít nhất 1 giá trị
            TS->>Calc: calculateRiskAndRMultiple(direction, open, close, grossPnl, netPnl, nextSL, nextRisk)
            Calc-->>TS: { initialStopLoss, initialRiskAmount, rMultiple }
            Note over TS: Đặt isManualRisk = true để khóa chống ghi đè khi re-sync
        end
    end

    TS->>DB: BEGIN $transaction
    opt body.tagIds !== undefined
        TS->>DB: tx.tradeTag.deleteMany({ where: { tradeId: id } })
        TS->>DB: tx.tradeTag.createMany(uniqueTagIds, skipDuplicates: true)
    end
    TS->>DB: tx.trade.update(data + include account, tags)
    TS->>DB: COMMIT $transaction

    TS-->>TC: Serialized TradeDto
    TC-->>Drawer: HTTP 200 OK (TradeDto)
    Drawer->>Drawer: Cập nhật hàng lệnh trong bảng & hiển thị thông báo đã lưu
    Drawer->>AnCtrl: GET /api/analytics/overview (làm mới Summary Strip Avg R-Multiple)
    AnCtrl-->>Drawer: Updated AnalyticsOverview
```

---

## 5. Entity Relationship Diagram (`erDiagram`)

Trích xuất chính xác **100% 7 bảng, toàn bộ trường, kiểu dữ liệu và quan hệ** từ `apps/api/prisma/schema.prisma`:

> **Enums định nghĩa trong Prisma Schema:**
> - `Platform`: `MT5` | `BINANCE` | `BYBIT`
> - `TradeDirection`: `BUY` | `SELL`
> - `TradeSource`: `MT5_WEBHOOK` | `MT5_IMPORT` | `MANUAL`
> - `SyncStatus`: `SUCCESS` | `PARTIAL` | `FAILED`

```mermaid
erDiagram
    User {
        string id PK "cuid()"
        string email UK "unique"
        string name
        string displayTimezone "default Asia/Ho_Chi_Minh"
        datetime createdAt "default now()"
        datetime updatedAt "updatedAt"
    }

    TradingAccount {
        string id PK "cuid()"
        string userId FK "UK(userId,platform,accountNumber)"
        string name
        string broker "nullable"
        Platform platform "default MT5, UK"
        string accountNumber "UK"
        string currency "default USD"
        decimal initialBalance "Decimal(18,2), default 0"
        decimal currentBalance "Decimal(18,2), nullable"
        decimal currentEquity "Decimal(18,2), nullable"
        string brokerTimezone "default Europe/Athens"
        string displayTimezone "default Asia/Ho_Chi_Minh"
        string webhookSecret "nullable"
        datetime createdAt "default now()"
        datetime updatedAt "updatedAt"
    }

    Trade {
        string id PK "cuid()"
        string accountId FK "UK(accountId,externalId)"
        string externalId "UK(accountId,externalId)"
        string symbol "index(accountId,symbol)"
        TradeDirection direction "BUY or SELL"
        decimal volume "Decimal(18,8)"
        datetime openTime "UTC"
        datetime closeTime "UTC, index(accountId,closeTime)"
        int holdingSeconds
        decimal openPrice "Decimal(18,8)"
        decimal closePrice "Decimal(18,8)"
        decimal stopLoss "Decimal(18,8), nullable"
        decimal takeProfit "Decimal(18,8), nullable"
        decimal initialStopLoss "Decimal(18,8), nullable"
        decimal initialRiskAmount "Decimal(18,2), nullable"
        decimal rMultiple "Decimal(10,4), nullable"
        boolean isManualRisk "default false"
        decimal grossPnl "Decimal(18,2)"
        decimal commission "Decimal(18,2), default 0"
        decimal swap "Decimal(18,2), default 0"
        decimal netPnl "Decimal(18,2)"
        string note "Text, nullable"
        string preTradePlan "Text, nullable"
        string postTradeReview "Text, nullable"
        string screenshotUrl "Text, nullable"
        TradeSource source "MT5_WEBHOOK, MT5_IMPORT, MANUAL"
        json rawPayload "nullable"
        datetime createdAt "default now()"
        datetime updatedAt "updatedAt"
    }

    Tag {
        string id PK "cuid()"
        string userId FK "UK(userId,name)"
        string name "UK(userId,name)"
        string color "default #6366f1"
        datetime createdAt "default now()"
    }

    TradeTag {
        string tradeId PK,FK "composite PK"
        string tagId PK,FK "composite PK, index(tagId)"
    }

    SyncLog {
        string id PK "cuid()"
        string accountId FK "index(accountId,createdAt)"
        TradeSource source
        SyncStatus status
        string fileName "nullable"
        int insertedCount "default 0"
        int updatedCount "default 0"
        int skippedCount "default 0"
        string errorMessage "Text, nullable"
        datetime createdAt "default now()"
    }

    Candle {
        string id PK "cuid()"
        string accountId FK "UK(accountId,symbol,timeframe,timestamp)"
        string symbol "UK"
        string timeframe "UK"
        datetime timestamp "UK"
        decimal open "Decimal(18,8)"
        decimal high "Decimal(18,8)"
        decimal low "Decimal(18,8)"
        decimal close "Decimal(18,8)"
        decimal volume "Decimal(18,8), nullable"
    }

    User ||--o{ TradingAccount : "owns (Cascade)"
    User ||--o{ Tag : "defines (Cascade)"
    TradingAccount ||--o{ Trade : "contains (Cascade)"
    TradingAccount ||--o{ SyncLog : "records (Cascade)"
    TradingAccount ||--o{ Candle : "stores (Cascade)"
    Trade ||--o{ TradeTag : "tagged_with (Cascade)"
    Tag ||--o{ TradeTag : "applied_to (Cascade)"
```
