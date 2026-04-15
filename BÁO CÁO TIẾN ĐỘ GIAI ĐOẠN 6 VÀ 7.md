BÁO CÁO TIẾN ĐỘ DỰ ÁN - GIAI ĐOẠN 6 VÀ 7 (BUỔI 6+7)

1. Mục tiêu giai đoạn 6 và 7

Tích hợp giải pháp thao tác dữ liệu hàng loạt (Nhập/Xuất Excel, xuất file PDF) nhằm giảm thiểu công sức nhập liệu thủ công cho bộ phận Đào tạo. Nâng cấp toàn diện các phân hệ Quản lý Giảng viên, Quản lý Điểm và Tra cứu điểm với các thuật toán tìm kiếm, sắp xếp nâng cao. Đồng thời, thiết lập hệ thống ràng buộc dữ liệu (Validation) chặt chẽ, phân quyền truy cập an toàn và tự động hóa các phép tính toán điểm số theo đúng quy chế đào tạo tín chỉ.

2. Nội dung công việc đã hoàn thành

2.1. Triển khai hệ thống Nhập/Xuất dữ liệu và Báo cáo (Import/Export & Reporting)

Đã hoàn thiện các module cho phép tương tác dữ liệu hai chiều (từ phần mềm ra file và ngược lại), đáp ứng tốt nhu cầu lưu trữ văn phòng:
•	Nghiệp vụ Excel: Áp dụng thư viện ClosedXML để xây dựng tính năng Nhập (Import) và Xuất (Export) danh sách Giảng viên, Bảng điểm sinh viên, và Kết quả tra cứu ra định dạng .xlsx. Các file xuất ra đều được định dạng chuyên nghiệp (in đậm tiêu đề, tô màu nền, tự động căn chỉnh độ rộng cột).
•	Nghiệp vụ PDF: Xây dựng tính năng xuất báo cáo điểm sang file PDF khổ A4 ngang (Landscape), tích hợp Font chữ Arial hỗ trợ tiếng Việt, đóng dấu Header quốc gia ("BỘ GIÁO DỤC") và thông tin Khoa/Lớp phục vụ công tác in ấn trực tiếp.

2.2. Nâng cấp nghiệp vụ Quản lý Giảng viên (CRUD & Validation)

•	Kiểm tra tính hợp lệ (Validation): Thiết lập 7 lớp kiểm tra ràng buộc trước khi lưu dữ liệu. Sử dụng Regex để chuẩn hóa định dạng Email (^[^@\s]+@[^@\s]+\.[^@\s]+$) và Số điện thoại (bắt đầu bằng 0, đúng 10 số). Thuật toán tự động tính tuổi dựa trên Ngày Sinh để chặn các trường hợp dưới 18 tuổi.
•	Tìm kiếm và sắp xếp nâng cao: Viết lại luồng truy xuất dữ liệu bằng LINQ AsQueryable(). Hỗ trợ tìm kiếm theo 4 tiêu chí (không phân biệt hoa/thường) và sắp xếp linh hoạt theo 3 trường dữ liệu (Tăng/Giảm).

2.3. Hoàn thiện phân hệ Quản lý Điểm và Tra cứu (Quy chế học vụ)

•	Tính toán tự động: Viết Model ViewModel xử lý ngầm các phép toán: Tính điểm trung bình môn (Quá trình 40% + Cuối kỳ 60%), tự động quy đổi sang Điểm hệ 4 (4.0, 3.0, 2.0, 1.0) và Điểm chữ (A, B, C, D, F).
•	Quy chế tiên quyết: Cài đặt "bức tường bảo vệ" ở cả chức năng Thêm điểm thủ công và Nhập từ Excel. Hệ thống sẽ quét bảng DieuKienMonHoc và từ chối lưu hoặc tự động bỏ qua dòng Excel nếu phát hiện sinh viên chưa hoàn thành môn tiên quyết.
•	Thống kê thời gian thực: Thuật toán tính toán Tín chỉ đạt, Tín chỉ tích lũy và Điểm Trung Bình Học Kỳ (GPA) ngay trên giao diện khi load danh sách.

3. CHI TIẾT CÁC NÂNG CẤP CỦA GIAI ĐOẠN 6 VÀ 7

3.1. Phân hệ Quản lý Điểm (UC_Diem.cs)

•	Xuất bảng điểm (btnXuat_Click): Tự động đặt tên file thông minh Diem_[TênSV]_[HọcKỳ].xlsx để tránh trùng lặp.
•	Nhập bảng điểm (btnNhap_Click): Đọc file chuẩn mẫu. Báo cáo chi tiết số lượng môn được cập nhật thành công và số môn bị bỏ qua do vi phạm quy chế tiên quyết.
•	Kiểm soát luồng dữ liệu: Tách biệt Model hiển thị (DiemViewModel) và Entity CSDL để an toàn hóa quá trình xử lý công thức tính điểm.

3.2. Phân hệ Quản lý Giảng viên (UC_GiangVien.cs)

•	Tìm kiếm (Advanced Search): Loại tìm kiếm đa dạng: Mã Giảng Viên, Họ Tên, Giới Tính, Số Điện Thoại. Tích hợp lệnh ToLower() để so sánh an toàn.
•	Sắp xếp (Advanced Sort): Sắp xếp theo Mã GV, Họ Tên, Ngày Sinh kết hợp RadioButton (Tăng/Giảm) qua hàm OrderBy/OrderByDescending.
•	Quản lý Giao diện: Tự động đồng bộ RadioButton (Nam/Nữ) qua sự kiện CurrentChanged của BindingSource. Khóa cứng các ComboBox (Học vị, Khoa) bắt buộc người dùng chọn chứ không được nhập tay.
•	Xử lý Import an toàn: Tự động kiểm tra trùng lặp khóa chính (Mã GV), tự ép kiểu DateTime sang DateOnly để khớp với CSDL và thông báo chi tiết số bản ghi import lỗi.

3.3. Phân hệ Tra cứu điểm tổng quát (UC_TraCuuDiem_Container.cs)

•	Lọc động nhiều cấp: Hỗ trợ lọc danh sách sinh viên lồng nhau theo cấp bậc (Tất cả -> Khoa -> Lớp). Hàm CapNhatDuLieuMoiNhat() giúp reload ComboBox Khoa/Lớp mượt mà không làm crash ứng dụng.
•	Phân quyền Role-based Access (RBAC):
o Quản lý Điểm: Giấu/khóa toàn bộ TextBox điểm nếu Session.RoleID == 1 (Sinh viên đăng nhập), chỉ cấp quyền sửa cho Admin/Giảng viên.
o Tra cứu: Sinh viên chỉ xem được duy nhất điểm của chính mình. Admin và Giảng viên được cấp quyền truy xuất toàn trường.
•	Điều hướng (Navigation): Xây dựng hàm XemChiTietSinhVien() giúp chuyển cảnh mượt mà từ màn hình danh sách (Container) sang UserControl chi tiết (UC_TraCuu_ChiTiet), kèm theo cơ chế ẩn/hiện panel hợp lý.

4. Định hướng công việc tiếp theo

•	Triển khai giao diện Chấm Điểm dành riêng cho Giảng viên (Áp dụng thiết kế thẻ Card động hiển thị lớp học phần).
•	Hoàn thiện thuật toán xử lý điểm nâng cao (Cộng dồn điểm thi lại, điểm thi cải thiện theo quy chế).
•	Tăng cường tính bảo mật của hệ thống bằng mật khẩu thứ cấp và module Audit Trail (Nhật ký hoạt động hệ thống).