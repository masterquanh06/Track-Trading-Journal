# 05. BA Portfolio — CV Bullet Points & Fintech Interview Prep (TrackDailyTrade)

> **Đối tượng sử dụng:** Ứng viên Business Analyst (BA) ứng tuyển các vị trí **Fintech BA / Trading Platform BA / Product BA / Junior–Middle BA** hoặc bảo vệ **Đồ án Tốt nghiệp**.

---

## 1. CV Bullet Points chuẩn STAR / XYZ (Domain Fintech / Trading)

Dưới đây là **5 bullet points** cô đọng theo công thức **XYZ** (*Accomplished [X] as measured by [Y], by doing [Z]*) và **STAR**, có thể đưa trực tiếp vào mục *Projects / Experience* trên CV:

- **Thiết kế bộ tài liệu nghiệp vụ đầu-cuối (End-to-End BA Artifacts) cho nền tảng Fintech Trading Journal (`TrackDailyTrade`):** Phân tích và đặc tả đầy đủ BRD, SRS (5 Epics, Gherkin Acceptance Criteria, 13 Business Rules), ERD (7 bảng PostgreSQL), Sequence/Swimlane Diagrams và Figma Screen Specs cho 5 phân hệ (Dashboard, Calendar PnL, Trade Journal, EA Sync/Import, Accounts & Tags).
- **Giải quyết bài toán toàn vẹn dữ liệu tài chính & đối soát số dư (Capital Reconciliation):** Chuẩn hóa 100% quy tắc tính toán bằng `Decimal` (loại bỏ sai số floating-point), thiết kế bộ lọc tách biệt giao dịch nạp/rút tiền (`DEAL_TYPE_BALANCE`) khỏi `Net PnL` và định nghĩa thuật toán đối soát vốn (`baseBalanceBeforeTrades = currentBalance - allTimeClosedNetPnl`), giúp loại bỏ hoàn toàn lỗi trừ đúp PnL trên Equity Curve.
- **Đặc tả cơ chế đồng bộ Idempotent & xử lý Edge Case Partial Close cho MetaTrader 5:** Phối hợp thiết kế luồng Real-time Webhook + Backfill 7 ngày (chunk 100 lệnh/request) gom nhiều deals chốt từng phần theo `positionId`, kết hợp khóa duy nhất `(accountId, externalId)` và cơ chế `isManualRisk`, đảm bảo 0% bản ghi trùng lặp và bảo toàn 100% ghi chú/tags/SL thủ công của Trader khi đồng bộ lại.
- **Chuẩn hóa hệ thống đo lường rủi ro (R-Multiple) & chuyển đổi đa múi giờ (DST-Aware Timezone):** Xây dựng đặc tả khóa Stop Loss ban đầu (`initialStopLoss` & `initialRiskAmount` 1R qua `OrderCalcProfit`) chống mất dữ liệu khi Trader dời SL về hòa vốn, đồng thời thiết kế quy trình chuẩn hóa thời gian Broker (`Europe/Athens` GMT+2/+3) → UTC → `Asia/Ho_Chi_Minh` (UTC+7), loại bỏ lỗi lệch giờ cuối tuần.
- **Tối ưu trải nghiệm nhập dữ liệu lịch sử với Dry-Run Preview & Multi-Locale Parser:** Đặc tả luồng Import báo cáo MT5 HTML (hỗ trợ cả UTF-16LE từ MT5 Windows) và CSV/TSV tối đa 25MB kèm bước xem trước `INSERT/UPDATE` trước khi ghi DB, cùng bộ quy tắc chuẩn hóa số đa định dạng (Mỹ, Châu Âu, NBSP, ngoặc kế toán âm), giảm thiểu lỗi nhập liệu của người dùng cuối.

---

## 2. Bộ 5 câu hỏi phỏng vấn BA chuyên sâu & Dàn ý trả lời sắc bén

### Câu hỏi 1: "Trong hệ thống Trading Journal, làm sao bạn xử lý bài toán lệch số dư (Balance Discrepancy) khi Trader liên tục nạp thêm hoặc rút tiền giữa chừng?"

**Dàn ý trả lời (Structured & Grounded):**
1. **Nhận diện gốc rễ vấn đề (Root Cause):** Trên MetaTrader 5, giao dịch nạp/rút tiền được lưu chung trong lịch sử Deals dưới dạng `DEAL_TYPE_BALANCE` (hoặc `CREDIT`/`BONUS`). Nếu hệ thống gộp nhầm dòng này vào bảng `Trade`, các chỉ số **Net PnL, Win Rate và Profit Factor sẽ bị bóp méo hoàn toàn**. Ngược lại, nếu bỏ qua hoàn toàn thì `initialBalance + sum(closedNetPnl)` sẽ không khớp với `currentBalance` thực tế trên sàn.
2. **Cách giải quyết 2 lớp (Two-Layer Separation):**
   - *Lớp 1 — Ingestion Filtering:* Chặn tuyệt đối các deal phi thương mại (`DEAL_TYPE_BALANCE`, `CREDIT`, `BONUS`, `CHARGE`...) khỏi bảng `Trade` ở cả 2 đầu (MT5 EA và Backend Adapters). Riêng tổng `DEAL_TYPE_BALANCE` được EA tính qua `ComputeNetDepositsCapital()` (hoặc đọc từ mục `Deposit/Withdrawal` của HTML Report) để truyền vào trường `initialCapital`.
   - *Lớp 2 — Capital Reconciliation (`reconcileAccountCapital`):*
     - Luôn lấy **Balance thực** (`ACCOUNT_BALANCE`), **tuyệt đối không dùng Floating Equity** để tránh lệnh đang chạy (chưa đóng) làm sai lệch vốn gốc.
     - Khi có `storedLiveBalance` từ sàn, điểm neo vốn trước các lệnh đã đồng bộ được tính là `baseBalanceBeforeTrades = currentBalance - allTimeClosedNetPnl`. Nhờ vậy, khi Analytics cộng dồn `startingEquity + closedNetPnl`, kết quả `endingEquity` luôn khớp chính xác tuyệt đối với `currentBalance` trên sàn mà không bao giờ bị trừ đúp 2 lần PnL.
     - Nếu tài khoản mới tự đăng ký từ Webhook mà thiếu `initialCapital`, hệ thống suy ngược `initialBalance = incomingBalance - allTimeClosedNetPnl` ngay sau khi lưu xong batch lệnh trong cùng transaction.

---

### Câu hỏi 2: "Trader thường chốt lời từng phần (Partial Close — ví dụ vào 1.0 lot, chốt 0.4 lot rồi chốt tiếp 0.6 lot). Bạn phân tích nghiệp vụ và thiết kế giải pháp cho trường hợp này như thế nào?"

**Dàn ý trả lời:**
1. **Xác định đơn vị nghiệp vụ (Domain Entity Definition):** Cần chốt rõ với stakeholder rằng **1 dòng trong Nhật ký giao dịch (Trade) = 1 Vị thế hoàn chỉnh (`positionId`)**, không phải 1 Deal đơn lẻ. Nếu lưu từng Deal chốt lời thành 1 Trade riêng sẽ làm tăng ảo số lượng lệnh (`totalTrades`), sai lệch `Win Rate` và `Avg Win`.
2. **Thiết kế quy trình xử lý 2 trạng thái (State Handling):**
   - *Trạng thái đang đóng dở (`IsPositionStillOpen(posId) == true`):* Khi EA bắt sự kiện `DEAL_ENTRY_OUT` nhưng khối lượng mở vẫn `> 0`, EA **không đẩy lệnh** vào mảng `trades[]` để tránh tạo bản ghi dở dang hoặc trùng lặp; thay vào đó EA gọi `PostAccountStateOnly()` (`trades: []`) để đồng bộ ngay `accountBalance` và `accountEquity` thực lên Web UI.
   - *Trạng thái đã đóng hoàn toàn (`remainingVolume == 0`):* EA gọi `HistorySelectByPosition(posId)` để gom toàn bộ các deals `BUY/SELL` của vị thế đó:
     - `volume` = tổng `inVolume`.
     - `openPrice` và `closePrice` = **giá trung bình gia quyền theo khối lượng** (`weightedPrice / totalVolume`).
     - `grossPnl`, `commission` (`DEAL_COMMISSION + DEAL_FEE`), `swap` = tổng cộng dồn của tất cả các deals.
     - `openTime` = thời điểm deal `IN` sớm nhất; `closeTime` = thời điểm deal `OUT` muộn nhất.
3. **Lợi ích:** Phản ánh chính xác hiệu suất thực của từng ý tưởng giao dịch (setup), đồng thời giữ số dư trên Web UI luôn real-time ngay cả khi mới chốt 1 phần.

---

### Câu hỏi 3: "Khi EA chạy Backfill 7 ngày mỗi lúc bật máy hoặc Trader import lại cùng 1 file báo cáo, làm sao đảm bảo tính Idempotency mà không làm mất ghi chú, tags hay Initial SL mà Trader đã sửa tay?"

**Dàn ý trả lời:**
1. **Khóa định danh tự nhiên (Natural Composite Key):** Ở tầng Database, định nghĩa `@@unique([accountId, externalId])` (trong đó `externalId = positionId` của MT5). Trước khi ghi, Backend khử trùng lặp ngay trong payload và truy vấn danh sách lệnh đã tồn tại trong 1 query `findMany`.
2. **Chiến lược Selective Upsert (Bảo toàn dữ liệu người dùng):**
   - Thực thi trong một **Prisma `$transaction`** để đảm bảo tính nguyên tử (atomicity).
   - Khi lệnh đã tồn tại (`UPDATE`), chỉ cập nhật các trường dữ liệu gốc từ sàn (`volume`, `openPrice`, `closePrice`, `grossPnl`, `commission`, `swap`, `netPnl`, `rawPayload`).
   - **Tuyệt đối không đụng vào** các trường dữ liệu chủ quan của Trader: `note`, `preTradePlan`, `postTradeReview`, `screenshotUrl` và bảng liên kết `TradeTag`.
3. **Cơ chế khóa rủi ro thủ công (`isManualRisk` Flag):**
   - Nếu Trader từng sửa `initialStopLoss` hoặc `initialRiskAmount` trên UI (`PATCH /api/trades/:id`), hệ thống bật `isManualRisk = true`.
   - Khi đồng bộ lại, nếu `isManualRisk === true`, hệ thống **giữ nguyên** `initialStopLoss`/`initialRiskAmount` của Trader và chỉ tính lại `rMultiple` theo `netPnl` mới nhất.
4. **Cơ chế xem trước an toàn (Dry-Run Preview):** Với luồng Import file, cung cấp bước `dryRun = true` hiển thị rõ dòng nào sẽ `INSERT`, dòng nào sẽ `UPDATE` trước khi Trader xác nhận ghi DB.

---

### Câu hỏi 4: "Tại sao dự án chọn kiến trúc viết MT5 EA Webhook thuần thay vì tích hợp dịch vụ bên thứ ba như MetaApi? Tradeoff ở đây là gì?"

**Dàn ý trả lời (Architecture Tradeoff Matrix):**

| Tiêu chí | MT5 EA Webhook thuần (`TrackDailyTrade.mq5`) | Dịch vụ Cloud bên thứ ba (MetaApi) |
| :--- | :--- | :--- |
| **Chi phí vận hành (Cost)** | **\$0 / tháng** (chạy trực tiếp trên MT5 Terminal sẵn có của Trader). | Phí thuê bao cao theo số tài khoản & lưu lượng (thường \$10–\$30+/tài khoản/tháng). |
| **Bảo mật thông tin đăng nhập** | **An toàn tuyệt đối:** Không cần chia sẻ Investor Password hay Master Password của tài khoản quỹ (Prop-firm) cho bên thứ ba. | Phải cung cấp mật khẩu tài khoản MT5 cho hạ tầng đám mây của bên thứ ba. |
| **Độ chính xác Initial SL (1R)** | **Rất cao:** EA lắng nghe trực tiếp `OnTradeTransaction` ngay lúc mở lệnh/đặt SL lần đầu và gọi hàm nội bộ `OrderCalcProfit()`, khóa vào CSV cục bộ. | Thường chỉ lấy được lịch sử lệnh đã đóng hoặc tốn nhiều polling để bắt SL ban đầu. |
| **Nhược điểm / Tradeoff** | Phụ thuộc vào việc MT5 Terminal đang mở (trên máy cá nhân hoặc VPS) và cần 1 bước cấu hình `Allow WebRequest`. | Đồng bộ 24/7 trên cloud không cần mở máy tính. |

**Kết luận BA:** Với bài toán MVP cho Retail/Prop-firm Trader Việt Nam (nhạy cảm về chi phí và bảo mật tài khoản quỹ), **EA Webhook kết hợp Backfill 7 ngày + Fallback HTML/CSV Import** là lựa chọn tối ưu về ROI. Trong Future Roadmap (Phase 2), tầng Ingestion đã được thiết kế sẵn theo **Adapter Pattern** (`ITradeIngestionAdapter`) nên có thể bổ sung Python MT5 Worker hoặc Cloud Adapter mà không phải sửa lõi nghiệp vụ `TradeIngestionService` hay `AnalyticsService`.

---

### Câu hỏi 5: "Là một BA làm sản phẩm Fintech, những rủi ro kỹ thuật ẩn (Hidden Edge Cases) nào dễ gây sai số nhất và bạn đã đặc tả cách phòng tránh ra sao?"

**Dàn ý trả lời (3 nhóm Edge Cases kinh điển trong Fintech):**
1. **Sai số dấu phẩy động (Floating-Point Drift) & Định dạng số đa quốc gia:**
   - *Rủi ro:* Trong JavaScript, `0.1 + 0.2 !== 0.3`; cộng dồn hàng trăm lệnh hoặc nhiều tài khoản bằng `Number` sẽ gây lệch vài cent trên báo cáo tài chính. Ngoài ra, file MT5 Export trên Windows có thể chứa mã hóa UTF-16LE, khoảng trắng không ngắt dòng (`NBSP`), dấu phẩy thập phân kiểu Châu Âu (`99.210,50`) hoặc ngoặc kế toán âm `(790.00)`.
   - *Giải pháp:* Đặc tả bắt buộc dùng `decimal.js` (`ROUND_HALF_UP`) + kiểu PostgreSQL `Decimal(18,2)` / `(18,8)` / `(10,4)` ở toàn bộ Backend & Shared Package (`aggregatePortfolioCapital`), đồng thời xây dựng hàm thuần `normalizeDecimalString()` có bộ Unit Test bao phủ mọi định dạng số và chặn `NaN`/`Infinity`.
2. **Lệch múi giờ cuối tuần (Weekend Timezone Drift) & DST:**
   - *Rủi ro:* Nhiều EA tính offset múi giờ bằng `TimeCurrent() - TimeGMT()`. Vào cuối tuần thị trường đóng cửa không có tick mới, `TimeCurrent()` bị đóng băng tại tối thứ Sáu trong khi `TimeGMT()` vẫn chạy, dẫn đến sai lệch hàng chục giờ khi chạy Backfill vào Chủ Nhật.
   - *Giải pháp:* EA gửi nguyên bản giờ server sàn (`openTimeServer`, `closeTimeServer`); Backend dùng thư viện **Luxon** ánh xạ theo `brokerTimezone` chuẩn IANA (hỗ trợ tự động DST mùa đông/mùa hè của `Europe/Athens`) → lưu **UTC** trong DB → quy đổi động sang `Asia/Ho_Chi_Minh` (`UTC+7`) khi gom nhóm Calendar PnL và Breakdown theo giờ.
3. **Chia cho 0 & Dữ liệu khuyết trong công thức phân tích:**
   - *Rủi ro:* Tài khoản mới toàn lệnh thắng (`grossLoss == 0`) làm lỗi `Profit Factor`; lệnh chưa đặt SL làm sai lệch `Avg R-Multiple`; lệnh đặt SL sai phía Entry (`riskDist <= 0`) làm âm mẫu số.
   - *Giải pháp:* Quy định rõ hành vi cho mọi biên: `grossLoss == 0` → API trả `profitFactor: null` và UI hiển thị `∞` (nếu `grossProfit > 0`) hoặc `0.00`; `Expectancy R` chỉ tính trung bình trên tập lệnh có `rMultiple != null`; `riskDist <= 0` trả về `null` thay vì số âm vô nghĩa.
