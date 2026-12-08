# Sổ MMO – web quản lý kiếm tiền online (bản 1)

Web app cài lên màn hình chính iPhone, giống app "Đa AI". Một file index.html, không cần Mac, không cần máy chủ.

## Có gì
- Tổng quan: lợi nhuận tháng, thu, chi, lãi hôm nay, lãi từ trước đến nay, biểu đồ 6 tháng, lãi theo từng dự án, việc sắp tới hạn.
- Thu chi: thêm khoản thu/chi, gắn dự án, loại (hoa hồng, quảng cáo, proxy/VPS...), nhập VNĐ hoặc USD (tự quy đổi theo tỷ giá).
- Dự án: mỗi nguồn MMO (kênh YouTube, shop TikTok, affiliate...) có loại, trạng thái, nền tảng, ghi chú; xem lãi tháng này và tổng.
- Việc: việc cần làm có hạn, gắn dự án, lặp lại hằng ngày/tuần/tháng (đánh dấu xong thì tự dời sang kỳ sau).
- Cài đặt: xuất/nhập file sao lưu, đổi đơn vị tiền, tỷ giá USD.

## Bảo mật
- Mã khóa (ít nhất 6 ký tự): Cài đặt → Đặt mã khóa. Dữ liệu trên máy được mã hóa AES-256 (khóa sinh từ mã bằng PBKDF2, 310.000 vòng). Không có mã thì không đọc được, kể cả khi lấy được file trong Safari.
- Tự khóa khi rời app: ngay lập tức, 1, 5 hoặc 15 phút. Có nút Khóa ngay.
- Nhập sai mã 5 lần liên tiếp: app khóa 5 tiếng, tải lại trang vẫn khóa.
- Nhật ký truy cập (Cài đặt): ghi giờ, thiết bị của mỗi lần mở khóa đúng/sai. Khi mở khóa, nếu trước đó có người nhập sai, app hiện cảnh báo.
- File sao lưu cũng được mã hóa bằng mã khóa; nhập lại phải gõ đúng mã.
- Quên mã thì không khôi phục được, chỉ có thể xóa hết hoặc nhập từ file sao lưu.
- Trang web không gửi dữ liệu đi đâu (đã chặn mọi kết nối ra ngoài bằng CSP). Đưa trang lên mạng chỉ là đưa phần mã, không có dữ liệu của anh.
- Không lưu mật khẩu tài khoản nền tảng. Dùng ứng dụng Mật khẩu của iPhone.

## Giả định cần anh xác nhận
- Dùng một mình, một máy (chưa đồng bộ giữa nhiều máy).
- Tiền mặc định VNĐ, tỷ giá 25.400 (tự sửa).
- Cần chỗ đưa file lên mạng để mở trên iPhone (VD GitHub Pages, miễn phí). Chưa tạo gì bên ngoài.
