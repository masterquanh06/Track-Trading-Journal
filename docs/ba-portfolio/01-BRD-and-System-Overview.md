# 01. Business Requirements Document (BRD) & System Overview — TrackDailyTrade

> **Phiên bản tài liệu:** 1.0 (Reverse-Engineered từ Codebase MVP hiện tại)  
> **Phạm vi hệ thống:** Trading Journal & Portfolio Analytics Platform cho MetaTrader 5 (MT5)  
> **Đối tượng đọc:** Business Analyst, Product Owner, Hội đồng Đồ án Tốt nghiệp, Kỹ sư phần mềm & QA

---

## 1. Tóm tắt điều hành (Executive Summary)

**TrackDailyTrade** là nền tảng **Trading Journal (Nhật ký giao dịch)** và **Performance Analytics (Phân tích hiệu suất giao dịch)** được thiết kế chuyên biệt cho nhà giao dịch cá nhân (Retail/Prop-firm Trader) sử dụng nền tảng **MetaTrader 5 (MT5)**.

Hệ thống giải quyết bài toán đồng bộ dữ liệu lệnh giao dịch đã đóng từ MT5 về kho dữ liệu tập trung (PostgreSQL) thông qua hai cơ chế song song:
1. **Real-time & Backfill Auto-Sync** bằng Expert Advisor MQL5 thuần (`TrackDailyTrade.mq5` v1.20) đẩy HTTP Webhook về Backend.
2. **Batch Statement Import** cho phép tải lên báo cáo lịch sử giao dịch MT5 định dạng HTML (hỗ trợ cả UTF-16LE/BE từ MT5 Windows) và CSV/TSV có bước **Dry-Run Preview**.

Từ dữ liệu lệnh đã chuẩn hóa bằng toán học thập phân chính xác (**Decimal Precision**), hệ thống tự động tính toán bộ chỉ số quản trị rủi ro và hiệu suất chuyên sâu (Net PnL, Win Rate, Profit Factor, Expectancy, Max Drawdown, R-Multiple, Equity Curve, Zella Score 5 trục, Trading Session Breakdown và Calendar PnL).

---

## 2. Mục tiêu kinh doanh (Business Objectives)

| Mã mục tiêu | Mục tiêu kinh doanh (Business Objective) | Chỉ số đo lường thành công (Success Criteria / KPI) |
| :--- | :--- | :--- |
| **BO-01** | **Tự động hóa 100% quy trình ghi chép nhật ký giao dịch** | Giảm thời gian nhập liệu thủ công từ 15–30 phút/ngày xuống còn `< 5 giây` ngay khi lệnh đóng trên MT5 thông qua EA Webhook, hoặc 1 thao tác kéo-thả file báo cáo. |
| **BO-02** | **Đảm bảo độ chính xác tuyệt đối cho dữ liệu tài chính** | 0% sai số làm tròn floating-point (`Decimal(18,2)` / `Decimal(18,8)` / `Decimal(10,4)`); Net PnL không bao giờ bị sai lệch do giao dịch nạp/rút tiền (`DEAL_TYPE_BALANCE`) hay cắt lệnh từng phần (Partial Close). |
| **BO-03** | **Chuẩn hóa đo lường kỷ luật quản trị rủi ro (R-Multiple)** | Tự động khóa cứng mức Stop Loss ban đầu (`initialStopLoss`) và rủi ro 1R (`initialRiskAmount`) ngay khi mở lệnh trên MT5 để tính chính xác `R-Multiple`, không bị mất dữ liệu khi Trader dời SL về hòa vốn (Breakeven) hoặc Trailing Stop. |
| **BO-04** | **Chuẩn hóa trải nghiệm đa múi giờ cho Trader Việt Nam** | Quy đổi chính xác 100% thời gian server sàn (thường là `Europe/Athens` có DST GMT+2/+3) về UTC lưu trữ và hiển thị chuẩn theo múi giờ Việt Nam (`Asia/Ho_Chi_Minh`, UTC+7) hoặc múi giờ tùy chọn. |
| **BO-05** | **Hỗ trợ ra quyết định dựa trên dữ liệu (Data-Driven Review)** | Cung cấp góc nhìn đa chiều theo phiên giao dịch (Tokyo / London / New York), khung giờ, ngày trong tuần, thời lượng giữ lệnh và Strategy Tags để Trader nhận diện điểm mạnh/điểm yếu tâm lý. |

---

## 3. Phân tích nỗi đau người dùng (Problem Statement) & Giải pháp (Proposed Solution)

| # | Nỗi đau thực tế của Trader (Problem Statement) | Giải pháp của TrackDailyTrade (Proposed Solution) |
| :-: | :--- | :--- |
| **1** | **Ghi chép Excel/Notion thủ công tốn thời gian & dễ bỏ sót:** Trader thường quên ghi lại lệnh thua (survivorship bias), nhập sai phí Commission/Swap hoặc lười cập nhật sau phiên giao dịch mệt mỏi. | Cung cấp **MT5 EA `TrackDailyTrade.mq5` v1.20** tự động lắng nghe sự kiện `OnTradeTransaction` để bắn Webhook ngay khi vị thế đóng hoàn toàn, kèm cơ chế tự động Backfill 7 ngày gần nhất khi khởi động MT5 và nút `Sync Now` trên chart. |
| **2** | **Lệch Net PnL & trùng lặp lệnh khi Partial Close:** Khi Trader chốt lời từng phần (ví dụ vào 1.0 lot, chốt 0.5 lot rồi chốt tiếp 0.5 lot), nhiều công cụ đơn giản ghi nhận thành 2 lệnh tách biệt hoặc tạo lệnh trùng lặp. | EA kiểm tra `IsPositionStillOpen(posId)` và chỉ gửi lệnh khi khối lượng mở bằng 0 (`remainingVolume == 0`), sau đó gom toàn bộ các deals (`DEAL_ENTRY_IN`, `DEAL_ENTRY_OUT`, `DEAL_ENTRY_OUT_BY`, `DEAL_ENTRY_INOUT`) theo `positionId` với giá vào/ra trung bình gia quyền. |
| **3** | **Nạp/rút tiền làm sai lệch lợi nhuận và đường cong vốn:** Trong MT5 History, giao dịch nạp/rút tiền nằm chung bảng Deals với loại `DEAL_TYPE_BALANCE`. Nếu cộng nhầm vào Trade sẽ làm méo mó Net PnL và Win Rate. | Tách biệt hoàn toàn: EA và Import Adapter **lọc bỏ nghiêm ngặt** mọi dòng `DEAL_TYPE_BALANCE`, `CREDIT`, `BONUS`, `CHARGE`, `CORRECTION` khỏi danh sách `trades[]`, đồng thời chỉ dùng tổng `DEAL_TYPE_BALANCE` để đối soát vốn gốc (`initialCapital`) thông qua hàm thuần `reconcileAccountCapital` và `resolveSyncAccountCapitalUpdate`. |
| **4** | **Mất dữ liệu Stop Loss ban đầu khi dời SL về hòa vốn (BE) hoặc Trailing:** Khi lệnh đã đóng, MT5 chỉ lưu SL cuối cùng tại thời điểm đóng lệnh, khiến việc tính toán `R-Multiple` trở nên sai lệch hoặc bằng `null`. | EA tự động bắt `initialStopLoss` và tính rủi ro 1R bằng hàm `OrderCalcProfit()` ngay khi mở vị thế hoặc lần đầu đặt SL, sau đó khóa cứng xuống file cục bộ `MQL5/Files/TrackDailyTrade_risk_<AccountLogin>.csv`. Trên Web App, Trader cũng có thể chỉnh sửa thủ công `initialStopLoss` / `initialRiskAmount` và hệ thống sẽ khóa `isManualRisk = true` để các lần đồng bộ sau không ghi đè. |
| **5** | **Lệch múi giờ cuối tuần & sai số định dạng số đa quốc gia:** Nhiều EA tính offset bằng `TimeCurrent() - TimeGMT()`, gây lệch 1–2 giờ vào cuối tuần khi không có tick mới. Ngoài ra, báo cáo MT5 có thể dùng dấu phẩy/dấu chấm kiểu Mỹ hoặc Châu Âu, khoảng trắng NBSP, hoặc ngoặc kế toán `(790.00)`. | EA gửi nguyên bản giờ server sàn (`openTimeServer`, `closeTimeServer`); Backend dùng thư viện **Luxon** quy đổi theo `brokerTimezone` (hỗ trợ DST) → UTC → `displayTimezone`. Mọi con số đi qua bộ chuẩn hóa `normalizeDecimalString` và thư viện `decimal.js`. |

---

## 4. Ma trận các bên liên quan (Stakeholders Matrix)

| Stakeholder | Vai trò (Role) | Mục tiêu & Kỳ vọng chính | Điểm chạm hệ thống (Touchpoints) |
| :--- | :--- | :--- | :--- |
| **Trader (Retail / Prop-firm)** | Người dùng chính (Primary End User) | Theo dõi vốn & PnL chính xác theo thời gian thực; ghi chú Pre-trade Plan / Post-trade Review; gắn Strategy Tags; phân tích hiệu suất theo phiên và lịch ngày; xuất ảnh thẻ chia sẻ (Share PNG) có chế độ ẩn số tiền (Privacy Mode). | Web App (`http://localhost:3000`: 5 màn hình chính + Trade Detail Drawer + Share PNG Modal), nút `Sync Now` trên biểu đồ MT5. |
| **Broker / MT5 Terminal (EA v1.20)** | Hệ thống nguồn dữ liệu bên ngoài (External Data Source) | Cung cấp lịch sử deals, thông tin vị thế mở/đóng, số dư thực (`ACCOUNT_BALANCE`), vốn chủ sở hữu (`ACCOUNT_EQUITY`), nạp/rút (`DEAL_TYPE_BALANCE`) và báo cáo sao kê HTML/CSV. | Endpoint `POST /api/webhooks/mt5/batch`, `POST /api/webhooks/mt5/trade`, và file export nạp qua `POST /api/imports/mt5`. |
| **System Admin / Developer** | Quản trị & Vận hành kỹ thuật (Operator) | Đảm bảo API (NestJS), Web App (Next.js) và PostgreSQL vận hành ổn định, dễ giám sát sức khỏe hệ thống, kiểm tra lịch sử đồng bộ (`SyncLog`) và cấu hình CORS / biến môi trường. | Endpoint `GET /api/health`, `GET /api/imports/logs`, Prisma Migrations, Docker PostgreSQL. |

---

## 5. Phạm vi dự án (Project Scope)

### 5.1. In-Scope (MVP hiện tại — Đã triển khai đầy đủ trong Codebase)
- **Kiến trúc Single-User Local Workspace:** Tự động khởi tạo người dùng mặc định (`trader@trackdailytrade.local` — `Default Trader`, múi giờ mặc định `Asia/Ho_Chi_Minh`) qua `DefaultUserService`, không yêu cầu đăng nhập trong bản MVP.
- **Quản lý Tài khoản giao dịch & Nhãn chiến lược (`/accounts`):**
  - Tạo, sửa, xóa nhiều tài khoản MT5 (`TradingAccount`) với cấu hình `initialBalance`, `currency`, `brokerTimezone`, `displayTimezone`.
  - Tự động đăng ký tài khoản mới khi MT5 EA gửi Webhook cho một `accountNumber` chưa tồn tại.
  - Quản lý danh mục Strategy Tags (`Tag`) kèm mã màu Hex 6 ký tự và thống kê số lệnh gắn tag.
- **Đồng bộ & Nhập dữ liệu lệnh (`/import` & Webhook API):**
  - MT5 Expert Advisor (`TrackDailyTrade.mq5` v1.20 + file biên dịch `.ex5` tải trực tiếp từ `/downloads/`).
  - Real-time Webhook + Backfill tự động theo chunk 100 lệnh/request.
  - Import báo cáo MT5 định dạng `.html` / `.htm` (hỗ trợ UTF-16LE, UTF-16BE, UTF-8 BOM) và `.csv` / `.tsv` tối đa `25MB`, hỗ trợ chế độ **Dry-Run Preview** trước khi ghi DB.
  - Lưu vết lịch sử đồng bộ (`SyncLog`) với trạng thái `SUCCESS`, `PARTIAL`, `FAILED`.
- **Nhật ký giao dịch chuyên sâu (`/trades` + `TradeDetailDrawer` + `ShareTradeDialog`):**
  - Lọc theo tài khoản, khoảng ngày, symbol, tag, chiều lệnh (`BUY`/`SELL`), tìm kiếm toàn văn (`symbol`, `externalId`, `note`, `preTradePlan`, `postTradeReview`) với phím tắt `/`, phân trang 25 lệnh/trang.
  - Cập nhật `preTradePlan`, `postTradeReview`, `note`, đính kèm ảnh chụp màn hình (nén WebP client-side / Ctrl+V paste / dán link TradingView Snapshot `/x/<id>`), gắn/tạo nhanh Strategy Tags, chỉnh sửa `initialStopLoss` / `initialRiskAmount` tự động tính lại `rMultiple`.
  - Tạo thẻ ảnh chia sẻ kết quả giao dịch (`Share PNG` 1200×675px trên HTML5 Canvas) hỗ trợ **Privacy Mode** (ẩn số tiền tuyệt đối và số lot, chỉ hiển thị R-Multiple / %).
- **Bảng điều khiển phân tích hiệu suất (`/`):**
  - 8 chỉ số KPI chính & phụ, biểu đồ **Equity Curve** (`lightweight-charts`) và **Cumulative PnL & Drawdown Underwater** (`recharts`), thẻ **Zella Score** (Radar 5 trục), phân tích **3 Phiên giao dịch** (Tokyo, London, New York), và **Breakdown Bar Chart** theo 4 chiều (Giờ trong ngày, Thứ trong tuần, Thời lượng giữ lệnh, Strategy Tags).
- **Lịch lợi nhuận theo ngày (`/calendar`):**
  - Lịch tháng kèm cột tổng kết tuần (Weekly Total), heatmap 3 mức độ đậm nhạt cho ngày lãi/lỗ, click trực tiếp vào ngày có lệnh để drill-down sang `/trades` lọc đúng ngày đó.
- **Tiện ích giao diện toàn cục (`AppShell` & `GlobalTopbar`):**
  - Bộ lọc toàn cục (Account Switcher lưu `localStorage`, Date Presets `7D / 30D / 90D / YTD / ALL` + Custom Date Range, Display Timezone), chuyển đổi Dark/Light theme, song ngữ Việt/Anh (`VI / EN`), thu gọn Sidebar.

### 5.2. Out-of-Scope / Future Roadmap (Chưa triển khai ở MVP — Định hướng mở rộng)
> *Ghi chú đối chiếu Codebase:* Một số nền tảng dữ liệu đã được thiết kế sẵn (prepared) ở tầng Prisma Schema để sẵn sàng mở rộng mà không cần phá vỡ cấu trúc DB:
- **Multi-tenant Authentication & Authorization:** Đăng ký/đăng nhập (JWT/OAuth2), phân quyền nhiều người dùng độc lập thay cho `DefaultUserService`.
- **Webhook Signature Verification:** Cột `TradingAccount.webhookSecret` đã tồn tại trong `schema.prisma`, nhưng MVP chạy localhost chưa bật kiểm tra chữ ký HMAC/Header Secret trên `WebhooksController`.
- **Python MT5 Worker / Cloud Auto-Sync:** Đồng bộ trực tiếp qua MT5 Python API hoặc dịch vụ cloud mà không cần mở máy cá nhân chạy Terminal.
- **Hỗ trợ sàn Crypto (Binance / Bybit) & Nhập lệnh thủ công:** Enum `Platform` đã định nghĩa sẵn `BINANCE`, `BYBIT` và `TradeSource` đã có `MANUAL`, nhưng hiện tại mới triển khai adapter cho `MT5_WEBHOOK` và `MT5_IMPORT`.
- **Biểu đồ nến OHLCV tích hợp trên từng lệnh (Trade Replay Chart):** Bảng `Candle` (`accountId`, `symbol`, `timeframe`, `timestamp`, `open`, `high`, `low`, `close`, `volume`) đã được khai báo sẵn trong `schema.prisma`, hiện chưa có API ingestion và UI hiển thị nến trong MVP.

---

## 6. Yêu cầu chức năng (Functional Requirements — FR)

| Mã FR | Phân hệ (Module) | Mô tả yêu cầu chức năng | Thành phần đối chiếu trong Code |
| :--- | :--- | :--- | :--- |
| **FR-01** | Account & Tag Management | Cho phép CRUD tài khoản giao dịch (`TradingAccount`), tự động đăng ký tài khoản MT5 mới từ Webhook, đối soát và hiển thị `initialBalance`, `currentBalance`, `currentEquity`, `netPnl`, `tradeCount`; cho phép CRUD `Tag` với màu sắc tùy chỉnh. | `AccountsController`, `AccountsService`, `TagsController`, `TagsService`, `/accounts` |
| **FR-02** | MT5 EA Auto-Sync | Tiếp nhận payload đơn (`POST /api/webhooks/mt5/trade`) và theo lô (`POST /api/webhooks/mt5/batch`) từ EA v1.20; lọc bỏ giao dịch phi thương mại (`BALANCE`, `CREDIT`, `BONUS`...); upsert idempotent theo `(accountId, externalId)` và cập nhật số dư thực của tài khoản. | `WebhooksController`, `Mt5WebhookAdapter`, `TradeIngestionService`, `ea/TrackDailyTrade.mq5` |
| **FR-03** | MT5 Statement File Import | Cho phép tải lên báo cáo MT5 định dạng HTML (kể cả UTF-16) hoặc CSV/TSV (tối đa 25MB); tự động nhận diện bảng `Positions` và phần `Summary`/`Deals` (chỉ trích xuất vốn nạp/rút & balance); hỗ trợ xem trước (`dryRun=true`) và xác nhận lưu (`dryRun=false`); ghi nhật ký `SyncLog`. | `ImportsController`, `Mt5StatementImportAdapter`, `TradeIngestionService`, `/import` |
| **FR-04** | Trade Journal & Risk Review | Hiển thị danh sách lệnh phân trang, tìm kiếm và lọc đa điều kiện; cho phép xem chi tiết, sửa `preTradePlan`, `postTradeReview`, `note`, `screenshotUrl`, `tagIds`, và chỉnh sửa `initialStopLoss`/`initialRiskAmount` để tính lại `rMultiple`; cho phép xóa lệnh và chia sẻ ảnh PNG. | `TradesController`, `TradesService`, `/trades`, `TradeDetailDrawer`, `ShareTradeDialog` |
| **FR-05** | Performance Analytics | Tính toán và cung cấp các API tổng quan KPIs (`overview`), chuỗi đường cong vốn và sụt giảm (`equity-curve`), điểm kỷ luật 5 trục (`zellaScore`), hiệu suất theo 3 phiên giao dịch và 4 chiều phân tách (`breakdowns`). | `AnalyticsController`, `AnalyticsService`, `/` |
| **FR-06** | Calendar PnL | Tổng hợp Net PnL, số lệnh, số lệnh thắng/thua theo từng ngày dương lịch thuộc múi giờ hiển thị (`displayTimezone`), hiển thị theo lưới tháng kèm tổng tuần và hỗ trợ điều hướng sang `/trades` theo ngày đã chọn. | `AnalyticsController.getCalendar`, `/calendar` |

---

## 7. Yêu cầu phi chức năng (Non-Functional Requirements — NFR)

| Mã NFR | Nhóm chất lượng | Đặc tả yêu cầu & Cơ chế đảm bảo trong hệ thống |
| :--- | :--- | :--- |
| **NFR-01** | **Idempotency (Tính lũy đẳng)** | Mọi thao tác đồng bộ lại (EA Backfill 7 ngày, bấm `Sync Now` nhiều lần, hoặc Import lại cùng 1 file HTML/CSV) đều định danh duy nhất lệnh theo composite unique key `@@unique([accountId, externalId])`. Khi gặp lệnh đã tồn tại, hệ thống thực hiện `UPDATE` các trường số liệu từ sàn trong cùng một Prisma `$transaction`, **tuyệt đối không tạo bản ghi trùng lặp** và **tuyệt đối không ghi đè** dữ liệu do Trader tự nhập (`note`, `preTradePlan`, `postTradeReview`, `screenshotUrl`, `tags`, và cặp `initialStopLoss`/`initialRiskAmount` khi `isManualRisk = true`). |
| **NFR-02** | **Precision / Decimal Math (Độ chính xác tài chính)** | Tuyệt đối không sử dụng kiểu `float`/`double` chuẩn của JavaScript cho phép cộng/trừ/nhân/chia tiền tệ hay tỷ lệ rủi ro ở Backend và Shared Utility. Sử dụng thư viện `decimal.js` (`ROUND_HALF_UP`) kết hợp kiểu cột PostgreSQL chuẩn: `Decimal(18, 2)` cho tiền tệ (`initialBalance`, `currentBalance`, `currentEquity`, `grossPnl`, `commission`, `swap`, `netPnl`, `initialRiskAmount`), `Decimal(18, 8)` cho giá và khối lượng (`volume`, `openPrice`, `closePrice`, `stopLoss`, `takeProfit`, `initialStopLoss`), và `Decimal(10, 4)` cho `rMultiple`. Tổng hợp vốn đa tài khoản trên UI cũng dùng hàm thuần `aggregatePortfolioCapital` bằng `Decimal`. |
| **NFR-03** | **Timezone Integrity (Toàn vẹn múi giờ)** | Toàn bộ cột thời gian trong PostgreSQL (`openTime`, `closeTime`, `createdAt`, `updatedAt`) được lưu ở chuẩn **UTC**. Quy đổi đầu vào từ giờ server sàn dùng `Luxon` (`parseBrokerTimeToUtc`) hỗ trợ cả chuẩn IANA có DST (`Europe/Athens`, `Europe/Helsinki`) lẫn offset cố định (`UTC+2`, `UTC+3`, `GMT+2`). Mọi bộ lọc ngày (`from`, `to`), gom nhóm lịch ngày (`/calendar`) và phân tách giờ trong ngày (`byHour`, `byDayOfWeek`) đều quy đổi động theo `displayTimezone` (mặc định `Asia/Ho_Chi_Minh`, UTC+7). |
| **NFR-04** | **Performance & Scalability** | Database đánh composite index trên `Trade(accountId, closeTime)`, `Trade(accountId, symbol)`, `SyncLog(accountId, createdAt)` và `TradeTag(tagId)`. EA tự động chia lô gửi `BATCH_CHUNK_SIZE = 100` lệnh/request (timeout `5000ms`), giới hạn file cache risk ở 2.000 vị thế gần nhất. API `/trades` hỗ trợ phân trang (mặc định `limit=50`, tối đa `200`; UI dùng `25`). Các truy vấn tham chiếu và analytics trên UI được gọi song song bằng `Promise.all`. |
| **NFR-05** | **Security & Input Validation** | Mọi request body và query params đi qua `ZodValidationPipe` với schema chặt chẽ từ `@trackdailytrade/shared` (chặn `NaN`, `Infinity`, định dạng số lỗi, độ dài chuỗi `note`/`preTradePlan`/`postTradeReview` tối đa `10,000` ký tự, `screenshotUrl` tối đa `2,500,000` ký tự). Express giới hạn JSON body `10MB`, Multer giới hạn file upload `25MB`. CORS cấu hình qua biến môi trường `CORS_ORIGIN` (mặc định `http://localhost:3000`). Quan hệ DB dùng `onDelete: Cascade` đảm bảo không phát sinh dữ liệu mồ côi. |
| **NFR-06** | **Maintainability & Extensibility** | Kiến trúc Monorepo (`pnpm` + `Turborepo`) chia 3 workspace độc lập (`apps/api`, `apps/web`, `packages/shared`) giúp chia sẻ 100% Zod schemas, TypeScript types và hàm thuần đối soát vốn (`capital.util.ts`) giữa Frontend và Backend. Tầng Ingestion áp dụng **Adapter Pattern** (`ITradeIngestionAdapter`) giúp dễ dàng bổ sung adapter cho Binance/Bybit trong tương lai. |
