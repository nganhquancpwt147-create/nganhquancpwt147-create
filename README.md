## Hi there 👋
- 🔭 I’m currently working on laptop  
- 🌱 I’m currently learning tech  
- 🤔 I’m looking for help with ...
- 💬 Ask me about ...
- 📫 How to reach me: ...
- 😄 Pronouns: ...
- ⚡ Fun fact: ..

# Nhật ký kiểm tra chất lượng & làm sạch dữ liệu (MT1)

Dữ liệu gốc đọc từ `data/raw/` (không ghi đè). `created_at` được đọc thành datetime; dữ liệu không có thông tin múi giờ nên giữ nguyên giờ gốc (naive).

## 1. Tổng quan các bảng gốc

| bảng               |   số dòng | khóa                 |   khóa trùng | NULL theo cột                                                               | giá trị âm   | từ                  | đến                 |
|:-------------------|----------:|:---------------------|-------------:|:----------------------------------------------------------------------------|:-------------|:--------------------|:--------------------|
| website_sessions   |    472871 | website_session_id   |            0 | utm_source=83328, utm_campaign=83328, utm_content=83328, http_referer=39917 | không        | 2012-03-19 08:04:16 | 2015-03-19 07:59:08 |
| website_pageviews  |   1188124 | website_pageview_id  |            0 | không                                                                       | không        | 2012-03-19 08:04:16 | 2015-03-19 07:59:32 |
| orders             |     32313 | order_id             |            0 | không                                                                       | không        | 2012-03-19 10:42:46 | 2015-03-19 05:38:31 |
| order_items        |     40025 | order_item_id        |            0 | không                                                                       | không        | 2012-03-19 10:42:46 | 2015-03-19 05:38:31 |
| order_item_refunds |      1731 | order_item_refund_id |            0 | không                                                                       | không        | 2012-04-06 11:32:43 | 2015-04-01 18:11:08 |
| products           |         4 | product_id           |            0 | không                                                                       | không        | 2012-03-19 08:00:00 | 2014-02-05 10:00:00 |

## 2. Kiểm tra toàn vẹn quan hệ

| Kiểm tra | Số dòng |
|---|---|
| Phiên không có pageview nào | 0 |
| Pageview không khớp phiên | 0 |
| Đơn hàng không khớp phiên | 0 |
| Phiên có >1 đơn hàng | 0 |
| Đơn hàng: user_id khác user_id của phiên | 0 |
| Order_items không khớp đơn | 0 |
| Đơn: price_usd ≠ tổng price_usd order_items | 0 |
| Đơn: items_purchased ≠ số order_items | 0 |
| Hoàn tiền không khớp order_item | 0 |
| Hoàn tiền > giá món | 0 |
| Pageview trước thời điểm bắt đầu phiên | 0 |

## 3. Các bước làm sạch

| Bước | Lý do | Trước | Sau |
|---|---|---|---|
| Loại phiên không có pageview | không xác định được trang đích/bounce | 472871 | 472871 |
| Loại pageview không khớp phiên | không gắn được vào phiên | 1188124 | 1188124 |
| Loại đơn không khớp phiên | không gắn được vào phiên | 32313 | 32313 |

## 4. Kiểm tra bảng cấp phiên

| Kiểm tra | Kết quả |
|---|---|
| Số phiên đầu ra | 472,871 (gốc 472,871) |
| Tổng revenue (price_usd, trước hoàn tiền) | 1,938,509.75 = tổng price_usd orders |
| Tổng refund_amount | 85,338.69 |
| Số phiên has_order | 32,313 = số đơn khớp phiên |
| Phiên có đơn nhưng KHÔNG đến /thank-you | 0 |
| Phiên đến /thank-you nhưng KHÔNG có đơn | 0 |
| Cặp bước phễu không đơn điệu (đến bước sau mà không qua bước trước) | 0 |
| Trang đích khác nhau | /home, /lander-1, /lander-2, /lander-3, /lander-4, /lander-5 |

## 5. Phân bố nhóm kênh (channel_group)

| channel_group         |   số phiên |
|:----------------------|-----------:|
| paid_nonbrand_gsearch |     282706 |
| paid_nonbrand_bsearch |      54909 |
| organic_search        |      43411 |
| paid_brand            |      41243 |
| direct_type_in        |      39917 |
| paid_social           |      10685 |

