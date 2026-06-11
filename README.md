# Bài học V4 — Vườn Tri Thức Việt

Prototype (HTML + React qua Babel standalone) cho luồng **Bài học V4** — gộp mọi thứ vào một màn, bỏ hẳn Thư viện.

## Trang chính

- **`index.html`** / **`Bài học V4.html`** — 3 màn liền mạch:
  1. **Danh sách bài học** (hub): bảng cột Bài đọc / Video / Từ khóa video / Sách nói. Bài đã tạo có nút **Sửa**, chưa có thì nút **Tạo**.
  2. Nút **Tạo** → mở thẳng trang **Tạo nội dung bằng AI** (tái dùng luồng V3). Lưu xong → quay lại danh sách, các cột chuyển sang trạng thái đã tạo.
  3. Click **tên bài** → **Danh sách câu hỏi** với dropdown **"Bộ câu hỏi"**: *Bài luyện tập chung* + từng **bài đã giao theo mức độ** (Bài dễ 1, dễ 2, TB 1, khó 1…). Nút **Sửa** ở Bài đọc/Video/Sách nói mở trang xem nội dung AI kèm **Tạo lại** + **Lịch sử tạo**.

## Các bản trước (vẫn truy cập được trong repo)

- `Tạo bài giảng V3.html` · `Tạo bài giảng V2.html` · `Tạo bài giảng.html`

## Chạy cục bộ

Các file `.jsx` nạp qua `<script type="text/babel">` nên cần web server (không mở bằng `file://`):

```bash
python -m http.server 8000   # rồi mở http://localhost:8000
```

> Bản prototype tương tác — phần đọc file & sinh nội dung bằng AI là mô phỏng.
