# Backdoor Learning Lab

> **Research on Backdoor Attacks and Defenses in Machine Learning**

**Backdoor Learning Lab** là không gian của tổ chức THIÊN ĐÌNH nhằm nghiên cứu và thực nghiệm về **backdoor attacks** và các phương pháp phòng thủ trong hệ thống học máy. Hướng ứng dụng khởi đầu là **mô hình học sâu phân loại ảnh** (*deep learning-based image classification*); tên dự án không giới hạn các hướng nghiên cứu mở rộng trong tương lai.

## Tổng quan

| Thuộc tính | Nội dung |
| --- | --- |
| Lĩnh vực | Adversarial Machine Learning / ML Security |
| Chủ đề | Backdoor Attacks and Defenses |
| Hướng thực nghiệm đầu tiên | Image Classification |
| Phương pháp | Literature Review + Controlled Experimental Evaluation |
| Câu hỏi nghiên cứu | RQ1, RQ2, RQ3 |
| Kịch bản | E0 Clean Baseline; E1 Attack; E2 Poisoning Ratio; E3 Defense |
| Chỉ số chính | Clean Accuracy (ACC), Attack Success Rate (ASR) |
| Giai đoạn hiện tại | Research Foundation / chuẩn bị Experimental Design |

## Vấn đề nghiên cứu

Một mô hình học sâu có thể duy trì độ chính xác tốt trên dữ liệu sạch nhưng đưa ra dự đoán theo mục tiêu của kẻ tấn công khi đầu vào chứa một *trigger* cụ thể. Do đó, **hiệu năng phân loại trên dữ liệu sạch không đủ để chứng minh mô hình an toàn trước backdoor**.

Dự án nghiên cứu ba vấn đề:

1. **RQ1 — Backdoor behavior:** Tấn công tác động như thế nào đến dự đoán trên đầu vào sạch và có trigger?
2. **RQ2 — Poisoning ratio:** Tỷ lệ dữ liệu bị đầu độc ảnh hưởng như thế nào đến hiệu quả tấn công?
3. **RQ3 — Defense trade-off:** Phòng thủ giảm ASR được bao nhiêu và làm thay đổi Clean Accuracy thế nào?

Đọc [[Problem Definition]] và [[Research Questions and Scope]] để xem phát biểu đầy đủ, phạm vi và tiêu chí đánh giá.

## Bắt đầu từ đâu?

### Research Foundation
- [[Problem Definition]] — Bối cảnh, vấn đề, ý nghĩa và định vị nghiên cứu.
- [[Research Questions and Scope]] — RQ1–RQ3, giả thuyết, phạm vi và phép đo.
- [[Research Plan]] — Giai đoạn, đầu ra, tiêu chí hoàn thành và mốc dự kiến.

### Scientific Background
- [[Literature Overview]] — Chiến lược đọc paper, công trình nền tảng và ma trận tổng hợp.

### Governance & Deliverables
- [[Decision Log]] — Quyết định đã chốt, phương án đang cân nhắc và lý do thay đổi.
- [[Report Outline]] — Đề cương báo cáo học thuật v2.0, gồm năm chương.

## Phân định nguồn tham chiếu

| Không gian | Vai trò |
| --- | --- |
| **GitHub Wiki** | Kiến thức nghiên cứu, mục tiêu, tổng hợp paper, quyết định, kế hoạch |
| **Main repository** | Mã nguồn, cấu hình, môi trường, giao thức thực nghiệm được đóng băng, logs và kết quả có thể truy vết |
| **GitHub Issues / Projects** | Công việc, owner, trạng thái, deadline và review |
| **Báo cáo học thuật** | Tổng hợp phương pháp, kết quả, phân tích và kết luận đã được kiểm chứng |

