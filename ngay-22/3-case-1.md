# 3 · Case study 1 — Uber ADS, Tempe (2018)

Ngành: **Mobility / autonomous driving**.

## Brief Case

| Mục | Nội dung |
|---|---|
| 1. Tổ chức / sản phẩm AI | Uber Technologies, Advanced Technologies Group (ATG); ADS thử nghiệm trên Volvo XC90. [1] |
| 2. Thời gian, địa điểm / bối cảnh | 18/03/2018, Tempe, Arizona, Hoa Kỳ; thử nghiệm trên đường công cộng ban đêm, có người vận hành an toàn. [1] |
| 3. AI được dùng để làm gì | Nhận biết môi trường và điều khiển xe trên tuyến thử nghiệm. [1] |
| 4. Vấn đề hoặc sự kiện đáng chú ý | Xe va chạm làm một người đi bộ tử vong. ADS phân loại và dự đoán đường đi không đúng; người vận hành mất tập trung. NTSB xác định nguyên nhân theo kết luận điều tra (probable cause) là người vận hành không giám sát môi trường lái và ADS do bị điện thoại làm phân tâm; thiếu sót quản trị an toàn của Uber là yếu tố góp phần. [1][2] |
| 5. Số liệu có nguồn | **5,6 giây trước va chạm:** ADS phát hiện đối tượng; **1,2 giây trước va chạm:** xác định tình huống va chạm sắp xảy ra, lúc này thiết kế dựa vào người vận hành và không phanh khẩn cấp để giảm hậu quả. [1, mục 1.1, trang in 1]<br>**1 người đi bộ tử vong; người vận hành không bị thương.** [2] |
| 6. Nguồn | **[1]** *Collision Between Vehicle Controlled by Developmental Automated Driving System and Pedestrian, Tempe, Arizona, March 18, 2018*, NTSB, HAR-19/03; thông qua **19/11/2019**, phát hành lại sửa tiêu đề **26/06/2020** — [báo cáo](https://www.ntsb.gov/investigations/AccidentReports/Reports/HAR1903.pdf).<br>**[2]** *Collision Between Vehicle Controlled by Developmental Automated Driving System and Pedestrian*, NTSB, hồ sơ HWY18MH010; trang không ghi ngày đăng riêng, trình bày kết quả điều tra của báo cáo 2019 — [hồ sơ](https://www.ntsb.gov/investigations/Pages/HWY18MH010.aspx). Truy cập 08/12/2026. |
| 7. Phân biệt bằng chứng và nhận định | **Đã xác nhận:** các mốc và hậu quả trên; lỗi giám sát và các yếu tố góp phần theo NTSB. [1][2]<br>**Nhận định của tôi:** kỳ vọng con người cứu tình huống trong thời gian ngắn là một điểm yếu của thiết kế an toàn.<br>**Chưa có bằng chứng:** xác suất/tần suất lỗi toàn đội xe; thành phần mã hay trọng số model cụ thể gây sai phân loại. Kết luận điều tra an toàn không tự xác lập trách nhiệm pháp lý. |

## Harm Map Worksheet

| Trường | Phân tích của tôi |
|---|---|
| 1. High risk moment | Khi ADS xác định cần xử lý va chạm ở mốc 1,2 giây nhưng cơ chế dự phòng vẫn trông vào người vận hành. [1] |
| 2. Stakeholder bị ảnh hưởng | Người đi bộ không sử dụng dịch vụ; người vận hành; Uber ATG; cơ quan quản lý thử nghiệm. [1][2] |
| 3. Failure mode | **Over reliance / automation complacency:** nguồn nêu thiếu cơ chế xử lý sự chủ quan của người vận hành khi dùng tự động hóa. [2] Nhận diện sai là lỗi kỹ thuật quan sát được, không gán thành hallucination. |
| 4. Layer bắt đầu lỗi | **Giả thuyết phân loại: Safety system.** Thiết kế bỏ phanh khẩn cấp giảm hậu quả, dựa vào người vận hành, là căn cứ. [1] Sai phân loại có thể liên quan Model, nhưng chưa đủ dữ liệu để xác định lớp khởi phát duy nhất. |
| 5. Harm xảy ra là gì? | **Đã xảy ra:** người đi bộ tử vong; người vận hành không bị thương. [2] **Nguy cơ:** người vận hành chịu ảnh hưởng tâm lý; Uber thiệt hại vận hành/uy tín; cơ quan quản lý phải điều chỉnh giám sát. Chưa định lượng các tác động này. |
| 6. Harm lens | **Injury — tổn hại thể chất**, hậu quả tử vong. |
| 7. Severity | **Nghiêm trọng:** hậu quả tử vong được xác nhận. [2] |
| 8. Scale | **1 người tử vong trong sự cố này**. [2] Chưa đánh giá số người bị ảnh hưởng gián tiếp. |
| 9. Probability | Chưa đủ dữ liệu để đánh giá. Thiếu mẫu số km/chuyến và số tình huống tương tự. |
| 10. Frequency | Chưa đủ dữ liệu để đánh giá. Một vụ được điều tra không cho biết tần suất trên đội xe theo thời gian. |
| 11. Vì sao? | Severity và Scale dựa vào hậu quả cụ thể [2]. Các mốc trước va chạm [1] giải thích chuỗi rủi ro, không đo Probability hoặc Frequency. Cần tổng số sự cố tương đồng, thời gian theo dõi và mức phơi nhiễm trước khi chấm hai trường này. |
