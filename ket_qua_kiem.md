# Phiếu kết quả kiểm

Họ tên: ...
Lớp: CNTT1
Trình duyệt và phiên bản (chrome://version hoặc edge://version): Chromium 150.0.7871.250 / Electron 43.8.9 (môi trường trình duyệt tích hợp)

| Việc kiểm | Kết quả bạn thấy |
|---|---|
| `python kiem_tra.py` (số mục đạt) | 80/80 mục đạt |
| Trình kiểm W3C, tệp `index.html` (số lỗi, số cảnh báo) | chưa kiểm được: trang W3C bị chặn xác minh Cloudflare |
| Trình kiểm CSS của W3C, tệp `css/style.css` (số lỗi) | chưa kiểm được: trang W3C bị chặn xác minh Cloudflare |
| Tương phản chữ "Gửi tệp in" trên nút chính (tỷ lệ DevTools ghi) | 10,32 : 1 |
| Tương phản câu dẫn trong khối tiêu đề lớn (tỷ lệ DevTools ghi) | 8,45 : 1 |
| Rendered Fonts của tiêu đề lớn (tên phông, số ký tự) | Montserrat, 43 ký tự |
| Rendered Fonts của chữ "Xem đường đi" (tên phông, số ký tự) | Source Sans 3, 12 ký tự |
| Ngăn Styles của nút "Xem đường đi": các quy tắc áp vào, quy tắc nào đặt `color` | Quy tắc `.btn-secondary` đặt `color: rgb(75, 42, 117)` (#4b2a75); quy tắc `.btn` và `.btn-secondary` áp vào nút |
| Thẻ Network, lọc Font: số tệp phông tải về | 6 tệp `.woff2` (3 Montserrat, 3 Source Sans 3) |
| Chế độ thiết bị 390 px và bề rộng 1280 px: có phải cuộn ngang không | Không cuộn ngang ở cả 390 px và 1280 px |
