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
