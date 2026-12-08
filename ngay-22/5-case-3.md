# 5 · Case study 3 — Workday AI Hiring System

> Brief Case theo [Bước 3a](../docs/04-brief-case.md), rồi Harm Map Worksheet theo [Bước 3b](../docs/05-harm-map.md). Cùng ngành với các case khác, khác sự kiện.

## Brief Case

| Mục | Nội dung |
|---|---|
| 1. Tổ chức / sản phẩm AI | Workday · Hệ thống AI hỗ trợ sàng lọc và đánh giá ứng viên trong quy trình tuyển dụng |
| 2. Thời gian, địa điểm / bối cảnh | Vụ kiện bắt đầu từ năm 2023, được chứng nhận tập thể năm 2025 tại Hoa Kỳ · Công cụ AI được nhiều công ty sử dụng để lọc hồ sơ |
| 3. AI được dùng để làm gì | Hỗ trợ nhà tuyển dụng sàng lọc, xếp hạng và đánh giá ứng viên thông qua thuật toán |
| 4. Vấn đề hoặc sự kiện đáng chú ý | Nguyên đơn cáo buộc hệ thống AI của Workday phân biệt đối xử dựa trên tuổi, chủng tộc và khuyết tật. Tòa án liên bang cho phép kiện Workday như “agent” của các nhà tuyển dụng. Vụ kiện tập thể được chứng nhận với hơn 14.000 người tham gia. |
| 5. Số liệu có nguồn | Hơn 14.000 ứng viên đã tham gia vụ kiện tập thể (collective action) chống lại Workday [1] |
| 6. Nguồn | [1] Các báo cáo về vụ Mobley v. Workday · Tòa án liên bang Mỹ chứng nhận tập thể · cập nhật 2025 · (tham khảo: Reuters / Law360 / Bloomberg Law đưa tin về chứng nhận tập thể tháng 5/2025) |
| 7. Phân biệt bằng chứng và nhận định | **Đã xác nhận:** Tòa án cho phép kiện Workday với tư cách “agent” của nhà tuyển dụng theo luật chống phân biệt đối xử; hơn 14.000 người đã tham gia vụ kiện tập thể. **Nhận định của tôi:** Việc một nhà cung cấp phần mềm AI có thể bị coi là “agent” mở rộng trách nhiệm pháp lý ra ngoài công ty tuyển dụng trực tiếp, tạo áp lực lớn hơn đối với các công ty cung cấp công cụ AI tuyển dụng. **Chưa có bằng chứng:** Tòa chưa ra phán quyết về nội dung (merits); chưa có kết luận chính thức rằng thuật toán của Workday thực sự phân biệt đối xử. Các cáo buộc vẫn đang trong quá trình tố tụng. |

## Harm Map Worksheet

| Trường | Phân tích của tôi |
|---|---|
| 1. High risk moment | Khoảnh khắc hệ thống AI của Workday sàng lọc hoặc xếp hạng hồ sơ ứng viên trước khi nhà tuyển dụng đưa ra quyết định cuối cùng |
| 2. Stakeholder bị ảnh hưởng | Ứng viên (đặc biệt nhóm lớn tuổi, người thuộc chủng tộc thiểu số, người khuyết tật); các công ty sử dụng Workday; chính Workday |
| 3. Failure mode | Thiên lệch (Bias / fairness) — có căn cứ từ cáo buộc trong vụ kiện rằng hệ thống phân biệt đối xử theo tuổi, chủng tộc và khuyết tật |
| 4. Layer bắt đầu lỗi | Chưa đủ dữ liệu. Giả thuyết: Model và dữ liệu huấn luyện hoặc quy tắc sàng lọc, vì vụ kiện tập trung vào kết quả đầu ra của thuật toán |
| 5. Harm xảy ra là gì? | Ứng viên: có nguy cơ bị loại hoặc xếp hạng thấp hơn do các đặc điểm được bảo vệ (tuổi, chủng tộc, khuyết tật) — đây là cáo buộc, chưa được tòa kết luận. Workday: đang đối mặt với rủi ro pháp lý lớn và chi phí kiện tụng (đã xảy ra ở mức bị kiện). Các công ty dùng Workday: có thể bị ảnh hưởng trách nhiệm liên đới. |
| 6. Harm lens | Opportunity loss · Dignity loss |
| 7. Severity | Cao: Nếu cáo buộc đúng, việc phân biệt đối xử dựa trên các đặc điểm được pháp luật bảo vệ ảnh hưởng nghiêm trọng đến cơ hội việc làm |
| 8. Scale | Hơn 14.000 người đã tham gia vụ kiện tập thể [1] |
| 9. Probability | Chưa đủ dữ liệu để đánh giá |
| 10. Frequency | Chưa đủ dữ liệu để đánh giá |
| 11. Vì sao? | Số lượng người tham gia vụ kiện (hơn 14.000) cho phép đánh giá Scale ở mức lớn. Tuy nhiên vụ việc vẫn đang tranh tụng, chưa có phán quyết cuối cùng về việc thuật toán có thực sự gây phân biệt đối xử hay không, nên Probability và Frequency chưa đủ dữ liệu để đánh giá. Severity được đánh giá cao dựa trên tính chất của cáo buộc (phân biệt đối xử theo các nhóm được bảo vệ). |