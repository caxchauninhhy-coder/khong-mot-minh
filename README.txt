KHÔNG MỘT MÌNH – BẢN ONLINE TÍCH HỢP API
Phiên bản trò chơi: 2.2.4 Online
API: https://script.google.com/macros/s/AKfycbw08XhdXWo9Un4VY-nvzBk4esCRX7o7OEOcCHl98gVoCED7z7pr1VLJVmER-Cauw3cRvA/exec

1. ĐÃ TÍCH HỢP
- Xác thực mã truy cập qua Apps Script API; không còn danh sách mã cố định trong trình duyệt.
- 4 mã trong bảng Codes của KMM - THI CHINH THUC có quyền như nhau.
- Mã trong bảng Codes của KMM - DEV - KIEM THU chỉ vào môi trường DEV.
- Kết quả thi được gửi lên máy chủ; bảng xếp hạng được đọc trực tuyến.
- DEV và thi chính thức dùng hai bảng tính tách biệt.
- Chơi tự do vẫn không lưu kết quả.
- Giữ nguyên ngân hàng câu hỏi, hình ảnh, âm thanh và cơ chế chơi của bản 2.2.4.

2. CẤU TRÚC ĐƯA LÊN GITHUB PAGES
- index.html
- assets/
- LICENSES/
Các tệp phải được tải lên ở thư mục gốc của repository hoặc thư mục được chọn làm GitHub Pages source.
Không đổi tên hoặc di chuyển riêng thư mục assets.

3. CẤU HÌNH MÃ
Mã truy cập được quản lý tại Google Sheets:
- KMM - THI CHINH THUC > Codes: nhập 4 mã chính thức.
- KMM - DEV - KIEM THU > Codes: nhập 1 mã DEV.
Các cột: code | type | active | maxUses | uses | label
Đối với mã được phép sử dụng không giới hạn: active=TRUE, maxUses=0.
Bốn mã chính thức phải có type=official; mã DEV phải có type=dev.
Không cần sửa mã nguồn khi thay đổi mã trong Sheets.

4. KIỂM TRA TRƯỚC KHI CÔNG BỐ
- Kiểm tra endpoint health.
- Kiểm tra đủ 4 mã chính thức (mỗi mã xác thực mode=official).
- Kiểm tra mã DEV (xác thực mode=dev).
- Chơi thử một lượt bằng mã DEV và xác nhận dữ liệu chỉ xuất hiện trong bảng DEV.
- Chỉ sau đó mới kiểm tra lượt thi chính thức và xác nhận dữ liệu chỉ xuất hiện trong bảng chính thức.
- Kiểm tra bảng xếp hạng từ một thiết bị/trình duyệt khác.

5. LƯU Ý QUAN TRỌNG
- Đây là bản tích hợp mã nguồn; chưa tự động tải lên hoặc bật GitHub Pages.
- Bản này gửi kết quả từ trình duyệt lên máy chủ. Máy chủ kiểm tra mã, trường thông tin, giới hạn điểm/thời gian và chống gửi trùng request, nhưng chưa xác minh lại từng câu trả lời từ phía máy chủ. Không dùng riêng cơ chế này làm căn cứ trao giải có giá trị cao nếu chưa bổ sung biện pháp chống gian lận.
- Bảng xếp hạng hiển thị họ tên, trường, lớp theo phương án đã thống nhất. Cần bảo đảm đã có thông báo và chấp thuận/phê duyệt phù hợp về việc công khai dữ liệu cá nhân của người tham gia, nhất là học sinh.
- Không chạy lại hàm setup() trong Apps Script. Không cần thay Code.gs nếu API v1.1 đang hoạt động như các lần kiểm tra vừa thực hiện.
- Nếu sửa Code.gs hoặc thay đổi cấu trúc API, cần triển khai phiên bản mới và cập nhật endpoint tương ứng trong index.html.

6. CÁCH CHẠY THỬ
Mở bằng GitHub Pages/HTTPS sau khi tải lên repository. Không đánh giá kết nối API bằng cách mở file index.html trực tiếp từ ổ đĩa (file://).
