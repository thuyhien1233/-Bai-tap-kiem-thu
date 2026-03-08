́́́* Giới thiệu

Dự án này minh họa cách sử dụng Apache JMeter để thực hiện kiểm thử hiệu năng cho một trang web.
Mục tiêu của bài kiểm thử là mô phỏng nhiều người dùng truy cập vào hệ thống cùng lúc để đánh giá khả năng xử lý của website thông qua các chỉ số như:
Thời gian phản hồi (Response Time)
Thông lượng (Throughput)
Tỷ lệ lỗi (Error Rate)
Trong kế hoạch kiểm thử, ba kịch bản tải (load scenarios) khác nhau được thiết lập nhằm quan sát cách hệ thống hoạt động khi lượng truy cập thay đổi.

* Môi trường kiểm thử
Thành phần	Mô tả
Công cụ kiểm thử	Apache JMeter 5.6.3
Loại request	HTTP GET
Đối tượng kiểm thử	Trang chủ và một số trang con
Phương pháp	Load Testing với nhiều Thread Group

Tất cả file kịch bản kiểm thử và tài nguyên liên quan được lưu trong thư mục /jmeter của repository.

⚙️ Các kịch bản kiểm thử

Ba kịch bản kiểm thử được xây dựng để mô phỏng các mức tải khác nhau của người dùng.

🟢 Kịch bản 1 — Kiểm thử tải cơ bản (Basic Load Test)
Cấu hình
Tham số	Giá trị
Số người dùng	10
Số vòng lặp	5
Request	GET / (Trang chủ)
Kết quả
Chỉ số	Giá trị
Tổng request	50
Thời gian phản hồi trung bình	120 ms
Thời gian nhỏ nhất	44 ms
Thời gian lớn nhất	769 ms
Throughput	37.5 request/giây
Tỷ lệ lỗi	0%
Phân tích

Ở mức tải thấp, hệ thống hoạt động ổn định.
Thời gian phản hồi trung bình khá thấp và không xuất hiện lỗi trong quá trình kiểm thử.

🟡 Kịch bản 2 — Kiểm thử tải trung bình (Medium Load Test)
Cấu hình
Tham số	Giá trị
Số người dùng	50
Ramp-up	30 giây
Request	Trang chủ + trang con
Kết quả
Trang	Samples	Thời gian TB	Min	Max	Error
Homepage	50	157 ms	126	221	0%
Subpage	50	51 ms	40	101	100%
Tổng kết
Tổng request	Thời gian TB	Throughput	Error
100	104 ms	3.4 req/sec	50%
Phân tích
Trang chủ vẫn hoạt động ổn định với tỷ lệ lỗi bằng 0.
Tuy nhiên tất cả request đến trang con đều thất bại, dẫn đến tỷ lệ lỗi 100%.
Nguyên nhân có thể bao gồm:
Đường dẫn endpoint trong JMeter chưa chính xác
Trang web không tồn tại (HTTP 404)
Server có cơ chế chặn request
Hệ thống có cơ chế giới hạn truy cập

* Kịch bản 3 — Kiểm thử chịu tải cao (Stress Test)
Cấu hình
Tham số	Giá trị
Số người dùng	20
Thời gian chạy	60 giây
Request	Page 1 + Page 2
Kết quả
Trang	Samples	Avg Response	Min	Max	Error
Page 1	11,940	47 ms	32	413	100%
Page 2	11,933	47 ms	33	394	100%
Tổng kết
Tổng request	Avg Response	Throughput	Error
23,873	47 ms	397.5 req/sec	100%
Phân tích
Trong kịch bản kiểm thử áp lực cao:
Hệ thống nhận gần 24.000 request trong 60 giây
Throughput đạt khoảng 397 request mỗi giây
Tuy nhiên tất cả request đều thất bại, cho thấy hệ thống không thể xử lý lượng truy cập lớn trong điều kiện này hoặc server đã chặn các request từ JMeter.

=> Nhận xét chính
- Hiệu năng trang chủ ổn định
Trang chủ hoạt động tốt trong điều kiện tải thấp và trung bình:
Thời gian phản hồi: khoảng 120 – 157 ms
Không phát sinh lỗi

* Lỗi ở các trang con
Các request đến trang con gặp lỗi 100%.
Một số nguyên nhân có thể là:
Sai đường dẫn endpoint
Trang không tồn tại
Server có cơ chế bảo mật
Giới hạn tốc độ truy cập

* Giới hạn tải của hệ thống
Khi lượng truy cập tăng cao:
Khoảng 400 request/giây
Gần 24.000 request trong 1 phút
Hệ thống không thể xử lý thành công các request trong điều kiện này.
📷 Ảnh kết quả kiểm thử
Scenario 1 Result
Scenario 2 Result
Scenario 3 Result

📂 Cấu trúc thư mục
project-root
│
├── jmeter
│   ├── Performance_Test_Plan.jmx
│
├── screenshots
│   ├── Summary_Report_Thread1.jpg
│   ├── Summary_Report_Thread2.png
│   └── Summary_Report_Thread3.png
│
└── README.md
==> Kết luận
Bài thực hành này cho thấy cách sử dụng Apache JMeter để mô phỏng lưu lượng truy cập thực tế và đánh giá hiệu năng của hệ thống.
Một số kết luận chính:
Trang chủ xử lý tốt trong điều kiện tải bình thường.
Một số trang con gặp lỗi khi thực hiện kiểm thử.
Khi tải tăng cao, server không thể xử lý toàn bộ request.
Kiểm thử hiệu năng giúp phát hiện sớm các điểm nghẽn hệ thống, giới hạn server và lỗi cấu hình, từ đó hỗ trợ cải thiện chất lượng trước khi triển khai thực tế.