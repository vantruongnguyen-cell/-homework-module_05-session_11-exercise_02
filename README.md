# Bài 2: Định tuyến Request đến API Gateway

## 1. Cấu hình định tuyến
- Đường dẫn bắt đầu bằng `/api/` chuyển tiếp tới `http://localhost:8080` (Backend API Gateway).
- Các đường dẫn còn lại (`/`, `/about`, `/products`, ...) chuyển tiếp tới `http://localhost:3000` (Frontend).
- Xem chi tiết trong file `default.conf`.

## 2. Tại sao phải truyền Header `X-Forwarded-For`?
- Khi Nginx đóng vai trò reverse proxy, kết nối trực tiếp tới Backend xuất phát từ Nginx chứ không phải từ trình duyệt người dùng.
- `X-Forwarded-For` giúp giữ lại chuỗi địa chỉ IP của client gốc để Backend phục vụ ghi log, rate limiting, bảo mật và truy vết lỗi.
- **Câu hỏi bẫy:** Nếu không truyền `X-Forwarded-For`, Backend sẽ chỉ nhìn thấy IP của Nginx (**`127.0.0.1`** hoặc IP nội bộ của proxy).
