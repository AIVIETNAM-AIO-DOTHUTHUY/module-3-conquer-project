# DATA RELATIONSHIP – VELA SUPPLY CHAIN

Tài liệu mô tả chi tiết các mối quan hệ giữa các bảng Fact và Dimension trong mô hình dữ liệu chuỗi cung ứng TMĐT của Vela (gồm 7 quan hệ Active và 2 quan hệ Inactive).

## Danh sách quan hệ giữa các bảng

| # | Từ (phía nhiều) | Tới (phía một) | Kiểu | Trạng thái | Ghi chú |
| :-: | :--- | :--- | :--- | :-: | :--- |
| 1 | `fact_orders[customer_id]` | `dim_customer[customer_id]` | Nhiều – một, lọc một chiều | Active | |
| 2 | `fact_orders[seller_id]` | `dim_seller[seller_id]` | Nhiều – một, lọc một chiều | Active | Đơn nhiều kho nối vào dòng `MULTI` ("Nhiều kho") |
| 3 | `fact_orders[carrier_id]` | `dim_carrier[carrier_id]` | Nhiều – một, lọc một chiều | Active | |
| 4 | `fact_orders[purchase_date]` | `dim_date[date]` | Nhiều – một, lọc một chiều | Active | Mặc định gắn đơn vào ngày đặt hàng |
| 5 | `fact_orders[delivered_date]` | `dim_date[date]` | Nhiều – một, lọc một chiều | Inactive | Bật khi cần bằng `USERELATIONSHIP` |
| 6 | `fact_orders[promised_date]` | `dim_date[date]` | Nhiều – một, lọc một chiều | Inactive | Bật khi cần bằng `USERELATIONSHIP` |
| 7 | `fact_order_lines[order_id]` | `fact_orders[order_id]` | Nhiều – một, lọc một chiều | Active | Dòng hàng thuộc về đơn |
| 8 | `fact_order_lines[product_id]` | `dim_product[product_id]` | Nhiều – một, lọc một chiều | Active | |
| 9 | `fact_reviews[order_id]` | `fact_orders[order_id]` | Nhiều – một, lọc một chiều | Active | Chỉ cần khi làm phần mở rộng |
