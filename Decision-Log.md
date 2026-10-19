## 1. Trạng thái

- **Accepted:** Đã thống nhất, là baseline hiện tại.
- **Proposed:** Phương án đề xuất, chưa được chốt.
- **Deferred:** Chưa quyết định, cần thêm bằng chứng.
- **Superseded:** Đã được thay bằng quyết định mới.

## 2. Decision Register

| ID | Decision | Status | Rationale / Conditions |
| --- | --- | --- | --- |
| D-001 | Định hướng nghiên cứu Backdoor Attacks & Defenses trong ML | **Accepted** | Chủ đề xuyên suốt, không gắn với một học phần |
| D-002 | Hướng ứng dụng thực nghiệm khởi đầu: image classification | **Accepted** | Giới hạn bài toán để có pipeline kiểm chứng được |
| D-003 | Cấu trúc báo cáo nghiên cứu năm chương v2.0 | **Accepted** | Tách nền tảng, phương pháp, kết quả và kết luận |
| D-004 | Ba câu hỏi RQ1–RQ3 và các thí nghiệm E0–E3 | **Accepted** | Mỗi RQ có phép đo và bằng chứng tương ứng |
| D-005 | Chỉ số cốt lõi: Clean ACC và ASR | **Accepted** | Đánh giá đồng thời hiệu năng sạch và hiệu quả backdoor |
| D-006 | CIFAR-10 hoặc GTSRB | **Proposed** | Cần đánh giá tính phù hợp, tài nguyên và khả năng tái lập |
| D-007 | CNN nhỏ hoặc ResNet18 | **Proposed** | Chọn sau pilot run và đánh giá tài nguyên |
| D-008 | BadNets cho attack đầu tiên | **Proposed** | Dễ diễn giải cơ chế; cần đối chiếu literature/feasibility |
| D-009 | Fine-Tuning hoặc Fine-Pruning cho defense | **Proposed** | Cần làm rõ giả định defender và dữ liệu sạch khả dụng |
| D-010 | Nhiều seed và các mức poisoning ratio cụ thể | **Deferred** | Chốt sau pilot run, không dùng kết quả thử để cherry-pick |

