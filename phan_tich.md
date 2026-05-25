# Phân tích: Vì sao Parameterized Logging tối ưu hơn dùng dấu +

- Khi dùng toán tử `+`, Java sẽ nối chuỗi ngay lập tức trước khi gọi hàm log, kể cả khi level log đó đang bị tắt.

- Khi dùng Parameterized Logging với `{}`, SLF4J chỉ thay giá trị vào chuỗi log khi level log được bật, giúp tránh việc tạo chuỗi không cần thiết.

- Cách viết `log.info("SP: {}, SL: {}", productId, qty)` giúp code ngắn gọn, dễ đọc hơn và giảm lãng phí CPU/bộ nhớ so với `"SP: " + productId + ", SL: " + qty`.