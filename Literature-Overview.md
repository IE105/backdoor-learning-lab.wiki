
## 1. Mục tiêu tổng quan tài liệu

- Thống nhất khái niệm: backdoor, trigger, poisoning, targeted attack, attacker/defender capability.
- Phân biệt backdoor với poisoning nói chung và evasion attack.
- Hiểu các họ attack/defense và điều kiện áp dụng.
- Xác định metric, threat model và những yếu tố làm kết quả khó so sánh.
- Giải thích lựa chọn dataset, model, attack, defense cho E0–E3.

**Không nên:** Chỉ liệt kê paper theo năm hoặc sao chép abstract mà thiếu phân tích, không có liên hệ với Research Questions.

## 2. Nguyên tắc tìm và chọn nguồn

### Nguồn ưu tiên

1. Bài báo từ hội nghị và tạp chí học thuật có uy tín, cùng phiên bản xuất bản chính thức khi có.
2. Tài liệu tiêu chuẩn/thuật ngữ từ cơ quan chuyên môn.
3. arXiv preprint khi hữu ích, nhưng phải ghi rõ tình trạng xuất bản.
4. GitHub implementation/benchmark phục vụ tái hiện, **không thay thế bài báo gốc** khi trình bày đóng góp học thuật.

### Tiêu chí chọn paper

- Phù hợp trực tiếp RQ1–RQ3 hoặc phương pháp được cân nhắc.
- Trình bày đủ threat model, cơ chế, data/model, metrics và điều kiện đánh giá.
- Có thể truy nguyên bản gốc và thông tin trích dẫn.
- Với paper thực nghiệm: xem xét có code hoặc thông số đủ để tái hiện hay không.

Ghi rõ thời điểm tìm kiếm, từ khóa, tiêu chí loại và số lượng bài được xem xét khi tổng hợp chính thức. Không tuyên bố đây là *systematic literature review* nếu chưa có quy trình chọn lọc hệ thống phù hợp.

## 3. Công trình nền tảng nên đọc

### [P01] BadNets

**Gu et al.** *BadNets: Identifying Vulnerabilities in the Machine Learning Model Supply Chain* (preprint, 2017).  
Link: https://arxiv.org/abs/1708.06733

**Vai trò:** Giới thiệu kịch bản backdoor trong chuỗi cung ứng ML, là nền tảng để hiểu cơ chế trigger và hành vi dự đoán có điều kiện.

**Cần đọc:** quyền kiểm soát của attacker; cách thay đổi dữ liệu/nhãn; clean performance và attack behavior; những giả định khiến phương pháp hoạt động.

**Liên hệ:** RQ1, RQ2; ứng viên attack cho E1/E2.

### [P02] Fine-Pruning

**Liu et al.** *Fine-Pruning: Defending Against Backdooring Attacks on Deep Neural Networks* (2018).  
Link: https://arxiv.org/abs/1805.12185

**Vai trò:** Nghiên cứu phòng thủ kết hợp pruning và fine-tuning, hữu ích khi phân tích cơ chế removal/mitigation và sự đánh đổi về hiệu năng.

**Cần đọc:** defender assumptions, dữ liệu sạch cần thiết, điều kiện áp dụng và đánh giá sau phòng thủ.

**Liên hệ:** RQ3; ứng viên tham khảo hoặc mở rộng defense.

### [P03] Neural Cleanse

**Wang et al.** *Neural Cleanse: Identifying and Mitigating Backdoor Attacks in Neural Networks* (IEEE Symposium on Security and Privacy, 2019).  
Link: https://people.cs.uchicago.edu/~ravenben/publications/abstracts/backdoor-sp19.html

**Vai trò:** Một hướng phát hiện và giảm thiểu backdoor; giúp phân biệt nhiệm vụ *detection* với *mitigation/removal*.

**Cần đọc:** giả định về trigger, cách phát hiện bất thường, giới hạn với các loại attack khác nhau.

**Liên hệ:** Cơ sở lý thuyết Chương 2, không bắt buộc triển khai.

### [P04] BackdoorBench

**Wu et al.** *BackdoorBench: A Comprehensive Benchmark of Backdoor Learning* (NeurIPS, 2022).  
Link: https://proceedings.neurips.cc/paper_files/paper/2022/hash/4491ea1c91aa2b22c373e5f1dfce234f-Abstract.html

**Vai trò:** Tham khảo giao thức thực nghiệm, cách lựa chọn attack/defense và tính công bằng khi so sánh.

**Cần đọc:** các biến ảnh hưởng đến kết quả, cách báo cáo metric, điều kiện tài nguyên và giới hạn benchmark.

**Liên hệ:** Experimental Design, evaluation và validity.

### [P05] NIST Adversarial Machine Learning

**NIST.** *Adversarial Machine Learning: A Taxonomy and Terminology of Attacks and Mitigations* (NIST AI 100-2e2025, 2025).  
Link: https://doi.org/10.6028/NIST.AI.100-2e2025

**Vai trò:** Thống nhất thuật ngữ, khả năng attacker, mục tiêu tấn công và cách phân loại mối đe dọa.

**Liên hệ:** Chương 1, 2 và Threat Model ở Chương 3.

> Đây là **reading starter set**, chưa được coi là đủ nguồn cho toàn bộ Chương 2. Cần mở rộng theo các nhánh attack/defense thực sự được chọn.

## 4. Literature Review Matrix — mẫu điền

| ID | Paper | Năm | Threat model / quyền attacker | Attack/Defense | Dataset/Model | Metrics | Điểm mạnh | Giới hạn | Liên quan RQ |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| P01 | BadNets | 2017 | *Đọc & điền* | Backdoor attack | *Đọc & điền* | *Đọc & điền* | *Đọc & điền* | *Đọc & điền* | RQ1, RQ2 |
| P02 | Fine-Pruning | 2018 | *Đọc & điền* | Defense | *Đọc & điền* | *Đọc & điền* | *Đọc & điền* | *Đọc & điền* | RQ3 |
| P03 | Neural Cleanse | 2019 | *Đọc & điền* | Detection/Mitigation | *Đọc & điền* | *Đọc & điền* | *Đọc & điền* | *Đọc & điền* | RQ3 |
| P04 | BackdoorBench | 2022 | *Đọc & điền* | Benchmark | *Đọc & điền* | *Đọc & điền* | *Đọc & điền* | *Đọc & điền* | RQ1–RQ3 |
| P05 | NIST taxonomy | 2025 | Taxonomy | Tổng quan | Không áp dụng | Không áp dụng | *Đọc & điền* | *Đọc & điền* | Threat Model |

**Không tự điền kết quả định lượng theo trí nhớ.** Phải kiểm tra trực tiếp paper, dataset và giao thức đánh giá trước khi trích dẫn số liệu.

## 5. Mẫu ghi chú một paper

```markdown
# [Pxx] Paper Title

- Authors / Year / Venue / DOI or URL:
- Research problem:
- Claimed contribution:
- Threat model (goal, knowledge, capability):
- Attack or defense mechanism:
- Dataset / Model / Data split:
- Metrics / Evaluation protocol:
- Main findings (kèm trang/bảng của paper):
- Limitations acknowledged by authors:
- Limitations observed by our team (ghi rõ là nhận xét):
- Reproducibility: code, config, dependencies:
- Relevance to RQ1/RQ2/RQ3:
- Candidate experimental implications:
- Verification status:
```

**Quy tắc ghi chép:** Phân tách *(a) tác giả khẳng định*, *(b) kết quả thực nghiệm của paper*, *(c) suy luận hoặc nhận xét của nhóm*. Không biến giả thuyết của nhóm thành phát biểu của nguồn.

## 6. Hướng tổng hợp thành Chương 2

1. Khái quát ML/DL và CNN vừa đủ để hiểu bài toán.
2. Vị trí của backdoor trong Adversarial ML và ML supply chain.
3. Phân loại các cơ chế backdoor theo **threat model**, không chỉ tên thuật toán.
4. Phân biệt Detection, Mitigation và Removal.
5. So sánh công trình bằng một ma trận tiêu chí thống nhất.
6. Tổng hợp giới hạn và giải thích lựa chọn thử nghiệm.

### Câu hỏi kiểm tra chất lượng Literature Review

- Những phương pháp được so sánh có cùng quyền attacker/defender không?
- Kết quả ACC/ASR có dùng cùng dataset, trigger, attack ratio và evaluation protocol không?
- Có ghi rõ điều kiện nào làm phép so sánh không trực tiếp tương đương không?
- Có lý do khoa học cho phương pháp nhóm sẽ triển khai không?
- Có dẫn nguồn cho mọi khái niệm và khẳng định quan trọng không?

## 7. Quyết định chưa chốt

Việc có paper hoặc GitHub implementation không đồng nghĩa phương pháp đã được chọn. Chỉ khóa attack/defense/dataset sau khi đánh giá **mức phù hợp RQ, khả năng triển khai, tài nguyên và kiểm chứng**; cập nhật [[Decision Log