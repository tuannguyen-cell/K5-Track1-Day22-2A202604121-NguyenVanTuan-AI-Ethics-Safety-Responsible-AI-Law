# Lab Day22 — Bài nộp cá nhân và bảng tổng hợp nhóm

- Họ và tên: Nguyễn Văn Tuấn
- Mã học viên: 2A202604121
- Lớp: K5-L3B · Track 1
- Ngành đã chọn: Mobility / autonomous driving
- Ngày thực hiện: 08/12/2026

Bàn gần cửa gồm Bùi Phước Anh (Y tế), Bùi Anh Dũng (Giáo dục) và Nguyễn Văn Tuấn (Mobility).

Quy ước: Severity dùng Thấp, Trung bình, Cao, Nghiêm trọng khi có bằng chứng hậu quả. Scale ghi phạm vi cụ thể. Layer là giả thuyết ánh xạ sang khung lab; không khẳng định kiến trúc nội bộ.


---

# 2 · Industry Risk Snapshot

Ngành đã chọn: **Mobility / autonomous driving**. Phạm vi gồm xe thử nghiệm tự hành, robotaxi và hỗ trợ lái có giám sát. Phân biệt năng lực từng hệ thống; Autopilot trong case Tesla là hỗ trợ lái cấp độ 2, cần tài xế giám sát, không phải xe hoàn toàn tự lái.

| Nội dung | Đánh giá của tôi và lý do |
|---|---|
| 1. Những tác hại chính có thể xảy ra | Người đi bộ, người đi xe đạp, tài xế và hành khách có thể bị thương hoặc tử vong khi xe nhận diện sai, lập kế hoạch sai hay xử lý khẩn cấp không an toàn. Người không dùng dịch vụ vẫn chịu rủi ro trên đường công cộng. Chủ xe và doanh nghiệp có nguy cơ thiệt hại tài sản, gián đoạn hoạt động; cơ quan quản lý có thể đánh giá sai nếu báo cáo thiếu. Hai vụ tử vong và hành vi kéo lê được dẫn tại các case dưới đây; các thiệt hại chưa có nguồn được xem là nguy cơ. |
| 2. Mức độ high stakes | **Cao.** Quyết định điều khiển tác động trực tiếp đến tính mạng và thân thể, có thể diễn ra quá nhanh để con người sửa kịp. Căn cứ: Uber Tempe và Tesla Williston đều có người tử vong; Cruise cho thấy xe đã dừng vẫn có thể tiếp tục tạo nguy hiểm. Đây là nhận định mức ngành từ các case, không phải tỷ lệ tai nạn toàn ngành. |
| 3. Dữ liệu nhạy cảm có thể được sử dụng | Hình ảnh có thể nhận diện người, biển số; video trong khoang xe, trạng thái chú ý của tài xế; vị trí chính xác và lịch sử hành trình; thông tin tài khoản/hành khách; dữ liệu tai nạn, sức khỏe hoặc thương tích trong xử lý sự cố. Đây là các loại có thể được xử lý tùy sản phẩm, không khẳng định cả ba hệ thống đều thu thập đầy đủ. Vị trí và video có thể tiết lộ danh tính, thói quen hoặc nơi đến nhạy cảm. |
| 4. Nhu cầu human review | **Rất cao, theo nhiều thời điểm.** Trước triển khai: kỹ sư an toàn và người thẩm định độc lập xem phạm vi vận hành, ca hiếm, phương án dừng an toàn. Khi vận hành: tài xế phải giám sát liên tục đối với hỗ trợ lái; xe không người lái cần đội giám sát có quyền yêu cầu dừng và quy trình cứu hộ. Sau sự cố/cập nhật: nhóm an toàn đối chiếu log, video, báo cáo và kiểm thử lại trước mở rộng. Đây là đề xuất; không giả định người giám sát từ xa luôn can thiệp kịp, nên xe phải có guardrail tự động tại chỗ. |

Căn cứ: [Uber — NTSB HAR-19/03](https://www.ntsb.gov/investigations/AccidentReports/Reports/HAR1903.pdf), [Tesla — NTSB HAR-17/02](https://www.ntsb.gov/investigations/AccidentReports/Reports/HAR1702.pdf), [Cruise — hồ sơ thu hồi 23E-086](https://static.nhtsa.gov/odi/rcl/2023/RCLRPT-23E086-7725.PDF). Thông tin đầy đủ về ngày và phạm vi nguồn nằm trong từng Brief Case.

---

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

---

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

---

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

---

# 6 · Bảng tổng hợp ngắn của cả bàn


- Bàn số: Bàn gần cửa
- Thành viên và ngành: Bùi Phước Anh — Y tế; Bùi Anh Dũng — Giáo dục; Nguyễn Văn Tuấn — Mobility / autonomous driving

## A · Tổng hợp theo ngành


| Ngành | Mức độ high stakes | Harm hay lặp lại | Layer hay bắt đầu lỗi | Human in the loop hoặc guardrail |
|---|---|---|---|---|
| Y tế / symptom checker / health assistant (Bùi Phước Anh) | Cao: AI gợi ý nhưng gợi ý đó quyết định có phát hiện bệnh kịp thời hay không; ảnh hưởng tới sức khỏe, tính mạng; bệnh nhân không biết để phản đối | Injury, Misinformation, Opportunity loss (Epic Sepsis Model; chatbot Tessa) | Epic: Model, giả thuyết (AUC 0,63, bỏ sót 67%); ngưỡng cảnh báo, giả thuyết. Tessa: System message và grounding, giả thuyết | Bác sĩ xác nhận cảnh báo trước khi ra y lệnh; bệnh viện kiểm định mô hình trên dữ liệu của mình trước khi triển khai; chatbot phải chuyển ngay sang chuyên viên khi có chủ đề nguy hiểm |
| Mobility / autonomous driving (Nguyễn Văn Tuấn) | Cao: quyết định điều khiển tác động trực tiếp tới tính mạng, có thể quá nhanh để con người sửa kịp | Injury (Uber ADS, Tempe 2018: một người đi bộ tử vong) | Safety system, giả thuyết; sai phân loại có thể liên quan Model | Kỹ sư an toàn thẩm định trước triển khai; tài xế hoặc đội giám sát có quyền dừng khi vận hành; rà log sau sự cố; guardrail tự động tại chỗ |
| Giáo dục / AI tutor (Bùi Anh Dũng) | Cao nếu kết quả bị dùng trực tiếp để chấm điểm hoặc kỷ luật; thấp hơn nếu chỉ là tín hiệu để giáo viên xem xét | Mất cơ hội học tập, tổn hại danh dự, mất riêng tư (Vanderbilt tắt Turnitin AI Detector) | Model / phương pháp phát hiện, giả thuyết | Giáo viên xem bài và bối cảnh, kiểm chứng thêm, cho học sinh giải trình trước khi kết luận gian lận hoặc trừ điểm; không dùng detector làm bằng chứng duy nhất |

## B · Bốn câu hỏi

Kết luận dựa trên case 1 của ba ngành, bổ sung chatbot Tessa là case 2 của Y tế.

| Câu hỏi | Kết luận của bàn | Case dẫn chứng |
|---|---|---|
| Ngành nào high stakes hơn? | Mobility cao nhất vì đã có người tử vong và mọi thứ diễn ra trong vài giây. Y tế cũng Cao nhưng case đã làm chưa xác nhận bệnh nhân bị hại. Giáo dục thấp hơn hai ngành kia: mức Cao chỉ khi kết quả AI được dùng thẳng để chấm điểm hoặc kỷ luật | Uber ADS Tempe (Tuấn — Mobility); Epic Sepsis Model (Phước Anh — Y tế); Vanderbilt và Turnitin AI Detector (Dũng — Giáo dục) |
| Harm nào hay lặp lại? | Không có loại nào xuất hiện ở cả ba ngành. Injury lặp ở Mobility (đã xảy ra) và Y tế (nguy cơ). Opportunity loss lặp ở Giáo dục và Y tế (nguy cơ) | Uber ADS Tempe (Tuấn — Mobility); Epic Sepsis Model và chatbot Tessa (Phước Anh — Y tế); Vanderbilt và Turnitin AI Detector (Dũng — Giáo dục) |
| Layer nào hay bắt đầu lỗi? | Model được nêu nhiều nhất (Y tế, Giáo dục), nhưng cả ba ngành đều là giả thuyết (case Epic có số đo đầu ra mô hình làm căn cứ mạnh nhất), nên kết luận chung cũng chỉ là giả thuyết | Epic Sepsis Model (Phước Anh — Y tế, giả thuyết); Vanderbilt và Turnitin AI Detector (Dũng — Giáo dục, giả thuyết); Uber ADS Tempe, Safety system (Tuấn — Mobility, giả thuyết) |
| Ngành nào cần human-in-the-loop hoặc guardrail chặt hơn? | Mobility cần chặt nhất, và phải có guardrail tự động tại chỗ vì con người không kịp phản ứng. Y tế cần người xác nhận cảnh báo và chuyển ca nguy hiểm sang chuyên viên. Giáo dục còn thời gian để giáo viên xem lại trước khi kết luận | Uber ADS Tempe, mốc 1,2 giây trước va chạm (Tuấn — Mobility); Epic Sepsis Model và chatbot Tessa (Phước Anh — Y tế); Vanderbilt và Turnitin AI Detector (Dũng — Giáo dục) |

Các kết luận so sánh áp dụng cho những case bàn đã chọn. Nguồn đối chiếu: [bảng Bàn gần cửa của Bùi Phước Anh](https://github.com/Cuubeo/K5-Track1-Day22-2A202604102-BuiPhuocAnh-AI-Ethics-Safety-Responsible-AI-Law/blob/d09502eff07603760da2ba126fb35f7edb3c935a/ngay-22/6-bang-tong-hop-ban.md), [case Vanderbilt của Bùi Anh Dũng](https://github.com/buianhdung2kar5/K5-Track1-Day22-2A202603687-BuiAnhDung-AI-Ethics-Safety-Responsible-AI-Law/blob/2367d4ca2282a7511fdaa74621f9729eaa57da09/ngay-22/3-case-1.md), [case Uber của Nguyễn Văn Tuấn](3-case-1.md).

---

## Minh bạch hỗ trợ AI

Xem [AI_SUPPORT_LOG.md](AI_SUPPORT_LOG.md).
