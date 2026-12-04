# Flaskr: app web nhỏ để dựng lại trên máy mình

Repo này dùng cho **Project Ngày 1, AI Builder Camp 04/12/2026**. Hướng dẫn đầy đủ từng bước, giờ và cách chấm nằm ở **Bài 05 trên web trại** (mục Bài học → Bài 05). File này chỉ ghi phần cần nhớ.

## Đây là gì

- **Flaskr** là app blog nhỏ trong bài hướng dẫn chính thức của **Flask**, một thư viện làm web bằng Python. Flask là repo mã nguồn mở rất phổ biến (khoảng 75 nghìn sao).
- App có đủ các tầng của bài 02: trang web (thư mục `flaskr/templates/`), server xử lý (`flaskr/auth.py`, `flaskr/blog.py`) và database SQLite (`flaskr/schema.sql`, file dữ liệu `instance/flaskr.sqlite` sinh ra khi chạy).
- **Nguồn:** chép từ thư mục `examples/tutorial` của repo `pallets/flask`, commit `49943b5a94413a530761350f04e896f76e8d620e` (30/10/2026). Giấy phép BSD-3-Clause, xem `LICENSE.txt`. Hướng dẫn gốc tiếng Anh: `README-upstream.rst`.
- **Ban tổ chức chỉ đổi phần cài đặt, không đổi code app:**
  - ghim `flask==3.1.3`, thêm Datasette 0.65.6 (công cụ xem database, mã nguồn mở) vào nhóm `dev`, và thêm file `uv.lock`, để cả lớp cài đúng cùng phiên bản;
  - thêm `requires-python`;
  - đổi tên README gốc thành `README-upstream.rst`.

## Ba lệnh chính

Gõ trong cửa sổ lệnh (terminal) mở ở thư mục repo này. Máy cần cài sẵn `uv`; cách cài xem Bài 05.

```
uv run flask --app flaskr init-db
uv run flask --app flaskr run --debug --port 5001
uv run datasette instance/flaskr.sqlite
```

1. Lệnh 1 tạo database trống. Chạy lại sẽ **xoá hết dữ liệu cũ**.
2. Lệnh 2 bật server. Mở trình duyệt tại `http://127.0.0.1:5001`. Muốn dừng thì bấm Ctrl+C. Dùng cổng 5001 vì máy Mac thường đã để AirPlay chiếm cổng 5000.
3. Lệnh 3 mở trang xem database. Chạy ở **một cửa sổ lệnh thứ hai** trong lúc server vẫn chạy, rồi mở `http://127.0.0.1:8001`.

Không cài được `uv` trên máy? Làm trong **Codespaces**:

- Trên trang repo **của bạn**, bấm nút xanh **Code** → tab **Codespaces** → **Create codespace on main**.
- Trong cửa sổ lệnh gõ `pip install uv` trước, sau đó dùng đúng 3 lệnh trên.
- Địa chỉ `127.0.0.1:…` thay bằng địa chỉ ở tab **PORTS**: bấm biểu tượng quả địa cầu ở dòng cổng 5001 hoặc 8001.
- Lưu thay đổi bằng biểu tượng **Source Control** bên trái, thay cho GitHub Desktop.

## Luật

- Chỉ nhập **dữ liệu giả**. Không nhập tên, số điện thoại hay nội dung thật của học sinh, phụ huynh hay khách hàng.
- Repo của bạn để **Public** thì ai cũng đọc được, kể cả email gắn với commit. Trước khi commit, vào GitHub Desktop → **Options → Git**, chọn email dạng `…@users.noreply.github.com`.
- Không commit thư mục `instance/` và `.venv/`. File `.gitignore` đã chặn sẵn hai thư mục này.
- `SECRET_KEY="dev"` trong `flaskr/__init__.py` chỉ dùng để học. App thật phải để khoá ở chỗ cất khoá riêng, không viết vào code.
