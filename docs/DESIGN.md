# Thiết kế

## Cấu trúc giao diện

- Render phía server bằng Jinja2 trong `app/templates/`; CSS ở `app/static/css/styles.css`. (README, mã nguồn)
- Chuỗi hiển thị bài học đi qua pipeline trong `app/main.py`; bản dịch trong `app/translation.py`, cache ở `app/static/translation-cache/`.

## Luật áp cho mọi giao diện

- Không dùng sọc màu một bên (`border-left`/`border-right` dày hơn 1px, `inset Npx 0`). Dùng chấm màu, nhãn, nền nhạt hoặc viền đều 1px. CSS hiện còn nhiều chỗ vi phạm; không thêm mới, sửa khi đụng tới.
- Màn mới hoặc đổi bố cục: chụp ảnh từng trạng thái, hiện trong chat và chờ duyệt trước khi phát hành.
- App có đăng nhập phải có Đăng xuất trong mục Cài đặt, kèm tài khoản đang dùng. Hiện nút Đăng xuất nằm trên thanh điều hướng, chưa có mục Cài đặt.
- LCP ≤ 2,5 s, INP ≤ 200 ms, CLS ≤ 0,1; không chặn giao diện quá 50 ms.
- Đủ tương phản, ảnh có alt, dùng được bằng bàn phím.

## Trạng thái và thao tác

- Mỗi màn có đủ trạng thái: chưa có dữ liệu, đang tải, lỗi, mất mạng, không có quyền, dữ liệu rất dài. Câu báo lỗi nói rõ chuyện gì xảy ra và làm gì tiếp.
- Mở lên biết bấm gì; không chèn khối hướng dẫn lên giao diện.
- Xóa thì hoàn tác được hoặc phải xác nhận.
- Web chạy đúng trên Chrome, Safari, Firefox, Edge và điện thoại.

## Quy ước code

- Code bằng tiếng Anh, không thêm comment. (AGENTS.md)

## Chưa quyết định

- Chưa có hệ màu, typography hay breakpoint được chốt bằng văn bản.
- Chưa có quy ước thiết kế cho route JSON.
