Internet Question Database
==========================

Project Structure
-----------------
- public/ : Trang dành cho người dùng đã đăng nhập, gồm:
  * public/index.php : Trang chủ sau đăng nhập.
  * public/contact.php : Form gửi liên hệ (lưu và gửi email).
  * public/user/ : Chức năng CRUD câu hỏi cho người dùng thường (questions, add, edit, delete).
  * public/login/ : Luồng đăng nhập, đăng ký, đăng xuất, forbidden.
- admin/ : Khu vực quản trị chia theo đối tượng:
  * admin/dashboard/ : Trang chào quản trị viên.
  * admin/questions/ : CRUD câu hỏi cho admin (index/add/edit/delete).
  * admin/modules/ : Quản lý module (index/add/edit/delete).
  * admin/users/ : Quản lý người dùng (index/add/edit/delete).
  * admin/contacts/ : Danh sách và xoá liên hệ gửi đến.
- includes/ : Function dùng chung (Auth, kết nối DB, truy vấn, upload ảnh).
- templates/ : View HTML chia theo public/ và admin/.
- assets/ : CSS và hình ảnh.
- scripts/ : Script tạo bảng database.
- index.php : Chuyển hướng về public/index.php.

Luồng Đăng nhập và Quyền hạn
-----------------------------
- includes/Auth.php xử lý session, đăng nhập, đăng xuất, kiểm tra quyền.
- requireLogin() chuyển hướng về public/login/index.php nếu chưa login.
- requireRole('admin') chuyển hướng về public/login/forbidden.php nếu không phải admin.
- Người dùng đăng nhập tại public/login/index.php, xử lý bởi process.php.

Chức năng Chính
----------------
1. Người dùng thường (public/user/)
	- questions.php: Xem câu hỏi của mình, xem danh sách câu hỏi chung, tìm kiếm.
	- addquestion.php: Tạo câu hỏi mới, upload ảnh (tự lưu vào assets/images).
	- editquestion.php: Sửa nội dung, module, ảnh của câu hỏi.
	- deletequestion.php: Xoá câu hỏi (POST).

2. Quản trị viên (admin/...)
	- questions/: Quản lý toàn bộ câu hỏi, bao gồm gán user, module, upload ảnh.
	- modules/: Thêm, sửa, xoá module, hiển thị danh sách.
	- users/: Quản lý người dùng (tạo, sửa vai trò, cập nhật mật khẩu, xoá).
	- contacts/: Xem danh sách liên hệ từ form public, xoá từng mục.
	- dashboard/: Trang chào đơn giản sau khi đăng nhập admin.

3. Form liên hệ
	- public/contact.php: Gửi nội dung liên hệ, lưu DB, cố gắng gửi email tới admin.

4. Đăng ký
	- public/login/signup.php: Tạo tài khoản user mới, đăng nhập tự động sau khi tạo.

Tài nguyên Tĩnh
---------------
- assets/css/questions.css: Style chính cho toàn site.
- assets/images/: Hình mặc định và ảnh người dùng upload.

Lưu ý Triển khai
----------------
- AUTH_BASE_PATH (trong includes/Auth.php) mặc định là /COMP1841/cw. Điều chỉnh nếu đường dẫn gốc thay đổi.
- Mọi đường dẫn tới CSS/JS/route đều dùng AUTH_BASE_PATH để chạy đúng khi deploy trong thư mục con.
- MySQL: sử dụng các script trong scripts/ để tạo bảng (users, modules, contacts...).
- Backup trước khi tái cấu trúc: c:\xampp\htdocs\COMP1841\cw_backup_20251129.
