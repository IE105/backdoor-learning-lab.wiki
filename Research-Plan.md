**Project:** Backdoor Learning Lab  
**Research approach:** Literature Review + Controlled Experimental Evaluation  
**Milestone dự kiến:** 15/11/2026  
**Status:** Kế hoạch cơ sở, có thể điều chỉnh theo kết quả nghiên cứu và yêu cầu giảng viên

## 1. Chiến lược

Nhóm ưu tiên **một pipeline thực nghiệm hoàn chỉnh và có khả năng tái lập** thay vì triển khai nhiều thuật toán rời rạc. Mọi lựa chọn kỹ thuật cần phục vụ ít nhất một câu hỏi nghiên cứu đã chốt.

Quy trình làm việc: **Problem Definition → Literature Review → Experimental Design → Clean Baseline → Attack → Defense → Results & Analysis → Report**.

Chỉ bắt đầu huấn luyện ở quy mô đáng kể sau khi đã xác định rõ threat model, dataset split, metric, đối chứng và cách lưu cấu hình.

## 2. Các giai đoạn và đầu ra

| Giai đoạn | Công việc trọng tâm | Deliverable | Tiêu chí hoàn thành |
| --- | --- | --- | --- |
| 01 — Problem Definition | Phát biểu vấn đề; RQ1–RQ3; phạm vi | Problem Definition, Scope | RQ liên kết với phép đo/thí nghiệm |
| 02 — Literature Review | Đọc, đánh giá và tổng hợp paper | Paper Notes, Literature Matrix, Synthesis | Giải thích được lý do chọn phương pháp |
| 03 — Experimental Design | Threat model, biến, metric, quy trình | Experimental Protocol (bản chốt) | Người khác hiểu được cách chạy và đánh giá |
| 04 — Clean Baseline | Data loader, huấn luyện sạch, kiểm tra | E0 logs, configs, checkpoint, ACC | Baseline có thể chạy lại |
| 05 — Backdoor Attack | Triển khai attack và khảo sát ratio | E1/E2 results, ASR, ACC | Trả lời RQ1 và RQ2 bằng dữ liệu |
| 06 — Defense | Áp dụng defense theo giả định xác định | E3 results | Đánh giá ΔASR và ΔACC |
| 07 — Analysis | Tổng hợp, trực quan và đối chiếu | Bảng, đồ thị, thảo luận validity | Không kết luận vượt bằng chứng |
| 08 — Research Report | Viết, kiểm tra trích dẫn, rà soát | Báo cáo, phụ lục, reproduction guide | Số liệu truy vết được |

## 3. Milestones dự kiến

| Hạn dự kiến | Milestone | Điều kiện kiểm tra |
| --- | --- | --- |
| **22/10/2026** | Research Foundation | Scope, RQ và bộ paper nền tảng; repo/wiki/project có cấu trúc |
| **27/10/2026** | Design & Baseline | Threat model và phương pháp đã xác định; E0 chạy được |
| **03/11/2026** | Backdoor Evaluation | E1 hoàn thành; E2 có các mức ratio theo kế hoạch |
| **09/11/2026** | Defense & Results | E3 và bảng kết quả trước/sau defense |
| **15/11/2026** | Research Report | Báo cáo và bằng chứng thí nghiệm tương ứng |

Các ngày là **kế hoạch nhóm**, không phải hạn chính thức đã xác minh từ giảng viên.

## 4. Mức độ ưu tiên

### Must — không nên cắt

- Threat model rõ ràng, được ghi nhận trước thí nghiệm.
- Literature Review có phân tích và nguồn trích dẫn.
- E0 Clean Baseline + E1 Attack.
- E2 để trả lời RQ2 (nếu giữ nguyên RQ2).
- E3 Defense với đo ACC/ASR trước và sau.
- Ghi cấu hình, seed, log và giới hạn; viết báo cáo trung thực.

### Should — tăng độ tin cậy

- Nhiều seed cho các cấu hình trọng yếu.
- Đối chứng hợp lý cho tài nguyên/dữ liệu defense.
- Kiểm tra tính hợp lệ của các phép đo và biến gây nhiễu.

### Could — chỉ làm sau khi core hoàn thành

- Dataset thứ hai, attack/defense thứ hai, kiến trúc khác, khảo sát kích thước/vị trí trigger.

### Won't — trong giai đoạn đầu

- Nền tảng web, dashboard phức tạp hoặc benchmark lớn vượt nguồn lực.

## 5. Nguyên tắc quản trị nghiên cứu

- Một issue gắn với một đầu ra có thể review.
- Không chốt dataset/attack/defense chỉ vì dễ cài; cần tiêu chí khoa học và feasibility test.
- **Wiki:** lưu cơ sở lý luận, quyết định và tổng hợp paper.
- **Main repository:** lưu `configs/`, `src/`, scripts, `requirements` hoặc lockfile, protocol snapshot, kết quả có thể truy vết.
- **GitHub Project:** quản lý owner, priority, status, due date và liên kết issue/PR.
- Quyết định thay đổi phạm vi hoặc giao thức phải ghi ở [[Decision Log]].

## 6. Rủi ro và cách giảm thiểu

| Rủi ro | Tác động | Ứng phó |
| --- | --- | --- |
| GPU hoặc runtime không đủ | Chậm hoặc không hoàn thành E0–E3 | Dùng model/dataset nhỏ; pilot run; Colab/cloud nếu phù hợp |
| Phương pháp khó tái hiện | Kết quả thiếu tin cậy | Tham khảo implementation/paper, kiểm tra quy trình tối thiểu |
| Kết quả giữa các lần chạy biến động | Kết luận yếu | Ghi seed, nhiều lần chạy nếu khả thi, không chọn cherry-pick |
| Data leakage hoặc metric sai | Kết luận không hợp lệ | Split rõ ràng; kiểm thử metric; tránh dùng test set để tune |
| Viết báo cáo quá muộn | Thiếu kiểm chứng | Viết phương pháp và bảng nguồn song song với thí nghiệm |
| Scope creep | Trễ milestone | Một attack + một defense + RQ hiện tại trước khi mở rộng |

## 7. Definition of Done

Một kết quả thực nghiệm chỉ được coi là hoàn thành khi có:

1. Mục tiêu thí nghiệm và cấu hình được định nghĩa.
2. Đường dẫn đến code/commit và hướng dẫn thực thi.
3. Seed, data split, phiên bản thư viện, mô hình và điều kiện tính toán.
4. Logs, metrics, checkpoint (hoặc chỉ dẫn vị trí lưu) và bảng kết quả.
5. Phân tích lỗi/bất thường và liên hệ với câu hỏi nghiên cứu.
6. Review của ít nhất một thành viên khác nếu nhóm đủ người.