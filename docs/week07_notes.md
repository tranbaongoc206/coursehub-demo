Spec và Triển khai
- Branch / PR / reviewer / commit: week_7
- Feature, AC1..AC6 (PASS/FAIL): PASS toàn bộ các kịch bản lọc theo đặc tả docs\feature_spec_week07.md
- Diff quan trọng và cách tự kiểm chứng: Tách hàm lọc thuần Python vào backend/app/section_filters.py, cập nhật route list_sections trong backend/app/main.py và sửa loadData() trong frontend/src/App.jsx. Đã kiểm tra qua DevTools Network và HTTP client.

Testing
- pytest backend/tests -q: PASS (6/6 unit tests mới đạt).
- npm test / npm run build: PASS.
- Compose / smoke script: PASS (`python scripts/smoke_release.py`).
- Regression 201/204/404/409 và SQL: Đã kiểm tra luồng POST/DELETE đăng ký, đảm bảo không ảnh hưởng transaction và row lock
AI và Bảo mật

Một đề xuất AI đã sử dụng và cách xác minh: Nhờ AI gợi ý khung hàm lọc thuần Python và bộ 6 unit test theo đặc tả, đã tự đọc diff, kiểm tra điều kiện biên và chạy pytest.
Một đề xuất AI đã từ chối và lý do: Từ chối việc AI tự ý viết lại cấu trúc truy vấn SQL hoặc thêm prefix /api trực tiếp vào route FastAPI vì sẽ làm sai lệch hợp đồng API và xung đột với cấu hình reverse proxy của Nginx.

Release và Demo
- URL local: http://127.0.0.1:8080
- Lệnh dựng lại: Chạy dịch vụ PostgreSQL trên host, sau đó thực thi lệnh docker compose up --build tại thư mục gốc của dự án.



## AI / Security
- 1 đề xuất AI đã sử dụng và test xác minh: Đề xuất hàm `filter_sections` không làm thay đổi mảng dữ liệu gốc.
- 1 đề xuất AI đã từ chối và vì sao: Từ chối yêu cầu thay thế toàn bộ `main.py` để tránh làm hỏng các route hiện có.
- Demo có auth? read-only? dữ liệu có phải giả không?: Chạy thử nghiệm local Docker Compose ở chế độ read-only.

## Release / Demo
- URL local: http://127.0.0.1:8080
- Known issues / giới hạn / lệnh dựng lại: `docker compose up --build`