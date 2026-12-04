KHÔNG MỘT MÌNH
Phiên bản giao diện: 2.2.15
Tên hiển thị khi chia sẻ: Không một mình - Đi tìm Đại sứ an toàn số học đường
Nền tảng: GitHub Pages + Cloudflare Worker API Gateway + Google Apps Script + Google Sheets
API trò chơi: https://kmm-api-gateway.caxchauninh-hy.workers.dev

1. NỘI DUNG PHIÊN BẢN 2.2.15
- Cập nhật tiêu đề chia sẻ qua Zalo/Facebook thành: "Không một mình - Đi tìm Đại sứ an toàn số học đường" bằng Open Graph và Twitter Card metadata.
- Đồng bộ tiêu đề tab trình duyệt; không thay đổi tên logo hiển thị trong trò chơi.
- Bổ sung cơ chế khôi phục độ rõ của nhân vật ngay khi người chơi chọn đáp án.
- Khi câu hỏi đang chờ trả lời, nhân vật chính và NPC đi qua vùng câu hỏi/đáp án được giảm độ đậm để hạn chế che chữ.
- Khi người chơi chọn một phương án, biến trạng thái answered chuyển sang true; từ khung hình kế tiếp, nhân vật chính và NPC không còn bị áp dụng hiệu ứng làm mờ do chồng lấp.
- Khi NPC có hiệu ứng riêng như bị đánh bại hoặc biến mất, alpha hoạt ảnh riêng của NPC vẫn được giữ nguyên; thay đổi này chỉ gỡ lớp làm mờ do đi qua khung câu hỏi.
- Giữ nguyên thứ tự lớp: khung câu hỏi bên dưới nhân vật/NPC; HUD nằm trên nhân vật/NPC; cửa sổ giao diện nằm trên cùng.
- Không thay đổi nội dung 120 câu hỏi, phương án, đáp án, cách tính điểm, lượt chơi, âm thanh, hình ảnh hoặc chuyển động; bổ sung bộ nhớ lưu tiến trình và kết quả chờ gửi như mô tả bên dưới.
- Cập nhật gameVersion gửi cùng kết quả thành 2.2.15-offline-resume.

- Bổ sung Service Worker (sw.js) để lưu bản game index.html và toàn bộ 17 tệp âm thanh (nhạc nền, hiệu ứng, giọng đọc) trong Cache Storage; sau khi tải trang và xác thực mã thành công, người chơi có thể tiếp tục chơi khi mất Internet mà không cần gọi máy chủ trong quá trình trả lời.
- Sau khi điền Họ tên, Trường, Lớp và bắt đầu thi, game lưu tự động tiến trình (điểm, lượt còn lại, thứ tự câu hỏi, hàng chờ câu sai, câu đang làm, thời gian và trạng thái hoạt ảnh) vào localStorage khoảng mỗi 0,75 giây và tại các thao tác quan trọng.
- Khi tải lại trang thông thường, game tự khôi phục phiên thi còn dang dở; không tạo lại 120 câu, không đặt lại điểm hoặc lượt.
- Khi kết thúc lượt, kết quả được lưu cục bộ trước khi gửi lên Worker. Nếu chưa có Internet hoặc chưa xác nhận được, kết quả được giữ lại và tự gửi lại khi tab đang mở và mạng hoạt động trở lại, hoặc khi mở game lại sau khi có mạng; giữ nguyên requestId giữa các lần gửi lại. Việc chặn bản ghi trùng phụ thuộc Apps Script xử lý idempotency theo requestId; cần xác nhận bằng thử nghiệm DEV trước khi triển khai rộng.
- Không thay đổi ngân hàng 120 câu hỏi, luật tính điểm, lượt chơi, giao diện chính, hai Google Sheets hoặc cấu hình Apps Script/Cloudflare Worker.
- Lưu ý: Ctrl+F5/Shift+Reload là tải cưỡng bức và trình duyệt có thể bỏ qua Service Worker ở lần tải đó. Khi mất Internet, không thể bảo đảm trang sẽ mở lại ngay bằng Ctrl+F5; dữ liệu tiến trình đã lưu trong localStorage vẫn còn và sẽ khôi phục khi trang được mở lại thành công. F5/tải lại thông thường được ưu tiên khi đang offline.

2. CÁC CHỨC NĂNG ONLINE ĐÃ TÍCH HỢP
- Xác thực mã truy cập qua Cloudflare Worker API Gateway; Worker chuyển tiếp yêu cầu đến Google Apps Script. Không lưu danh sách mã cố định trong trình duyệt.
- Bốn mã trong bảng Codes của KMM - THI CHINH THUC có quyền truy cập như nhau.
- Mã trong bảng Codes của KMM - DEV - KIEM THU chỉ vào môi trường DEV.
- Kết quả được gửi qua Cloudflare Worker đến máy chủ Google Apps Script; bảng xếp hạng được đọc trực tuyến qua Worker.
- Dữ liệu DEV và thi chính thức được lưu ở hai bảng tính riêng.
- Chơi tự do không lưu kết quả.

3. CẤU TRÚC GITHUB PAGES
- index.html: giao diện và mã trò chơi.
- assets/: tài nguyên âm thanh/hình ảnh của trò chơi.
- LICENSES/: thông tin giấy phép tài nguyên.
- README.txt: hướng dẫn và nhật ký thay đổi của bản online hiện tại.
- README_OFFLINE_ORIGINAL.txt là tài liệu lưu trữ lịch sử của bản offline trước đây; nội dung thân tài liệu được giữ nguyên và không dùng làm hướng dẫn cho bản online v2.2.15.
Các tệp phải nằm đúng vị trí tương đối ở thư mục gốc của repository hoặc thư mục được chọn làm GitHub Pages source. Không đổi tên hoặc di chuyển riêng thư mục assets.

4. QUẢN LÝ MÃ TRUY CẬP
Mã truy cập được quản lý trong Google Sheets, tại tab Codes của từng bảng tính:
- KMM - THI CHINH THUC: bốn mã chính thức, cùng quyền truy cập.
- KMM - DEV - KIEM THU: một mã kiểm thử DEV.
Các cột: code | type | active | maxUses | uses | label.
Với mã được phép sử dụng không giới hạn: active=TRUE, maxUses=0.
Không cần sửa mã nguồn khi thay đổi mã trong Sheets. Không chia sẻ công khai mã truy cập.

5. KIỂM TRA SAU KHI CẬP NHẬT
- Mở GitHub Pages trên máy tính và điện thoại khi đang có Internet; tải trang lần đầu để Service Worker cài đặt và lưu bản game. Sau khi cập nhật có thể dùng Ctrl+F5 khi đang có Internet, sau đó dùng F5 thông thường để thử chế độ offline.
- Trong lúc câu hỏi đang chờ trả lời, khi nhân vật/NPC đi qua vùng câu hỏi, sprite phải mờ để nội dung vẫn đọc được.
- Ngay khi chọn đáp án, cả nhân vật chính và NPC phải trở lại độ rõ bình thường; nếu NPC đang có hoạt ảnh riêng (ví dụ bị đánh bại), hoạt ảnh riêng vẫn được giữ.
- Kiểm tra câu hỏi, đủ bốn phương án, thanh thời gian, thời gian đếm ngược, cấp độ, chủ đề và điểm câu hỏi.
- Kiểm tra nút tạm dừng, âm thanh, chọn đáp án và thao tác cảm ứng.
- Kiểm tra màn hình bắt đầu trên điện thoại: nội dung phải không bị cắt; nếu chiều cao màn hình không đủ, khung bắt đầu được phép cuộn nội bộ.
- Kiểm tra API health qua Worker; xác nhận mã chính thức trả về mode=official, mã DEV trả về mode=dev và bảng xếp hạng đọc được qua Worker. Các phép thử GET này đã đạt ngày 04/12/2026; vẫn cần nghiệm thu một lượt nộp kết quả POST hoàn chỉnh qua Worker sau khi cập nhật GitHub Pages.
- Chơi thử bằng mã DEV và xác nhận dữ liệu chỉ xuất hiện trong bảng DEV; sau đó mới kiểm tra lượt thi chính thức.
- Kiểm tra bảng xếp hạng từ một thiết bị/trình duyệt khác.
- Với mã DEV: đăng nhập và bắt đầu thi khi có Internet, sau đó ngắt Internet; tiếp tục chơi vài câu, nhấn F5 thông thường và xác nhận điểm, lượt, câu hỏi đang làm được khôi phục.
- Tiếp tục chơi khi vẫn offline đến hết lượt; xác nhận màn hình giữ kết quả chờ gửi. Bật lại Internet hoặc mở lại game khi đã có mạng; kiểm tra kết quả xuất hiện đúng trong bảng DEV.
- Thử Ctrl+F5 khi đang có Internet giữa một lượt DEV để xác nhận tiến trình được khôi phục sau khi tải lại; không dùng Ctrl+F5 để kiểm tra offline vì thao tác này có thể bỏ qua Service Worker.

6. LƯU Ý VỀ AN TOÀN VÀ DỮ LIỆU
- Trình duyệt gửi kết quả lên máy chủ. Máy chủ kiểm tra mã, trường thông tin và giới hạn điểm/thời gian, nhưng chưa xác minh lại từng câu trả lời từ phía máy chủ. Không dùng riêng cơ chế này làm căn cứ trao giải có giá trị cao nếu chưa bổ sung biện pháp chống gian lận.
- Bảng xếp hạng có thể hiển thị họ tên, trường, lớp theo cấu hình. Cần bảo đảm đã có thông báo và chấp thuận phù hợp về việc công khai dữ liệu cá nhân của người tham gia, nhất là học sinh.
- Không chạy lại hàm setup() trong Apps Script. Không xóa hoặc tạo lại hai Google Sheets nếu API hiện tại vẫn hoạt động.
- Không thay Code.gs hoặc URL Web App Apps Script khi chỉ cập nhật giao diện. Trò chơi gọi API qua Cloudflare Worker: https://kmm-api-gateway.caxchauninh-hy.workers.dev

7. CÁCH CẬP NHẬT GITHUB PAGES
- Bản này đã cấu hình KMM_API_URL trỏ đến Cloudflare Worker: https://kmm-api-gateway.caxchauninh-hy.workers.dev
- Worker phải ở trạng thái Active/Latest trước khi phát hành bản frontend này. Không đưa URL Apps Script trực tiếp trở lại index.html.
- Sao lưu phiên bản đang chạy trước khi thay tệp.
- Giải nén gói cập nhật và đưa các tệp trong thư mục gốc của gói lên đúng thư mục GitHub Pages đang sử dụng; giữ nguyên cấu trúc assets/ và LICENSES/.
- Thay index.html, sw.js và README.txt bằng bản mới; giữ nguyên các thư mục assets/ và LICENSES/. Không xóa hoặc tạo lại Google Sheets, không chạy lại setup() và không thay URL Cloudflare Worker đã cấu hình.
- Commit thay đổi, chờ GitHub Pages triển khai xong rồi mở lại trang bằng tải mới.

Ghi chú: README_OFFLINE_ORIGINAL.txt là tài liệu lưu trữ của bản offline trước đây; README.txt là hướng dẫn hiện hành của bản online.

8. TIÊU ĐỀ KHI CHIA SẺ
Trang sử dụng og:title và twitter:title: "Không một mình - Đi tìm Đại sứ an toàn số học đường".
Zalo/Facebook có thể lưu bộ nhớ đệm nội dung xem trước của URL. Nếu vẫn hiện tiêu đề cũ sau khi GitHub Pages đã cập nhật, hãy làm mới bộ nhớ đệm chia sẻ hoặc thử URL có tham số truy vấn mới, ví dụ:
https://caxchauninhhy-coder.github.io/khong-mot-minh/?share=2215
