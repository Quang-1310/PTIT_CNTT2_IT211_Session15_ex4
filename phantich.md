Phần 1 - Phân tích logic
1. Vai trò của UserDetailsService và PasswordEncoder trong Spring Security
Trong kiến trúc của Spring Security, quá trình xác thực (Authentication) được vận hành như một dây chuyền phối hợp 
giữa nhiều thành phần, trong đó UserDetailsService và PasswordEncoder đóng vai trò cốt lõi tại tầng xử lý dữ liệu:

UserDetailsService (Trình kết nối dữ liệu người dùng): * Vai trò: Đây là một functional interface chứa phương thức duy nhất:loadUserByUsername(String username).

Chức năng: Thành phần này chịu trách nhiệm tìm kiếm và trích xuất thông tin tài khoản (Mật khẩu băm, danh sách quyền/roles...) 
từ một nguồn lưu trữ  dựa trên tên đăng nhập do client gửi lên. Nó đóng gói dữ liệu thô từ DB 
thành một đối tượng UserDetails mà Spring Security có thể hiểu được.

PasswordEncoder (Trình quản lý và xác mã hóa mật khẩu):

Vai trò: Chịu trách nhiệm mã hóa mật khẩu khi đăng ký và so khớp mật khẩu khi đăng nhập.

Chức năng: Gồm 2 hàm chính là encode(CharSequence rawPassword) (băm mật khẩu thô) và 
matches(CharSequence rawPassword, String encodedPassword)(đối chiếu mật khẩu người dùng nhập với chuỗi băm trong DB). 
AuthenticationProvider sẽ gọi hàm matches này để đưa ra quyết định tài khoản có hợp lệ hay không.

2. Sự nguy hiểm của Mật khẩu 'Plain Text' và NoOpPasswordEncoder
Việc lưu trữ mật khẩu dạng văn bản thuần túy hoặc sử dụng NoOpPasswordEncoder (không mã hóa) là một sai lầm chí mạng trong an toàn thông tin vì những lý do sau:

Nguy cơ rò rỉ nội bộ: Ngay cả khi hệ thống tường lửa, an ninh mạng bảo vệ Database cực kỳ nghiêm ngặt trước các Hacker bên ngoài, thì những người có quyền truy cập vào DB (như DBA, lập trình viên Backend, DevOps, nhân viên hệ thống) đều có thể nhìn thấy toàn bộ mật khẩu của người dùng.

Hậu quả khi bị chiếm quyền kiểm soát (SQL Injection/Data Leak): Nếu ứng dụng dính lỗ hổng SQL Injection hoặc server bị chiếm quyền điều khiển cục bộ, Hacker sẽ kết xuất (dump) toàn bộ bảng users. Mật khẩu dạng plain text lúc này sẽ lập tức bị lộ hoàn toàn.

Hiệu ứng dây chuyền: Người dùng có xu hướng dùng chung một mật khẩu cho nhiều dịch vụ (Email, Ngân hàng, Facebook...). Khi mật khẩu tại 'EduLibrary Corp' bị lộ ở dạng thuần túy, Hacker sẽ dùng thông tin đó để tấn công chiếm đoạt các tài khoản quan trọng khác của họ trên Internet.

3. Tại sao BCryptPasswordEncoder được khuyến nghị rộng rãi?
BCrypt là một thuật toán băm mật khẩu được thiết kế dựa trên mật mã Blowfish, sở hữu những đặc tính ưu việt giúp chống lại các kỹ thuật bẻ khóa hiện đại:

Cơ chế muối ngẫu nhiên (Salt): Mỗi lần mã hóa, BCrypt tự động tạo ra một chuỗi muối (Salt) ngẫu nhiên và trộn vào mật khẩu trước khi băm. Vì vậy, cùng một mật khẩu "password123", nếu băm 2 lần khác nhau sẽ cho ra 2 chuỗi kết quả hoàn toàn khác nhau. Điều này vô hiệu hóa hoàn toàn kiểu tấn công sử dụng bảng băm sẵn (Rainbow Table Attack).

Cơ chế làm chậm phần cứng (Work Factor/Adaptive Cost): BCrypt cho phép cấu hình hệ số kiểm soát (Cost từ 4 đến 31). 
Hệ số này quyết định số vòng lặp tính toán để cho ra kết quả băm. Khi phần cứng máy tính ngày càng mạnh (GPU, ASIC), 
ta chỉ cần nâng chỉ số Cost này lên để làm chậm quá trình băm. Điều này khiến các cuộc tấn công dò mã tốc độ cao 
(Brute-Force Attack) trở nên bất khả thi vì chi phí thời gian và tài nguyên máy tính để thử sai là quá lớn.

Phần 2 - Thực thi
graph TD 
A(Người dùng / Client) -->|1. Gửi Username & Password thô| 
B(AuthenticationFilter) B -->|2. Đóng gói thành UsernamePasswordAuthenticationToken| 
C(AuthenticationManager) C -->|3. Chuyển tiếp yêu cầu xác thực| D(DaoAuthenticationProvider)
D -->|4. Gọi loadUserByUsername| E(CustomUserDetailsService)
E -->|5. Truy vấn SQL/JPA| F(Database Thư viện)
F -->|6. Trả về thông tin User entity| E
E -->|7. Đóng gói và trả về đối tượng UserDetails| D

D -->|8. Truyền mật khẩu thô từ Client & mật khẩu băm từ UserDetails| G(PasswordEncoder / BCrypt)
G -->|9. Kiểm tra matches| D

D -->|10. Xác thực thành công: Tạo Authentication object| C
C -->|11. Lưu thông tin vào SecurityContextHolder| B
B -->|12. Phản hồi kết quả: Đăng nhập thành công| A

style E fill:#f9f,stroke:#333,stroke-width:2px
style G fill:#bbf,stroke:#333,stroke-width:2px
style F fill:#fbb,stroke:#333,stroke-width:2px