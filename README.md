# 🛍️ IVY MODA - E-Commerce Platform

> Website bán quần áo thời trang với kiến trúc MVC tùy chỉnh, tích hợp AI Chatbot, thanh toán MoMo và Email marketing.

![PHP](https://img.shields.io/badge/PHP-7.4+-777BB4?style=flat&logo=php&logoColor=white)
![MySQL](https://img.shields.io/badge/MySQL-8.0+-4479A1?style=flat&logo=mysql&logoColor=white)
![License](https://img.shields.io/badge/License-MIT-green.svg)

---

## 📋 Mục Lục

- [✨ Tính Năng Chính](#-tính-năng-chính)
- [🚀 Công Nghệ Sử Dụng](#-công-nghệ-sử-dụng)
- [💻 Yêu Cầu Hệ Thống](#-yêu-cầu-hệ-thống)
- [⚡ Cài Đặt Nhanh](#-cài-đặt-nhanh)
- [📖 Hướng Dẫn Cài Đặt Chi Tiết](#-hướng-dẫn-cài-đặt-chi-tiết)
- [⚙️ Cấu Hình](#️-cấu-hình)
- [🧱 Cấu Trúc Dự Án](#-cấu-trúc-dự-án) <!-- nếu bạn có thêm -->
- [📌 Sử Dụng](#-sử-dụng)              <!-- nếu bạn có thêm -->
- [🔐 Tài Khoản Demo](#-tài-khoản-demo)
- [🐛 Troubleshooting](#-troubleshooting)
- [📝 Development Notes](#-development-notes)
- [🤝 Contributing](#-contributing)
- [📄 License](#-license)
- [👨‍💻 Author](#-author)
- [🙏 Acknowledgments](#-acknowledgments)
- [📞 Support](#-support)

---

## ✨ Tính Năng Chính

### 🎯 Frontend (Khách Hàng)

- ✅ **Xem & Tìm Kiếm Sản Phẩm**  
  Lọc theo danh mục, giá, màu sắc, size.
- 🛒 **Giỏ Hàng Thông Minh**  
  Session-based cart với AJAX.
- 💳 **Thanh Toán MoMo**  
  Tích hợp MoMo Payment Gateway.
- 🤖 **AI Chatbot**  
  Hỗ trợ khách hàng 24/7 với Google Gemini AI.
- ⭐ **Đánh Giá & Nhận Xét**  
  Review sản phẩm với rating.
- 👤 **Quản Lý Tài Khoản**  
  Profile, đơn hàng, lịch sử mua hàng.
- 📧 **Email Notification**  
  Xác nhận đơn hàng, trạng thái giao hàng.

### 🔐 Admin Panel

- 📊 **Dashboard** – Thống kê doanh thu, đơn hàng, sản phẩm.
- 🏷️ **Quản Lý Sản Phẩm** – CRUD sản phẩm, upload nhiều ảnh.
- 📁 **Quản Lý Danh Mục** – Danh mục phân cấp (hierarchical categories).
- 📦 **Quản Lý Đơn Hàng** – Cập nhật trạng thái, xuất báo cáo.
- 👥 **Quản Lý Người Dùng** – User roles & permissions.
- 🎁 **Khuyến Mãi & Giảm Giá** – Mã giảm giá, chương trình khuyến mãi.
- 💬 **Quản Lý Chatbot** – Quản lý FAQ, training data.
- 📈 **Báo Cáo & Thống Kê** – Báo cáo doanh thu, phân tích.

---

## 🚀 Công Nghệ Sử Dụng

### Backend

- **PHP 7.4+** – Custom MVC Framework.
- **MySQL 8.0+** – Kết nối database qua PDO.
- **Composer** – Quản lý dependencies.
- **PHPMailer 6.8** – Dịch vụ gửi email.

### Frontend

- **HTML5/CSS3** – Responsive UI.
- **JavaScript (ES6+)** – Tương tác động.
- **jQuery** – AJAX requests.
- **Bootstrap 5** – UI Framework.

### Integrations

- **Google Gemini AI** – Chatbot intelligence.
- **MoMo Payment API** – Thanh toán trực tuyến.
- **SMTP (Gmail)** – Gửi email thông báo.

### Architecture

- **Custom MVC Pattern** – Tách biệt Model–View–Controller.
- **RESTful-style Routing** – Đường dẫn URL thân thiện.
- **Session Management** – Xác thực đăng nhập an toàn.
- **PDO với Prepared Statements** – Chống SQL injection.

---

## 💻 Yêu Cầu Hệ Thống

### Bắt Buộc

- **PHP**: >= 7.4 (khuyến nghị 8.0+)
- **MySQL**: >= 5.7 hoặc MariaDB >= 10.2
- **Composer**: Latest version
- **Web Server**: Apache 2.4+ hoặc Nginx
- **PHP Extensions**:
  - `pdo_mysql`
  - `mbstring`
  - `openssl`
  - `curl`
  - `gd` (image processing)
  - `fileinfo`

### Khuyến Nghị

- **OS**: Windows 10/11, Ubuntu 20.04+, macOS 12+
- **RAM**: >= 2GB
- **Disk Space**: >= 500MB

### Development Tools

- **XAMPP / WAMP / MAMP** (tùy hệ điều hành)
- **Git** – Version control
- **VS Code** – Code editor (khuyến nghị)

---

## ⚡ Cài Đặt Nhanh

### Option 1: Auto Setup Script (Windows)

```bat
:: 1. Clone repository
git clone https://github.com/quangtus/ivymoda.git
cd ivymoda/ivymoda_mvc

:: 2. Chạy script tự động
setup.bat

:: 3. Import database (script sẽ hướng dẫn)

:: Truy cập:
:: http://localhost/ivymoda/ivymoda_mvc/public
