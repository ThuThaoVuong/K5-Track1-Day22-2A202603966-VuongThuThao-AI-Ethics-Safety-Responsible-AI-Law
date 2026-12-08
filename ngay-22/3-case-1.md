# 3 · Case study 1 — Amazon AI Recruiting Tool

> Brief Case theo [Bước 3a](../docs/04-brief-case.md), rồi Harm Map Worksheet theo [Bước 3b](../docs/05-harm-map.md). Cùng ngành với các case khác, khác sự kiện. Xem [ví dụ Amazon](../docs/02-example.md).

## Brief Case

| Mục | Nội dung |
|---|---|
| 1. Tổ chức / sản phẩm AI | Amazon · Hệ thống AI chấm và xếp hạng hồ sơ ứng tuyển nội bộ |
| 2. Thời gian, địa điểm / bối cảnh | Phát triển từ năm 2014, bị dừng khoảng đầu năm 2017 tại Hoa Kỳ · Áp dụng thử nghiệm trong quy trình tuyển dụng kỹ sư và nhân sự công nghệ của Amazon |
| 3. AI được dùng để làm gì | Tự động chấm điểm CV theo thang 1–5 sao, nhằm hỗ trợ tuyển dụng viên sàng lọc và ưu tiên ứng viên |
| 4. Vấn đề hoặc sự kiện đáng chú ý | Hệ thống học được pattern từ dữ liệu lịch sử và bắt đầu hạ điểm các hồ sơ có dấu hiệu liên quan đến phụ nữ (ví dụ từ khóa “women’s”, tốt nghiệp trường nữ sinh). Amazon không khắc phục được bias này nên đã hủy toàn bộ dự án. |
| 5. Số liệu có nguồn | Hệ thống được huấn luyện trên tập CV mà Amazon nhận được trong khoảng 10 năm trước đó; phần lớn hồ sơ trong tập dữ liệu này thuộc về ứng viên nam [1]. |
| 6. Nguồn | [1] Reuters · “Amazon scraps secret AI recruiting tool that showed bias against women” · 10/10/2018 · https://www.reuters.com/article/us-amazon-com-jobs-automation-insight-idUSKCN1MK08G |
| 7. Phân biệt bằng chứng và nhận định | **Đã xác nhận:** Theo Reuters, model hạ điểm CV chứa từ “women’s” và CV của người tốt nghiệp trường nữ sinh; dự án bị giải tán khoảng đầu 2017 vì không tìm được cách sửa bias. **Nhận định của tôi:** Việc train trên dữ liệu lịch sử vốn đã mất cân bằng giới tính khiến AI tái tạo và khuếch đại bias sẵn có. Nếu hệ thống được đưa vào sử dụng chính thức mà không có cơ chế giám sát theo nhóm nhân khẩu học, danh sách ứng viên đến tay recruiter sẽ bị lệch ngay từ đầu. **Chưa có bằng chứng:** Nguồn không công bố số lượng hồ sơ nữ bị hạ điểm, cũng không xác nhận hệ thống từng được dùng để loại ứng viên trên quy mô lớn. |

## Harm Map Worksheet

| Trường | Phân tích của tôi |
|---|---|
| 1. High risk moment | Khoảnh khắc AI chấm điểm và xếp hạng CV **trước khi** tuyển dụng viên xem xét hồ sơ |
| 2. Stakeholder bị ảnh hưởng | Ứng viên nữ; tuyển dụng viên (recruiter); Amazon |
| 3. Failure mode | Thiên lệch (Bias / fairness) — có căn cứ rõ: model hạ điểm các CV chứa từ “women’s” và CV của người tốt nghiệp trường nữ sinh |
| 4. Layer bắt đầu lỗi | Chưa đủ dữ liệu. Giả thuyết: Model và dữ liệu huấn luyện, vì nguồn mô tả hệ thống học từ tập CV lịch sử phần lớn là của nam giới |
| 5. Harm xảy ra là gì? | Ứng viên nữ: bị xếp hạng thấp hơn, có nguy cơ mất cơ hội được mời phỏng vấn (nguy cơ; nguồn không xác nhận cá nhân cụ thể nào bị loại). Recruiter: nhận danh sách ứng viên đã bị lệch mà không biết (nguy cơ). Amazon: rủi ro pháp lý, uy tín và chi phí phát triển dự án bị hủy (đã xảy ra ở mức dự án bị dừng) |
| 6. Harm lens | Opportunity loss · Dignity loss |
| 7. Severity | Cao: Nguồn cho thấy model chủ động hạ điểm hồ sơ liên quan đến phụ nữ, ảnh hưởng trực tiếp đến cơ hội việc làm |
| 8. Scale | Chưa đủ dữ liệu để đánh giá |
| 9. Probability | Chưa đủ dữ liệu để đánh giá |
| 10. Frequency | Chưa đủ dữ liệu để đánh giá |
| 11. Vì sao? | Reuters mô tả rõ kiểu bias và việc dự án bị dừng, nhưng không công bố số lượng hồ sơ đã được chấm, số ứng viên bị ảnh hưởng, hay tần suất xảy ra. Do đó chỉ có thể đánh giá Severity, còn Scale – Probability – Frequency phải ghi “Chưa đủ dữ liệu để đánh giá”. |