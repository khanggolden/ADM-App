# Changelog — ADM Hub Releases

Định dạng phiên bản chuẩn: `v1.0.YYYY-MM-DD.01`

## v1.0.2026-12-26.01
- Hợp nhất 100% tài khoản, SSO và bảo mật về **ADM Hub tổng** (`1 tài khoản dùng xuyên suốt mọi sản phẩm`).
- Bổ sung đăng ký **xác minh Email OTP 6 chữ số** gửi từ `andromeda.continental.official@gmail.com`.
- Nâng chuẩn mật khẩu (`bcrypt`, tối thiểu **8 ký tự gồm chữ và số**).
- Bổ sung lá chắn bảo mật: chống dò OTP (khóa 10 phút sau 5 lần sai), chặn email tạm/rác, bẫy Honeypot, khóa IP quét đường dẫn nhạy cảm, ẩn header máy chủ (`Server`).
- Bổ sung **cảnh báo bảo mật thời gian thực qua Telegram**.
- Thêm hộp **Hồ sơ & Cài đặt tài khoản** ngay góc sảnh Hub và bảng **Quản lý thành viên** trên `/admin` (xem tổng user, Reset MK, Xóa tài khoản).
- Giữ riêng **Studio độc lập** cho từng sản phẩm (`Golden Game Store`, `Golden Cinema`).
