# DATA DICTIONARY – VELA SUPPLY CHAIN

Tài liệu mô tả chi tiết cấu trúc, kiểu dữ liệu và ý nghĩa các trường thông tin trong bộ dữ liệu chuỗi cung ứng TMĐT của Vela (gồm 3 bảng Fact và 5 bảng Dim).

## Mục lục

- **Bảng Fact**
  - [1. `fact_orders`](#1-fact_orders)
  - [2. `fact_order_lines`](#2-fact_order_lines)
  - [3. `fact_reviews`](#3-fact_reviews)
- **Bảng Dimension**
  - [4. `dim_customer`](#4-dim_customer)
  - [5. `dim_seller`](#5-dim_seller)
  - [6. `dim_product`](#6-dim_product)
  - [7. `dim_carrier`](#7-dim_carrier)
  - [8. `dim_date`](#8-dim_date)

---

## 1. `fact_orders`

| Tên cột | Kiểu dữ liệu | Mô tả | Ví dụ | Ghi chú |
| :--- | :--- | :--- | :--- | :--- |
| `customer_id` | Text | Mã khách hàng gắn với đơn | `9ef432eb…` | Nối `dim_customer` |
| `seller_id` | Text | Kho xuất đơn | `3504c0cb…` | Đơn xuất từ nhiều kho: `MULTI`, vì mốc bàn giao chỉ ghi một lần cho cả đơn nên không quy cho kho nào. Kho của từng dòng xem `fact_order_lines`. Trống nếu đơn không có dòng hàng |
| `n_warehouses` | Whole number | Số kho có hàng trong đơn | `1` | Trống nếu đơn không có dòng hàng |
| `carrier_id` | Text | Mã đơn vị vận chuyển nhận đơn | `C01` | Trống nếu chưa bàn giao |
| `order_status` | Text | Trạng thái đơn tại thời điểm xuất dữ liệu | `delivered` | `delivered` = đã giao; `shipped` = đang vận chuyển; `invoiced`, `processing`, `created`, `approved` = đang xử lý; `canceled` = đã hủy; `unavailable` = người bán không có hàng để giao |
| `purchase_ts` | Date/Time | Thời điểm khách đặt hàng | `2017-10-02 10:56` | |
| `approved_ts` | Date/Time | Thời điểm thanh toán được duyệt | `2017-10-02 11:07` | Trống nếu chưa duyệt |
| `carrier_handover_ts` | Date/Time | Thời điểm đơn được bàn giao cho đơn vị vận chuyển | `2017-10-04 19:55` | Một giá trị cho cả đơn, kể cả đơn nhiều kho. Trống nếu chưa bàn giao |
| `handover_deadline` | Date/Time | Hạn chót phải bàn giao đơn cho đơn vị vận chuyển | `2017-10-06 11:07` | Đơn nhiều kho: hạn sớm nhất trong các kho (chỉ có một lần bàn giao, phải đáp ứng mọi kho). Trống nếu đơn không có dòng hàng |
| `delivered_ts` | Date/Time | Thời điểm khách nhận hàng | `2017-10-10 21:25` | Trống nếu chưa giao |
| `promised_date` | Date | Ngày giao dự kiến sàn cam kết với khách khi đặt hàng | `2017-10-18` | |
| `purchase_date` | Date | Ngày đặt hàng (bỏ phần giờ của `purchase_ts`) | `2017-10-02` | Nối `dim_date` (quan hệ active) |
| `delivered_date` | Date | Ngày khách nhận hàng (bỏ phần giờ của `delivered_ts`) | `2017-10-10` | Nối `dim_date` (quan hệ inactive). Trống nếu chưa giao |

---

## 2. `fact_order_lines`

| Tên cột | Kiểu dữ liệu | Mô tả | Ví dụ | Ghi chú |
| :--- | :--- | :--- | :--- | :--- |
| `order_id` | Text | Mã đơn hàng | `e481f51c…` | Nối `fact_orders` |
| `line_no` | Whole number | Số thứ tự dòng trong đơn | `1` | `order_id` + `line_no` là khóa |
| `product_id` | Text | Mã sản phẩm | `87285b34…` | Nối `dim_product` |
| `seller_id` | Text | Kho xuất dòng hàng | `3504c0cb…` | Một đơn có thể có nhiều kho |
| `ordered_qty` | Whole number | Số lượng khách đặt | `1` | |
| `delivered_qty` | Whole number | Số lượng thực giao cho khách | `1` | Trống nếu đơn chưa hoàn tất; bằng 0 nếu đơn hủy hoặc không có hàng |
| `unit_price` | Decimal | Đơn giá (BRL) | `29.99` | |
| `freight_value` | Decimal | Cước vận chuyển của dòng hàng (BRL) | `8.72` | |

---

## 3. `fact_reviews`

| Tên cột | Kiểu dữ liệu | Mô tả | Ví dụ | Ghi chú |
| :--- | :--- | :--- | :--- | :--- |
| `review_id` | Text | Mã đánh giá | `7bc2406…` | Có thể lặp lại khi một đánh giá gắn với nhiều đơn |
| `order_id` | Text | Mã đơn được đánh giá | `73fc7af8…` | Một đơn có thể có nhiều đánh giá |
| `review_score` | Whole number | Điểm hài lòng của khách (1–5) | `4` | |
| `review_creation_date` | Date | Ngày gửi phiếu khảo sát cho khách | `2018-01-18` | |

---

## 4. `dim_customer`

| Tên cột | Kiểu dữ liệu | Mô tả | Ví dụ | Ghi chú |
| :--- | :--- | :--- | :--- | :--- |
| `customer_id` | Text | Mã khách hàng theo đơn | `9ef432eb…` | Khóa của bảng |
| `customer_unique_id` | Text | Mã định danh duy nhất của một người mua | `7c396fd4…` | Một người mua có thể có nhiều `customer_id` |
| `customer_city` | Text | Thành phố nhận hàng | `sao paulo` | Viết thường, không dấu |
| `customer_state` | Text | Mã bang nhận hàng | `SP` | |
| `state_name` | Text | Tên bang nhận hàng | `São Paulo` | |
| `region_code` | Text | Mã vùng nhận hàng | `SE` | `N`, `NE`, `CO`, `SE`, `S` |
| `region_name` | Text | Tên vùng nhận hàng | `Đông Nam` | Bắc, Đông Bắc, Trung Tây, Đông Nam, Nam |
| `state_capital` | Text | Thủ phủ của bang nhận hàng (viết như cột thành phố) | `sao paulo` | So với `customer_city` để biết đơn giao tới thủ phủ hay nội địa |

---

## 5. `dim_seller`

| Tên cột | Kiểu dữ liệu | Mô tả | Ví dụ | Ghi chú |
| :--- | :--- | :--- | :--- | :--- |
| `seller_id` | Text | Mã người bán (mỗi người bán có một kho xuất hàng) | `3504c0cb…` | Khóa của bảng. `MULTI` = nhóm đơn xuất từ nhiều kho |
| `warehouse_code` | Text | Mã kho rút gọn để hiển thị | `S-3504c0` | |
| `seller_city` | Text | Thành phố đặt kho | `maua` | Viết thường, không dấu |
| `seller_state` | Text | Mã bang đặt kho | `SP` | |
| `state_name` | Text | Tên bang đặt kho | `São Paulo` | |
| `region_code` | Text | Mã vùng đặt kho | `SE` | `N`, `NE`, `CO`, `SE`, `S` |
| `region_name` | Text | Tên vùng đặt kho | `Đông Nam` | |

---

## 6. `dim_product`

| Tên cột | Kiểu dữ liệu | Mô tả | Ví dụ | Ghi chú |
| :--- | :--- | :--- | :--- | :--- |
| `product_id` | Text | Mã sản phẩm | `87285b34…` | Khóa của bảng |
| `category` | Text | Ngành hàng | `Đồ gia dụng` | Trống nếu người bán chưa khai báo |
| `category_group` | Text | Nhóm ngành | `Nhà cửa & nội thất` | Trống nếu người bán chưa khai báo |
| `weight_g` | Whole number | Khối lượng (gam) | `500` | |
| `length_cm` | Whole number | Chiều dài kiện hàng (cm) | `19` | |
| `height_cm` | Whole number | Chiều cao kiện hàng (cm) | `8` | |
| `width_cm` | Whole number | Chiều rộng kiện hàng (cm) | `13` | |

---

## 7. `dim_carrier`

| Tên cột | Kiểu dữ liệu | Mô tả | Ví dụ | Ghi chú |
| :--- | :--- | :--- | :--- | :--- |
| `carrier_id` | Text | Mã đơn vị vận chuyển | `C01` | Khóa của bảng |
| `carrier_name` | Text | Tên hãng / dịch vụ | `Correios PAC` | |
| `service_type` | Text | Loại dịch vụ | `Bưu chính – tiêu chuẩn` | |
| `coverage` | Text | Vùng phục vụ | `Toàn quốc` | |

---

## 8. `dim_date`

| Tên cột | Kiểu dữ liệu | Mô tả | Ví dụ | Ghi chú |
| :--- | :--- | :--- | :--- | :--- |
| `date` | Date | Ngày lịch | `2017-10-02` | Khóa của bảng |
| `year` | Whole number | Năm | `2017` | |
| `month_no` | Whole number | Tháng trong năm | `10` | |
| `year_month` | Whole number | Năm × 100 + tháng | `201710` | Dùng làm cột sắp xếp (Sort by column) cho `month_label` |
| `month_label` | Text | Nhãn tháng | `10/2017` | |
