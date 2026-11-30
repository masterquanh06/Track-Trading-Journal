# 02. Software Requirements Specification (SRS), User Stories & Business Rules — TrackDailyTrade

> **Phiên bản tài liệu:** 1.0 (Đối chiếu trực tiếp với `apps/api`, `apps/web`, `packages/shared`, `ea/TrackDailyTrade.mq5`)  
> **Chuẩn viết Acceptance Criteria:** Gherkin (`Given / When / Then`)

---

## 1. Danh mục Epics & User Stories (5 Module Chính)

### EPIC 1: Account & Strategy Tag Management (`/accounts`)

#### US-1.1: Tạo, chỉnh sửa và xóa Tài khoản giao dịch (Trading Account)
- **As a** Trader,  
- **I want to** tạo mới, cập nhật thông tin (tên, sàn, vốn gốc, tiền tệ, múi giờ sàn/hiển thị) và xóa tài khoản MT5,  
- **So that** tôi có thể tách biệt hiệu suất giữa các quỹ (Prop-firm) và tài khoản cá nhân.

**Acceptance Criteria (Gherkin):**
```gherkin
Scenario: Tạo tài khoản mới với vốn gốc chứa dấu phân cách hàng nghìn
  Given Trader đang ở màn hình "/accounts" và mở modal "Thêm tài khoản"
  When Trader nhập name = "FTMO 100k Live", accountNumber = "51234567", initialBalance = "100,000.00", currency = "usd", brokerTimezone = "Europe/Athens"
  And nhấn nút tạo tài khoản
  Then Frontend chuẩn hóa initialBalance qua normalizeDecimalString thành "100000.00"
  And gọi POST /api/accounts trả về HTTP 201 với currency = "USD", currentBalance = "100000.00", currentEquity = "100000.00"
  And danh sách tài khoản trên "/accounts" và Global Account Switcher tự động cập nhật.

Scenario: Chặn tạo trùng tài khoản cùng platform và accountNumber
  Given đã tồn tại tài khoản MT5 có accountNumber = "51234567" thuộc Default User
  When Trader gửi POST /api/accounts với platform = "MT5" và accountNumber = "51234567"
  Then hệ thống bắt lỗi Prisma P2002 (@@unique([userId, platform, accountNumber]))
  And trả về HTTP 409 Conflict với thông báo "Account MT5 #51234567 already exists".

Scenario: Chỉnh sửa tài khoản không cho phép đổi accountNumber trên UI
  Given Trader mở modal chỉnh sửa một tài khoản đã có
  When modal hiển thị
  Then ô nhập accountNumber bị disabled (chỉ đọc)
  And Trader có thể cập nhật name, broker, initialBalance, currency, brokerTimezone, displayTimezone qua PATCH /api/accounts/:id.

Scenario: Xóa tài khoản xóa luôn toàn bộ dữ liệu liên quan (Cascade Delete)
  Given tài khoản đang có Trade, SyncLog và Candle trong PostgreSQL
  When Trader xác nhận hộp thoại confirm và gọi DELETE /api/accounts/:id
  Then hệ thống xóa tài khoản và tự động Cascade Delete toàn bộ Trade, TradeTag, SyncLog, Candle thuộc tài khoản đó
  And nếu tài khoản vừa xóa đang được chọn ở GlobalTopbar, FilterContext tự động chuyển về "All Accounts".
```

#### US-1.2: Quản lý Strategy Tags (Nhãn chiến lược)
- **As a** Trader,  
- **I want to** tạo và xóa các Strategy Tags kèm mã màu phân biệt,  
- **So that** tôi có thể phân loại setup giao dịch và thống kê hiệu suất theo từng chiến lược.

**Acceptance Criteria (Gherkin):**
```gherkin
Scenario: Tạo mới Strategy Tag hợp lệ
  Given Trader nhập tên tag "SMC-Breakout" (1–50 ký tự) và chọn màu "#10B981" (đúng regex ^#[0-9a-fA-F]{6}$)
  When gọi POST /api/tags
  Then hệ thống lưu Tag mới vào DB với tradeCount = 0 và hiển thị trong danh sách tag toàn hệ thống.

Scenario: Không cho phép trùng tên Tag trong cùng một User
  Given đã tồn tại Tag tên "SMC-Breakout"
  When Trader tạo lại Tag tên "SMC-Breakout"
  Then API trả về HTTP 409 Conflict với thông báo lỗi trùng tên.
```

---

### EPIC 2: Trade Sync & Ingestion (MT5 EA Webhook + HTML/CSV Import)

#### US-2.1: Đồng bộ Real-time & Backfill từ MT5 EA kèm xử lý Partial Close
- **As a** Trader sử dụng MetaTrader 5,  
- **I want to** tự động đẩy lệnh đã đóng hoàn toàn từ MT5 sang TrackDailyTrade mà không bị tách lẻ hay trùng lặp khi chốt lời từng phần,  
- **So that** nhật ký giao dịch luôn phản ánh đúng thực tế từng vị thế (Position).

**Acceptance Criteria (Gherkin):**
```gherkin
Scenario: Xử lý Partial Close (Vị thế mới đóng 1 phần, remainingVolume > 0)
  Given Trader mở vị thế BUY XAUUSD khối lượng 1.00 lot (positionId = 9001)
  When Trader chốt trước 0.40 lot (DEAL_ENTRY_OUT), còn lại 0.60 lot đang mở
  Then EA nhận sự kiện OnTradeTransaction (TRADE_TRANSACTION_DEAL_ADD)
  And gọi BuildClosedPositionJson(9001) phát hiện IsPositionStillOpen(9001) == true
  Then EA KHÔNG tạo trade mới trong trades[]
  And EA gọi PostAccountStateOnly() gửi POST /api/webhooks/mt5/batch với trades = [] kèm accountBalance và accountEquity mới nhất để Web UI cập nhật số dư tức thì.

Scenario: Đóng hoàn toàn vị thế sau nhiều lần Partial Close (remainingVolume == 0)
  Given vị thế positionId = 9001 đã chốt 0.40 lot ở giá 2650.00 và vừa chốt nốt 0.60 lot ở giá 2660.00
  When IsPositionStillOpen(9001) == false
  Then EA gọi HistorySelectByPosition(9001) và gom tất cả deals BUY/SELL của positionId = 9001:
    - volume = tổng inVolume (1.00 lot)
    - openPrice = giá vào trung bình gia quyền (inWeightedPrice / inVolume)
    - closePrice = giá ra trung bình gia quyền (outWeightedPrice / outVolume = 2656.00)
    - grossPnl = tổng DEAL_PROFIT
    - commission = tổng (DEAL_COMMISSION + DEAL_FEE)
    - swap = tổng DEAL_SWAP
    - netPnl = grossPnl + commission + swap
    - rawDealsCount = tổng số deal hợp lệ
  And gửi POST /api/webhooks/mt5/batch lên Backend.

Scenario: Tự động Backfill chống miss lệnh và chia lô (Chunking)
  Given Trader khởi động MT5 (InpSyncOnInit = true) hoặc bấm nút "Sync Now (7d)" trên chart
  When có 240 vị thế đã đóng trong 7 ngày gần nhất
  Then EA chia thành 3 request liên tiếp với BATCH_CHUNK_SIZE = 100 (100, 100, 40) gửi đến POST /api/webhooks/mt5/batch.
```

#### US-2.2: Lọc bỏ giao dịch nạp/rút tiền (`DEAL_TYPE_BALANCE`) & Đối soát vốn (Capital Reconciliation)
- **As a** Trader có nạp thêm hoặc rút tiền trong quá trình giao dịch,  
- **I want to** các khoản nạp/rút tiền không bị tính vào danh sách lệnh hay Net PnL, nhưng số dư hiện tại và vốn gốc vẫn khớp với sàn,  
- **So that** chỉ số Win Rate, Net PnL và Equity Curve không bị bóp méo.

**Acceptance Criteria (Gherkin):**
```gherkin
Scenario: Lọc DEAL_TYPE_BALANCE / CREDIT / BONUS ở cả EA và Backend
  Given trên MT5 phát sinh giao dịch nạp tiền +10,000 USD (DEAL_TYPE_BALANCE)
  When OnTradeTransaction nhận deal này
  Then EA không coi đây là lệnh giao dịch mà gọi PostAccountStateOnly()
  And EA tính ComputeNetDepositsCapital() = tổng DEAL_PROFIT của tất cả các deal DEAL_TYPE_BALANCE để gửi qua trường initialCapital.
  And nếu một payload bên ngoài cố gửi symbol nằm trong NON_TRADE_SYMBOLS (BALANCE, DEPOSIT, WITHDRAWAL, CREDIT, BONUS, CHARGE, CORRECTION, COMMISSION, INTEREST) hoặc volume <= 0 / openPrice <= 0
  Then Mt5WebhookAdapter từ chối dòng đó, tăng skippedRows += 1 và ghi cảnh báo vào warnings[].

Scenario: Đối soát vốn (Capital Reconciliation) khi có liveBalance từ sàn
  Given tài khoản có initialBalance = 100000.00, tổng closed netPnl = -790.00
  And MT5 EA gửi lên accountBalance = 99210.00, accountEquity = 99350.00
  When hệ thống gọi reconcileAccountCapital()
  Then currentBalance = "99210.00" (lấy từ live Balance, không dùng floating Equity)
  And currentEquity = "99350.00"
  And baseBalanceBeforeTrades = currentBalance - allTimeClosedNetPnl = 99210.00 - (-790.00) = "100000.00"
  And trên Analytics Dashboard: startingEquity (100000.00) + closedNetPnl (-790.00) == endingEquity (99210.00) (không bao giờ trừ đúp 2 lần PnL).

Scenario: Tự động suy ngược initialBalance cho tài khoản mới tự đăng ký từ Webhook khi thiếu initialCapital
  Given tài khoản MT5 #88888 chưa tồn tại trong DB và Webhook gửi tới không có initialCapital, nhưng có accountBalance = 10250.00 và batch lệnh có tổng netPnl = +250.00
  When AccountsService.findOrCreateByMt5AccountNumber() tạo tài khoản với initialBalance = 0
  And TradeIngestionService lưu xong các lệnh và gọi resolveSyncAccountCapitalUpdate()
  Then hệ thống tự tính initialBalance = incomingBalance - allTimeClosedNetPnl = 10250.00 - 250.00 = "10000.00".
```

#### US-2.3: Import báo cáo MT5 HTML/CSV với Dry-Run Preview & Parse số đa định dạng
- **As a** Trader muốn nhập dữ liệu lịch sử cũ hoặc không chạy EA,  
- **I want to** tải lên file MT5 Trade History Report (`.html`, `.htm`, `.csv`), xem trước danh sách lệnh sẽ thêm mới/cập nhật và xác nhận lưu,  
- **So that** tôi kiểm soát được dữ liệu trước khi ghi vào hệ thống.

**Acceptance Criteria (Gherkin):**
```gherkin
Scenario: Đọc file MT5 HTML mã hóa UTF-16LE và trích xuất đúng bảng Positions
  Given Trader chọn tài khoản đích, chọn brokerTimezone và tải lên file ReportHistory.html (UTF-16LE có BOM 0xFF 0xFE, dung lượng <= 25MB)
  When Frontend gọi POST /api/imports/mt5 với dryRun = "true"
  Then Mt5StatementImportAdapter tự động giải mã UTF-16LE sang chuỗi văn bản
  And chỉ đọc dữ liệu trong phần "Positions" (dừng khi gặp "Orders", "Deals", "Open Positions", "Working Orders", "Results", "Summary", "Total", "Balance:")
  And bỏ qua các thẻ <td> có class "hidden" và các dòng type khác "buy"/"sell"
  And quét riêng bảng "Deals" / dòng Summary để lấy Balance, Equity, Deposit/Withdrawal làm accountSnapshot (tuyệt đối không đưa vào trades[])
  And trả về danh sách preview gắn nhãn INSERT hoặc UPDATE (chưa ghi vào DB và chưa tạo SyncLog).

Scenario: Parse chính xác số thập phân & dấu phân cách hàng nghìn đa định dạng
  Given file báo cáo hoặc payload chứa các chuỗi số phức tạp:
    | Input | Expected Normalized Output |
    | "100,000.00" | "100000.00" |
    | "100 000.00" (hoặc NBSP) | "100000.00" |
    | "99.210,50" (Châu Âu) | "99210.50" |
    | "-790,50" | "-790.50" |
    | "$99,210.00" | "99210.00" |
    | "(790.00)" (ngoặc kế toán) | "-790.00" |
    | "0.50 / 0.50" (cột Volume HTML) | "0.50" |
  When đi qua normalizeDecimalString() và parseDecimalCell()
  Then tất cả đều được chuẩn hóa chính xác mà không mất chữ số thập phân; mọi giá trị "NaN", "Infinity" hoặc sai cấu trúc (ví dụ "1,23.45") đều trả về null và bị loại bỏ an toàn.

Scenario: Đồng bộ lại (Re-import / Re-sync) bảo toàn nhật ký và Manual Risk (Idempotency)
  Given lệnh externalId = "9001" đã tồn tại trong DB và Trader đã ghi note, preTradePlan, postTradeReview, screenshotUrl, gắn 2 tags, và đặt isManualRisk = true
  When Trader import lại cùng file hoặc EA backfill lại lệnh "9001"
  Then TradeIngestionService cập nhật các số liệu từ sàn (volume, prices, PnL...) và tính lại rMultiple dựa trên existing.initialStopLoss/existing.initialRiskAmount
  And KHÔNG ghi đè note, preTradePlan, postTradeReview, screenshotUrl, tags, initialStopLoss hay initialRiskAmount của Trader
  And ghi nhận 1 bản ghi SyncLog với updatedCount += 1.
```

#### US-2.4: Chuyển đổi múi giờ Broker Server sang UTC và Múi giờ hiển thị (UTC+7)
- **As a** Trader ở Việt Nam giao dịch trên sàn quốc tế (GMT+2/+3 DST),  
- **I want to** thời gian mở/đóng lệnh và bộ lọc ngày hiển thị chính xác theo giờ Việt Nam (`Asia/Ho_Chi_Minh`),  
- **So that** thống kê theo giờ và lịch PnL ngày khớp đúng với giờ giao dịch thực tế của tôi.

**Acceptance Criteria (Gherkin):**
```gherkin
Scenario: Chuyển đổi thời gian từ Broker Server Time sang UTC rồi sang UTC+7
  Given tài khoản cấu hình brokerTimezone = "Europe/Athens" (GMT+2 mùa đông, GMT+3 mùa hè DST)
  When lệnh có openTimeServer = "2026.01.15 10:00:00" (mùa đông, GMT+2)
  Then parseBrokerTimeToUtc() chuyển thành "2026-01-15T08:00:00.000Z" lưu vào PostgreSQL
  And khi hiển thị với displayTimezone = "Asia/Ho_Chi_Minh" (UTC+7), UI hiển thị "15/01/2026 15:00".

Scenario: Hỗ trợ múi giờ offset cố định
  Given brokerTimezone = "UTC+2" hoặc "GMT+3"
  When parseBrokerTimeToUtc() xử lý chuỗi thời gian
  Then normalizeTimezoneZone() chuẩn hóa thành "UTC+02:00" / "UTC+03:00" cho Luxon xử lý chính xác.
```

---

### EPIC 3: Trade Journal & Tagging (`/trades` + Drawers/Modals)

#### US-3.1: Tra cứu, lọc và phân trang danh sách lệnh giao dịch
- **As a** Trader,  
- **I want to** tìm kiếm lệnh theo mã cặp tiền, ticket ID hoặc nội dung ghi chú, lọc theo tài khoản/ngày/symbol/tag/chiều lệnh,  
- **So that** tôi nhanh chóng tìm lại các lệnh cần review.

**Acceptance Criteria (Gherkin):**
```gherkin
Scenario: Tìm kiếm nhanh bằng phím tắt "/" và lọc đa điều kiện
  Given Trader đang ở màn hình "/trades"
  When Trader nhấn phím "/" (khi không focus vào input/textarea)
  Then ô tìm kiếm được tự động focus
  And khi nhập từ khóa "XAU", chọn Side = "BUY", gọi GET /api/trades?search=XAU&direction=BUY&page=1&limit=25
  And hệ thống tìm không phân biệt hoa thường trên 5 trường: symbol, externalId, note, preTradePlan, postTradeReview
  And cập nhật đồng thời Summary Strip (tổng lệnh, Net PnL, Win Rate, Avg R-Multiple) thông qua GET /api/analytics/overview.
```

#### US-3.2: Chỉnh sửa Initial SL / Risk 1R tính lại R-Multiple & Ghi chép Nhật ký chuyên sâu
- **As a** Trader,  
- **I want to** bổ sung hoặc sửa lại mức Stop Loss ban đầu (`initialStopLoss`) hoặc số tiền rủi ro 1R (`initialRiskAmount`), gắn tags, ghi Pre-trade Plan/Post-trade Review và đính kèm ảnh chart,  
- **So that** tôi đánh giá đúng tỷ lệ Risk:Reward thực tế và rút kinh nghiệm sau mỗi lệnh.

**Acceptance Criteria (Gherkin):**
```gherkin
Scenario: Sửa Initial SL trên TradeDetailDrawer tự động tính lại R-Multiple và khóa Manual Risk
  Given lệnh BUY XAUUSD có openPrice = 2650.00, closePrice = 2670.00, grossPnl = +200.00, netPnl = +193.00 (commission -7.00)
  When Trader mở TradeDetailDrawer, nhập initialStopLoss = "2640.00" (để trống initialRiskAmount)
  Then UI tính preview R-Multiple ngay lập tức (client-side)
  And khi Trader bấm "Lưu" (PATCH /api/trades/:id)
  Then Backend gọi calculateRiskAndRMultiple():
    - riskDist = 2650 - 2640 = 10
    - pnlDist = 2670 - 2650 = 20
    - valuePerPriceUnit = |200 / 20| = 10 USD/unit
    - derivedRisk (initialRiskAmount) = 10 * 10 = 100.00 USD
    - rMultiple = netPnl / derivedRisk = 193.00 / 100.00 = 1.9300R
  And lưu isManualRisk = true để các lần sync/import sau không ghi đè
  And giao diện hiển thị huy hiệu khóa "Manual Risk".

Scenario: Xóa trắng cả Initial SL và Initial Risk Amount
  Given lệnh đang có isManualRisk = true
  When Trader xóa trống cả 2 ô initialStopLoss và initialRiskAmount rồi bấm Lưu
  Then Backend đặt initialStopLoss = null, initialRiskAmount = null, rMultiple = null, isManualRisk = false.

Scenario: Đính kèm ảnh chụp màn hình hoặc link TradingView Snapshot
  Given Trader mở TradeDetailDrawer
  When Trader dán link "https://www.tradingview.com/x/AbCd1234/"
  Then UI tự động chuyển sang URL ảnh preview "https://s3.tradingview.com/snapshots/a/AbCd1234.png"
  When Trader upload ảnh hoặc Ctrl+V ảnh từ clipboard
  Then trình duyệt tự động thu nhỏ tối đa chiều rộng 1400px và nén sang WebP (chất lượng 0.84) thành Data URL lưu vào screenshotUrl (giới hạn <= 2,500,000 ký tự).

Scenario: Chia sẻ thẻ kết quả giao dịch (Share PNG) có Privacy Mode
  Given Trader bấm nút "Share PNG" trong TradeDetailDrawer
  When ShareTradeDialog mở ra và Trader bật "Privacy Mode"
  Then HTML5 Canvas (1200x675px) ẩn số tiền Net PnL tuyệt đối và thay Volume thành "••• lot", chỉ hiển thị R-Multiple (hoặc % Return trên số dư tài khoản)
  And Trader có thể Copy ảnh vào clipboard hoặc tải xuống file "TrackDailyTrade-{symbol}-{externalId}.png".
```

---

### EPIC 4: Analytics Dashboard (`/`)

#### US-4.1: Xem KPIs tổng quan, Equity Curve, Drawdown Underwater, Zella Score và Breakdowns
- **As a** Trader,  
- **I want to** theo dõi toàn cảnh hiệu suất giao dịch qua các biểu đồ trực quan và bộ lọc động,  
- **So that** tôi nắm rõ đường cong tăng trưởng vốn, mức sụt giảm tối đa và phiên/khung giờ giao dịch hiệu quả nhất.

**Acceptance Criteria (Gherkin):**
```gherkin
Scenario: Tải đồng thời 3 nguồn dữ liệu phân tích khi thay đổi bộ lọc toàn cục
  Given Trader đang ở màn hình "/"
  When Trader đổi tài khoản, khoảng ngày, symbol, tag hoặc displayTimezone
  Then Frontend gọi song song GET /api/analytics/overview, GET /api/analytics/equity-curve, GET /api/analytics/breakdowns
  And cập nhật 8 thẻ KPI, biểu đồ Equity Curve / Underwater Drawdown, thẻ Zella Score 5 trục, 3 thẻ Trading Sessions (Tokyo/London/New York) và Breakdown Bar Chart (Hour/Day/Holding/Tag).

Scenario: Nhận diện phiên giao dịch tốt nhất và rủi ro nhất
  Given dữ liệu bySession có ít nhất 1 phiên có tradeCount > 0
  When phiên có Net PnL cao nhất > 0
  Then phiên đó được highlight viền/nền xanh và gắn badge "Best Session"
  And phiên có Net PnL thấp nhất < 0 (và khác phiên tốt nhất) được highlight đỏ và gắn badge "High Risk Session".

Scenario: Hiển thị Profit Factor khi không có lệnh thua (grossLoss == 0)
  Given tài khoản có tổng grossProfit > 0 và grossLoss == 0
  Then Backend trả về profitFactor = null
  And Dashboard hiển thị ký hiệu "∞" thay vì lỗi chia cho 0.
```

---

### EPIC 5: Calendar PnL (`/calendar`)

#### US-5.1: Theo dõi PnL theo lịch tháng và Drill-down sang Nhật ký lệnh
- **As a** Trader,  
- **I want to** xem lợi nhuận mỗi ngày và tổng mỗi tuần trên lưới lịch tháng theo múi giờ Việt Nam, đồng thời bấm vào một ngày để xem chi tiết các lệnh của ngày đó,  
- **So that** tôi kiểm soát được chuỗi ngày thắng/thua và kỷ luật giao dịch hằng ngày.

**Acceptance Criteria (Gherkin):**
```gherkin
Scenario: Gom nhóm lệnh theo ngày dựa trên closeTime ở displayTimezone
  Given lệnh đóng lúc "2026-05-10T18:30:00.000Z" (UTC)
  When Trader xem Calendar với displayTimezone = "Asia/Ho_Chi_Minh" (UTC+7)
  Then lệnh được gom vào ngày "2026-05-11" (01:30 sáng ngày 11/05 giờ VN).

Scenario: Heatmap cường độ màu 3 cấp độ và Drill-down
  Given tháng đang xem có maxAbsPnl = 1000 USD
  When ngày A có netPnl = +800 USD (ratio = 0.8 >= 0.66)
  Then ô ngày A hiển thị nền xanh đậm nhất (bg-emerald-500/[0.18])
  When Trader click vào ô ngày A ("2026-05-11")
  Then Global Filter tự động set customDateRange = { from: "2026-05-11", to: "2026-05-11" }
  And hệ thống điều hướng sang "/trades" hiển thị đúng các lệnh đóng trong ngày 11/05.
```

---

## 2. Danh mục Quy tắc nghiệp vụ (Business Rules Catalog)

| Mã BR | Tên quy tắc | Mô tả quy tắc chi tiết (Đối chiếu 100% Codebase) | Nguồn code |
| :--- | :--- | :--- | :--- |
| **BR-01** | **Position-Level Trade Definition** | Một bản ghi `Trade` đại diện cho **1 vị thế đã đóng hoàn toàn** (`remainingVolume == 0`), định danh duy nhất bởi `(accountId, externalId)` trong đó `externalId = positionId` từ MT5. | `TrackDailyTrade.mq5`, `schema.prisma` |
| **BR-02** | **Non-Trade Deal Exclusion** | Tuyệt đối loại bỏ các giao dịch không phải `BUY`/`SELL` (`DEAL_TYPE_BALANCE`, `CREDIT`, `BONUS`, `CHARGE`, `CORRECTION`, `COMMISSION`, `INTEREST`) hoặc có `volume <= 0`, `openPrice <= 0`, `closePrice <= 0` khỏi bảng `Trade`. | `mt5-webhook.adapter.ts`, `mt5-statement-import.adapter.ts`, `TrackDailyTrade.mq5` |
| **BR-03** | **Idempotent Upsert & Journal Preservation** | Khi đồng bộ lại một `externalId` đã có, chỉ cập nhật dữ liệu từ sàn. **Không bao giờ ghi đè** `note`, `preTradePlan`, `postTradeReview`, `screenshotUrl`, `tags`. Nếu `isManualRisk == true`, giữ nguyên `initialStopLoss`/`initialRiskAmount` của user và chỉ tính lại `rMultiple`. | `ingestion.service.ts` |
| **BR-04** | **Initial Risk Priority (EA vs Import vs Manual)** | Nếu `isManualRisk == false`, hệ thống ưu tiên dữ liệu rủi ro mới đến khi: (a) payload mới có `initialRiskAmount != null`, hoặc (b) bản ghi cũ chưa có risk, hoặc (c) nguồn đến là `MT5_WEBHOOK` có thông tin risk. Khi user chỉnh tay qua `PATCH /api/trades/:id`, bật `isManualRisk = true`. | `ingestion.service.ts`, `trades.service.ts` |
| **BR-05** | **Strict Balance vs Floating Equity Reconciliation** | Số dư hiện tại (`currentBalance`) chỉ lấy từ **Balance** thực của sàn, không bao giờ dùng Floating Equity để suy ngược vốn gốc. Nếu không có live balance từ sàn, `currentBalance = initialBalance + allTimeClosedNetPnl`. | `capital.util.ts` |
| **BR-06** | **No Synthetic Live Balance Persistence** | Trong quá trình Import file không có dòng Summary Balance, `resolveSyncAccountCapitalUpdate()` **không ghi** giá trị tổng hợp `initialBalance + netPnl` vào cột `currentBalance`/`currentEquity` trong DB (giữ `null` để tính động khi đọc). | `capital.util.ts`, `ingestion.service.ts` |
| **BR-07** | **Zero-Float Financial Arithmetic** | Toàn bộ phép tính tiền tệ, khối lượng, giá, R-Multiple và tổng hợp vốn danh mục phải thực hiện bằng `Decimal` (`decimal.js`), làm tròn `ROUND_HALF_UP`: tiền tệ 2 chữ số thập phân, R-Multiple 4 chữ số thập phân, giá/volume tối đa 8 chữ số thập phân. | `decimal.util.ts`, `capital.util.ts` |
| **BR-08** | **Multi-Locale Financial Number Parsing** | Chuẩn hóa số hỗ trợ: dấu phẩy/chấm Mỹ (`100,000.50`) và Châu Âu (`99.210,50`), khoảng trắng/NBSP (`100 000.00`), dấu nháy đơn (`100'000.00`), ký hiệu/mã tiền tệ (`$`, `€`, `₫`, `USD`, `USDT`...), dấu ngoặc kế toán âm `(790.00)`. Với 1 dấu phẩy duy nhất: nếu sau dấu phẩy có đúng 3 chữ số và phần nguyên 1–3 chữ số khác 0 (`1,250`, `100,000`) → hiểu là dấu phân cách hàng nghìn; ngược lại (`-790,50`, `0,125`) → hiểu là dấu thập phân. | `capital.util.ts` (`normalizeDecimalString`) |
| **BR-09** | **Weekend-Safe Timezone Conversion** | EA không tính chênh lệch `TimeCurrent() - TimeGMT()`. Mọi chuỗi thời gian từ sàn được parse theo `brokerTimezone` sang UTC khi ghi DB, và quy đổi sang `displayTimezone` (mặc định `Asia/Ho_Chi_Minh`) khi truy vấn filter/calendar/breakdown. | `timezone.util.ts`, `TrackDailyTrade.mq5` |
| **BR-10** | **Trade Classification (Win / Loss / Breakeven)** | Dựa trên `netPnl`: `netPnl > 0` → **Win**; `netPnl < 0` → **Loss**; `netPnl == 0` → **Breakeven**. | `analytics.service.ts` |
| **BR-11** | **Trading Sessions Mapping (UTC Open Hour)** | Phân loại phiên dựa trên giờ mở lệnh theo UTC (`openTime.getUTCHours()`): **Tokyo (Phiên Á):** `00:00–08:00 UTC` (`07:00–15:00 VN`); **London (Phiên Âu):** `08:00–14:00 UTC` (`15:00–21:00 VN`); **New York (Phiên Mỹ):** `14:00–24:00 UTC` (`21:00–07:00 VN`). | `analytics.service.ts` |
| **BR-12** | **Holding Duration Buckets** | 6 nhóm thời lượng giữ lệnh (`holdingSeconds`): `< 5m` (`[0, 300)`), `5m–15m` (`[300, 900)`), `15m–1h` (`[900, 3600)`), `1h–4h` (`[3600, 14400)`), `4h–24h` (`[14400, 86400)`), `> 24h` (`>= 86400`). | `analytics.service.ts` |
| **BR-13** | **Sync Status Determination** | Sau khi ingest: nếu `warnings.length > 0 && uniqueTrades.length > 0` → `PARTIAL`; nếu `uniqueTrades.length == 0 && warnings.length > 0` → `FAILED`; ngược lại → `SUCCESS`. Lưu tối đa 20 dòng cảnh báo đầu tiên vào `SyncLog.errorMessage`. | `ingestion.service.ts` |

---

## 3. Bảng Công thức tính toán chính xác (Verified Formulas from Code)

Tất cả công thức dưới đây được trích xuất nguyên bản từ `apps/api/src/common/decimal.util.ts`, `packages/shared/src/capital.util.ts` và `apps/api/src/analytics/analytics.service.ts`:

| Chỉ số (Metric) | Công thức toán học chính xác | Ghi chú Edge Case trong Code |
| :--- | :--- | :--- |
| **Net PnL (per Trade)** | $$\text{Net PnL} = \text{Gross PnL} + \text{Commission} + \text{Swap}$$ | Nếu webhook truyền sẵn `netPnl` thì dùng trực tiếp; ngược lại tự cộng 3 thành phần (`Commission` và `Swap` mang dấu âm nếu là chi phí). |
| **Holding Seconds** | $$\text{holdingSeconds} = \max\left(0, \left\lfloor \frac{\text{closeTime} - \text{openTime}}{1000} \right\rfloor\right)$$ | Tính theo milliseconds UTC. |
| **R-Multiple (Ưu tiên 1 — Có `initialRiskAmount > 0`)** | $$R = \frac{\text{Net PnL}}{\text{initialRiskAmount}}$$ | Làm tròn 4 chữ số thập phân (`ROUND_HALF_UP`). Nguồn từ `OrderCalcProfit()` của EA hoặc user nhập tay. |
| **R-Multiple (Ưu tiên 2 — Chỉ có `initialStopLoss`)** | $$\text{riskDist} = \begin{cases} \text{openPrice} - \text{SL}_0 & \text{nếu BUY} \\ \text{SL}_0 - \text{openPrice} & \text{nếu SELL} \end{cases}$$ $$\text{pnlDist} = \begin{cases} \text{closePrice} - \text{openPrice} & \text{nếu BUY} \\ \text{openPrice} - \text{closePrice} & \text{nếu SELL} \end{cases}$$ Nếu $\text{riskDist} > 0, \text{grossPnl} \neq 0, \text{pnlDist} \neq 0$: $$\text{derivedRisk} = \text{riskDist} \times \left|\frac{\text{grossPnl}}{\text{pnlDist}}\right|$$ $$R = \frac{\text{Net PnL}}{\text{derivedRisk}}$$ | Nếu `grossPnl == 0` hoặc `pnlDist == 0` (lệnh hòa vốn giá), fallback về tỷ lệ giá thuần $R = \frac{\text{pnlDist}}{\text{riskDist}}$. Nếu $\text{riskDist} \le 0$ (SL đặt sai phía Entry) → trả về `null`. |
| **Win Rate (%)** | $$\text{Win Rate} = \frac{\text{winCount}}{\text{totalTrades}} \times 100$$ | `totalTrades == 0` → `0`. Làm tròn 2 chữ số thập phân. Lưu ý: mẫu số là `totalTrades` (bao gồm cả lệnh Breakeven). |
| **Profit Factor** | $$\text{Profit Factor} = \frac{\text{grossProfit}}{|\text{grossLoss}|}$$ | `grossProfit` = tổng `netPnl` các lệnh thắng; `grossLoss` = tổng `netPnl` các lệnh thua. Nếu `grossLoss == 0` → trả về `null` (UI hiển thị `∞` nếu `grossProfit > 0`, ngược lại `0.00`). |
| **Avg Win / Avg Loss** | $$\text{Avg Win} = \frac{\text{grossProfit}}{\text{winCount}}, \quad \text{Avg Loss} = \frac{\text{grossLoss}}{\text{lossCount}}$$ | Mẫu số bằng `0` → `0.00`. |
| **Expectancy ($)** | $$\text{Expectancy} = \frac{\sum \text{Net PnL}}{\text{totalTrades}}$$ | Lợi nhuận kỳ vọng trung bình trên mỗi lệnh. `totalTrades == 0` → `0.00`. |
| **Expectancy (R) / Avg R** | $$\text{Expectancy}_R = \frac{\sum_{i \in \mathcal{R}} R_i}{|\mathcal{R}|}$$ | Chỉ tính trung bình trên tập các lệnh có `rMultiple != null`. Nếu không có lệnh nào có R → `null`. |
| **Base Balance & Starting Equity** | Với từng tài khoản $a$: $$\text{base}_a = \begin{cases} \text{currentBalance}_a - \text{allTimeNetPnl}_a & \text{nếu có live balance} \\ \text{initialBalance}_a & \text{nếu không có} \end{cases}$$ Nếu có bộ lọc `fromUtc`: $$\text{Starting Equity} = \sum_a \text{base}_a + \sum_{\text{closeTime} < \text{fromUtc}} \text{Net PnL}$$ | Đảm bảo khi lọc theo khoảng thời gian, điểm bắt đầu của Equity Curve phản ánh đúng số dư tại thời điểm mở đầu kỳ lọc. |
| **Equity Curve & Drawdown (tại lệnh thứ $i$)** | $$\text{Equity}_i = \text{Equity}_{i-1} + \text{Net PnL}_i$$ $$\text{Peak}_i = \max(\text{Peak}_{i-1}, \text{Equity}_i)$$ $$\text{DD}_{\$, i} = \text{Peak}_i - \text{Equity}_i$$ $$\text{DD}_{\%, i} = \begin{cases} \frac{\text{DD}_{\$, i}}{\text{Peak}_i} \times 100 & \text{nếu } \text{Peak}_i > 0 \\ 0 & \text{ngược lại} \end{cases}$$ | Sắp xếp lệnh theo `closeTime ASC, id ASC`. `Max Drawdown ($)` = $\max_i \text{DD}_{\$, i}$; `Max Drawdown (%)` = $\max_i \text{DD}_{\%, i}$. |
| **Zella Score (0–100)** | - $S_{\text{WR}} = \text{clamp}(\frac{\text{winRate}}{65} \times 100)$ (trọng số **20%**) <br> - $S_{\text{PF}} = \text{clamp}(\frac{\text{PF}}{2.5} \times 100)$ (trọng số **25%**) <br> - $S_{\text{Payoff}} = \text{clamp}(\frac{\text{AvgWin}/|\text{AvgLoss}|}{2.0} \times 100)$ (trọng số **20%**) <br> - $S_{\text{Risk}} = \text{clamp}(0.55 \times \text{SL\_Adherence\%} + 0.45 \times \max(0, 100 - 2.2 \times \text{MaxDD\%}))$ (trọng số **20%**) <br> - $S_{\text{Cons}} = \text{clamp}(\text{netPnl}>0 \;?\; 60 + \min(40, 15\cdot\text{PF}) - 0.8\cdot\text{MaxDD\%} : \max(10, 48 - 1.2\cdot\text{MaxDD\%} + 0.25\cdot\text{winRate}))$ (trọng số **15%**) <br> $$\text{Overall} = \text{clamp}(0.20 S_{\text{WR}} + 0.25 S_{\text{PF}} + 0.20 S_{\text{Payoff}} + 0.20 S_{\text{Risk}} + 0.15 S_{\text{Cons}})$$ | Xếp hạng (`grade`): `>= 80`: **Xuất sắc**; `65–79`: **Tốt**; `45–64`: **Trung bình**; `< 45`: **Cần kỷ luật**; `0 lệnh`: **Chưa đủ lệnh**. |
