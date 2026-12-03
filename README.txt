KHÔNG MỘT MÌNH – BẢN ONLINE TÍCH HỢP API
Phiên bản: 2.2.11 Online
Nền tảng: GitHub Pages (giao diện) + Google Apps Script API + Google Sheets
API: https://script.google.com/macros/s/AKfycbw08XhdXWo9Un4VY-nvzBk4esCRX7o7OEOcCHl98gVoCED7z7pr1VLJVmER-Cauw3cRvA/exec

1. NỘI DUNG PHIÊN BẢN 2.2.11
- Sửa thứ tự lớp hiển thị trên điện thoại: nhân vật/quái vật không còn che khung câu hỏi và đáp án.
- Tối ưu màn hình bắt đầu ở chế độ điện thoại nằm ngang để nội dung vừa khung, không cần cuộn.
- Giữ cỡ chữ và vùng chạm đủ lớn; giữ nguyên API, ngân hàng 120 câu, nhân vật, hình ảnh, âm thanh và luật chơi.
- Căn giữa nội dung hai ghi chú Chơi tự do/Dự thi chính thức ở màn hình đăng nhập.
- Căn giữa thông báo chế độ chơi tự do ở màn hình kết quả.
- Tăng kích thước khung câu hỏi, cỡ chữ câu hỏi và 4 phương án; tăng chiều cao vùng bấm trên điện thoại.
- Phóng to bảng đăng nhập, ô nhập mã và nút thao tác để dễ đọc, dễ chạm.
- Tăng mức sử dụng chiều rộng màn hình; giữ chế độ điện thoại nằm ngang và không cuộn trang ở màn chơi.
- Kế thừa bản online đã tích hợp API và cơ chế xác thực mã truy cập qua Apps Script.
- Điều chỉnh giao diện đăng nhập: bỏ nhãn nền tảng ở góc trên và dòng thông tin phiên bản/âm thanh ở chân trang.
- Tối ưu khung câu hỏi để hạn chế cuộn nội bộ; giữ hiển thị cấp độ/chủ đề, thời gian đếm ngược, thanh thời gian và thông tin điểm câu hỏi.
- Mở rộng giao diện theo chiều rộng màn hình; bố trí lại chiều cao khung chơi theo vùng hiển thị thực tế.
- Tối ưu hiển thị máy tính và điện thoại nằm ngang; hạn chế cuộn trang và giữ HUD, câu hỏi, nút điều khiển trong vùng nhìn.
- Giữ nguyên ngân hàng câu hỏi, nhân vật, hình ảnh, âm thanh, luật chơi và cấu trúc API của bản online nền.

2. CÁC CHỨC NĂNG ONLINE ĐÃ TÍCH HỢP Ở BẢN NỀN
- Xác thực mã truy cập qua Apps Script API; không lưu danh sách mã cố định trong trình duyệt.
- Mã trong bảng Codes của KMM - THI CHINH THUC dùng cho môi trường thi chính thức.
- Mã trong bảng Codes của KMM - DEV - KIEM THU chỉ vào môi trường DEV.
- Kết quả được gửi lên máy chủ; bảng xếp hạng được đọc trực tuyến.
- DEV và thi chính thức sử dụng hai bảng tính tách biệt.
- Chơi tự do không lưu kết quả (nếu được bật trong cấu hình giao diện hiện hành).

3. CẤU TRÚC GITHUB PAGES
- index.html: giao diện và mã trò chơi.
- assets/: tài nguyên hình ảnh/âm thanh của trò chơi.
- LICENSES/: thông tin giấy phép tài nguyên.
- README.txt: hướng dẫn của bản online hiện tại.
Các tệp phải nằm đúng đường dẫn tương đối ở thư mục gốc của repository hoặc thư mục được chọn làm GitHub Pages source. Không đổi tên hoặc di chuyển riêng thư mục assets.

4. QUẢN LÝ MÃ TRUY CẬP
Mã truy cập được quản lý trong Google Sheets, tại tab Codes của từng bảng tính:
- KMM - THI CHINH THUC: mã dự thi chính thức.
- KMM - DEV - KIEM THU: mã kiểm thử DEV.
Các cột: code | type | active | maxUses | uses | label.
Với mã được phép sử dụng không giới hạn: active=TRUE, maxUses=0.
Không cần sửa mã nguồn khi thay đổi mã trong Sheets. Không chia sẻ công khai mã truy cập.

5. KIỂM TRA TRƯỚC KHI CÔNG BỐ
- Kiểm tra endpoint health.
- Kiểm tra mã chính thức trả về mode=official.
- Kiểm tra mã DEV trả về mode=dev.
- Chơi thử bằng mã DEV và xác nhận dữ liệu chỉ xuất hiện trong bảng DEV.
- Chỉ sau đó mới kiểm tra lượt thi chính thức và xác nhận dữ liệu chỉ xuất hiện trong bảng chính thức.
- Kiểm tra bảng xếp hạng từ một thiết bị/trình duyệt khác.
- Kiểm tra giao diện trên máy tính và điện thoại xoay ngang; xác nhận không bị cắt mất thời gian, thanh thời gian hoặc phần mô tả câu hỏi.

6. LƯU Ý VỀ AN TOÀN VÀ DỮ LIỆU
- Đây là hệ thống nhận kết quả do trình duyệt gửi lên máy chủ. Máy chủ kiểm tra mã, trường thông tin và giới hạn điểm/thời gian, nhưng chưa xác minh lại từng câu trả lời từ phía máy chủ. Không dùng riêng cơ chế này làm căn cứ trao giải có giá trị cao nếu chưa bổ sung biện pháp chống gian lận.
- Bảng xếp hạng có thể hiển thị họ tên, trường, lớp theo cấu hình. Cần bảo đảm đã có thông báo và phê duyệt/chấp thuận phù hợp về việc công khai dữ liệu cá nhân của người tham gia, nhất là học sinh.
- Không chạy lại hàm setup() trong Apps Script. Không thay Code.gs hoặc tạo lại Google Sheets nếu API hiện tại vẫn hoạt động.
- Nếu sửa Code.gs hoặc thay đổi cấu trúc API, cần triển khai phiên bản mới và cập nhật endpoint tương ứng trong index.html.

7. CÁCH CHẠY
Truy cập trò chơi qua GitHub Pages/HTTPS sau khi commit và chờ triển khai hoàn tất. Không đánh giá kết nối API bằng cách mở index.html trực tiếp từ ổ đĩa (file://).
