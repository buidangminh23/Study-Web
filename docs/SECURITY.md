# Bảo mật

## Dữ liệu được xử lý

- Tài khoản, hash mật khẩu, tiến độ học, lượt làm bài. (app/models.py)
- Văn bản bài học được gửi tới dịch vụ dịch của Google để dịch. (app/translation.py)

## Secret: chỉ ghi tên

- `SESSION_SECRET` ký cookie phiên. Bản triển khai thật phải đặt biến này; giá trị dự phòng trong mã chỉ dành cho chạy local.
- `DATABASE_URL` trỏ database; trên Vercel mặc định là SQLite tạm, không bền. (app/database.py)
- `GITHUB_PAT` chỉ dùng cho `auto_deploy.py`, nằm trong `.env` không commit. (auto_deploy.py, .gitignore)

## Quyền

- Mật khẩu hash bằng bcrypt. (app/security.py)
- Route admin phải đi qua `require_admin`; kiểm quyền ở server.
- Người đăng ký đầu tiên thành admin, nên database mới trên bản công khai là rủi ro chiếm quyền. (README, app/main.py)
- Trước khi phát hành: rate limit đăng nhập, cookie `Secure`, validate input, `pip-audit` sạch lỗi high/critical, có theo dõi lỗi.

## Sao lưu

- Database local không đưa lên GitHub. (README)
- Chưa có quy trình sao lưu và khôi phục; phải có và thử khôi phục thật trước khi coi là sẵn sàng.

## Agent không bao giờ được

- Commit `.venv`, `.env`, `study_web.db`, cache hay file tạm sinh ra. (AGENTS.md)
- Sửa file local hoặc chạy lệnh làm đổi workspace khi chưa hỏi. (AGENTS.md)
- Chạy `auto_deploy.py`, hoặc `run.py` khi có `GITHUB_PAT` trong môi trường hay `.env`: `run.py` tự bật auto deploy, script này `git add -A`, push và xóa deployment cũ. (run.py, auto_deploy.py)
- Đưa token vào URL remote, log hay commit message.

## Chưa quyết định

- Chính sách CSRF, lưu giữ và xóa dữ liệu người học chưa được ghi ở đâu.
- Trang nền đang nạp script bên thứ ba từ CDN theo phiên bản `latest`; chưa có quyết định giữ hay bỏ.
