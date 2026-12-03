TÀI LIỆU LƯU TRỮ – HƯỚNG DẪN CỦA BẢN OFFLINE CŨ
Tình trạng tài liệu: LƯU TRỮ, KHÔNG PHẢI HƯỚNG DẪN HIỆN HÀNH

Gói phát hành hiện hành của dự án: KHÔNG MỘT MÌNH – ONLINE v2.2.14.
Tệp này được giữ lại để bảo toàn nội dung và lịch sử của phiên bản offline trước đây (bản v2.2.3 cùng các ghi chú cập nhật offline). Tệp không mô tả các chức năng online được bổ sung sau đó và không được dùng làm căn cứ cấu hình, vận hành hoặc triển khai phiên bản online.

Đối với bản đang sử dụng:
- Hướng dẫn hiện hành: README.txt
- Mã truy cập: quản lý trong hai Google Sheets (thi chính thức và DEV) thông qua Apps Script API.
- Kết quả và bảng xếp hạng: ghi/đọc trực tuyến; không sử dụng cơ chế localStorage của tài liệu lịch sử này làm nguồn dữ liệu chính.
- Khi cập nhật GitHub Pages: thay index.html và tài liệu README hiện hành theo gói phát hành mới; không chạy lại setup() trong Apps Script và không tạo lại hai Google Sheets.

Lưu ý bảo toàn lịch sử: Phần bên dưới là nội dung cũ được giữ nguyên để tham khảo. Các mã truy cập, mô tả localStorage, bảng xếp hạng cục bộ và hướng dẫn offline trong phần này đã lỗi thời đối với bản online v2.2.14. Không dùng các mã mẫu bên dưới.

--- NỘI DUNG TÀI LIỆU CŨ ---

KHÔNG MỘT MÌNH – BẢN v2.2.3 (BẢNG XẾP HẠNG GỘP THÍ SINH)

CÁCH BẮT ĐẦU
- Màn hình đầu tiên có 2 trường: Nickname (bắt buộc) và Mã dự thi (không bắt buộc).
- Chơi tự do: nhập nickname và chọn CHƠI TỰ DO. Người chơi trải nghiệm game nhưng kết quả không lưu, không tham gia bảng xếp hạng.
- Dự thi: nhập nickname và một mã hợp lệ, chọn XÁC NHẬN MÃ VÀ DỰ THI. Sau khi mã được chấp nhận, điền đủ Họ và tên, Trường, Lớp rồi mới bắt đầu.
- Kết quả người dự thi được lưu cục bộ trên thiết bị (tối đa 30 lượt gần nhất) và hiển thị bảng xếp hạng trên thiết bị.
- Mã DEV lưu ở khu vực riêng, không trộn với bảng xếp hạng thí sinh.

05 MÃ DỰ THI (MỖI MÃ 8 KÝ TỰ)
1. N8C4Q2ZM – Người tham gia
2. H3P7K9XA – Người tham gia
3. V6M2R8QD – Người tham gia
4. T9A5W3KC – Người tham gia
5. D4V8X2PN – DEV (kiểm thử)

LƯU Ý VỀ DỮ LIỆU
Bản này xác thực mã ở phía trình duyệt và lưu dữ liệu bằng localStorage trên thiết bị đang chơi. Đây chưa phải hệ thống lưu trữ tập trung; bảng xếp hạng chưa đồng bộ giữa nhiều thiết bị. Không dùng các mã mẫu này cho kỳ thi chính thức trước khi chuyển việc xác thực mã và ghi nhận kết quả sang máy chủ (ví dụ Google Apps Script + Google Sheets).

CẤU TRÚC
- index.html: game và giao diện đăng ký.
- assets/audio: nhạc nền, giọng đọc và hiệu ứng âm thanh.
- LICENSES: thông tin giấy phép tài nguyên âm thanh.

Mở index.html bằng trình duyệt hiện đại. Nên chơi ở chế độ màn hình ngang.


NGÂN HÀNG CÂU HỎI VÀ CƠ CHẾ CHƠI
- Tích hợp ngân hàng 120 câu từ bản chốt biên tập; giữ nguyên nội dung câu hỏi, 4 phương án, đáp án đúng, điểm, thời gian, giải thích và nguồn tham chiếu.
- Mỗi lượt bắt đầu, game xáo trộn ngẫu nhiên 120 câu theo thuật toán Fisher–Yates; một câu không xuất hiện lần thứ hai trong vòng đầu tiên.
- Câu trả lời sai hoặc hết giờ được đưa vào hàng chờ ôn lại. Các câu trong hàng chờ chỉ xuất hiện lại sau khi đã đi qua vòng 120 câu đầu; thứ tự ôn lại cũng được xáo trộn.
- Nếu trả lời sai ở lượt ôn lại, câu tiếp tục được đưa vào hàng chờ cho vòng kế tiếp. Nếu hết lượt chơi, game kết thúc và không tiếp tục hiển thị câu trong hàng chờ.
- Chỉ trả lời đúng mới cộng điểm; một câu được tính hoàn thành khi trả lời đúng.


CẬP NHẬT GIAO DIỆN v2.2.1
- Nút CHƠI TỰ DO chuyển sang nền xanh nhạt, chữ xanh đậm để tăng độ tương phản; căn thẳng hàng với nút xác nhận dự thi.
- Đồng bộ font chữ toàn bộ giao diện theo Segoe UI, Arial, Tahoma; các nút và ô nhập kế thừa font chung (không tải font từ Internet, bảo đảm chạy offline và hiển thị tiếng Việt).
- Không thay đổi ngân hàng 120 câu, cơ chế xáo trộn/hàng chờ câu sai, điểm, thời gian, âm thanh hoặc luật chơi.


CẬP NHẬT BIỂU TƯỢNG LƯỢT v2.2.2
- Biểu tượng lượt chơi hiển thị bằng SVG cùng một hình dạng và kích thước cố định.
- Khi mất lượt, trái tim đỏ chuyển thành trái tim rỗng có cùng kích thước, không làm xô lệch dãy biểu tượng.
- Không thay đổi cách trừ lượt, cơ chế câu hỏi, điểm số hoặc luật chơi.


CẬP NHẬT BẢNG XẾP HẠNG v2.2.3
- Các kết quả có cùng Họ và tên, Trường, Lớp được gộp thành một dòng; chuẩn hóa chữ hoa/thường và dấu tiếng Việt để hạn chế tách nhầm cùng một người.
- Bảng hiển thị thêm Trường, Lớp và Lượt chơi. Lượt chơi được đếm tích lũy trên cùng thiết bị và tách riêng giữa khu vực DEV với dự thi chính thức.
- Thành tích hiển thị là điểm cao nhất và thời gian tương ứng trong 30 lượt lưu gần nhất trên thiết bị.
- Bảng xếp hạng vẫn lưu cục bộ bằng localStorage; chưa đồng bộ giữa các thiết bị.
- Dãy 5 trái tim dùng biểu tượng SVG cố định; khi mất lượt, trái tim tương ứng chuyển thành trái tim rỗng cùng kích thước.
