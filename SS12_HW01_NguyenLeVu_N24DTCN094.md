# SS12_HW01_NguyenLeVu_N24DTCN094

# BÀI TẬP 01: Phân tích yêu cầu nghiệp vụ mở tài khoản ngân hàng trực tuyến eKYC bằng Prompt

## 1. Tổng quan bài toán

ABC Bank là ngân hàng số muốn số hóa hoàn toàn quy trình mở tài khoản ngân hàng thông qua eKYC. Thay vì khách hàng phải đến quầy giao dịch, khách hàng có thể thực hiện toàn bộ quy trình trên ứng dụng di động.

Luồng nghiệp vụ cơ bản:

```text
Tải app → Đăng ký thông tin cơ bản → Chụp ảnh 2 mặt CCCD → Liveness Check → Đối chiếu dữ liệu → Cấp số tài khoản tự động
```

Mục tiêu cốt lõi của ngân hàng là:

```text
Zero manual operation
```

Điều này nghĩa là hệ thống cần giảm tối đa sự can thiệp thủ công của giao dịch viên, tự động hóa toàn bộ các bước từ thu thập thông tin, xác minh danh tính đến tạo tài khoản.

---

## 2. Actors tham gia hệ thống

| Actor | Vai trò trong hệ thống |
|---|---|
| Khách hàng | Người dùng tải app và thực hiện quy trình mở tài khoản trực tuyến |
| Mobile App | Giao diện để khách hàng nhập thông tin, chụp CCCD và quét khuôn mặt |
| eKYC System | Hệ thống xử lý quy trình xác minh danh tính điện tử |
| OCR Service | Dịch vụ trích xuất thông tin từ ảnh CCCD |
| Liveness Detection Service | Dịch vụ kiểm tra người dùng thật, không phải ảnh/video giả |
| Face Matching Service | Dịch vụ đối chiếu khuôn mặt khách hàng với ảnh trên CCCD |
| Core Banking System | Hệ thống lõi ngân hàng dùng để tạo CIF và cấp số tài khoản |
| Risk/Compliance System | Hệ thống kiểm tra blacklist, danh sách rủi ro, chống gian lận |
| Admin/Ops User | Người vận hành theo dõi dashboard, xử lý exception nếu chính sách cho phép |
| Notification Service | Gửi thông báo kết quả mở tài khoản qua app, SMS hoặc email |

---

## 3. Business Flow

| Step | Actor | Action | System Processing | Expected Output | Exception |
|---|---|---|---|---|---|
| 1 | Khách hàng | Tải và mở ứng dụng ABC Bank | App hiển thị màn hình đăng ký mở tài khoản | Người dùng bắt đầu quy trình eKYC | App lỗi hoặc không có kết nối mạng |
| 2 | Khách hàng | Nhập thông tin cơ bản | Hệ thống kiểm tra định dạng dữ liệu | Thông tin hợp lệ được lưu tạm | Thiếu thông tin bắt buộc hoặc sai định dạng |
| 3 | Khách hàng | Chụp mặt trước CCCD | App kiểm tra chất lượng ảnh cơ bản | Ảnh mặt trước được gửi lên hệ thống | Ảnh mờ, thiếu góc, lóa sáng |
| 4 | Khách hàng | Chụp mặt sau CCCD | App kiểm tra chất lượng ảnh cơ bản | Ảnh mặt sau được gửi lên hệ thống | Ảnh không rõ hoặc sai loại giấy tờ |
| 5 | OCR Service | Trích xuất dữ liệu CCCD | OCR đọc số CCCD, họ tên, ngày sinh, ngày hết hạn | Dữ liệu định danh được chuẩn hóa | OCR confidence thấp |
| 6 | eKYC System | Kiểm tra dữ liệu CCCD | Đối chiếu thông tin nhập tay với thông tin OCR | Xác định dữ liệu có khớp hay không | Dữ liệu nhập khác dữ liệu CCCD |
| 7 | Khách hàng | Thực hiện Liveness Check | Camera ghi nhận chuyển động/khuôn mặt thật | Kết quả liveness pass/fail | Phát hiện ảnh/video giả hoặc không đủ ánh sáng |
| 8 | Face Matching Service | Đối chiếu khuôn mặt | So sánh khuôn mặt hiện tại với ảnh trên CCCD | Similarity score | Điểm đối chiếu thấp |
| 9 | Risk System | Kiểm tra blacklist/trùng lặp | Kiểm tra số CCCD, số điện thoại, thiết bị, khuôn mặt | Xác định khách hàng có rủi ro không | Nằm trong blacklist hoặc trùng hồ sơ |
| 10 | eKYC System | Ra quyết định tự động | Tổng hợp kết quả OCR, liveness, face matching, risk check | Approve hoặc Reject | Dữ liệu không đủ tin cậy |
| 11 | Core Banking | Tạo CIF/tài khoản | Hệ thống tạo khách hàng và số tài khoản | Số tài khoản được cấp | Core Banking lỗi hoặc timeout |
| 12 | Notification Service | Thông báo kết quả | Gửi kết quả mở tài khoản cho khách hàng | Khách hàng nhận thông báo thành công/thất bại | Gửi thông báo thất bại |

---

## 4. Functional Requirements

| Requirement ID | Tên yêu cầu | Mô tả | Actor | Input | Processing | Output | Exception/Edge Cases | Priority |
|---|---|---|---|---|---|---|---|---|
| FR-01 | Đăng ký thông tin cơ bản | Cho phép khách hàng nhập thông tin cá nhân ban đầu | Khách hàng | Họ tên, số điện thoại, email, ngày sinh | Validate định dạng và trường bắt buộc | Hồ sơ đăng ký tạm thời | Thiếu trường bắt buộc, sai định dạng | High |
| FR-02 | Chụp ảnh CCCD 2 mặt | Cho phép khách hàng chụp/upload ảnh mặt trước và mặt sau CCCD | Khách hàng | Ảnh CCCD | Kiểm tra chất lượng ảnh, định dạng file | Ảnh CCCD được lưu tạm | Ảnh mờ, thiếu góc, sai loại giấy tờ | High |
| FR-03 | OCR thông tin CCCD | Hệ thống tự động trích xuất thông tin từ ảnh CCCD | OCR Service | Ảnh CCCD | OCR số CCCD, họ tên, ngày sinh, ngày hết hạn | Dữ liệu CCCD dạng text | OCR confidence thấp | High |
| FR-04 | Kiểm tra dữ liệu CCCD | Đối chiếu dữ liệu nhập tay và dữ liệu OCR | eKYC System | Thông tin nhập, thông tin OCR | So sánh các trường quan trọng | Kết quả khớp/không khớp | Sai họ tên, ngày sinh, số CCCD | High |
| FR-05 | Liveness Check | Xác minh khách hàng là người thật tại thời điểm đăng ký | Khách hàng, Liveness Service | Video/ảnh khuôn mặt | Phân tích chuyển động, ánh sáng, anti-spoofing | Liveness pass/fail | Ảnh giả, video replay, môi trường thiếu sáng | High |
| FR-06 | Face Matching | Đối chiếu khuôn mặt khách hàng với ảnh trên CCCD | Face Matching Service | Ảnh selfie/liveness, ảnh CCCD | Tính similarity score | Kết quả match/pass/fail | Similarity thấp | High |
| FR-07 | Kiểm tra trùng lặp khách hàng | Không cho phép tạo nhiều tài khoản trùng định danh | eKYC System | Số CCCD, số điện thoại, khuôn mặt | So sánh với dữ liệu khách hàng hiện có | Kết quả trùng/không trùng | Đã tồn tại tài khoản | High |
| FR-08 | Kiểm tra blacklist/risk list | Từ chối hồ sơ có rủi ro cao | Risk System | CCCD, số điện thoại, thông tin thiết bị | Kiểm tra danh sách rủi ro | Pass hoặc Reject | Khách hàng nằm trong blacklist | High |
| FR-09 | Tự động phê duyệt eKYC | Hệ thống tự động ra quyết định dựa trên kết quả kiểm tra | eKYC System | Kết quả OCR, Liveness, Face Match, Risk | Rule engine ra quyết định | Approved/Rejected | Một bước bắt buộc thất bại | High |
| FR-10 | Tạo số tài khoản tự động | Tạo CIF và số tài khoản khi eKYC hợp lệ | Core Banking | Hồ sơ khách hàng hợp lệ | Gọi Core Banking tạo tài khoản | Số tài khoản mới | Core Banking timeout/lỗi | High |
| FR-11 | Thông báo kết quả | Gửi kết quả mở tài khoản cho khách hàng | Notification Service | Trạng thái hồ sơ | Gửi push/SMS/email | Khách hàng nhận kết quả | Gửi thông báo thất bại | Medium |
| FR-12 | Lưu audit trail eKYC | Lưu lại toàn bộ quá trình eKYC phục vụ kiểm toán | eKYC System | Log thao tác, kết quả xử lý | Ghi nhận lịch sử và bằng chứng | Audit record | Không lưu được log | High |

---

## 5. Non-Functional Requirements

| NFR ID | Nhóm NFR | Mô tả yêu cầu | Chỉ tiêu đo lường | Điều kiện áp dụng | Priority | Cách kiểm chứng |
|---|---|---|---|---|---|---|
| NFR-01 | Security | Dữ liệu CCCD và dữ liệu sinh trắc học phải được mã hóa | 100% dữ liệu nhạy cảm được mã hóa khi lưu và truyền | Khi upload, lưu trữ, xử lý eKYC | High | Review security, kiểm tra encryption |
| NFR-02 | Security | Không lưu ảnh/biometric ở nơi không được phân quyền | Chỉ service được cấp quyền mới truy cập được | Khi lưu ảnh CCCD/selfie | High | Kiểm thử phân quyền truy cập |
| NFR-03 | Performance | OCR phải xử lý trong thời gian hợp lý | p95 <= 5 giây | Ảnh CCCD hợp lệ | High | Performance test OCR |
| NFR-04 | Performance | Liveness Check phải phản hồi nhanh | p95 <= 7 giây | Thiết bị có camera và mạng ổn định | High | Test trên thiết bị thật |
| NFR-05 | Performance | Toàn bộ quy trình eKYC tự động cần hoàn tất nhanh | p95 <= 60 giây | Không có lỗi từ provider ngoài | High | End-to-end performance test |
| NFR-06 | Availability | Hệ thống eKYC cần có độ sẵn sàng cao | Uptime >= 99.9%/tháng | Production | High | Monitoring uptime |
| NFR-07 | Reliability | Hệ thống cần retry khi provider OCR/Liveness timeout | Retry tối đa 3 lần với backoff | Provider lỗi tạm thời | Medium | Test giả lập timeout |
| NFR-08 | Scalability | Hệ thống phải chịu được lượng đăng ký tăng cao | Tối thiểu 5.000 request eKYC/ngày | Chiến dịch mở tài khoản mới | Medium | Load test |
| NFR-09 | Compliance | Phải lưu audit trail phục vụ kiểm toán | 100% hồ sơ eKYC có audit trail | Mọi hồ sơ eKYC | High | Kiểm tra log/audit record |
| NFR-10 | Usability | App cần hướng dẫn khách hàng chụp CCCD rõ ràng | Tỷ lệ ảnh lỗi do chụp sai < 10% | Mobile app | Medium | User testing |
| NFR-11 | Observability | Hệ thống cần có log/monitoring cho từng bước eKYC | Có dashboard trạng thái OCR, Liveness, Face Match | Production | Medium | Kiểm tra dashboard/log |
| NFR-12 | Privacy | Dữ liệu cá nhân phải được xử lý theo nguyên tắc tối thiểu hóa | Chỉ thu thập dữ liệu cần thiết cho eKYC | Toàn bộ quy trình | High | Privacy review |

---

## 6. Assumptions

| ID | Assumption |
|---|---|
| AS-01 | Khách hàng có điện thoại thông minh hỗ trợ camera |
| AS-02 | Khách hàng có CCCD hợp lệ và còn hiệu lực |
| AS-03 | Hệ thống có tích hợp dịch vụ OCR, Liveness và Face Matching |
| AS-04 | Core Banking hỗ trợ tạo CIF/tài khoản tự động qua API |
| AS-05 | Hệ thống có dữ liệu để kiểm tra trùng lặp và blacklist |
| AS-06 | Khách hàng có kết nối internet ổn định trong quá trình eKYC |
| AS-07 | Ngân hàng đã có chính sách ngưỡng confidence cho OCR, Liveness và Face Matching |
| AS-08 | Hệ thống có cơ chế lưu audit trail phục vụ kiểm toán |

---

## 7. Business Rules

| Rule ID | Tên rule | Nội dung quy tắc | Điều kiện áp dụng | Hành vi hệ thống | Exception | Priority |
|---|---|---|---|---|---|---|
| BR-01 | Điều kiện độ tuổi | Khách hàng phải đủ độ tuổi mở tài khoản theo chính sách ABC Bank | Khi đăng ký eKYC | Nếu không đủ tuổi, từ chối hồ sơ | Trả lý do không đủ điều kiện | High |
| BR-02 | CCCD còn hiệu lực | CCCD phải còn hiệu lực tại thời điểm đăng ký | Sau OCR CCCD | Nếu hết hạn, từ chối hồ sơ | CCCD expired | High |
| BR-03 | Ảnh CCCD hợp lệ | Ảnh CCCD phải rõ, đủ 2 mặt và đúng loại giấy tờ | Khi upload/chụp CCCD | Nếu không đạt, yêu cầu chụp lại | Ảnh mờ/lóa/sai giấy tờ | High |
| BR-04 | OCR confidence | OCR phải đạt ngưỡng tin cậy tối thiểu | Sau khi OCR | Nếu thấp, yêu cầu chụp lại hoặc reject | OCR confidence thấp | High |
| BR-05 | Liveness đạt chuẩn | Liveness Check phải pass | Khi quét khuôn mặt | Nếu fail, không tiếp tục tạo tài khoản | Spoofing/replay detected | High |
| BR-06 | Face Matching đạt ngưỡng | Khuôn mặt khách hàng phải khớp với ảnh trên CCCD | Sau Liveness | Nếu similarity thấp, từ chối hoặc review | Face mismatch | High |
| BR-07 | Không nằm trong blacklist | Khách hàng không được thuộc danh sách rủi ro | Khi risk check | Nếu thuộc blacklist, reject | Blacklist hit | High |
| BR-08 | Không tạo tài khoản trùng | Một định danh không được tạo nhiều tài khoản trái chính sách | Khi duplicate check | Nếu đã tồn tại, không tạo mới | Duplicate customer | High |
| BR-09 | Audit trail bắt buộc | Mọi bước eKYC phải có log/audit trail | Toàn bộ quy trình | Lưu trạng thái và kết quả từng bước | Không lưu được audit phải cảnh báo | High |
| BR-10 | Không cấp tài khoản nếu bước bắt buộc fail | Nếu OCR, Liveness, Face Match hoặc Risk Check fail thì không cấp tài khoản | Trước khi gọi Core Banking | Reject hồ sơ | Mandatory check failed | High |

---

## 8. User Stories

| User Story ID | User Story | Acceptance Criteria | Priority |
|---|---|---|---|
| US-01 | As a khách hàng, I want to đăng ký mở tài khoản trên app, So that tôi không cần đến quầy giao dịch. | Khách hàng có thể bắt đầu hồ sơ eKYC trên app | High |
| US-02 | As a khách hàng, I want to nhập thông tin cá nhân cơ bản, So that ngân hàng có dữ liệu ban đầu để xác minh. | App validate các trường bắt buộc | High |
| US-03 | As a khách hàng, I want to chụp 2 mặt CCCD, So that hệ thống có thể xác minh giấy tờ tùy thân. | Ảnh mặt trước/mặt sau được upload thành công | High |
| US-04 | As a khách hàng, I want to được hướng dẫn chụp CCCD đúng cách, So that tôi không phải thao tác lại nhiều lần. | App hiển thị hướng dẫn rõ ràng | Medium |
| US-05 | As a hệ thống eKYC, I want to OCR thông tin CCCD, So that dữ liệu giấy tờ được nhập tự động. | OCR trả về số CCCD, họ tên, ngày sinh | High |
| US-06 | As a hệ thống eKYC, I want to kiểm tra liveness, So that tôi xác định khách hàng là người thật. | Liveness pass/fail rõ ràng | High |
| US-07 | As a hệ thống eKYC, I want to đối chiếu khuôn mặt với CCCD, So that giảm rủi ro giả mạo danh tính. | Face match đạt ngưỡng mới pass | High |
| US-08 | As a risk team, I want to hệ thống kiểm tra blacklist, So that ngân hàng không mở tài khoản cho khách hàng rủi ro cao. | Hồ sơ blacklist bị reject | High |
| US-09 | As a hệ thống eKYC, I want to tự động phê duyệt hồ sơ hợp lệ, So that giảm thao tác thủ công. | Hồ sơ pass tất cả rule được approve tự động | High |
| US-10 | As a khách hàng, I want to nhận số tài khoản ngay sau khi eKYC thành công, So that tôi có thể sử dụng dịch vụ ngân hàng. | Tài khoản được tạo và hiển thị/gửi thông báo | High |
| US-11 | As an admin, I want to xem lịch sử eKYC, So that tôi có thể kiểm tra và audit khi cần. | Có màn hình/log tra cứu audit trail | Medium |
| US-12 | As a compliance officer, I want to toàn bộ eKYC được lưu vết, So that ngân hàng đáp ứng yêu cầu kiểm toán. | Mọi bước có log và kết quả xử lý | High |

---

## 9. Use Case List

| Use Case ID | Use Case Name | Primary Actor | Trigger | Preconditions | Main Flow | Alternative Flow | Exceptions | Postconditions | Priority |
|---|---|---|---|---|---|---|---|---|---|
| UC-01 | Đăng ký thông tin cơ bản | Khách hàng | Khách hàng chọn mở tài khoản | App hoạt động, khách hàng có kết nối internet | Nhập thông tin, hệ thống validate, lưu hồ sơ tạm | Khách hàng sửa thông tin sai | Thiếu trường bắt buộc | Hồ sơ tạm được tạo | High |
| UC-02 | Chụp/Upload CCCD | Khách hàng | Đến bước xác minh giấy tờ | Khách hàng có CCCD | Chụp mặt trước/sau, upload lên hệ thống | Chụp lại nếu ảnh không đạt | Ảnh mờ/sai giấy tờ | Ảnh CCCD được lưu tạm | High |
| UC-03 | OCR CCCD | OCR Service | Ảnh CCCD được upload | Ảnh đủ chất lượng | OCR trích xuất thông tin | Gửi lại OCR nếu lỗi tạm thời | OCR confidence thấp | Dữ liệu CCCD được trích xuất | High |
| UC-04 | Liveness Check | Khách hàng | Đến bước quét khuôn mặt | Camera hoạt động | Khách hàng quét khuôn mặt, hệ thống kiểm tra liveness | Thực hiện lại nếu thất bại | Phát hiện giả mạo | Có kết quả liveness | High |
| UC-05 | Face Matching | Face Matching Service | Liveness pass | Có ảnh CCCD và ảnh selfie | So sánh khuôn mặt, tính similarity | Review nếu điểm sát ngưỡng | Face mismatch | Có kết quả matching | High |
| UC-06 | Kiểm tra trùng lặp/blacklist | Risk System | Dữ liệu định danh đã có | Có dữ liệu CCCD | Kiểm tra trùng định danh và blacklist | Có thể chuyển review nếu nghi ngờ | Blacklist hit/duplicate | Có kết quả risk check | High |
| UC-07 | Phê duyệt eKYC tự động | eKYC System | Tất cả kiểm tra hoàn tất | Có kết quả OCR, Liveness, Face Match, Risk | Rule engine ra quyết định | Review nếu dữ liệu không chắc chắn | Một bước bắt buộc fail | Hồ sơ approved/rejected | High |
| UC-08 | Tạo tài khoản tự động | Core Banking | Hồ sơ eKYC approved | Khách hàng hợp lệ | Gọi Core Banking tạo CIF/tài khoản | Retry nếu timeout | Core lỗi | Số tài khoản được cấp | High |
| UC-09 | Thông báo kết quả | Notification Service | Có kết quả eKYC | Có thông tin liên hệ | Gửi push/SMS/email | Gửi lại nếu thất bại | Notification failed | Khách hàng nhận kết quả | Medium |
| UC-10 | Lưu audit trail | eKYC System | Mỗi bước eKYC diễn ra | Hệ thống logging hoạt động | Ghi log trạng thái, thời gian, kết quả | Retry ghi log | Audit storage lỗi | Có lịch sử eKYC đầy đủ | High |

---

## 10. Kết luận

Bài toán eKYC của ABC Bank cần được phân tích đầy đủ ở cả góc nhìn nghiệp vụ và kỹ thuật. Việc sử dụng chuỗi prompt đóng vai Senior Business Analyst giúp AI bóc tách được:

- Actors tham gia hệ thống.
- Business Flow từng bước.
- Functional Requirements.
- Non-Functional Requirements.
- Assumptions & Business Rules.
- User Stories.
- Use Cases.

Kết quả phân tích này có thể dùng làm nền tảng cho tài liệu SRS, thiết kế hệ thống, viết test case và triển khai quy trình eKYC theo mục tiêu Zero manual operation.
