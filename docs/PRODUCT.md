# Sản phẩm: Study Web

Web học tập full-stack (FastAPI, Jinja2, SQLite). Luật repo ở [AGENTS.md](../AGENTS.md), cách chạy ở [README](../README.md).

## Dành cho ai, làm việc gì

- Người học theo môn: đọc bài, làm bài tập tương tác, theo dõi tiến độ; admin quản lý nội dung. (README)

## Luồng chính

- Đăng ký, đăng nhập, chọn môn, vào bài, làm bài tập hoặc luyện tập, xem dashboard. (README, app/main.py)
- Admin thêm và xóa môn, mục, bài, bài tập. (README, app/main.py)
- Người đăng ký đầu tiên trên một database là admin, các người sau là học viên. (README, app/main.py)
- Bài có chế độ dịch Việt/Anh; bỏ qua code, pre, script, style.

## Bất biến

- Nội dung môn nằm trong `app/content/subjects/`; tên folder môn đúng bằng tên môn. Mỗi mục có `section.json`, mỗi bài là một file JSON. (AGENTS.md, README)
- App tự tạo database và seed khi chạy. (README)
- Bài không có chữ nhìn thấy được thì đặt `is_published: false`.
- Test không ghim cứng id bài như `/lessons/1`; phải truy vấn database.
- Đổi nội dung mà giao diện còn cũ thì seed lại database local.

## Cách làm việc

- Chạy chung bằng `python run.py`, cổng mặc định 8036. Lệnh này cũng bật auto deploy, xem [SECURITY.md](SECURITY.md) trước khi chạy. (AGENTS.md, run.py)
- Sau khi sửa: chạy kiểm tra liên quan, đạt thì commit và push `origin/main`; không push bản hỏng nếu không được yêu cầu. (AGENTS.md)
- Ưu tiên sửa trực tiếp trên GitHub; không tạo hay sửa file trên máy của chủ repo khi chưa được yêu cầu làm local. (AGENTS.md)

## Chưa quyết định

- Chưa có danh sách những việc sản phẩm cố ý không làm.
- README mô tả đây là phiên bản đầu; chưa ghi mục tiêu hay phạm vi bản tiếp theo.
