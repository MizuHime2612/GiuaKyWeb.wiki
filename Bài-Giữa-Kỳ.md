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

Dưới đây là hướng dẫn chi tiết về thiết kế cấu trúc và chức năng cho một website động sử dụng CodeIgniter 4 framework, cũng như phân tích và đề xuất cấu trúc, chức năng cho một website du lịch.

# Thiết kế cấu trúc và chức năng cho website động dựa trên nền tảng CodeIgniter 4

## 1. Cài đặt CodeIgniter 4
Trước tiên cần cài đặt CodeIgniter 4.
## 2. Cấu trúc thư mục dự án CodeIgniter 4
CodeIgniter 4 có cấu trúc rõ ràng và dễ quản lý:

* app/: Chứa các thành phần chính của ứng dụng như Controllers, Models, Views, Config, Filters.
* public/: Thư mục gốc phục vụ web, chứa index.php.
* writable/: Chứa các file log, cache, và các file tạm.
* tests/: Chứa các file kiểm thử.
* vendor/: Chứa các gói thư viện cài đặt qua Composer.

### Các thư mục con quan trọng trong app/
* Controllers/: Chứa các controller xử lý logic ứng dụng.
* Models/: Chứa các model tương tác với cơ sở dữ liệu.
* Views/: Chứa các file giao diện.
* Config/: Chứa các file cấu hình.
* Database/: Chứa các file migration và seeders.

## 3. Chức năng chính cho website động

##### Authentication
Sử dụng thư viện `Myth\Auth` để thêm chức năng đăng ký, đăng nhập, và quên mật khẩu.

Cài đặt Myth\Auth:

```bash
composer require myth/auth
php spark auth:install
php spark migrate
```

Cấu hình trong **app/Config/Filters.php** để kích hoạt middleware cho xác thực:

```php
public $globals = [
    'before' => [
        'honeypot',
        'csrf',
        'login' => ['except' => ['login', 'register', 'forgot', 'reset']],
    ],
    // ...
];
```

##### CRUD Operations
Tạo controller, model, và view cho một đối tượng, ví dụ: "Bài viết".

Tạo model **PostModel**:

```php
namespace App\Models;

use CodeIgniter\Model;

class PostModel extends Model
{
    protected $table = 'posts';
    protected $allowedFields = ['title', 'body'];
}
```

Tạo controller **PostController**:

```php
namespace App\Controllers;

use App\Models\PostModel;

class PostController extends BaseController
{
    public function index()
    {
        $model = new PostModel();
        $data['posts'] = $model->findAll();

        return view('posts/index', $data);
    }

    public function create()
    {
        return view('posts/create');
    }

    public function store()
    {
        $model = new PostModel();
        $model->save([
            'title' => $this->request->getPost('title'),
            'body' => $this->request->getPost('body'),
        ]);

        return redirect()->to('/posts');
    }

    // Other CRUD methods...
}
```

Tạo view **posts/index.php** và **posts/create.php**:

```html
<!-- posts/index.php -->
<h2>Posts</h2>
<ul>
    <?php foreach ($posts as $post): ?>
        <li><?= $post['title'] ?></li>
    <?php endforeach; ?>
</ul>
<a href="/posts/create">Create new post</a>

<!-- posts/create.php -->
<h2>Create Post</h2>
<form action="/posts/store" method="post">
    <label for="title">Title</label>
    <input type="text" name="title" id="title">
    <label for="body">Body</label>
    <textarea name="body" id="body"></textarea>
    <button type="submit">Create</button>
</form>
```

## 4. Phân tích và đề xuất cấu trúc, chức năng cho website du lịch

#### Chức năng chính

- **Quản lý Tour du lịch**: Thêm, sửa, xóa tour du lịch.
- **Đặt Tour**: Khách hàng có thể xem chi tiết tour và đặt tour.
- **Tìm kiếm Tour**: Tìm kiếm tour theo địa điểm, giá cả, thời gian.
- **Đánh giá và bình luận**: Khách hàng có thể đánh giá và bình luận về tour.
- **Quản lý người dùng**: Quản lý thông tin người dùng, phân quyền.
- **Blog**: Chia sẻ kinh nghiệm du lịch.
- **Liên hệ**: Form liên hệ và hỗ trợ khách hàng.
- **API**: Cung cấp API cho ứng dụng di động.

##### Cấu trúc cơ sở dữ liệu (Database Schema)
- **Users**: id, name, email, password, role.
- **Tours**: id, title, description, price, location, start_date, end_date.
- **Bookings**: id, user_id, tour_id, booking_date, status.
- **Reviews**: id, user_id, tour_id, rating, comment, created_at.
- **BlogPosts**: id, title, content, author_id, created_at, updated_at.
- **Contacts**: id, name, email, message, created_at.

#### Wireframe cơ bản

1. **Trang chủ**: Hiển thị các tour nổi bật, blog mới nhất.
2. **Trang danh sách tour**: Hiển thị danh sách tour, kèm bộ lọc.
3. **Trang chi tiết tour**: Chi tiết về tour, form đặt tour.
4. **Trang quản lý**: Dashboard cho quản trị viên, quản lý tour, người dùng, và đánh giá.
5. **Trang blog**: Danh sách bài viết, chi tiết bài viết.
6. **Trang liên hệ**: Form liên hệ, thông tin hỗ trợ.

#### Kế hoạch triển khai

1. **Lên kế hoạch chi tiết**: Bao gồm phân tích yêu cầu, lập kế hoạch công việc.
2. **Thiết kế giao diện**: Sử dụng các công cụ như Figma, Sketch để thiết kế.
3. **Phát triển backend**: Sử dụng CodeIgniter 4 để xây dựng API và logic xử lý.
4. **Phát triển frontend**: Sử dụng HTML, CSS, JavaScript hoặc tích hợp với frontend framework như Vue.js.
5. **Kiểm thử và triển khai**: Kiểm thử chức năng, sửa lỗi, và triển khai trên server.