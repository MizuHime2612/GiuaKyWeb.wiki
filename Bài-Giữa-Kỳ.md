# Câu 1:
## 1. Giới thiệu:
1.1 Ưu Điểm
* Nhẹ và Hiệu Suất Cao:
  * CodeIgniter có kích thước nhẹ và không yêu cầu quá nhiều tài nguyên hệ thống, giúp cải thiện hiệu suất của ứng dụng web.
* Dễ Dàng Học và Sử Dụng:
  * Cấu trúc đơn giản và tài liệu phong phú, chi tiết giúp các lập trình viên, kể cả người mới, dễ dàng tiếp cận và sử dụng.
* Cấu Trúc MVC Rõ Ràng:
  * CodeIgniter tuân theo mô hình MVC (Model-View-Controller) giúp tổ chức mã nguồn rõ ràng, dễ bảo trì và mở rộng.
* Tài Liệu và Hỗ Trợ Cộng Đồng Tốt:
  * Tài liệu chính thức chi tiết cùng với sự hỗ trợ mạnh mẽ từ cộng đồng lập trình viên trên nhiều diễn đàn và blog.
* Tính Linh Hoạt Cao:
  * Cho phép các lập trình viên tuỳ chỉnh và mở rộng dễ dàng theo nhu cầu của dự án.
* Tích Hợp và Hỗ Trợ Nhiều Thư Viện:
  * Cung cấp sẵn nhiều thư viện giúp xử lý các công việc phổ biến như gửi email, tạo form, xử lý tệp tin, bảo mật và nhiều tính năng khác.

1.2 Nhược Điểm
* Thiếu Một Số Tính Năng Hiện Đại:
  * So với các framework khác như Laravel hay Symfony, CodeIgniter thiếu một số tính năng hiện đại và công cụ hỗ trợ phát triển.
* Hạn Chế về Mặt Bảo Mật:
  * Một số tính năng bảo mật tiên tiến không được tích hợp sẵn, đòi hỏi lập trình viên phải tự cài đặt và cấu hình.
* Không Hỗ Trợ Tốt Cho RESTful API:
  * So với các framework khác, CodeIgniter không hỗ trợ tốt cho việc xây dựng RESTful API mà cần phải thêm các gói hoặc thực hiện các tùy chỉnh.
* Thiếu Tính Năng ORM (Object-Relational Mapping):
  * Không có một ORM mạnh mẽ tích hợp sẵn như Eloquent của Laravel, việc làm việc với cơ sở dữ liệu có thể phức tạp hơn.
* Cập Nhật và Phát Triển:
  * CodeIgniter đã có thời gian chững lại trong phát triển và cập nhật, điều này có thể khiến nó trở nên lỗi thời so với các framework khác đang phát triển nhanh chóng.
## 2. Cài đặt:
Yêu cầu PHP từ phiên bản 7.3
### Cài đặt CodeIgniter
B1: Tải CodeIgniter: Truy cập trang web chính thức của CodeIgniter [codeigniter.com](https://codeigniter.com/) và tải phiên bản mới nhất.

B2: Giải nén: Giải nén file tải về vào thư mục gốc của web server của bạn (ví dụ: htdocs nếu bạn sử dụng XAMPP).

B3: Cấu hình cơ bản:
    
    Base URL: Mở file app/Config/App.php và cấu hình biến $baseURL để trỏ đến URL gốc của dự án.
    
    Database: Mở file app/Config/Database.php để cấu hình kết nối cơ sở dữ liệu.
## 3. Cấu trúc
a. Tạo Controller
Tạo một file LoginController.php trong thư mục app/Controllers/ 

b. Tạo View
Tạo một file LoginView.php trong thư mục app/Views/

c. Tạo Model
Tạo một file LoginModel.php trong thư mục app/Models/

d. Cấu hình Route
Mở file app/Config/Routes.php và thêm route cho controller vừa tạo
## 4. Chạy Dự Án
Mở terminal chạy lệnh: php spark serve


![image](https://github.com/MizuHime2612/GiuaKyWeb/assets/124748182/c1efebb5-0198-40f5-b8e3-729e198e9483)



