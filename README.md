# PHÂN TÍCH CHUỖI CUNG ỨNG TMĐT CỦA VELA

**Chương trình:** AIVIETNAM – eDA Conquer 2026  
**Nhóm thực hiện:** eDA_Explorer  
**Thành viên:** Nguyễn Ngọc Kim Trâm | Đỗ Thu Thủy  

---

## Mục lục

1. [Problems & Analytical Questions](#1-problems--analytical-questions)
   - [Bối cảnh & vấn đề](#bối-cảnh--vấn-đề)
   - [Mục tiêu phân tích](#mục-tiêu-phân-tích)
   - [Câu hỏi phân tích](#câu-hỏi-phân-tích)
   - [Cây vấn đề](#cây-vấn-đề)
   - [Giả thuyết cần kiểm chứng](#giả-thuyết-cần-kiểm-chứng)
2. [Data & Preparation](#2-data--preparation)
   - [Dữ liệu & phạm vi](#dữ-liệu--phạm-vi)
   - [Mô hình quan hệ dữ liệu](#mô-hình-quan-hệ-dữ-liệu)
   - [Làm sạch dữ liệu](#làm-sạch-dữ-liệu)
3. [Metrics & Định nghĩa](#3-metrics--định-nghĩa)
   - [Phần A – KPIs](#phần-a--kpis)
   - [Phần B – Metrics](#phần-b--metrics)

---

## 1. Problems & Analytical Questions

### Bối cảnh & vấn đề

Vela Marketplace là sàn thương mại điện tử tại Brazil, kết nối khoảng 3.000 người bán với tệp khách hàng ở 27 bang. Mỗi đơn hàng giao dịch trên Vela đi qua ba chặng để đến tay khách hàng, bao gồm: đặt hàng, người bán chuẩn bị hàng tại kho và bàn giao cho đơn vị vận chuyển, hãng vận chuyển giao đến khách.

Đầu tháng 09/2018, tổng kết số đơn tám tháng đầu năm gấp 2,4 lần cùng kỳ năm 2017, tuy nhiên sàn nhận được phản hồi từ khách hàng về việc giao chậm, giao thiếu hàng tăng ở các đợt cao điểm. Để chuẩn bị cho mùa cao điểm Black Friday (23/11/2018), Giám đốc Vận hành cần biết Vela có đảm bảo việc giao hàng đúng hạn cho khách hàng trong thời gian này không? Nếu không, việc giao hàng hiện tại đang bị chậm ở khâu nào và Vela cần ưu tiên cải thiện điều gì trước (khu vực, kho, đơn vị vận chuyển...)?

### Mục tiêu phân tích

- Đánh giá và đo lường chất lượng chuỗi cung ứng giai đoạn 2017 & 2018.
- Xác định điểm nghẽn trong vòng đời đơn hàng.
- So sánh sự khác biệt giữa các khu vực, kho và đơn vị vận chuyển để xác định vấn đề cần ưu tiên cải thiện.

### Câu hỏi phân tích

1. **Câu hỏi 1:** Mùa cao điểm cuối năm, Vela có giữ được lời hứa giao hàng không? Nếu không đạt thì vì do giao trễ hay thiếu hàng? Cú sốc Black Friday 2017 có cảnh báo rủi ro gì cho cao điểm 2018?
2. **Câu hỏi 2:** Đơn hàng đang bị chậm ở chặng nào? Giao trễ là do vận hành chậm hay do đặt hàng cam kết quá sát thực tế?
3. **Câu hỏi 3:** Nên ưu tiên can thiệp vào khu vực và đơn vị vận chuyển nào trước? Trễ hạn đang tập trung ở tuyến liên vùng, khu vực nội địa hay ở hãng nào? Cước phí có tương xứng với tốc độ giao hàng không?
4. **Câu hỏi 4:** Những kho lớn nào đang chậm bàn giao và ngành hàng nào dễ hết hàng? Đơn nhiều kho hay kiện hàng cồng kềnh đang làm chậm tiến độ giao?
5. **Câu hỏi 5 (mở rộng):** Việc giao hàng trễ và thiếu hàng làm giảm điểm hài lòng khách hàng ra sao và ảnh hưởng đến doanh thu thế nào?

### Cây vấn đề

| # | Nhánh (câu hỏi cấp 1) | Mã | Câu hỏi cấp 2 | Chỉ tiêu / cách đo |
| :-: | :--- | :-: | :--- | :--- |
| 1 | Lời hứa có được giữ, theo thời gian? | 1.1 | OTIF, On-Time, In-Full, Order Cycle Time theo tháng so với chuẩn 95%? | OTIF %, On-Time %, In-Full %, Cycle Time (trung vị) |
| | | 1.2 | Tháng cao điểm (11–12/2017, 02–03/2018) khác tháng thường bao nhiêu? | Chênh lệch điểm % On-Time/OTIF; trung vị cycle time |
| 2 | Không đạt vì trễ hay vì thiếu hàng? | 2.1 | Phần OTIF hụt so với 95% đến từ On-Time hay In-Full? | On-Time %, In-Full %, OTIF % |
| | | 2.2 | Đơn trễ trễ bao nhiêu ngày? Đơn thiếu (`unavailable`) tập trung ở đâu? | Số ngày trễ; Line/Unit Fill Rate; số đơn `unavailable` |
| 3 | Đơn chậm ở khâu nào? | 3.1 | Chặng 1 – Duyệt thanh toán (đặt → duyệt) | Trung vị số ngày chặng 1 |
| | | 3.2 | Chặng 2 – Kho chuẩn bị & bàn giao (duyệt → bàn giao) | Trung vị chặng 2; Handover SLA % |
| | | 3.3 | Chặng 3 – Vận chuyển (bàn giao → khách nhận) | Trung vị chặng 3 |
| 4 | Khác biệt ở khu vực, kho, hãng nào? *(so trong cùng điều kiện, đủ cỡ mẫu)* | 4.1 | Khu vực nhận hàng: vùng, bang, thủ phủ/nội địa, nội vùng/liên vùng | On-Time %, trung vị chặng 3, số đơn |
| | | 4.2 | Kho: kho nào bàn giao trễ nhiều và ảnh hưởng lớn (kho ≥ 30 đơn) | Handover SLA %, số lần bàn giao trễ, % đóng góp lũy kế |
| | | 4.3 | Hãng vận chuyển: so trong cùng vùng nhận hàng | On-Time % theo hãng × vùng (ô ≥ 100 đơn) |

### Giả thuyết cần kiểm chứng

| Mã | Giả thuyết | Nhánh | Cách kiểm chứng (Power BI) | Kết quả sơ bộ (Python, đơn `delivered` 01/2017–08/2018) | Ghi chú | Sơ bộ |
| :-: | :--- | :-: | :--- | :--- | :--- | :-: |
| **H1** | OTIF không đạt chủ yếu do giao trễ, không phải do giao thiếu. | 2.1, 2.2 | So On-Time % và In-Full % theo tháng; tính phần hụt so với 95% của từng chỉ tiêu. | In-Full 98,8% (ổn định 98–99%/tháng); On-Time 93,2% (thấp nhất 81% ở 03/2018); OTIF 92,1%. | Mẫu số In-Full/OTIF = `delivered` + `unavailable` (theo `KPI_Definitions`). | **Đúng** |
| **H2** | Vào cao điểm, chặng vận chuyển kéo dài là nguyên nhân chính gây trễ; kho bàn giao trễ là nguyên nhân phụ. | 1.2, 3 | Trung vị từng chặng theo tháng; % đơn trễ khi kho bàn giao trễ vs đúng hạn. | On-Time: tháng thường 95,7% vs cao điểm 86,5%. Trung vị chặng 3: 7 → 10 ngày; chặng 2 gần như không đổi (1–3 ngày). Kho bàn giao trễ: 8,1% → 11,1%. Đơn bàn giao trễ có tỷ lệ giao trễ 21,1% (đúng hạn: 5,4%), nhưng chỉ chiếm 27,7% số đơn trễ. | Tháng cao điểm = 11/2017, 12/2017, 02/2018, 03/2018 (nhóm tự định nghĩa theo OTIF thấp, cần ghi rõ). | **Đúng** |
| **H3** | Khách ở vùng Bắc (N) và Đông Bắc (NE) bị giao trễ nhiều hơn rõ rệt, kể cả khi cùng hãng. | 4.1 | On-Time % theo vùng nhận hàng; ma trận vùng × hãng. | On-Time: NE 87,2%, N 91,4%, SE 93,9%. Trung vị chặng 3: NE 14, N 16, SE 6 ngày. Ở NE mọi hãng đều thấp (85,5–90,8%). | Vấn đề nằm ở tuyến/vùng, không riêng một hãng. Vùng N chỉ ~1.800 đơn → đọc kèm cỡ mẫu. | **Đúng (NE)** |
| **H4** | Hiệu suất hãng khác nhau ngay trong cùng vùng; C01 PAC và C05 kém nhất. | 4.3 | On-Time % hãng trong cùng vùng nhận hàng, chỉ lấy ô ≥ 100 đơn. | SE: C05 91,4%, C01 93,1% vs C02 SEDEX 95,3%. NE: C01 85,5% vs C02 90,8%. C01 chiếm ~49% số đơn; C05 có Handover SLA thấp nhất (86%). | C05 chỉ phục vụ Nam & Đông Nam, nên chỉ so trong 2 vùng này. | **Đúng** |
| **H5** | *(Dự phòng)* Một nhóm nhỏ kho gây ra phần lớn số lần bàn giao trễ. | 4.2 | Pareto số lần bàn giao trễ theo kho (bỏ `seller_id = MULTI`; kho ≥ 30 đơn). | 10% số kho chiếm 77% số lần bàn giao trễ; top 20 kho: 13% số đơn nhưng 25% số lần bàn giao trễ. | Ứng viên cho hành động cụ thể trước Black Friday. | **Đúng** |

---

## 2. Data & Preparation

### Dữ liệu & phạm vi

**Bảng 1. Phạm vi dữ liệu phân tích**

| Hạng mục | Nội dung |
| :--- | :--- |
| **Phạm vi thời gian** | Đơn đặt từ 01/2017 đến 08/2018 |
| **Phạm vi địa lý** | 27 bang của Brazil |
| **Số bảng** | 3 bảng fact (`fact_orders`, `fact_order_lines`, `fact_reviews`)<br>5 bảng dim (`dim_customer`, `dim_seller`, `dim_product`, `dim_carrier`, `dim_date`) |
| **Đơn vị tiền** | BRL (Real Brazil) |
| **Định dạng ngày** | `dd/mm/yyyy` |

**Bảng 2. Tổng quan bảng dữ liệu**

| Bảng | Vai trò | Một dòng đại diện cho | Khóa | Số dòng |
| :--- | :--- | :--- | :--- | --: |
| `fact_orders` | Fact | 1 đơn hàng | `order_id` | 99.441 |
| `fact_order_lines` | Fact | 1 dòng hàng (1 sản phẩm của 1 kho trong đơn) | `order_id` + `line_no` | 102.425 |
| `fact_reviews` | Fact (mở rộng) | 1 phiếu đánh giá của khách | Không có khóa duy nhất | 99.224 |
| `dim_customer` | Dim | 1 `customer_id` | `customer_id` | 99.441 |
| `dim_seller` | Dim | 1 người bán = 1 kho xuất hàng | `seller_id` | 3.096 |
| `dim_product` | Dim | 1 sản phẩm | `product_id` | 32.951 |
| `dim_carrier` | Dim | 1 đơn vị vận chuyển | `carrier_id` | 5 |
| `dim_date` | Dim | 1 ngày lịch | `date` | 852 |

### Mô hình quan hệ dữ liệu

Mô hình quan hệ gồm 7 quan hệ hoạt động và 2 quan hệ không hoạt động.

<!-- Chèn ảnh sơ đồ Data Model vào đây bằng cách kéo thả ảnh trực tiếp vào khung Edit của GitHub -->
![Data Model](images/data_model.png)

**Bảng 3. 10 quan hệ được xác lập giữa các bảng**

| # | Từ (phía nhiều) | Đến (phía một) | Trạng thái | Ghi chú |
| :-: | :--- | :--- | :-: | :--- |
| 1 | `fact_orders[customer_id]` | `dim_customer[customer_id]` | Active | |
| 2 | `fact_orders[seller_id]` | `dim_seller[seller_id]` | Active | Đơn nhiều kho nối vào dòng `MULTI` ("Nhiều kho") |
| 3 | `fact_orders[carrier_id]` | `dim_carrier[carrier_id]` | Active | |
| 4 | `fact_orders[purchase_date]` | `dim_date[date]` | Active | Mặc định gắn đơn vào ngày đặt hàng |
| 5 | `fact_orders[delivered_date]` | `dim_date[date]` | Inactive | Bật khi cần bằng `USERELATIONSHIP` |
| 6 | `fact_orders[promised_date]` | `dim_date[date]` | Inactive | Bật khi cần bằng `USERELATIONSHIP` |
| 7 | `fact_order_lines[order_id]` | `fact_orders[order_id]` | Active | Dòng hàng thuộc về đơn |
| 8 | `fact_order_lines[product_id]` | `dim_product[product_id]` | Active | |
| 9 | `fact_reviews[order_id]` | `fact_orders[order_id]` | Active | Chỉ cần khi làm phần mở rộng |
| 10 | `fact_order_lines[seller_id]` | `dim_seller[seller_id]` | Active | |

### Làm sạch dữ liệu

#### Phần A – Nhật ký vấn đề dữ liệu & cách xử lý

| Mã | Bảng | Cột | Vấn đề phát hiện | Cách xử lý | Lý do | Ảnh hưởng tới KPI |
| :-: | :--- | :--- | :--- | :--- | :--- | :--- |
| **D01** | `fact_orders` | `purchase_date` | Ngoài phạm vi phân tích: 2016 rất ít đơn, trống 11/2016; 09–10/2018 dữ liệu chưa hoàn tất | Giữ trong model; thêm `dim_date[is_in_scope]` (M15) và đặt filter cấp report = 1 | So sánh theo tháng công bằng, không bị méo bởi tháng thiếu dữ liệu | Tất cả KPI (còn 99.092 đơn) |
| **D02** | `fact_orders` | `delivered_ts` / `order_status` | Đơn `delivered` nhưng trống ngày giao | `is_delivered = 0` (M20) → loại khỏi mẫu số On-Time, OTIF | Không xác định được đúng hạn hay trễ | Mẫu số `# Delivered` 96.203 (thay vì 96.211) |
| **D03** | `fact_orders` | `delivered_ts` / `order_status` | Đơn chưa `delivered` nhưng có ngày giao | Giữ `order_status` làm chuẩn, không tính là đã giao | Trạng thái là nguồn sự thật theo README | Không đáng kể |
| **D04** | `fact_orders` | `carrier_handover_ts`, `approved_ts` | Bàn giao trước khi duyệt (chặng 2 âm); 161 đơn bàn giao trước cả lúc đặt | `is_stage_valid = 0` (M26) → loại khi tính thời gian chặng; VẪN giữ trong On-Time/OTIF | Mốc thời gian sai không làm sai kết quả giao đúng hạn (chỉ dùng purchase/delivered/promised) | K06, K07: loại 705 đơn `delivered` trong phạm vi |
| **D05** | `fact_orders` | `delivered_ts`, `carrier_handover_ts` | Giao trước khi bàn giao (chặng 3 âm) | Gộp vào `is_stage_valid = 0` như D04 | Như D04 | K06, K07 |
| **D06** | `fact_orders` | `approved_ts` | Trống ngày duyệt (`canceled` 141, `delivered` 14, `created` 5) | Giữ `null`; chặng 1 và 2 = `null` → `is_stage_valid = 0` | Không suy diễn ngày duyệt | K06, K07 |
| **D07** | `fact_orders` | `carrier_id` | Trống hãng: đơn chưa bàn giao (1.781) và 2 đơn `delivered` | Giữ; khi phân tích theo hãng lọc `carrier_id` không trống | Không gán sai hãng | K15 (theo hãng) |
| **D08** | `fact_orders` | `seller_id`, `n_warehouses`, `handover_deadline` | Đơn không có dòng hàng (`unavailable` 603, `canceled` 164, khác 8) | Giữ; `is_in_full = 0` khi Merge trả `null` (M34) | Đơn `unavailable` không có dòng = không giao đủ – đúng nghĩa In-Full | K01, K03 |
| **D09** | `fact_orders` | `seller_id` | Đơn từ nhiều kho (`MULTI`) không quy được trách nhiệm cho 1 kho | `is_single_warehouse` (M27) = 0 → loại khi so sánh kho; giữ ở KPI tổng | Không đổ lỗi sai kho | K08, K15, K16 (theo kho) |
| **D10** | `fact_orders` | `handover_deadline` | Hạn bàn giao năm 2020 (ngoại lai) – 1 đơn `delivered` | Giữ; ghi chú trong báo cáo (ảnh hưởng < 0,01%) | Quá ít để thay đổi kết quả | K08 không đáng kể |
| **D11** | `fact_orders` | `delivered_date` | Cycle time rất dài (> 60 ngày, max 210) | Giữ; đọc trung vị thay cho trung bình (K05, K06) | Đơn trễ thật, là một phần vấn đề cần phản ánh | K05, K06 |
| **D12** | `fact_order_lines` | `delivered_qty` | Trống ở đơn chưa hoàn tất (`shipped`, `invoiced`, `processing`…) | `line_full = 0` (M33); các đơn này không thuộc mẫu số In-Full (`in_otif_base = 0`) | Đơn chưa kết thúc không đánh giá In-Full | Không ảnh hưởng K03 |
| **D13** | `dim_product` | `category`, `category_group` | Trống ngành hàng | Replace `null` → `"Chưa phân loại"` | Giữ sản phẩm khi lọc theo ngành | Lát cắt theo ngành |
| **D14** | `dim_product` | `weight_g`, kích thước | Trống 2 sản phẩm; 4 sản phẩm nặng 0 g | Giữ nguyên; không dùng trong KPI chính | Ngoài phạm vi câu hỏi | Không |
| **D15** | `dim_seller` | `seller_id = MULTI` | Dòng giả "Nhiều kho" trong dim; `region_code = MULTI` | Giữ để quan hệ không lỗi; lọc bỏ khi phân tích vùng kho | Toàn vẹn khóa ngoại | Lát cắt vùng kho |
| **D16** | `fact_reviews` | `review_id`, `order_id` | `review_id` lặp 814; 551 dòng thuộc đơn có nhiều phiếu | Ngoài phạm vi chính; nếu dùng: trung bình điểm theo đơn | Tránh đếm trùng | Phần mở rộng |

#### Phần B – Các bước Power Query theo bảng

| Bước | Bảng | Thao tác | Chi tiết | Ghi chú kiểm tra |
| :-: | :--- | :--- | :--- | :--- |
| **P01** | Tất cả | Nạp nguồn | `Get Data` → Excel → `Vela_P1_Dataset.xlsx`; chọn 8 sheet `fact_`/`dim_` (không nạp sheet tham khảo) | Số dòng khớp `QC_Summary` |
| **P02** | Tất cả | Đổi kiểu dữ liệu | `*_ts` → Date/Time; `purchase_date`, `delivered_date`, `promised_date`, `dim_date[date]` → Date; `qty`, `n_warehouses`, `review_score` → Whole Number; `unit_price`, `freight_value` → Decimal; khóa → Text | Không có lỗi kiểu (`Column quality = 0% Error`) |
| **P03** | `fact_order_lines` | Add column: `line_full` | Conditional column `delivered_qty = ordered_qty` | Σ `ordered_qty` 112.650; Σ `delivered_qty` 109.566 |
| **P04** | `lines_agg` *(Reference `fact_order_lines`)* | Group By | `order_id`: `Min(line_full)` → `is_in_full`; Count rows → `n_lines`; Sum `ordered_qty` / `delivered_qty`. Tắt `Enable load` | Bằng số đơn có dòng hàng |
| **P05** | `fact_orders` | Add column: ngày | `approved_date`, `handover_date` (`Date.From`) | |
| **P06** | `fact_orders` | Add column: chặng | `stage1_days`, `stage2_days`, `stage3_days`, `cycle_days`, `promised_days`, `late_days` (`Duration.Days`) | Giá trị âm giữ nguyên, xử lý ở P09 |
| **P07** | `fact_orders` | Merge Queries | Left Outer với `lines_agg` theo `order_id`; Expand `is_in_full` (và `n_lines`); Replace `null` → 0 | Số dòng không đổi sau Merge (không nhân bản) |
| **P08** | `fact_orders` | Add column: cờ kết quả | `is_delivered`, `is_on_time`, `is_late`, `is_unavailable`, `in_otif_base`, `is_otif` | Trong phạm vi: `# Delivered` 96.203; `# OTIF Base` 96.805 |
| **P09** | `fact_orders` | Add column: cờ chất lượng & phạm vi phân tích | `is_handed_over`, `is_handover_on_time`, `is_stage_valid`, `is_single_warehouse` | Trong phạm vi: 705 đơn `delivered` có `is_stage_valid = 0` |
| **P10** | `dim_customer` | Add column | `city_type`: `"Thủ phủ"` / `"Nội địa"` | |
| **P11** | `dim_product` | Replace values | `category`, `category_group`: `null` → `"Chưa phân loại"` | |
| **P12** | `dim_date` | Add column | `is_in_scope`, `is_peak_month`, `period_type` (`"Cao điểm"`/`"Thường"`) | |
| **P13** | Model | Quan hệ & thiết lập | Tạo 9 quan hệ theo `1. Data_Overview`; Mark `dim_date` as date table; `month_label` Sort by `year_month`; ẩn cột khóa ở fact | Không có quan hệ nhiều–nhiều |
| **P14** | Model | DAX | Cột `is_intra_region` (M28); measure cơ sở M30–M41; KPI K01–K16 | Đối chiếu với cột "Giá trị kiểm tra" ở `3. Metrics` |
| **P15** | Report | Filter cấp report | `dim_date[is_in_scope] = 1` | Card `# Orders` = 99.092 |

#### Phần C – Đối soát sau xử lý (trong phạm vi 01/2017–08/2018)

| # | Chỉ số | Định nghĩa | Dùng làm mẫu số cho |
| :-: | :--- | :--- | :--- |
| 1 | Tổng đơn trong phạm vi | Đơn đặt 01/01/2017–31/08/2018 | `# Orders` |
| 2 | Đơn đã giao hợp lệ | `is_delivered = 1` | On-Time %, Cycle Time |
| 3 | Đơn `unavailable` | `is_unavailable = 1` | — |
| 4 | Mẫu số OTIF / In-Full | `in_otif_base = 1` (2 + 3) | OTIF %, In-Full %, Fill Rate |
| 5 | Đơn `delivered` có mốc chặng hợp lệ | `is_delivered = 1` và `is_stage_valid = 1` | Thời gian chặng, tỷ trọng chặng |
| 6 | Đơn `delivered` quy được cho 1 kho | `is_delivered = 1` và `is_single_warehouse = 1` | So sánh kho |
| 7 | Đơn loại khỏi phạm vi | Ngoài 01/2017–08/2018 | — |

---

## 3. Metrics & Định nghĩa

### Phần A – KPIs

| Mã | KPI | Nhánh câu hỏi | Giả thuyết | Định nghĩa | Công thức (từ Metrics) |
| :-: | :--- | :-: | :-: | :--- | :--- |
| **K01** | OTIF % | 1.1, 2.1 | H1, H2 | Tỷ lệ đơn vừa đúng hạn vừa đủ hàng | `# OTIF ÷ # OTIF Base` (M35 ÷ M30) |
| **K02** | On-Time Delivery % | 1.1, 2.1, 4.x | H1–H4 | Tỷ lệ đơn đã giao không muộn hơn `promised_date` | `# On-Time ÷ # Delivered` (M31 ÷ M30) |
| **K03** | In-Full Rate % | 2.1 | H1 | Tỷ lệ đơn giao đủ mọi dòng hàng (đơn `unavailable` = không đủ) | `# In-Full ÷ # OTIF Base` (M35 ÷ M30) |
| **K04** | OTIF gap vs chuẩn | 1.1 | H1 | Khoảng cách OTIF so với 95% | `(K01 − 95%) × 100` |
| **K05** | Order Cycle Time (trung vị) | 1.1 | H2 | Số ngày từ đặt đến nhận, đơn đã giao | `MEDIAN(cycle_days M10)` với `is_delivered = 1` (M20) |
| **K06** | Thời gian từng chặng (trung vị) | 3.1–3.3 | H2 | Trung vị số ngày của chặng 1, 2, 3 | `MEDIAN(M07/M08/M09)` với `M20 = 1` và `M26 = 1` |
| **K07** | Tỷ trọng chặng trong cycle time | 3 | H2 | Phần trăm thời gian mỗi chặng chiếm trong tổng (dùng trung bình vì trung vị không cộng được) | `M40_3 ÷ (M40_1 + M40_2 + M40_3)` |
| **K08** | Handover SLA % | 3.2, 4.2 | H2, H5 | Tỷ lệ đơn kho bàn giao cho hãng đúng hạn | `# Handover On-Time ÷ # Handed Over` (M36) |
| **K09** | Tỷ lệ trễ theo tình trạng bàn giao | 3.2 | H2 | % đơn giao trễ, tách nhóm kho bàn giao trễ vs đúng hạn | `# Late ÷ # Delivered` (M31 ÷ M30), lọc `is_handover_on_time = 0 / = 1` (M23) |
| **K10** | % đơn trễ do kho bàn giao trễ | 3.2 | H2 | Trong các đơn giao trễ, bao nhiêu % có bàn giao trễ | `# Late` có bàn giao trễ (M31 lọc `M23 = 0`) ÷ `# Late` (M31) |
| **K11** | Số ngày trễ (trung vị) | 2.2 | H1 | Mức độ trễ của đơn giao trễ | `MEDIAN(late_days M12)` với `is_late = 1` (M22) |
| **K12** | Line Fill Rate | 2.2 | H1 | Tỷ lệ dòng hàng giao đủ (đơn đã hoàn tất) | `# Lines Full ÷ # Lines Completed` (M38) |
| **K13** | Unit Fill Rate | 2.2 | H1 | Tỷ lệ đơn vị hàng được giao (đơn đã hoàn tất) | `Delivered Qty ÷ Ordered Qty Completed` (M41) |
| **K14** | Chênh On-Time cao điểm vs thường | 1.2 | H2 | On-Time % tháng cao điểm − tháng thường | `K02 (M16 = 1) − K02 (M16 = 0)` |
| **K15** | On-Time % đủ cỡ mẫu | 4.1, 4.3 | H3, H4 | On-Time % chỉ hiển thị khi ô có đủ đơn (so sánh công bằng) | `K02` nếu `# Delivered` (M30) ≥ ngưỡng |
| **K16** | Tỷ trọng lũy kế bàn giao trễ theo kho (Pareto) | 4.2 | H5 | % lũy kế số lần bàn giao trễ khi xếp kho từ trễ nhiều → ít | `# Late Handover` (M36) lũy kế ÷ tổng |

### Phần B – Metrics

| Mã | Metric | Nhóm | Bảng | Nơi tạo | Logic |
| :-: | :--- | :--- | :--- | :--- | :--- |
| **M01** | `approved_date` | B1. Cột ngày | `fact_orders` | Power Query | Bỏ giờ của `approved_ts` |
| **M02** | `handover_date` | B1. Cột ngày | `fact_orders` | Power Query | Bỏ giờ của `carrier_handover_ts` |
| **M03** | `purchase_date`, `delivered_date`, `promised_date` *(có sẵn)* | B1. Cột ngày | `fact_orders` | — | Dùng trực tiếp, đã khớp với cột `_ts` |
| **M07** | `stage1_days` | B2. Cột chặng (số ngày) | `fact_orders` | Power Query | Chặng 1: duyệt − đặt |
| **M08** | `stage2_days` | B2. Cột chặng (số ngày) | `fact_orders` | Power Query | Chặng 2: bàn giao − duyệt (trách nhiệm kho) |
| **M09** | `stage3_days` | B2. Cột chặng (số ngày) | `fact_orders` | Power Query | Chặng 3: nhận − bàn giao (trách nhiệm hãng) |
| **M10** | `cycle_days` | B2. Cột chặng (số ngày) | `fact_orders` | Power Query | Order Cycle Time: nhận − đặt |
| **M11** | `promised_days` | B2. Cột chặng (số ngày) | `fact_orders` | Power Query | Thời gian cam kết: `promised` − đặt |
| **M12** | `late_days` | B2. Cột chặng (số ngày) | `fact_orders` | Power Query | Số ngày trễ, chỉ đơn trễ |
| **M20** | `is_delivered` | B3. Cột cờ (flag) | `fact_orders` | Power Query | Đơn đã giao VÀ có ngày giao |
| **M21** | `is_on_time` | B3. Cột cờ (flag) | `fact_orders` | Power Query | Đã giao và `delivered_date ≤ promised_date` |
| **M22** | `is_late` | B3. Cột cờ (flag) | `fact_orders` | Power Query | Đơn đã giao nhưng trễ hạn |
| **M23** | `is_handed_over` / `is_handover_on_time` | B3. Cột cờ (flag) | `fact_orders` | Power Query | Đã bàn giao; bàn giao ≤ `handover_deadline` |
| **M24** | `is_unavailable` / `in_otif_base` | B3. Cột cờ (flag) | `fact_orders` | Power Query | Đơn hết hàng; đơn thuộc mẫu số OTIF/In-Full |
| **M25** | `is_otif` | B3. Cột cờ (flag) | `fact_orders` | Power Query | Vừa đúng hạn vừa đủ hàng |
| **M26** | `is_stage_valid` | B3. Cột cờ (flag) | `fact_orders` | Power Query | Cả 3 chặng không âm (mốc thời gian hợp lệ) |
| **M27** | `is_single_warehouse` | B3. Cột cờ (flag) | `fact_orders` | Power Query | Đơn 1 kho (quy được cho kho) |
| **M28** | `is_intra_region` | B3. Cột cờ (flag) | `fact_orders` | DAX column | Kho và khách cùng vùng |
| **M33** | `line_full` | B4. Gộp dòng hàng | `fact_order_lines` | Power Query | Dòng giao đủ số lượng |
| **M34** | `is_in_full` (cấp đơn) | B4. Gộp dòng hàng | `fact_orders` | Power Query (Group By + Merge) | Đơn đủ hàng khi MỌI dòng `line_full = 1` |
| **M30** | `# Orders` / `# Delivered` / `# Unavailable` / `# OTIF Base` | B5. Measure cơ sở | `fact_orders` | DAX measure | Đếm đơn theo cờ |
| **M31** | `# On-Time` / `# Late` | B5. Measure cơ sở | `fact_orders` | DAX measure | Đếm đơn đúng hạn / trễ |
| **M35** | `# In-Full` / `# OTIF` | B5. Measure cơ sở | `fact_orders` | DAX measure | Đếm đơn đủ hàng / OTIF |
| **M36** | `# Handed Over` / `# Handover On-Time` / `# Late Handover` | B5. Measure cơ sở | `fact_orders` | DAX measure | Đếm đơn đã bàn giao, đúng hạn, trễ |
| **M38** | `# Lines Completed` / `# Lines Full` | B5. Measure cơ sở | `fact_order_lines` | DAX measure | Đếm dòng của đơn đã hoàn tất |
| **M40** | `Avg Stage 1/2/3` | B5. Measure cơ sở | `fact_orders` | DAX measure | Trung bình từng chặng (để tính tỷ trọng) |
| **M41** | `Ordered` / `Delivered Qty Completed` | B5. Measure cơ sở | `fact_order_lines` | DAX measure | Tổng số lượng của đơn đã hoàn tất |
| **M15** | `is_in_scope` | B6. Cột bổ sung cho dim | `dim_date` | Power Query | Ngày thuộc phạm vi 01/2017–08/2018 |
| **M16** | `is_peak_month` / `period_type` | B6. Cột bổ sung cho dim | `dim_date` | Power Query | Tháng cao điểm 11–12/2017, 02–03/2018 |
| **M17** | `is_capital` / `city_type` | B6. Cột bổ sung cho dim | `dim_customer` | Power Query | Giao tới thủ phủ hay nội địa |
