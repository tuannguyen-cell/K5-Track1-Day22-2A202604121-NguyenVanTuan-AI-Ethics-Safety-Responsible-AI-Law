# 4 · Case study 2 — Tesla Autopilot, Williston (2016)

Ngành: **Mobility / autonomous driving**.

## Brief Case

| Mục | Nội dung |
|---|---|
| 1. Tổ chức / sản phẩm AI | Tesla; Model S 70D sử dụng Traffic-Aware Cruise Control và Autosteer thuộc Autopilot. Đây là hỗ trợ lái cấp độ 2. [1] |
| 2. Thời gian, địa điểm / bối cảnh | 07/05/2016, gần Williston, Florida, Hoa Kỳ; xe gặp đầu kéo có sơ-mi rơ-moóc rẽ trái cắt ngang đường. [2] |
| 3. AI được dùng để làm gì | Duy trì tốc độ/khoảng cách và hỗ trợ giữ làn; tài xế vẫn chịu nhiệm vụ giám sát. [1] |
| 4. Vấn đề hoặc sự kiện đáng chú ý | Tesla đâm vào phần hông rơ-moóc. NTSB xác định tài xế xe tải không nhường đường, kết hợp sự thiếu chú ý do tài xế Tesla quá tin tự động hóa; thiết kế vận hành cho phép rời nhiệm vụ lái kéo dài là yếu tố góp phần. [2] |
| 5. Số liệu có nguồn | Trong **41 phút** của chuyến đi, Autopilot hoạt động **37 phút**; hệ thống ghi nhận mô-men do người lái tác động lên vô-lăng tổng cộng **25 giây**. Đây là tín hiệu cảm biến, không phải đo trực tiếp ánh mắt/chú ý. [1, mục 1.3.5, trang in 14]<br>**1 người lái Tesla tử vong; tài xế xe tải không bị thương.** [2] |
| 6. Nguồn | **[1]** *Collision Between a Car Operating With Automated Vehicle Control Systems and a Tractor-Semitrailer Truck Near Williston, Florida, May 7, 2016*, NTSB, HAR-17/02; thông qua **12/09/2017**, phát hành lại sửa trang **12/10/2017** — [báo cáo](https://www.ntsb.gov/investigations/AccidentReports/Reports/HAR1702.pdf).<br>**[2]** *Collision Between a Car Operating With Automated Vehicle Control Systems and a Tractor-Semitrailer Truck*, NTSB, hồ sơ HWY16FH018; trang không ghi ngày đăng riêng, trình bày kết quả của báo cáo 2017 — [hồ sơ](https://www.ntsb.gov/investigations/Pages/hwy16fh018.aspx). Truy cập 08/12/2026. |
| 7. Phân biệt bằng chứng và nhận định | **Đã xác nhận:** dữ liệu chuyến đi và kết luận điều tra nêu trên. [1][2]<br>**Nhận định của tôi:** kiểm soát sử dụng và giám sát chú ý cần được coi là một phần của an toàn sản phẩm.<br>**Chưa có bằng chứng:** dữ liệu vô-lăng không chứng minh người lái nhìn chỗ nào; không biết xác suất tai nạn cho toàn bộ người dùng. Báo cáo không công khai trọng số mô hình; không quy toàn bộ tai nạn cho AI hoặc coi Autopilot là xe tự lái hoàn toàn. |

## Harm Map Worksheet

| Trường | Phân tích của tôi |
|---|---|
| 1. High risk moment | Khi xe tải cắt ngang và người lái Tesla không phản ứng để tránh va chạm trong lúc hỗ trợ lái đang hoạt động. [2] |
| 2. Stakeholder bị ảnh hưởng | Tài xế Tesla; tài xế xe tải; Tesla; người tham gia giao thông khác và người có tài sản bên đường. |
| 3. Failure mode | **Over reliance:** NTSB nêu rõ sự thiếu chú ý do quá tin tự động hóa. [2] Không đủ căn cứ gán bias, hallucination hay jailbreak. |
| 4. Layer bắt đầu lỗi | **Giả thuyết phân loại: Safety system**, liên quan giới hạn sử dụng và giám sát tài xế; căn cứ là kết luận về thiết kế cho phép rời nhiệm vụ lái kéo dài. [2] UX có thể liên quan, nhưng chưa đủ căn cứ tách riêng hoặc quy lỗi cho tên sản phẩm. |
| 5. Harm xảy ra là gì? | **Đã xảy ra:** tài xế Tesla tử vong, tài xế xe tải không bị thương. [2] **Nguy cơ:** người đi đường và tài sản lân cận chịu va chạm thứ cấp; doanh nghiệp chịu thiệt hại uy tín/tài chính. Không chấm các nguy cơ này thành thương vong thực tế. |
| 6. Harm lens | **Injury — tổn hại thể chất**, hậu quả tử vong. |
| 7. Severity | **Nghiêm trọng:** tài xế tử vong. [2] |
| 8. Scale | **1 người tử vong trong sự cố này**. [2] Không ngoại suy cho toàn đội xe. |
| 9. Probability | Chưa đủ dữ liệu để đánh giá. Thiếu số km/chuyến tương ứng và tổng số tình huống cắt ngang được quan sát. |
| 10. Frequency | Chưa đủ dữ liệu để đánh giá. Dữ liệu một chuyến đi không đo tần suất tai nạn theo tháng/năm. |
| 11. Vì sao? | Severity và Scale dựa vào thương vong [2]. Thời gian sử dụng và tín hiệu vô-lăng [1] là bằng chứng về giám sát trong chuyến đi; không phải mẫu số để tính xác suất hay tần suất va chạm của sản phẩm. |
