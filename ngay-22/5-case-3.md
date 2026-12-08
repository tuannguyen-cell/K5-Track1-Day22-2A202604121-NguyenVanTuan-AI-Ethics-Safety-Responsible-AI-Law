# 5 · Case study 3 — Cruise ADS, San Francisco (2023)

Ngành: **Mobility / autonomous driving**.

## Brief Case

| Mục | Nội dung |
|---|---|
| 1. Tổ chức / sản phẩm AI | Cruise LLC; hệ thống lái tự động Cruise ADS, gồm phân hệ phát hiện va chạm và chọn phản ứng sau va chạm. [1] |
| 2. Thời gian, địa điểm / bối cảnh | 02/10/2023, khu vực 5th và Market, San Francisco, Hoa Kỳ; xe Cruise chạy không có tài xế. Một xe do người lái đâm người đi bộ vào đường đi của Cruise. [1][2] |
| 3. AI được dùng để làm gì | Điều khiển xe và lựa chọn đứng yên hoặc tấp vào lề sau va chạm. [1] |
| 4. Vấn đề hoặc sự kiện đáng chú ý | Cruise phanh, cán qua người đi bộ rồi dừng; sau đó tiếp tục tấp vào lề khi người vẫn dưới gầm. [2] DMV đình chỉ giấy phép triển khai và thử nghiệm không người lái ngày 24/10/2023; giấy phép thử nghiệm có tài xế an toàn không bị ảnh hưởng. [3] |
| 5. Số liệu có nguồn | Xe đi tiếp khoảng **20 feet**, đạt **7 mph** trước khi dừng lần cuối. [2, trang 1]<br>**1 người đi bộ** được mô tả trong sự cố. [2]<br>Hồ sơ thu hồi ngày **07/11/2023** bao phủ **950 đơn vị phần mềm ADS**, không phải 950 tai nạn hay nạn nhân. [1, trang 1] |
| 6. Nguồn | **[1]** *Part 573 Safety Recall Report 23E-086*, Cruise LLC nộp, NHTSA công bố, **07/11/2023** — [hồ sơ](https://static.nhtsa.gov/odi/rcl/2023/RCLRPT-23E086-7725.PDF).<br>**[2]** *Order of Suspension — Cruise LLC*, California DMV, **24/10/2023**; bản lưu tại CPUC có dấu nộp 01/12/2023 — [lệnh](https://docs.cpuc.ca.gov/PublishedDocs/Efile/G000/M521/K134/521134155.PDF).<br>**[3]** *DMV Statement on Cruise LLC Suspension*, California DMV, **24/10/2023** — [thông cáo](https://www.dmv.ca.gov/portal/news-and-media/dmv-statement-on-cruise-llc-suspension/). Truy cập 08/12/2026. |
| 7. Phân biệt bằng chứng và nhận định | **Đã xác nhận:** chuyển động sau lần dừng đầu và phạm vi thu hồi. Hồ sơ do Cruise nộp ghi phân loại sai thành va chạm bên hông rồi ra lệnh tấp lề. [1][2]<br>**Nhận định của tôi:** trạng thái an toàn sau va chạm cần được kiểm thử độc lập.<br>**Chưa có bằng chứng:** mức thương tích tăng thêm do kéo lê; DMV chỉ nói hành vi có thể gây thêm thương tích. [2] Thiếu tỷ lệ lỗi theo km/chuyến và chi tiết kiến trúc model. |

## Harm Map Worksheet

| Trường | Phân tích của tôi |
|---|---|
| 1. High risk moment | Ngay sau lần dừng đầu: xe quyết định chuyển động để tấp lề trong khi có người dưới gầm. [2] |
| 2. Stakeholder bị ảnh hưởng | Người đi bộ không dùng dịch vụ; người đi đường khác; Cruise; DMV và lực lượng cứu hộ. |
| 3. Failure mode | **Lỗi chọn hành động sau va chạm:** được hồ sơ mô tả trực tiếp. [1] Trong tám nhãn gợi ý, chưa đủ căn cứ gán escalation failure vì chưa có dữ liệu cơ chế chuyển người; không ép gán harmful advice cho hệ thống điều khiển xe. |
| 4. Layer bắt đầu lỗi | **Giả thuyết phân loại: Safety system**, vì điều kiện cho phép chuyển động sau va chạm chưa bảo vệ người dưới gầm. Sai phân loại có thể ở Model hoặc logic phân hệ; hồ sơ [1] không đủ xác định chính xác nơi lỗi bắt đầu. |
| 5. Harm xảy ra là gì? | **Đã xảy ra:** người đi bộ bị cán qua và kéo đi. [2] Cruise bị đình chỉ các giấy phép nêu trên. [3] **Nguy cơ:** thương tích tăng thêm; người đi đường/cứu hộ bị nguy hiểm khi xe chuyển động. Chưa có số liệu xác nhận thiệt hại của những người này. |
| 6. Harm lens | **Injury — tổn hại thể chất**; tác động quản trị an toàn là yếu tố phụ. |
| 7. Severity | Chưa đủ dữ liệu để đánh giá **đối với mức thương tích do riêng hành vi kéo lê**. Nguồn xác nhận hành vi nguy hiểm nhưng không phân tách hậu quả y khoa giữa các lần va chạm. [2] |
| 8. Scale | **1 người đi bộ trong sự cố** [2]; **950 ADS thuộc phạm vi thu hồi** [1]. Hai con số đo hai phạm vi khác nhau; không cộng hay đồng nhất. |
| 9. Probability | Chưa đủ dữ liệu để đánh giá. Phạm vi thu hồi không phải xác suất gây thương tích. |
| 10. Frequency | Chưa đủ dữ liệu để đánh giá. Không có thống kê sự cố tương đồng trong một khoảng thời gian xác định. |
| 11. Vì sao? | Scale có phạm vi cụ thể trong [1][2]. Severity để chưa đánh giá vì chưa tách được thương tích của pha kéo lê; không phủ nhận việc tổn hại thể chất đã xảy ra. Probability/Frequency cần số sự cố, mẫu số tình huống/km/chuyến và kỳ theo dõi; số 950 không thay thế được các dữ liệu đó. |
