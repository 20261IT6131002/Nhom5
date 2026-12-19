# Ứng dụng bán hàng công nghệ (Tkinter + MySQL)

Bài tập lớn môn Lập trình Python nâng cao – Nhóm 5.

Ứng dụng desktop cho cửa hàng điện thoại, laptop, phụ kiện: bán hàng tại quầy (tiền mặt, VietQR, quẹt thẻ POS), hóa đơn, hủy đơn, hoàn trả, tra cứu bảo hành, sản phẩm, nhập kho, nhà cung cấp, khách hàng, báo cáo doanh thu – lợi nhuận, quản trị tài khoản, nhật ký, sao lưu – khôi phục và trợ lý AI.

## Cài đặt

Cần **Python 3.10+** và **MySQL 8**.

```bash
python -m venv venv
venv\Scripts\activate
pip install -r requirements.txt
```

Sao chép `.env.example` thành `.env`, sửa `DB_PASSWORD` thành mật khẩu MySQL của máy mình.
File `.env` không đưa lên GitHub.

## Chạy

```bash
python database/seed_data.py     # tạo CSDL và dữ liệu mẫu (chạy một lần)
python main.py                   # mở ứng dụng
```

Đăng nhập: `admin / admin123` (Quản trị), `sales / sales123` (Thu ngân), `kho / kho123` (Thủ kho).

Chạy kiểm thử trên một CSDL riêng để không ảnh hưởng dữ liệu thật:

```powershell
$env:DB_NAME="techstore_test"
python database/seed_data.py
python -m pytest tests/
```

Bộ kiểm thử gồm 48 bài trong 5 tệp (quy tắc nghiệp vụ, trường hợp biên, model, chức năng mới, bảo mật).

## Phân quyền

| Vai trò | Màn hình |
|---|---|
| Quản trị (ADMIN) | Tất cả, gồm Báo cáo và Hệ thống |
| Thu ngân (SALES) | Bán hàng, Hóa đơn (được hủy đơn, hoàn trả), Khách hàng, Trợ lý AI |
| Thủ kho (WAREHOUSE) | Sản phẩm, Kho hàng, Nhà cung cấp, Hóa đơn (chỉ xem, in, xuất, tra bảo hành), Trợ lý AI |

Danh sách màn hình theo vai trò khai báo ở `PAGES` trong `controllers/main_controller.py`; quyền hủy đơn, hoàn trả ở `REFUND_ROLES` trong `controllers/order_controller.py`.

## Đổi tài khoản ngân hàng nhận tiền

Khi chọn **Chuyển khoản QR**, ứng dụng hiện mã VietQR. Khách quét bằng app ngân hàng sẽ tự điền
số tài khoản, số tiền và nội dung (mã hóa đơn). Đổi tài khoản nhận tiền bằng cách sửa trong `.env`:

```env
BANK_BIN=970422             # mã ngân hàng: MB 970422, Vietcombank 970436, BIDV 970418,
                            # VietinBank 970415, Techcombank 970407, ACB 970416
BANK_NAME=MB Bank
BANK_ACCOUNT_NO=so_tai_khoan
BANK_ACCOUNT_NAME=          # tên hiện trên hộp thoại, để trống cũng được
```

## Trợ lý AI (Gemini)

Lấy key tại [aistudio.google.com/apikey](https://aistudio.google.com/apikey) rồi thêm vào `.env`:

```env
GEMINI_API_KEY=key_cua_ban
```

Không có key hoặc mất mạng thì trợ lý tự trả lời offline theo từ khóa. Lời gọi Gemini chạy ở luồng phụ, câu trả lời đưa về giao diện qua `queue.Queue` nên cửa sổ không bị treo.

Trợ lý chỉ dùng số liệu trong phạm vi vai trò: doanh thu, giá vốn, lợi nhuận chỉ Quản trị hỏi được; thông tin khách hàng dành cho Quản trị và Thu ngân. Số điện thoại khách không được gửi sang Gemini.

## Cấu trúc

```
main.py                điểm khởi chạy
config.py              đọc .env, tên cửa hàng, thư mục
database/              schema.sql, kết nối MySQL, dữ liệu mẫu
models/                truy vấn SQL (sản phẩm, hóa đơn, khách hàng, nhập kho, báo cáo...)
views/                 các màn hình Tkinter
controllers/           xử lý sự kiện, nối view với model
utils/                 kiểm tra dữ liệu, xuất Excel/CSV, ảnh, mã QR, băm mật khẩu
tests/                 kiểm thử pytest
assets/products/       ảnh sản phẩm (nguồn ảnh trong NGUON_ANH.md)
exports/               hóa đơn (exports/hoa_don), file Excel/CSV, bản sao lưu
```

View không viết câu SQL. View gọi controller, controller gọi model, model nói chuyện với MySQL.
