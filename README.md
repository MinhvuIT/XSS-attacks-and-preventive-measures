# Tấn công XSS và biện pháp phòng chống

Repository thực hành mô phỏng các dạng tấn công **Cross-Site Scripting (XSS)** và hướng dẫn biện pháp phòng chống trong môi trường PHP/MySQL. Mục đích chính là phục vụ học tập, nghiên cứu và trình bày trong phạm vi đề tài của Nhóm 38.

> Chỉ chạy lab trên máy chủ và hệ thống do bạn sở hữu hoặc được phép thử nghiệm. Không sử dụng mã trong repository để tấn công hệ thống người khác.

## Nội dung repository

- `SOURCE/demo_lab/`: Trang web PHP có chức năng đăng nhập và bình luận.
- `SOURCE/demo-lab.sql/`: Dữ liệu và cấu trúc cơ sở dữ liệu MySQL của lab.
- `SOURCE/xss-demo/`: Máy chủ thu thập dữ liệu demo cho bài thực hành.
- `SETUP/`: Tài liệu và tài nguyên hỗ trợ cài đặt.
- `SOFT/`: Hướng dẫn tải phần mềm và payload mẫu.
- `THESIS/`: Tiểu luận và slide của đề tài.
- `Thanh_vien_nhom.txt`: Thông tin thành viên nhóm.

## Yêu cầu

- Windows
- XAMPP hoặc môi trường tương đương
- PHP
- MariaDB/MySQL
- Trình duyệt web

## Cài đặt nhanh

### 1. Cài XAMPP

Cài XAMPP theo hướng dẫn trong `SETUP/HUONGDANCAIDAT.pdf` hoặc tải XAMPP tại:

https://www.apachefriends.org/download.html

Mở XAMPP Control Panel, khởi động **Apache** và **MySQL**.

### 2. Tạo cơ sở dữ liệu

1. Truy cập phpMyAdmin: `http://localhost/phpmyadmin`
2. Tạo database tên `demo_lab`
3. Tạo hai bảng `users` và `comments`
4. Thêm tài khoản quản trị mẫu:

| Username | Password |
|---|---|
| `admin` | `123456` |

Cấu hình kết nối tại `SOURCE/demo_lab/db.php` đang sử dụng:

- Host: `localhost:3307`
- User: `root`
- Password: trống
- Database: `demo_lab`

Nếu MySQL của XAMPP dùng cổng khác, cập nhật biến `$host` trong file `db.php`.

### 3. Chạy trang web lab

Nếu thư mục repository đã được đặt trong thư mục `htdocs` của XAMPP, truy cập:

```text
http://localhost/ten-thu-muc/SOURCE/demo_lab/login.php
```

Hoặc chạy trang bằng PHP CLI từ thư mục gốc của lab:

```powershell
cd "SOURCE\demo_lab"
C:\xampp\php\php.exe -S localhost:8888
```

Sau đó truy cập:

```text
http://localhost:8888/login.php
```

Tài khoản mặc định:

- Username: `admin`
- Password: `123456`

## Máy chủ thu thập dữ liệu demo

`SOURCE/xss-demo/log.php` cung cấp endpoint giả lập nhằm nhận dữ liệu test dưới dạng query parameter `d`. Khi chạy riêng máy chủ demo trên cổng `8000`:

```powershell
cd "SOURCE\xss-demo"
C:\xampp\php\php.exe -S localhost:8000
```

Endpoint:

```text
http://localhost:8000/log.php?d=<base64-data>
```

Chỉ sử dụng dữ liệu do chính lab tạo ra. Không đưa cookie, token hoặc thông tin cá nhân thật vào payload.

## Các dạng XSS đã mô phỏng

- **Stored XSS:** Nội dung bình luận được lưu trong cơ sở dữ liệu rồi hiển thị lại mà không mã hóa HTML.
- **DOM-based hoặc Reflected XSS:** Có thể mô phỏng bằng payload trong dữ liệu đầu vào hoặc URL tùy theo bài thực hành.

Trang lab đặt `cookie_httponly` là `false` và có CSP giới hạn source của script để phục vụ mục đích quan sát. Đây là cấu hình có chủ đích của lab, không nên áp dụng cho ứng dụng thực tế.

## Biện pháp phòng chống

- Mã hóa dữ liệu đầu ra bằng `htmlspecialchars(..., ENT_QUOTES, 'UTF-8')`.
- Không chèn dữ liệu không tin cậy trực tiếp vào HTML, thuộc tính, JavaScript hoặc URL.
- Sử dụng template engine có auto-escaping.
- Thiết lập `HttpOnly` và `Secure` cho cookie.
- Cấu hình CSP phù hợp, tránh `unsafe-inline` và `unsafe-eval`.
- Kiểm tra và chuẩn hóa dữ liệu đầu vào theo ngữ cảnh.
- Sử dụng truy vấn tham số hóa để phòng SQL Injection.
- Kiểm tra phiên đăng nhập và phân quyền phía máy chủ.

## Đội thực hiện

- Huỳnh Đức Huy
- Nguyễn Lê Minh Thuận
- Nguyễn Minh Vũ (Nhóm trưởng)

**Nhóm 38 - TẤN CÔNG XSS (CROSS-SITE SCRIPTING) VÀ BIỆN PHÁP PHÒNG CHỐNG**
