# HƯỚNG DẪN THỰC HIỆN PROJECT – SUPPLY CHAIN PROJECT 1 (VELA MARKETPLACE)

## Giới thiệu và cách dùng tài liệu

Tài liệu đi qua 7 bước, từ hiểu dữ liệu tới viết báo cáo. Mức hỗ trợ của project là khoảng 60%: dữ liệu đã tổ chức sẵn thành mô hình sao; tài liệu nêu việc cần làm và tiêu chí kiểm tra; nhóm tự nối quan hệ, tạo cột tính, measure và thiết kế dashboard.

### Lộ trình 7 bước làm bài

> Từ hiểu dữ liệu tới báo cáo; bước 6 là bước tự đối chiếu số liệu trước khi kết luận.

`1 · Hiểu dữ liệu & KPI` → `2 · Power Query` → `3 · Mô hình` → `4 · DAX` → `5 · Dashboard` → `6 · Kiểm thử & đối chiếu` → `7 · Báo cáo`

### Quy ước

- **Phạm vi gợi ý:** Đơn đặt từ `01/2017` đến `08/2018`.
- **Thời gian:** Tính bằng ngày lịch.
- **Tỷ lệ:** So sánh bằng điểm %; mỗi tỷ lệ ghi rõ mẫu số.
- **Nạp dữ liệu:** Import từ Excel, không cần SQL.

---

## Bước 1. Hiểu dữ liệu và chỉ tiêu

### 1.1 Câu hỏi kinh doanh và cây vấn đề

Giám đốc Vận hành hỏi: *Mùa cao điểm có giữ được lời hứa giao hàng không, đơn chậm ở khâu nào, và nên ưu tiên khu vực, kho, đơn vị vận chuyển nào?* Nhóm chuyển câu hỏi này thành **cây vấn đề bốn tầng**:

| Tầng | Trọng tâm câu hỏi | Nội dung & chỉ tiêu phân tích |
| :--- | :--- | :--- |
| **Tầng 1** | **Lời hứa có được giữ?** | On-Time Delivery · In-Full Rate → **OTIF** (chuẩn ≥ 95%); Order Cycle Time theo tháng |
| **Tầng 2** | **Không đạt vì trễ hay thiếu?** | Phân tách đơn không đạt OTIF thành: **Trễ hạn** \| **Không đủ hàng** |
| **Tầng 3** | **Chậm ở khâu nào?** | Phân rã vòng đời: `duyệt` + `bàn giao` + `vận chuyển` → tìm khâu gây chậm trễ lớn nhất |
| **Tầng 4** | **Khác biệt ở đâu?** | So sánh trong cùng điều kiện theo 3 chiều:<br>• **Khu vực** *(Giám đốc Vận hành)*: OTIF, tỷ lệ trễ, cycle time theo vùng / bang / tuyến<br>• **Kho bãi** *(Trưởng nhóm Quản lý kho)*: bàn giao đúng hạn, In-Full theo kho<br>• **Đơn vị vận chuyển** *(Trưởng nhóm Vận tải)*: tỷ lệ trễ theo hãng, so trong cùng vùng |

- **Cấu trúc mỗi nút của cây (3 phần):** Câu hỏi phân tích (đo được) → Chỉ tiêu (xem `KPI_Definitions`) → Biểu đồ trên dashboard.  
  *Ví dụ tầng 1:* *"Bao nhiêu % đơn đến không muộn hơn ngày đã hứa?"* → `On-Time Delivery` → Biểu đồ đường theo tháng.
- **Lưu ý:** Câu hỏi kinh doanh kết thúc bằng một lựa chọn (làm gì, ở đâu, với ai). *"OTIF theo tháng là bao nhiêu?"* là câu hỏi phân tích, không phải câu hỏi kinh doanh.

### 1.2 Vòng đời đơn hàng và ba chặng của Order Cycle Time

Bốn mốc thời gian trong bảng `fact_orders` chia **Order Cycle Time** thành ba chặng; mỗi chặng thuộc trách nhiệm của một bên:

`Đặt hàng (purchase_ts)` → `Duyệt thanh toán (approved_ts)` → `Kho bàn giao cho hãng (carrier_handover_ts)` → `Khách nhận hàng (delivered_ts)`

| Chặng | Tên chặng | Khoảng thời gian | Bên chịu trách nhiệm |
| :-: | :--- | :--- | :--- |
| **Chặng 1** | Duyệt | `approved_ts` − `purchase_ts` | Sàn, cổng thanh toán |
| **Chặng 2** | Chuẩn bị & bàn giao | `carrier_handover_ts` − `approved_ts` | Kho của người bán |
| **Chặng 3** | Vận chuyển | `delivered_ts` − `carrier_handover_ts` | Đơn vị vận chuyển |

- **Order Cycle Time** = `ngày nhận hàng` − `ngày đặt hàng` = `duyệt` + `chuẩn bị & bàn giao` + `vận chuyển` *(tính bằng ngày lịch)*.
- **Lời hứa giao hàng:** Đúng ngày đã hứa (`promised_date`) + đủ món đã đặt (`ordered_qty`) → `On-Time Delivery`, `In-Full Rate`, `OTIF`.
- **Hạn bàn giao (`handover_deadline`):** Kho bàn giao ≤ hạn → bàn giao đúng hạn.
- **Ngày cam kết với khách (`promised_date`):** Nhận ≤ cam kết → giao đúng hạn.

### 1.3 Bốn chỉ tiêu và quy ước mẫu số

> `OTIF` = Đúng hạn **VÀ** đủ hàng. Mẫu số mỗi chỉ tiêu khác nhau; tính sai mẫu số là sai cả bài.

| Chỉ tiêu | Định nghĩa | Mẫu số |
| :--- | :--- | :--- |
| **Order Cycle Time** | Ngày nhận − ngày đặt *(đọc trung vị và trung bình)* | Đơn `delivered` có ngày giao |
| **On-Time Delivery %** | Ngày nhận ≤ `promised_date` | Đơn `delivered` có ngày giao |
| **In-Full Rate %** | Mọi dòng `delivered_qty = ordered_qty` | Đơn `delivered` + `unavailable` *(không tính `canceled`)* |
| **OTIF %** | Đúng hạn và đủ hàng | Đơn `delivered` có ngày giao + `unavailable` |

- **Ngưỡng tham chiếu:** OTIF ≥ 95% (dẫn đầu ≥ 98%) · Fill Rate 97–99%.

### 1.4 Mô hình sao được giao

Gồm **3 bảng fact** (`fact_orders` một dòng một đơn, `fact_order_lines` một dòng một dòng hàng, `fact_reviews` cho phần mở rộng) và **5 bảng dim** (`dim_customer`, `dim_seller`, `dim_product`, `dim_carrier`, `dim_date`).

- `fact_orders` nối **một – nhiều (lọc một chiều)** với:
  - `dim_customer` qua `customer_id`
  - `dim_seller` qua `seller_id` *(dòng `MULTI` = Nhiều kho)*
  - `dim_carrier` qua `carrier_id`
  - `dim_date` qua `purchase_date` *(Active)*; `delivered_date`, `promised_date` *(Inactive)*
- `fact_order_lines` nối với `fact_orders` qua `order_id` và nối với `dim_product` qua `product_id`.
- `fact_reviews` *(mở rộng)* nối với `fact_orders` qua `order_id` *(1 đơn có thể có nhiều đánh giá)*.

Đọc trang `Model_Overview` và `Model_Relationships`; sau khi nối, tự kiểm grain và khóa của hai bảng fact, các cột ngày và cột được phép trống.

---

## Bước 2. Power Query

### 2.1 Nạp dữ liệu

Tắt `Auto date/time`; chọn `Get data` › `Excel workbook`; chọn 8 bảng `tbl_fact_*` và `tbl_dim_*`; nhấn `Transform data`.

### 2.2 Các bước trên bảng `fact_orders`

| # | Thao tác (ribbon) | Kết quả |
| :-: | :--- | :--- |
| 1 | `Changed Type` | Kiểu Date/Time cho mốc thời gian, Date cho `promised_date` |
| 2 | `Filtered Rows` | Giữ đơn đặt trong phạm vi đã chọn |
| 3 | `Add Column` › `Date` › `Date Only` | `approved_date`, `handover_date` (`purchase_date`, `delivered_date` đã có sẵn) |
| 4 | `Merge Queries` + `Expand` | Thông tin cấp đơn từ `fact_order_lines` (số dòng, số kho, số dòng thiếu) |
| 5 | `Add Column` › `Date` › `Subtract Days` | `cycle_days`, `appr_days`, `hand_days`, `transit_days`, `promise_days` |
| 6 | `Conditional Column` | `is_delivered`, `is_on_time`, `is_in_full`, `handover_ok` *(xử lý ô trống trước)* |

### 2.3 Bảng `fact_order_lines`

Dùng `Reference` rồi `Group By` theo `order_id`: đếm dòng, `MAX` số lượng, `SUM` số dòng giao thiếu. Đếm số kho: `Remove Other Columns` (`order_id`, `seller_id`) → `Remove Duplicates` → `Group By` đếm dòng.

### 2.4 Bảng dim

Bang và vùng đã có trong `dim_customer` (nơi nhận) và `dim_seller` (kho). Chỉ cần đổi tên cột hiển thị, ví dụ `region_name` → `"Vùng khách hàng"` và `"Vùng kho"`, để hai cột vùng không lẫn nhau trên biểu đồ.

---

## Bước 3. Nối mô hình và EDA

### 3.1 Bảng ngày

`dim_date` có sẵn (`01/09/2016`–`31/12/2018`). `Mark as date table` theo cột `date`; sắp xếp `month_label` theo `year_month` (`Sort by column`).

### 3.2 Nối quan hệ

Nối đủ các quan hệ ở trang `Model_Relationships`: dim → fact một – nhiều, lọc một chiều; `purchase_date` active, `delivered_date` và `promised_date` inactive; `fact_order_lines` → `fact_orders` theo `order_id`. Chụp ảnh **Model view** nộp ở mốc 1.

### 3.3 Quy trình EDA trên Power BI

**Giai đoạn 1 – Nạp và kiểm tra dữ liệu:**
`Bước 0 · Cài đặt (Tắt Auto date/time, tắt tự nhận quan hệ)` → `Bước 1 · Nạp và nối (8 bảng tbl_fact_*, tbl_dim_*, Mark as date table)` → `Bước 2 · Power Query (Kiểu dữ liệu, lọc phạm vi, cột ngày, cột chặng, cờ)` → `Bước 3 · Đối chiếu (Bảng tự tính đặt cạnh QC_Summary)`

**Giai đoạn 2 – Khám phá dữ liệu trên trang nháp (sau khi khớp QC):**
1. **Trạng thái đơn:** Đơn nào vào mẫu số?
2. **Phạm vi thời gian:** Tháng nào thưa dữ liệu?
3. **Phân phối cycle time:** Trung vị khác trung bình?
4. **Theo vùng, theo tháng:** Khác biệt ở đâu?

> **Đầu ra mốc 1:** Ảnh Model view đã nối · Grain và khóa hai bảng fact · Bảng đối chiếu `QC_Summary` · Danh sách vấn đề dữ liệu · Cây vấn đề đã điền.

---

## Bước 4. DAX

### 4.1 Bẫy `BLANK = 0`

Trong DAX, `BLANK() = 0` là `TRUE`. Khi lọc cột cờ bằng `0`, thêm điều kiện `fact_orders[is_delivered] = 1`, nếu không tỷ lệ trễ theo nhóm sẽ phình to.

### 4.2 Khuôn tổng quát

```dax
Đếm có điều kiện  = CALCULATE(COUNTROWS(<bảng>), <cột cờ> = 1)
Tỷ lệ             = DIVIDE(<số đơn thỏa>, <mẫu số>)
Trung vị          = CALCULATE(MEDIAN(<cột số ngày>), <điều kiện>)
Đổi quan hệ ngày  = CALCULATE(<measure>, USERELATIONSHIP(<ngày>, <cột ngày khác>))
