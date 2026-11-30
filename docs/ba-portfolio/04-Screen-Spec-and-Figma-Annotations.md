# 04. Screen Specifications, Data Dictionary & Figma BA Annotations — TrackDailyTrade

> **Mục đích tài liệu:** Cung cấp đặc tả chi tiết từng màn hình (Screen Spec), luồng người dùng (User Flow), từ điển dữ liệu (Data Dictionary), ma trận kiểm tra hợp lệ (Field Validation Matrix) và đủ **4 trạng thái UI (`Default`, `Loading`, `Empty`, `Error`)** để Business Analyst copy trực tiếp làm **BA Annotations** trên file thiết kế Figma.

---

## 1. User Flow tổng thể (5 Màn hình + Drawers/Modals)

```mermaid
flowchart LR
    Shell["Global Shell: Sidebar + GlobalTopbar (Account, Date, Timezone, Theme, VI/EN, Refresh)"]

    S1["/ — Analytics Dashboard"]
    S2["/calendar — Calendar PnL"]
    S3["/trades — Trade Journal"]
    S4["/import — Sync EA & Import"]
    S5["/accounts — Accounts & Tags"]

    D1["TradeDetailDrawer (Sheet)"]
    M1["ShareTradeDialog (PNG Canvas)"]
    M2["Create Account Modal"]
    M3["Edit Account Modal"]

    Shell --> S1
    Shell --> S2
    Shell --> S3
    Shell --> S4
    Shell --> S5

    S2 -- "Click ngày có lệnh (Set customDateRange)" --> S3
    S3 -- "Click 1 dòng lệnh" --> D1
    D1 -- "Click Share PNG" --> M1
    S3 -- "Empty State CTA: Import MT5" --> S4
    S3 -- "Empty State CTA: Manage Accounts" --> S5
    S5 -- "Click Add Account" --> M2
    S5 -- "Click Edit icon trên Account Card" --> M3
    Shell -- "Collapsed Sidebar Wallet Icon" --> S5
```

---

## 2. Data Dictionary & Field Validation Matrix

Đối chiếu 100% từ `packages/shared/src/trade.schema.ts`, `packages/shared/src/capital.util.ts`, `apps/api/src/ingestion/imports.controller.ts` và các form trên Frontend:

### 2.1. Form Create / Edit Trading Account (`/accounts`)
| Field UI | API Key | Kiểu dữ liệu | Bắt buộc | Quy tắc Validation (Frontend + Zod Backend) | Mặc định / Ghi chú |
| :--- | :--- | :--- | :-: | :--- | :--- |
| Tên tài khoản | `name` | `string` | Có | `trim()`, độ dài `1..100` ký tự. | VD: `"FTMO 100k Live"` |
| Số tài khoản MT5 | `accountNumber` | `string` | Có (Create) | `trim()`, độ dài `1..64` ký tự. Unique theo `(userId, platform, accountNumber)` (lỗi `409 Conflict` nếu trùng). | **Disabled** trong Edit Modal. |
| Sàn môi giới | `broker` | `string \| null` | Không | `trim()`, tối đa `100` ký tự; chuỗi rỗng gửi `null`. | VD: `"Exness / FTMO"` |
| Nền tảng | `platform` | `Platform` | Không | Enum: `MT5` \| `BINANCE` \| `BYBIT`. | UI cố định gửi `'MT5'`. |
| Vốn gốc ban đầu | `initialBalance` | `Decimal(18,2)` | Không | Chuẩn hóa qua `normalizeDecimalString()` (chấp nhận `100000`, `100,000.00`, `100 000`). Nếu sai định dạng báo lỗi inline. | Mặc định `'0'`. |
| Tiền tệ | `currency` | `string` | Không | `trim()`, độ dài `1..10` ký tự, tự động `toUpperCase()`. | Mặc định `'USD'`. |
| Múi giờ server sàn | `brokerTimezone` | `string` | Không | Dropdown preset: `Europe/Athens`, `Europe/Helsinki`, `UTC+2`, `UTC+3`, `UTC`, `Asia/Ho_Chi_Minh`. | Mặc định `'Europe/Athens'`. |
| Múi giờ hiển thị | `displayTimezone` | `string` | Không | Dropdown preset: `Asia/Ho_Chi_Minh`, `UTC`, `America/New_York`, `Europe/London`, `Asia/Tokyo`. | Mặc định `'Asia/Ho_Chi_Minh'`. |

### 2.2. Form Create Strategy Tag (`/accounts` & Quick-Create trong `TradeDetailDrawer`)
| Field UI | API Key | Kiểu dữ liệu | Bắt buộc | Quy tắc Validation | Mặc định / Ghi chú |
| :--- | :--- | :--- | :-: | :--- | :--- |
| Tên nhãn | `name` | `string` | Có | `trim()`, độ dài `1..50` ký tự. Unique theo `(userId, name)` (lỗi `409 Conflict` nếu trùng). | Nhấn `Enter` để tạo nhanh trong Drawer. |
| Màu nhãn | `color` | `string` | Không | Regex `^#[0-9a-fA-F]{6}$` (6-digit Hex). 7 swatches gợi ý trên UI. | Mặc định `'#6366f1'` (API) / `'#10B981'` (UI swatch đầu tiên). |

### 2.3. Form Import MT5 Statement (`/import`)
| Field UI | API Key (FormData) | Kiểu dữ liệu | Bắt buộc | Quy tắc Validation | Ghi chú |
| :--- | :--- | :--- | :-: | :--- | :--- |
| File sao kê | `file` | `File` | Có | Phần mở rộng `.html`, `.htm`, `.csv`; dung lượng tối đa **25MB** (Multer limit); không được rỗng (0 byte → `400 Bad Request`). | Hỗ trợ drag-and-drop; tự giải mã UTF-16LE/BE & UTF-8 BOM. |
| Tài khoản đích | `accountId` | `string` | Có | Phải thuộc 1 `TradingAccount` hợp lệ (`404 Not Found` nếu không tồn tại). | Tự động chọn tài khoản đầu tiên khi mở trang. |
| Múi giờ sàn | `brokerTimezone` | `string` | Không | Ghi đè `account.brokerTimezone` chỉ cho lần parse này. | Tự động điền theo tài khoản đang chọn. |
| Chế độ xem trước | `dryRun` | `boolean` | Không | `'true'` / `'1'` = chỉ parse & trả preview (không ghi DB); `'false'` = ghi DB + tạo `SyncLog`. | Bước 1 bấm Preview (`true`), Bước 2 bấm Confirm (`false`). |

### 2.4. Form Edit Trade Journal & Risk (`TradeDetailDrawer` → `PATCH /api/trades/:id`)
| Field UI | API Key | Kiểu dữ liệu | Bắt buộc | Quy tắc Validation | Ghi chú |
| :--- | :--- | :--- | :-: | :--- | :--- |
| Initial Stop Loss | `initialStopLoss` | `Decimal(18,8) \| null` | Không | `NullableDecimalStringSchema` (chuẩn hóa qua `normalizeDecimalString`). | Chỉ gửi lên API khi giá trị thực sự thay đổi so với `trade.initialStopLoss`. |
| Risk 1R (Tiền tệ) | `initialRiskAmount` | `Decimal(18,2) \| null` | Không | `NullableDecimalStringSchema`. Nếu sửa `initialStopLoss` hoặc `initialRiskAmount`, Backend bật `isManualRisk = true` và tính lại `rMultiple`. | Xóa trống cả 2 ô sẽ reset `isManualRisk = false` và `rMultiple = null`. |
| Strategy Tags | `tagIds` | `string[]` | Không | Mảng các Tag ID không rỗng; Backend khử trùng lặp và thay thế toàn bộ `TradeTag` của lệnh trong transaction. | Toggle chọn/bỏ chọn đa tag. |
| Kế hoạch trước lệnh | `preTradePlan` | `string \| null` | Không | Tối đa `10,000` ký tự; chuỗi rỗng gửi `null`. | Textarea 4 dòng. |
| Đánh giá sau lệnh | `postTradeReview` | `string \| null` | Không | Tối đa `10,000` ký tự; chuỗi rỗng gửi `null`. | Textarea 4 dòng. |
| Ghi chú bổ sung | `note` | `string \| null` | Không | Tối đa `10,000` ký tự; chuỗi rỗng gửi `null`. | Textarea 2 dòng. |
| Ảnh chụp / Link Chart | `screenshotUrl` | `string \| null` | Không | Tối đa `2,500,000` ký tự (đủ chứa Data URL ảnh nén WebP max-width `1400px`, quality `0.84`). | Hỗ trợ Upload file ảnh, `Ctrl+V` paste từ clipboard, hoặc dán link TradingView `/x/<id>`. |

---

## 3. Đặc tả chi tiết từng màn hình (Figma BA Annotations)

### 3.0. Global Layout (`AppShell` + `GlobalTopbar`)
- **Mục đích:** Duy trì bộ lọc ngữ cảnh toàn cục (tài khoản, thời gian, múi giờ) và điều hướng nhất quán trên cả 5 màn hình.
- **API Endpoints:** `GET /api/accounts`, `GET /api/tags`, `GET /api/trades/symbols?accountId=...` (gọi song song khi khởi tạo hoặc bấm Refresh).
- **Thành phần & Logic hiển thị:**
  - **Sidebar (Desktop `240px` mở rộng / `68px` thu gọn; Mobile top nav):** 3 nhóm menu (`Overview`: `/`, `/calendar`; `Journal`: `/trades`; `Data`: `/import`, `/accounts`), nút thu gọn luôn hiển thị ở cả 2 trạng thái, và thẻ chân trang hiển thị **Equity & Net PnL** của tài khoản đang chọn (hoặc tổng Portfolio tính bằng `aggregatePortfolioCapital` dùng `Decimal` khi chọn All Accounts).
  - **GlobalTopbar (Sticky `56px`):**
    1. *Global Account Switcher:* Lưu `accountId` vào `localStorage` (`tdt_selected_account_id`). Nếu tài khoản đã lưu bị xóa, tự động fallback về `All Accounts`.
    2. *Date Presets (`SegmentedControl`):* `7D`, `30D`, `90D`, `YTD`, `ALL` + *Custom DateRangePicker* (`from`, `to`).
    3. *Display Timezone Selector:* Mặc định `Asia/Ho_Chi_Minh` (`UTC+7`).
    4. *Theme Toggle (`Dark ↔ Light`)*, *Locale Toggle (`VI ↔ EN`)*, *Global Refresh Button* (tăng `refreshTick` làm mới dữ liệu toàn trang).

---

### 3.1. Screen 1: Analytics Dashboard (`/`)
- **Mục đích:** Cung cấp bức tranh toàn cảnh về hiệu suất giao dịch, đường cong tăng trưởng vốn, mức sụt giảm, điểm kỷ luật Zella Score và phân tách hiệu suất đa chiều.
- **API Endpoints:**
  - `GET /api/analytics/overview`
  - `GET /api/analytics/equity-curve`
  - `GET /api/analytics/breakdowns`
  *(Gọi song song qua `Promise.all` mỗi khi `filters` hoặc `refreshTick` thay đổi).*
- **Danh sách thành phần & Logic hiển thị:**
  1. **Header & Subfilters:** Tiêu đề, phụ đề kèm `shortTz`, 2 dropdown lọc nhanh `Symbol` và `Strategy Tag` (đồng bộ ngược vào `GlobalFilters`).
  2. **Primary KPI Row (4 thẻ):**
     - *Net PnL:* Màu xanh (`text-profit`) nếu `> 0`, đỏ (`text-loss`) nếu `< 0`; phụ đề `{totalTrades} · {winCount}W / {lossCount}L` (hiện thêm `/ {breakevenCount}BE` nếu `> 0`).
     - *Win Rate:* Tỷ lệ `%` (2 chữ số thập phân) kèm thanh progress bar màu xanh.
     - *Profit Factor:* Hiển thị 2 chữ số thập phân; nếu `profitFactor === null` thì hiện `∞` khi `grossProfit > 0`, ngược lại `0.00`; phụ đề `Avg W` & `Avg L`.
     - *Max Drawdown:* Số tiền âm màu đỏ + Badge `-{maxDrawdownPct}%`; phụ đề `Starting Capital`.
  3. **Secondary KPI Row (4 thẻ):** `Expectancy / Trade`, `Avg R-Multiple` (hiện `+X.XXR` hoặc nhãn không có dữ liệu R), `Avg Holding Time` (format `d / h / m / s`), `Ending Equity`.
  4. **Main Chart (2/3 width) + Zella Score Card (1/3 width):**
     - `SegmentedControl` chuyển đổi giữa `Equity Curve` (`EquityCurveChart` dùng `lightweight-charts`) và `Cumulative PnL & Drawdown` (`PnlUnderwaterChart` dùng `recharts`).
     - `ZellaScoreCard`: Biểu đồ Radar 5 trục (`Win Rate`, `Profit Factor`, `Avg W/L`, `Kỷ luật SL`, `Ổn định`), điểm tổng `0–100` và xếp hạng (`Xuất sắc` / `Tốt` / `Trung bình` / `Cần kỷ luật` / `Chưa đủ lệnh`).
  5. **Trading Sessions Performance (3 thẻ):** `Tokyo`, `London`, `New York` kèm khung giờ VN & UTC, Net PnL, số lệnh W/L, Win Rate, PF, Avg R. Tự động gắn badge `Best Session` (viền xanh) cho phiên lãi cao nhất `> 0` và `High Risk Session` (viền đỏ) cho phiên lỗ sâu nhất `< 0`.
  6. **Detailed Breakdowns Card:** `SegmentedControl` 4 tab (`Hour`, `Day of Week`, `Holding Duration`, `Strategy Tag`) vẽ `BreakdownBarChart`; riêng tab `Tag` ẩn các bucket 0 lệnh và hiển thị thêm bảng chi tiết 6 cột (`Strategy Tag`, `Trades`, `Win Rate`, `Profit Factor`, `Avg R`, `Net PnL`).
- **4 Trạng thái UI (Figma Annotations):**
  - **Default:** Hiển thị đầy đủ 8 KPIs, biểu đồ tương tác hover tooltip, 3 thẻ phiên và Breakdown chart.
  - **Loading:** Hiển thị `Skeleton` đồng bộ cho từng KPI card, khung biểu đồ, Zella Score và 3 thẻ Trading Sessions.
  - **Empty (0 lệnh trong kỳ lọc):** Các KPI hiển thị `0.00` / `0%`, Zella Score hiển thị `0` — `"Chưa đủ lệnh"`, các biểu đồ hiển thị trạng thái trống (không có điểm dữ liệu), không highlight Best/Worst Session.
  - **Error:** Hiển thị banner cảnh báo đỏ (`border-[var(--loss-border)] bg-[var(--loss-bg)]`) ngay dưới Header kèm thông điệp lỗi từ API và gợi ý kiểm tra kết nối backend.

---

### 3.2. Screen 2: Calendar PnL (`/calendar`)
- **Mục đích:** Theo dõi phân bổ lợi nhuận theo từng ngày dương lịch và từng tuần trong tháng để kiểm soát tâm lý và tính nhất quán.
- **API Endpoint:** `GET /api/analytics/calendar?month=YYYY-MM&accountId=...&symbol=...&direction=...&tagIds=...&timezone=...`
- **Danh sách thành phần & Logic hiển thị:**
  1. **Header & Month Navigation:** Nút tháng trước (`<`), nút `Tháng này`, nút tháng sau (`>`).
  2. **Monthly Summary Header:** Tên tháng/năm theo ngôn ngữ `VI/EN` + 3 badges: tổng số lệnh, số ngày xanh · số ngày đỏ, tổng Net PnL tháng.
  3. **8-Column Calendar Grid (Min-width `700px`, scroll ngang trên mobile):** 7 cột thứ (`T2–CN`) + cột thứ 8 `Weekly Total`.
     - Ô ngày trống đầu/cuối tháng: viền nét đứt mờ (`border-dashed opacity-45`).
     - Ô ngày có lệnh: là `<button>` có heatmap 3 cấp độ theo tỷ lệ `|pnl| / maxAbsPnl` (`>= 0.66` đậm nhất, `>= 0.33` trung bình, `< 0.33` nhạt), hiển thị ngày, `{tradeCount}T`, `Net PnL` và `{winCount}W / {lossCount}L`. Click vào ô → set `customDateRange({ from: dateKey, to: dateKey })` và chuyển sang `/trades`.
     - Cột `Weekly Total`: cộng dồn Net PnL và số lệnh của 7 ngày trong tuần tương ứng.
- **4 Trạng thái UI (Figma Annotations):**
  - **Default:** Lưới lịch tháng đầy đủ màu heatmap, hover sáng viền, click ngày điều hướng sang `/trades`.
  - **Loading:** Các ô ngày chưa có dữ liệu hiển thị `Skeleton` (`h-4 w-12`) ở góc dưới phải.
  - **Empty (Tháng không có lệnh):** Tất cả ô ngày trong tháng hiển thị ký tự `—` (không click được), cột tuần hiển thị `—` và nhãn không có lệnh, tổng tháng `0 trades` / `$0.00`.
  - **Error:** Hiện tại log lỗi ra console (`Failed to fetch calendar`) và giữ lưới ở trạng thái rỗng an toàn *(Ghi chú BA cho Figma/Sprint sau: khuyến nghị bổ sung banner Error nhất quán như Dashboard `/`)*.

---

### 3.3. Screen 3: Trade Journal (`/trades`) + `TradeDetailDrawer` + `ShareTradeDialog`
- **Mục đích:** Tra cứu chi tiết từng vị thế đã đóng, thực hiện review tâm lý/chiến lược, hiệu chỉnh rủi ro ban đầu (1R) và xuất ảnh chia sẻ.
- **API Endpoints:**
  - `GET /api/trades` (page, limit=25, search, direction, symbol, tagIds, from, to, accountId)
  - `GET /api/analytics/overview` (cho Summary Strip)
  - `PATCH /api/trades/:id` (lưu Journal/Tags/Risk trong Drawer)
  - `DELETE /api/trades/:id` (xóa lệnh trong Drawer)
  - `POST /api/tags` (tạo nhanh tag trong Drawer)
- **Danh sách thành phần & Logic hiển thị:**
  1. **Single-row Fintech Toolbar:** Ô tìm kiếm (hỗ trợ phím tắt `/` để focus, nút `X` xóa nhanh), Select `Symbol`, Select `Tag`, `SegmentedControl` chiều lệnh (`ALL` / `BUY` / `SELL`), nút `Reset` (chỉ hiện khi có bộ lọc cục bộ).
  2. **Summary Strip (4 cột):** Tổng lệnh (`winCount W / lossCount L`), `Net PnL`, `Win Rate`, `Avg R-Multiple`.
  3. **Trades Table (9 cột):** `Close Time (shortTz)`, `Symbol`, `Side` (Badge BUY xanh / SELL đỏ), `Volume`, `Entry → Exit`, `Hold`, `Net PnL`, `R-Multiple`, `Tags & Note` (pills tag + icon Camera nếu có `screenshotUrl` + icon FileText nếu có `note`/`preTradePlan`/`postTradeReview`). Click bất kỳ dòng nào mở `TradeDetailDrawer`.
  4. **Pagination Footer:** `Showing X / Y trades · Page P / TotalPages` + nút `Prev` / `Next`.
  5. **`TradeDetailDrawer` (Slide-over Sheet `max-w-[580px]`):**
     - Header: Symbol, Badge Side, `#externalId`, Account Name + Source (`MT5 Webhook` / `MT5 Import`), nút `Share PNG`, nút đóng.
     - Hero Cards: `Net PnL` (kèm Gross) & `R-Multiple` (tính live `previewR` khi gõ SL/1R) kèm Holding Time.
     - 2×2 Telemetry Grid: Open Time & Entry, Close Time & Exit, Volume & Final SL/TP, Commission & Swap.
     - Chart Snapshot Box: Upload ảnh / `Ctrl+V` paste toàn Drawer (tự nén WebP) hoặc dán URL (tự nhận diện link TradingView `/x/<id>`).
     - Risk Editor: Ô nhập `Initial Stop Loss` và `Risk 1R`, hiển thị badge khóa `Manual Locked` nếu `isManualRisk === true`.
     - Strategy Tags Picker + Quick Create Tag (tên + 7 màu).
     - Structured Notes: `Pre-Trade Plan`, `Post-Trade Review`, `Extra Note`.
     - Sticky Footer: Nút `Delete Trade` (có `window.confirm`), nút `Close`, nút `Save`.
  6. **`ShareTradeDialog`:** Render HTML5 Canvas `1200×675px` thích ứng Dark/Light theme, nút toggle `Privacy Mode` (ẩn số tiền & thay lot thành `••• lot`), nút `Copy Image` và `Download PNG`.
- **4 Trạng thái UI (Figma Annotations):**
  - **Default:** Bảng 25 lệnh/trang, click dòng mở Drawer mượt mà; lưu thành công hiện banner xanh trong Drawer và cập nhật ngay hàng lệnh + Summary Strip.
  - **Loading:** Summary Strip hiện 4 `Skeleton`; bảng hiện 6 hàng `Skeleton` full-width.
  - **Empty:** Chia 2 biến thể rõ ràng:
    - *Empty do bộ lọc:* Icon BookOpen + thông báo không có lệnh khớp bộ lọc + nút CTA `Clear Current Filters`.
    - *Empty chưa có dữ liệu:* Icon BookOpen + hướng dẫn + 2 nút CTA điều hướng trực tiếp sang `/import` (`Import MT5`) và `/accounts` (`Manage Accounts`).
  - **Error:** Trong `TradeDetailDrawer`, mọi lỗi validation/API khi Lưu, Xóa hoặc Tạo Tag hiển thị khung cảnh báo đỏ (`border-[var(--loss-border)] bg-[var(--loss-bg)]`) ngay phía trên Sticky Footer.

---

### 3.4. Screen 4: Sync EA & Import MT5 Statement (`/import`)
- **Mục đích:** Hướng dẫn cài đặt MT5 EA Auto-Sync 1-click, nhập báo cáo sao kê MT5 HTML/CSV có bước xem trước an toàn và theo dõi lịch sử đồng bộ (`SyncLog`).
- **API Endpoints:**
  - `POST /api/imports/mt5` (`dryRun=true` cho Preview, `dryRun=false` cho Confirm Import)
  - `GET /api/imports/logs?limit=30`
- **Danh sách thành phần & Logic hiển thị:**
  1. **Card 1 — Auto-Sync Realtime EA v1.20:** Nút tải trực tiếp `/downloads/TrackDailyTrade.ex5` và mã nguồn `/downloads/TrackDailyTrade.mq5`; 3 thẻ hướng dẫn cài đặt; thanh hiển thị Webhook URL (`http://127.0.0.1:3005/api/webhooks/mt5/batch`) kèm nút `Copy`.
  2. **Card 2 — Import MT5 HTML/CSV Statement:**
     - Dropdown chọn `Target Account` và `Broker Timezone` (tự điền theo tài khoản đã chọn).
     - Drag-and-drop Dropzone chấp nhận `.html, .htm, .csv` (hiển thị tên file, dung lượng KB và nút `X` gỡ file khi đã chọn).
     - Nút `Preview` (disabled khi chưa chọn file/account hoặc đang `busy`); sau khi có kết quả Preview hiện nút `Confirm Import (+X new · ~Y updated)`.
     - Bảng **Dry-Run Preview** (cuộn tối đa `max-h-72`, hiển thị tối đa 50 dòng đầu): cột Status (`NEW` xanh / `UPDATE` xám), Position ID, Symbol, Side, Volume, Close Time (`shortTz`), Net PnL.
  3. **Card 3 — Sync Logs Table:** Nút `Refresh`, bảng 6 cột: `Time (shortTz)`, `Account`, `Source` (`MT5 Webhook` / `MT5 Import`), `Status` (Badge `SUCCESS` xanh / `PARTIAL` tím / `FAILED` đỏ), `File`, `Counts (+inserted / ~updated / skipped)`.
- **4 Trạng thái UI (Figma Annotations):**
  - **Default:** Đầy đủ 3 card; sau khi Confirm Import thành công hiển thị banner xanh tổng kết số lệnh thêm mới/cập nhật/bỏ qua, reset dropzone và tự động reload `Sync Logs` + `FilterReferences`.
  - **Loading (`busy = true`):** Nút `Preview` chuyển nhãn `Analyzing...` và vô hiệu hóa cả nút `Preview` lẫn `Confirm Import`.
  - **Empty:** Khi chưa có lịch sử đồng bộ, bảng `Sync Logs` hiển thị dòng thông báo trống căn giữa (`colSpan={6}`).
  - **Error:** Khi file sai định dạng (không có bảng `Positions`, CSV lỗi, file rỗng hoặc quá 25MB), hiển thị khung lỗi đỏ ngay dưới hàng nút bấm và xóa state `preview`.

---

### 3.5. Screen 5: Accounts & Strategy Tags (`/accounts`)
- **Mục đích:** Quản lý danh sách tài khoản giao dịch, cấu hình múi giờ/vốn gốc và quản lý danh mục Strategy Tags toàn hệ thống.
- **API Endpoints:**
  - `GET /api/accounts`, `POST /api/accounts`, `PATCH /api/accounts/:id`, `DELETE /api/accounts/:id`
  - `GET /api/tags`, `POST /api/tags`, `DELETE /api/tags/:id`
- **Danh sách thành phần & Logic hiển thị:**
  1. **Header + Nút `Add Account`:** Mở `Create Account Modal`.
  2. **MT5 EA Webhook Card:** Hiển thị Batch Webhook URL + nút `Copy` + hướng dẫn bật `Allow WebRequest` trong MT5.
  3. **Accounts Grid (`md:grid-cols-2 xl:grid-cols-3`):** Mỗi thẻ hiển thị: Tên tài khoản, Badge `Platform`, `#accountNumber · broker`, 2 nút icon `Edit` (mở `Edit Account Modal`) & `Delete` (có `window.confirm`), `Current Equity`, `Net PnL`, `Current Balance`, `Initial Capital`, `brokerTimezone` và `{tradeCount} trades`.
  4. **Strategy Tags Card:** Form tạo tag inline (Input tên + 7 màu swatches + nút `Add Tag`) và danh sách Tag pills hiển thị chấm màu, tên, `(tradeCount)` và nút xóa `Trash2` (có `window.confirm`).
- **4 Trạng thái UI (Figma Annotations):**
  - **Default:** Hiển thị lưới tài khoản và danh sách tag pills đầy đủ; mọi thao tác CRUD gọi `refreshReferences()` đồng bộ ngay lập tức với `GlobalTopbar` và `Sidebar`.
  - **Loading (Submit state):** Nút submit trong Modal/Form bị `disabled` và đổi nhãn thành `Creating...` / `Saving...`.
  - **Empty:** Tiêu đề hiển thị `(0)` khi chưa có tài khoản hoặc chưa có tag nào *(Ghi chú BA cho Figma: có thể bổ sung Empty Card kèm CTA "Add First Account" để hướng dẫn người dùng mới rõ hơn)*.
  - **Error:** Banner cảnh báo đỏ ngay dưới Header hiển thị lỗi validate client (ví dụ `Initial Capital must be a valid number`) hoặc lỗi từ API (ví dụ `409 Conflict` trùng số tài khoản hoặc trùng tên Tag).
