# MPT Class – Sổ lớp

Trang quản lý lớp học của **Lớp Toán cô Phan Tuyết**: điểm danh, nhận xét từng buổi, nhật ký học tập, điểm số, học phí theo buổi, phiếu học phí có mã QR.

## Các file

| File | Nội dung |
|---|---|
| `index.html` | Toàn bộ trang web (giao diện + chức năng) |
| `assets/logo-goc.png` | Logo gốc MPT Class |
| `assets/logo-mark.webp` | Logo thu nhỏ (thanh menu, nhật ký) |
| `assets/logo-full.webp` | Logo tròn đầy đủ (phiếu học phí) |

## Trạng thái

- **Hiện tại:** dữ liệu lưu trên Firebase (dự án `mptclass-7bff8`, Firestore ở Singapore). Đăng nhập bằng email/mật khẩu, có quên mật khẩu qua mail, tự đăng xuất sau 60 phút không dùng.
- Chỉ các tài khoản có UID trong quy tắc Firestore mới đọc/ghi được dữ liệu.
- **Bước tiếp theo:** đưa lên Vercel, thêm link riêng cho phụ huynh, gắn tên miền riêng.

## Lưu ý

- Kho này để **Private**. Không đưa dữ liệu học sinh (tên, số điện thoại, học phí) vào kho này — dữ liệu nằm ở nơi lưu trữ riêng có đăng nhập.
