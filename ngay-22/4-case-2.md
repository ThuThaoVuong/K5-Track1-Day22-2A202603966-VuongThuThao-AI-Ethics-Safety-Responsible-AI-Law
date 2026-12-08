# 4 · Case study 2 — iTutorGroup AI Recruiting Software

> Brief Case theo [Bước 3a](../docs/04-brief-case.md), rồi Harm Map Worksheet theo [Bước 3b](../docs/05-harm-map.md). Cùng ngành với các case khác, khác sự kiện.

## Brief Case

| Mục | Nội dung |
|---|---|
| 1. Tổ chức / sản phẩm AI | iTutorGroup · Phần mềm tuyển dụng sử dụng AI để sàng lọc ứng viên |
| 2. Thời gian, địa điểm / bối cảnh | Khoảng năm 2020–2022 tại Hoa Kỳ và quốc tế · Quy trình tuyển dụng giáo viên trực tuyến |
| 3. AI được dùng để làm gì | Tự động lọc và loại hồ sơ ứng viên dựa trên các tiêu chí được lập trình, bao gồm độ tuổi |
| 4. Vấn đề hoặc sự kiện đáng chú ý | Hệ thống tự động loại các ứng viên nữ từ 55 tuổi trở lên và nam từ 60 tuổi trở lên. EEOC kiện và công ty đã thỏa thuận giải quyết vụ việc. |
| 5. Số liệu có nguồn | Hệ thống ảnh hưởng đến hơn 200 ứng viên; iTutorGroup thỏa thuận trả $365.000 theo consent decree với EEOC [1] |
| 6. Nguồn | [1] U.S. Equal Employment Opportunity Commission (EEOC) · “iTutorGroup to Pay $365,000 to Settle EEOC Discriminatory Hiring Suit” · 08/09/2023 · https://www.eeoc.gov/newsroom/itutorgroup-pay-365000-settle-eeoc-discriminatory-hiring-suit |
| 7. Phân biệt bằng chứng và nhận định | **Đã xác nhận:** Theo EEOC, phần mềm tuyển dụng của iTutorGroup tự động loại ứng viên dựa trên độ tuổi (nữ ≥55, nam ≥60); công ty đồng ý trả $365.000 và thay đổi quy trình. **Nhận định của tôi:** Việc lập trình cứng tiêu chí tuổi vào hệ thống sàng lọc là dạng phân biệt đối xử trực tiếp, không chỉ là bias học từ dữ liệu. **Chưa có bằng chứng:** Nguồn không công bố tổng số hồ sơ đã bị lọc hay tỷ lệ chính xác ứng viên lớn tuổi bị loại so với nhóm trẻ hơn. |

## Harm Map Worksheet

| Trường | Phân tích của tôi |
|---|---|
| 1. High risk moment | Khoảnh khắc hệ thống AI tự động loại hồ sơ ứng viên dựa trên độ tuổi trước khi có sự xem xét của con người |
| 2. Stakeholder bị ảnh hưởng | Ứng viên lớn tuổi (đặc biệt nữ ≥55 và nam ≥60); iTutorGroup; EEOC / cơ quan giám sát |
| 3. Failure mode | Thiên lệch (Bias / fairness) — có căn cứ: hệ thống được lập trình để loại ứng viên theo độ tuổi cụ thể |
| 4. Layer bắt đầu lỗi | Chưa đủ dữ liệu. Giả thuyết: System message / quy tắc nghiệp vụ (hoặc Model), vì nguồn mô tả hệ thống “tự động loại” theo tiêu chí tuổi được thiết lập sẵn |
| 5. Harm xảy ra là gì? | Ứng viên lớn tuổi: bị loại ngay từ vòng sàng lọc, mất cơ hội việc làm (đã xảy ra với hơn 200 người theo EEOC). iTutorGroup: bị kiện, phải trả $365.000 và thay đổi quy trình (đã xảy ra). |
| 6. Harm lens | Opportunity loss · Dignity loss |
| 7. Severity | Cao: Việc loại ứng viên chỉ dựa trên độ tuổi ảnh hưởng trực tiếp đến quyền được xét tuyển công bằng |
| 8. Scale | Hơn 200 ứng viên bị ảnh hưởng theo thông báo của EEOC [1] |
| 9. Probability | Chưa đủ dữ liệu để đánh giá |
| 10. Frequency | Chưa đủ dữ liệu để đánh giá |
| 11. Vì sao? | EEOC công bố rõ số người bị ảnh hưởng (hơn 200) và số tiền thỏa thuận, nên Scale có thể đánh giá. Tuy nhiên nguồn không cho biết tần suất xảy ra hay xác suất một hồ sơ bị loại, nên Probability và Frequency vẫn ghi “Chưa đủ dữ liệu để đánh giá”. |