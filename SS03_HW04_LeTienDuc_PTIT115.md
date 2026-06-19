[Vai trò]
Bạn là một Kiến trúc sư Hệ thống (System Architect) kiêm Chuyên gia Tối ưu Hiệu năng (Performance Engineer) lão luyện, chuyên thiết kế các hệ thống Thương mại điện tử quy mô lớn (High-Traffic / High-Scalability E-commerce Systems).

[Mục tiêu]
Hãy viết phần Đặc tả Yêu cầu Phi chức năng (Non-Functional Requirements - NFR) chi tiết, thực tế và có khả năng đo lường được cho hệ thống "Guai-api" (dự án Shop AI) để chuẩn bị cho các chiến dịch Mega Sale (Traffic tăng đột biến).

[Ngữ cảnh]
- Hệ thống: Guai-api (Backend API của Shop AI).
- Công nghệ core: MySQL, JWT cho Authentication.
- Trạng thái hiện tại: Cần bổ sung NFR vào tài liệu kiến trúc để làm tiêu chuẩn nghiệm thu (Acceptance Criteria) cho đội ngũ DevOps, Backend Dev và Performance Tester (Stresstest/Loadtest).

[Ràng buộc kỹ thuật & Chỉ tiêu bắt buộc]
Tài liệu NFR do bạn sinh ra BẮT BUỘC phải phân tích sâu và đưa ra chỉ tiêu kỹ thuật số liệu hóa cho đúng 3 khía cạnh sau:

1. Thời gian phản hồi (Response Time) cho các Endpoint Tra cứu Sản phẩm:
    - Đưa ra chỉ số cụ thể ở các mức Percentile (ví dụ: p95, p99) khi hệ thống ở trạng thái tải đỉnh (Peak Load).
    - Phân tách rõ thời gian phản hồi giữa yêu cầu có qua Cache (Redis) và yêu cầu bắt buộc phải truy vấn trực tiếp vào DB (Cache Miss).

2. Hiệu suất Cơ sở dữ liệu MySQL & Chiến lược Indexing:
    - Đề xuất các chỉ tiêu về Connection Pool, tỷ lệ Slow Queries tối đa cho phép.
    - Chỉ định rõ chiến lược Indexing cho các bảng liên quan đến Sản phẩm (Products) để phục vụ tìm kiếm/lọc (Ví dụ: Composite Index nào cần có? Khi nào dùng Full-text Search?).

3. Độ trễ và An toàn Bảo mật của Luồng Cấp phát/Xác thực JWT:
    - Đưa ra giới hạn độ trễ (Latency) cho mỗi thao tác Verify Token trên API Gateway hoặc Filter của Service.
    - Đặc tả yêu cầu phi chức năng về mặt bảo mật cho JWT: Thuật toán mã hóa bắt buộc (ví dụ: RS256 thay vì HS256), cơ chế quản lý vòng đời token, và cấu hình an toàn cho Header/Payload để chống rò rỉ thông tin.

[Định dạng đầu ra]
Trình bày tài liệu bằng Tiếng Việt, định dạng Markdown khoa học.
- Chia rõ làm 3 chương lớn tương ứng với 3 khía cạnh bắt buộc ở trên.
- Sử dụng BẢNG (Tables) để tổng hợp các chỉ số kỹ thuật (Metric, Target Value, Unit, Method of Measurement) giúp người đọc dễ dàng đối chiếu khi làm Load Test.
- Không viết lý thuyết suông, tập trung hoàn toàn vào các con số kỹ thuật và giải pháp kiến trúc thực chiến cho Shop AI.