# App Số hóa hồ sơ đảng viên

App web offline (1 file HTML duy nhất) hỗ trợ Tổ công tác số hóa hồ sơ đảng viên theo
Kế hoạch 21-KH/ĐU của Đảng ủy Đại học Huế và Quyết định 24-QĐ/ĐU của Đảng ủy Trường
Đại học Kinh tế: rà soát, số hóa, kiểm tra chất lượng, bàn giao ký số và cập nhật
CSDL đảng viên cho 280 hồ sơ tại phòng làm việc tập trung (3 máy, không Internet).

## Cách dùng

Mở file `index.html` bằng Chrome hoặc Edge. Không cần cài đặt, không cần Internet.
Đăng nhập bằng tài khoản được cấp (PIN mặc định `123456`, đổi ngay sau lần đăng nhập đầu).

## Chức năng chính

- Đăng nhập phân quyền 15 thành viên theo 4 nhóm: A (rà soát & giao nhận),
  B (số hóa), C (kiểm tra chất lượng), D (bàn giao ký số & hệ thống), Tổ trưởng quản trị.
- Luân chuyển hồ sơ qua 9 giai đoạn, có lưu vết người thực hiện.
- Checklist 104 loại tài liệu theo Phụ lục 1 KH 21 (3 độ ưu tiên, 5 tài liệu cốt lõi bắt buộc).
- Đặt tên tệp theo Phụ lục 2 KH 21; mã thư mục chi bộ chính thức
  (46.CS048.TT006.CB001–CB013) theo báo cáo chuẩn hóa dữ liệu 30/11/2026.
- Xuất phiếu checklist hồ sơ từng đảng viên (in A4).
- Đồng bộ dữ liệu giữa các máy trong phòng qua file JSON dùng chung trên mạng LAN,
  hoặc xuất/nạp gói dữ liệu JSON; xuất CSV tiến độ cho bảng Excel.

## Dữ liệu

Dữ liệu lưu tại trình duyệt của từng máy (localStorage). Hãy sao lưu định kỳ bằng
chức năng Bàn giao & Sao lưu trong app.
