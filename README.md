<p align="center">
  <img alt="Python" src="https://img.shields.io/badge/python-3.9%2B-2e548a?style=flat-square">
  <img alt="Buổi" src="https://img.shields.io/badge/th%E1%BB%B1c%20h%C3%A0nh-105%20ph%C3%BAt-1a3355?style=flat-square">
  <img alt="Hình thức" src="https://img.shields.io/badge/c%C3%A1%20nh%C3%A2n%20%2B%20theo%20b%C3%A0n-kh%C3%B4ng%20c%E1%BA%A7n%20API%20key-2f8f5b?style=flat-square">
  <img alt="Track" src="https://img.shields.io/badge/AI20K-Track%201%20%C2%B7%20Day%2022-667085?style=flat-square">
</p>

<h3 align="center">Lab ngày 22 · Phân tích rủi ro AI qua case study thực tế<br><em>Sản phẩm AI có thể gây hại cho ai, nặng đến đâu, và bằng chứng nằm ở đâu?</em></h3>

---

> **Case phải có thật, mỗi số liệu phải có nguồn.** Không bịa case, không chấm mức độ bằng cảm tính. Repo là Public: không đưa thông tin cá nhân của ứng viên, bệnh nhân, học sinh hay người dùng nào ngoài những gì nguồn đã công khai.

Bạn chọn một ngành, chấm nhanh rủi ro của ngành đó, rồi phân tích 2–3 case AI **có thật** trong ngành bằng **Brief Case** và **Harm Map Worksheet**. Sau đó cả bàn ghép case của từng người lại để tìm pattern chung.

**Hình thức:** Bài tập 1 làm **cá nhân** (52 phút, trên lớp xong case 1; case 2–3 làm ở nhà). Bài tập 2 làm **theo bàn** (40 phút). Mỗi người nộp **một repo cá nhân** trên LMS, trong đó có bảng tổng hợp của bàn.

**Dành cho ai:** không cần API key hay biết code. Bạn cần trình duyệt để tìm và đọc nguồn, và slide ngày 22. Python 3.9+ (không cài thêm thư viện) chỉ để chạy script tự kiểm. [Xem các chặng và điểm tự kiểm](CHECKPOINTS.md).

**Sau buổi học bạn làm được:**
- chấm risk profile của một ngành theo bốn câu hỏi: tác hại chính, mức high stakes, dữ liệu nhạy cảm, nhu cầu human review;
- tóm tắt một case AI có thật đủ 7 mục, mỗi số liệu gắn với một nguồn, tách bằng chứng khỏi nhận định;
- dùng 8 kiểu lỗi và 4 lớp của system map để điền Harm Map 11 trường, biết khi nào phải ghi "Chưa đủ dữ liệu để đánh giá";
- cùng bàn rút ra pattern giữa các ngành, mỗi kết luận có case dẫn chứng.

## Trước buổi học

1. Tạo repo của bạn theo [hướng dẫn nộp bài](SUBMISSION.md), clone về máy rồi chạy:

```bash
python3 check_setup.py
```

Khi thấy `Sẵn sàng`, máy đã chạy được script tự kiểm.

Trên Windows, chạy trong PowerShell và bật UTF-8 để script in được tiếng Việt; nếu máy dùng lệnh `python`, thay `py` bằng `python`.

```powershell
$env:PYTHONUTF8 = "1"
py check_setup.py
```

Không muốn dùng máy? Bạn vẫn làm được toàn bộ bài trên giao diện GitHub (bút chì **Edit** → **Commit changes**). Thay cho script, mở tab **Preview** kiểm từng bảng hiện đủ cột và không còn ô trống.

2. Đọc [đề bài và cách làm](docs/01-overview.md), rồi xem [ví dụ mẫu case Amazon](docs/02-example.md).

## Lịch thực hành (105 phút, sau giờ nghỉ)

```mermaid
flowchart LR
    M["0:00 Giới thiệu<br/>3'"] --> B1["0:03 Bước 1–2<br/>ngành, Snapshot"]
    B1 --> B3a["0:15 Bước 3a<br/>tìm case, Brief Case"]
    B3a --> B3b["0:37 Bước 3b<br/>Harm Map, tự kiểm"]
    B3b --> T2["0:55 Bài tập 2<br/>theo bàn"]
    T2 --> K["1:35 Tổng kết"]
    K --> N["Ở nhà<br/>case 2–3, nộp"]
```

| Giờ | Phần | Bạn làm ra |
|---|---|---|
| 0:00–0:03 | Giới thiệu phần thực hành | |
| 0:03–0:15 | [Bước 1–2 · Chọn ngành, Industry Risk Snapshot](docs/03-industry-snapshot.md) | README (mục 1), [`ngay-22/2-industry-snapshot.md`](ngay-22/2-industry-snapshot.md) |
| 0:15–0:37 | [Bước 3a · Tìm case thật, viết Brief Case](docs/04-brief-case.md) | Phần Brief Case trong [`ngay-22/3-case-1.md`](ngay-22/3-case-1.md) |
| 0:37–0:55 | [Bước 3b · Harm Map Worksheet, tự kiểm](docs/05-harm-map.md) | Phần Harm Map trong [`ngay-22/3-case-1.md`](ngay-22/3-case-1.md) |
| 0:55–1:35 | [Bài tập 2 · Theo bàn: tìm pattern chung](docs/06-table-pattern.md) | [`ngay-22/6-bang-tong-hop-ban.md`](ngay-22/6-bang-tong-hop-ban.md) |
| 1:35–1:45 | Tổng kết của giảng viên | |
| Ở nhà | [Case 2–3, AI log, nộp](docs/07-submission.md) | [`4-case-2.md`](ngay-22/4-case-2.md), [`5-case-3.md`](ngay-22/5-case-3.md), [`AI_SUPPORT_LOG.md`](ngay-22/AI_SUPPORT_LOG.md) |

Giờ tính từ lúc bắt đầu thực hành; trên lịch của slide (trang 7) là 02:15–04:00.

## Thứ tự cần giữ

1. Chọn **đúng một ngành** trước. Mọi case phải thuộc ngành đó; hai bài báo kể cùng một sự kiện vẫn là **một** case.
2. Với mỗi case: **Brief Case trước, Harm Map sau.** Harm Map chỉ được dựa trên những gì Brief Case đã có nguồn.
3. Severity, Scale, Probability, Frequency **chỉ chấm khi có số liệu hoặc nguồn**; thiếu thì ghi đúng câu `Chưa đủ dữ liệu để đánh giá`.
4. Commit case 1 trước khi sang Bài tập 2, để bàn làm việc trên bản bạn đã lưu.
5. **Không bịa.** Case không có thật, hoặc con số mà nguồn đã dẫn không hề nói tới: mất toàn bộ điểm Brief Case và Harm Map (60 điểm), kể cả khi đó là case 3. Ghi `Chưa đủ dữ liệu để đánh giá` không bị trừ điểm.

## Cấu trúc repo

| Thư mục, file | Dùng để |
|---|---|
| [`README.md`](README.md) | **Mục 1** của bài nộp: thông tin đầu bài, và mục lục tới mục 2–6 |
| [`ngay-22/`](ngay-22/) | Bài làm của bạn: **mục 2–6** theo đúng khung bài nộp, cộng AI log |
| [`docs/`](docs/) | Hướng dẫn từng bước |
| [`scripts/`](scripts/) | Script tự kiểm `kiem_nop_bai.py` |
| [RUBRIC.md](RUBRIC.md) · [SUBMISSION.md](SUBMISSION.md) · [CHECKPOINTS.md](CHECKPOINTS.md) | Thang 100 điểm và cách chấm · cách nộp · điểm tự kiểm từng chặng |

## 1. Thông tin đầu bài

- Họ và tên: Nguyễn Văn Tuấn
- Mã học viên: 2A202604121
- Lớp: K5-L3B / Track 1
- Ngành đã chọn: Mobility / autonomous driving

| Mục | File |
|---|---|
| 2. Industry Risk Snapshot | [`ngay-22/2-industry-snapshot.md`](ngay-22/2-industry-snapshot.md) |
| 3. Case study 1 | [`ngay-22/3-case-1.md`](ngay-22/3-case-1.md) |
| 4. Case study 2 | [`ngay-22/4-case-2.md`](ngay-22/4-case-2.md) |
| 5. Case study 3 (nếu có) | [`ngay-22/5-case-3.md`](ngay-22/5-case-3.md) |
| 6. Bảng tổng hợp ngắn của cả bàn | [`ngay-22/6-bang-tong-hop-ban.md`](ngay-22/6-bang-tong-hop-ban.md) |

## Bản bài làm cá nhân

[Bản gộp](ngay-22/BAI_LAM_CA_NHAN.md) / [Kiểm tra](ngay-22/kiem-tra-ca-nhan.txt).

Bàn gần cửa gồm Bùi Phước Anh (Y tế), Bùi Anh Dũng (Giáo dục) và Nguyễn Văn Tuấn (Mobility).

- [Bản bài nộp gộp cá nhân và bảng tổng hợp nhóm](ngay-22/BAI_NOP_DAY22.md)
- [Bảng thảo luận nhóm](ngay-22/6-bang-tong-hop-ban.md)
- [Kết quả kiểm tra toàn bài](ngay-22/kiem-tra-toan-bai.txt)
