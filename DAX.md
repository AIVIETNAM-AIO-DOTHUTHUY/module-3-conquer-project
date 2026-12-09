# PHỤ LỤC: TỪ ĐIỂN CHỈ SỐ & CÔNG THỨC DAX – VELA SUPPLY CHAIN

Tài liệu tổng hợp toàn bộ 39 chỉ số (measures), công thức DAX và số đối chiếu trong phạm vi phân tích (`01/2017–08/2018`) của dự án chuỗi cung ứng TMĐT Vela.

| STT | Chỉ số (Metric) | Giải thích chỉ số | Công thức DAX | Số đối chiếu |
| :-: | :--- | :--- | :--- | :--- |
| 1 | `# Orders` | Số đơn đặt trong phạm vi | `COUNTROWS ( fact_orders )` | 99.092 (toàn file 99.441) |
| 2 | `# Delivered` | Đơn đã giao có ngày giao; mẫu số On-Time và Cycle Time | `CALCULATE ( COUNTROWS ( fact_orders ), fact_orders[is_delivered] = 1 )` | 96.203 |
| 3 | `# OTIF Base` | Đơn đã giao có ngày giao cộng đơn unavailable; mẫu số In-Full và OTIF | `CALCULATE ( COUNTROWS ( fact_orders ), fact_orders[in_otif_base] = 1 )` | 96.805 |
| 4 | `# On-Time` | Đơn đã giao không muộn hơn ngày cam kết | `CALCULATE ( COUNTROWS ( fact_orders ), fact_orders[is_on_time] = 1 )` | 89.672 |
| 5 | `# Late` | Đơn đã giao sau ngày cam kết | `CALCULATE ( COUNTROWS ( fact_orders ), fact_orders[is_late] = 1 )` | 6.531 |
| 6 | `# In-Full` | Đơn trong mẫu số có mọi dòng giao đủ | `CALCULATE ( COUNTROWS ( fact_orders ), fact_orders[is_in_full] = 1 )` | 95.609 |
| 7 | `# OTIF` | Đơn vừa đúng hạn vừa đủ hàng | `CALCULATE ( COUNTROWS ( fact_orders ), fact_orders[is_otif] = 1 )` | 89.119 |
| 8 | `# Not OTIF` | Đơn trong mẫu số không đạt OTIF | `[# OTIF Base] - [# OTIF]` | 7.686 |
| 9 | `# Chỉ trễ` | Nhánh 1 tầng 2: trễ nhưng đủ hàng | `COUNTROWS ( FILTER ( fact_orders, fact_orders[is_delivered] = 1 && fact_orders[is_on_time] == 0 && fact_orders[is_in_full] == 1 ) )` | 6.490 |
| 10 | `# Vừa trễ vừa thiếu` | Nhánh 2 tầng 2 | `COUNTROWS ( FILTER ( fact_orders, fact_orders[is_delivered] = 1 && fact_orders[is_on_time] == 0 && fact_orders[is_in_full] == 0 ) )` | 41 |
| 11 | `# Chỉ thiếu` | Nhánh 3 tầng 2: đúng hạn nhưng thiếu, hoặc unavailable | `COUNTROWS ( FILTER ( fact_orders, OR ( fact_orders[is_on_time] == 1 && fact_orders[is_in_full] == 0, fact_orders[is_unavailable] = 1 ) ) )` | 1.155 (gồm 602 unavailable) |
| 12 | `On-Time %` | Tỷ lệ đơn đã giao đúng hạn | `DIVIDE ( [# On-Time], [# Delivered] )` | 93,2% |
| 13 | `In-Full %` | Tỷ lệ đơn giao đủ hàng; unavailable tính là thiếu | `DIVIDE ( [# In-Full], [# OTIF Base] )` | 98,8% |
| 14 | `OTIF %` | Tỷ lệ đơn vừa đúng hạn vừa đủ hàng; chuẩn ≥ 95% | `DIVIDE ( [# OTIF], [# OTIF Base] )` | 92,1% |
| 15 | `OTIF Gap (điểm %)` | Khoảng cách OTIF so với chuẩn 95% | `( [OTIF %] - [Chuẩn OTIF] ) * 100` | −2,9 |
| 16 | `Tỷ lệ trễ %` | Tỷ lệ đơn đã giao bị trễ | `DIVIDE ( [# Late], [# Delivered] )` | 6,8% |
| 17 | `# Handed Over` | Đơn đã được kho bàn giao cho hãng | `CALCULATE ( COUNTROWS ( fact_orders ), fact_orders[is_handed_over] = 1 )` | 97.376 |
| 18 | `# Handover On-Time` | Đơn bàn giao không muộn hơn hạn | `CALCULATE ( COUNTROWS ( fact_orders ), fact_orders[is_handover_on_time] = 1 )` | 88.657 |
| 19 | `# Late Handover` | Đơn bàn giao quá hạn | `COUNTROWS ( FILTER ( fact_orders, fact_orders[is_handover_on_time] == 0 ) )` | 8.719 |
| 20 | `Handover SLA %` | Tỷ lệ bàn giao đúng hạn; chỉ tiêu của kho | `DIVIDE ( [# Handover On-Time], [# Handed Over] )` | 91,0% |
| 21 | `Cycle Time trung vị` | Số ngày từ đặt đến nhận của đơn điển hình | `CALCULATE ( MEDIAN ( fact_orders[cycle_days] ), fact_orders[is_delivered] = 1 )` | 10 ngày |
| 22 | `Cycle Time trung bình` | Dùng để thấy đuôi dài; luôn đọc cùng trung vị | `CALCULATE ( AVERAGE ( fact_orders[cycle_days] ), fact_orders[is_delivered] = 1 )` | 12,5 ngày |
| 23 | `Cam kết trung vị` | Số ngày sàn hứa với khách | `CALCULATE ( MEDIAN ( fact_orders[promised_days] ), fact_orders[is_delivered] = 1 )` | 24 ngày (01/2017: 40; 08/2018: 14) |
| 24 | `Đệm cam kết trung vị` | Số ngày dư giữa lời hứa và thời gian giao thật | `MEDIANX ( FILTER ( fact_orders, fact_orders[is_delivered] = 1 ), fact_orders[promised_days] - fact_orders[cycle_days] )` | 12 ngày (08/2018: 7) |
| 25 | `TB Duyệt / TB Bàn giao / TB Vận chuyển` | Số ngày trung bình từng chặng, đơn có mốc hợp lệ | `CALCULATE ( AVERAGE ( fact_orders[stage3_days] ), fact_orders[is_stage_valid] = 1 )` *(đổi stage1/2/3)* | 0,5 / 2,7 / 9,3 ngày |
| 26 | `TV Vận chuyển` | Trung vị chặng vận chuyển; chỉ tiêu của hãng | `CALCULATE ( MEDIAN ( fact_orders[stage3_days] ), fact_orders[is_stage_valid] = 1 )` | 7 ngày |
| 27 | `Tỷ trọng Vận chuyển %` | Phần thời gian giao nằm ở chặng vận chuyển | `DIVIDE ( [TB Vận chuyển], [TB Duyệt] + [TB Bàn giao] + [TB Vận chuyển] )` | 74,4% |
| 28 | `Tỷ lệ trễ % theo tình trạng bàn giao` | Tỷ lệ trễ khi kho bàn giao trễ so với đúng hạn | `[Tỷ lệ trễ %]` cắt theo `fact_orders[handover_status]` | Trễ 21,1% / đúng hạn 5,4% |
| 29 | `On-Time % (ô ≥ 100 đơn)` | On-Time chỉ hiện khi ô đủ cỡ mẫu | `IF ( [# Delivered] >= 100, [On-Time %] )` | NE × C01 85,5%; NE × C02 90,8% |
| 30 | `On-Time % Thường / 11–12/2017 / Tuần BF` | On-Time theo giai đoạn định nghĩa bằng số đơn và sự kiện | `CALCULATE ( [On-Time %], REMOVEFILTERS ( dim_date ), dim_date[period_type] = "Thường" )` *(đổi điều kiện)* | 95,8% / 89,7% / 83,0% (4.255 đơn) |
| 31 | `Chênh cao điểm vs thường (điểm %)` | Mức giảm On-Time khi vào cao điểm 11–12/2017 | `( [On-Time % 11–12/2017] - [On-Time % Thường] ) * 100` | −6,1 |
| 32 | `Cước / đơn (BRL)` | Cước trung bình mỗi đơn | `DIVIDE ( SUM ( fact_order_lines[freight_value] ), DISTINCTCOUNT ( fact_order_lines[order_id] ) )` | 22,82 BRL |
| 33 | `Cước / giá trị hàng %` | Cước so với giá trị hàng | `DIVIDE ( SUM ( fact_order_lines[freight_value] ), SUMX ( fact_order_lines, fact_order_lines[unit_price] * fact_order_lines[ordered_qty] ) )` | 16,6% |
| 34 | `Pareto % lũy kế (kho)` | % lũy kế số lần bàn giao trễ khi xếp kho từ nhiều đến ít | Xem Bước 4, thư mục 5 | 10% kho đầu khoảng 55% (kho ≥ 30 đơn) |
| 35 | `Điểm đánh giá TB` | Điểm hài lòng trung bình, tính theo đơn để tránh đếm trùng | `AVERAGEX ( VALUES ( fact_reviews[order_id] ), CALCULATE ( AVERAGE ( fact_reviews[review_score] ) ) )` | 4,09 |
| 36 | `Δ OTIF (điểm %)` | Thay đổi OTIF so với tháng trước | `IF ( NOT ISBLANK ( [OTIF % tháng trước] ), ( [OTIF %] - [OTIF % tháng trước] ) * 100 )` | 04/2018: +14,5; 08/2018: −2,7 |
| 37 | `Xu hướng OTIF` | Mũi tên ▲ ▼ ▶ theo Δ, bỏ qua thay đổi dưới 0,5 điểm % | Xem Bước 11.2 | 04/2018: ▲; 08/2018: ▼ |
| 38 | `Trạng thái OTIF` | Nhãn Đạt / Cảnh báo / Nghiêm trọng theo ngưỡng 95% và 90% | Xem Bước 11.2 | Cả kỳ: Cảnh báo; 03/2018: Nghiêm trọng (80,3%) |
| 39 | `Số tháng dưới chuẩn OTIF` | Đếm tháng có OTIF < 95% | `COUNTROWS ( FILTER ( VALUES ( dim_date[year_month] ), [OTIF %] < [Ngưỡng Đạt OTIF] ) )` | 13 / 20 tháng |
