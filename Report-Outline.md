
**Tên đề tài:** Nghiên cứu và đánh giá thực nghiệm tấn công cửa hậu (Backdoor Attack) và phương pháp phòng thủ trên mô hình học sâu phân loại ảnh.

**English title:** *An Experimental Study of Backdoor Attacks and Defenses in Deep Learning-Based Image Classification.*

**Research type:** Literature Review + Experimental Reproduction and Evaluation  
**Status:** **Cấu trúc đã chốt**; dữ liệu kết quả và lựa chọn kỹ thuật sẽ được bổ sung sau.  
**Độ dài mục tiêu:** Khoảng 30–38 trang nội dung chính; điều chỉnh theo mẫu và yêu cầu thực tế của giảng viên.

> **Nguyên tắc chính:** Vấn đề bảo mật → Câu hỏi nghiên cứu → Giả thuyết → Phương pháp → Thí nghiệm → Bằng chứng → Kết luận. Không viết kết quả hoặc kết luận như thể đã hoàn thành trước khi chạy thực nghiệm.

## Phần đầu — Hình thức học thuật

1. Trang bìa theo mẫu trường/khoa.
2. Lời cảm ơn (nếu cần).
3. Tóm tắt tiếng Việt (khoảng 150–250 từ theo hướng dẫn cụ thể).
4. Abstract tiếng Anh (nếu yêu cầu).
5. Mục lục.
6. Danh mục hình.
7. Danh mục bảng.
8. Danh mục từ viết tắt và ký hiệu.

**Abstract cần có:** Bối cảnh → mục tiêu → phương pháp → phạm vi → kết quả chính → kết luận. **Viết sau khi có kết quả**, không đưa số liệu giả định.

---

## Chương 1. Tổng quan đề tài

**Dự kiến: 4–5 trang.** Mục tiêu là trả lời *vì sao vấn đề quan trọng, nhóm nghiên cứu điều gì và chứng minh bằng cách nào?*

### 1.1. Bối cảnh nghiên cứu và lý do chọn đề tài
- Vai trò của ML/DL trong phân loại và nhận dạng.
- Việc sử dụng dữ liệu, mô hình hoặc tài nguyên từ bên thứ ba.
- Các rủi ro đối với tính toàn vẹn mô hình.
- Tính chất hành vi ẩn có điều kiện của Backdoor Attack.

### 1.2. Phát biểu vấn đề nghiên cứu
- Khác biệt giữa độ chính xác dự đoán và tính an toàn.
- Giới hạn của đánh giá chỉ sử dụng dữ liệu sạch.
- Nhu cầu đánh giá backdoor trên dữ liệu chứa trigger.

### 1.3. Mục tiêu nghiên cứu
- Một mục tiêu tổng quát.
- Mục tiêu cụ thể SO1–SO6, liên kết với đầu ra thực tế.

### 1.4. Câu hỏi nghiên cứu
- RQ1: Ảnh hưởng của attack đến dự đoán sạch và có trigger.
- RQ2: Ảnh hưởng của Poisoning Ratio.
- RQ3: Hiệu quả defense và đánh đổi Clean Accuracy.

### 1.5. Phạm vi và giới hạn
- Phân loại ảnh; một dataset/model chính; tối thiểu một attack và một defense.
- Không khái quát kết quả vượt các điều kiện thực nghiệm.

### 1.6. Phương pháp nghiên cứu
- Literature Review; phân tích so sánh; thực nghiệm có đối chứng; đánh giá định lượng.

### 1.7. Đóng góp dự kiến
- Pipeline tái hiện; báo cáo có bằng chứng; phân tích giới hạn.
- Không khẳng định phát minh thuật toán mới.

### 1.8. Cấu trúc báo cáo
- Giới thiệu logic của năm chương.

**Đầu ra Chương 1:** Problem Statement, Objectives, RQ và Scope nhất quán.

---

## Chương 2. Cơ sở lý thuyết và nghiên cứu liên quan

**Dự kiến: 9–11 trang.** Trả lời *backdoor hoạt động thế nào, tài liệu trước đã làm gì và nhóm lựa chọn hướng thử nghiệm dựa trên cơ sở nào?*

### 2.1. Kiến thức nền về ML và DL
- ML/DL, supervised learning và classification.
- Training/inference; train, validation, test.
- Generalization và overfitting ở mức cần thiết.

### 2.2. Mô hình phân loại ảnh
- CNN: tích chập, feature extraction, classifier.
- Kiến trúc liên quan trực tiếp đến thực nghiệm.
- Thước đo độ chính xác phân loại.

### 2.3. An toàn và bảo mật trong ML
- Adversarial ML và các bề mặt tấn công.
- Phân biệt evasion, data poisoning và backdoor.
- Rủi ro trong ML supply chain.

### 2.4. Cơ sở lý thuyết về Backdoor Attack
- **2.4.1** Khái niệm và đặc trưng.
- **2.4.2** Cơ chế hình thành/kích hoạt hành vi backdoor.
- **2.4.3** Trigger, poisoned sample, target label, poisoning ratio.
- **2.4.4** Threat model tổng quát: mục tiêu, tri thức, quyền kiểm soát.
- **2.4.5** Các hướng phân loại: training-time, data/model poisoning, clean-label/dirty-label, targeted/untargeted (trình bày chính xác theo tiêu chí phân loại).
- **2.4.6** Các phương pháp tiêu biểu, nhấn mạnh ứng viên được lựa chọn.

### 2.5. Phương pháp phòng thủ
- **2.5.1** Mục tiêu và thách thức của defense.
- **2.5.2** Detection.
- **2.5.3** Mitigation / Removal.
- **2.5.4** Phân biệt phát hiện với loại bỏ hành vi backdoor.
- **2.5.5** Điều kiện, giả định và giới hạn của defense dự kiến.

### 2.6. Các công trình nghiên cứu liên quan
- Tiêu chí chọn paper; nguồn, từ khóa và phạm vi tìm kiếm.
- Phân tích các nghiên cứu attack, defense và benchmark.
- Bảng so sánh tác giả/năm, threat model, phương pháp, dataset/model, metric, kết quả và hạn chế.

### 2.7. Tổng hợp và nhận xét
- Những kết quả đã được công bố và các điểm khác biệt về giả định.
- Hạn chế so sánh khi điều kiện thực nghiệm khác nhau.
- Các khía cạnh nhóm sẽ tái hiện hoặc kiểm chứng, tránh tuyên bố khoảng trống nghiên cứu giả tạo.

### 2.8. Cơ sở lựa chọn thực nghiệm
- Lý do chọn dataset, model, attack và defense.
- Khả năng thực hiện, độ tương thích với RQ và tài nguyên.

**Đầu ra Chương 2:** Cơ sở học thuật, Literature Matrix và rationale lựa chọn phương pháp.

---

## Chương 3. Phương pháp và thiết kế thực nghiệm

**Dự kiến: 8–10 trang.** Trả lời *cụ thể nhóm sẽ kiểm chứng gì, giữ cố định biến nào, thay đổi gì, đo ra sao?*

### 3.1. Phát biểu bài toán và giả thuyết
- Bài toán phân loại ảnh và mục tiêu của từng mô hình.
- H1–H3 gắn với RQ1–RQ3.
- Quan sát nào ủng hộ hoặc bác bỏ giả thuyết.

### 3.2. Threat Model cụ thể
- Mục tiêu attacker; điểm can thiệp; mức quyền kiểm soát dữ liệu/nhãn.
- Kiến thức attacker về dữ liệu, model, training process.
- Giả định và giới hạn của defender.

### 3.3. Dataset và xử lý dữ liệu
- Nguồn gốc, license/điều kiện sử dụng, số lớp và phân bố.
- Train/validation/test split, tiền xử lý, transformations.
- Biện pháp tránh data leakage và contamination không chủ đích.

### 3.4. Kiến trúc và huấn luyện Clean Model
- Model architecture, loss, optimizer, hyperparameters.
- Quy tắc chọn checkpoint, kiểm tra baseline.
- Logs, seed và điều kiện tính toán.

### 3.5. Phương pháp Backdoor Attack
- Lý do chọn phương pháp.
- Trigger specification, poisoned data selection, label handling.
- Training protocol và thiết lập triggered test set.

### 3.6. Phương pháp Defense
- Cơ chế, giả định, dữ liệu sạch và mức truy cập cần thiết.
- Quy trình defense, hyperparameters, checkpoint.
- Đảm bảo điều kiện so sánh hợp lệ trước/sau phòng thủ.

### 3.7. Kịch bản thí nghiệm
- **E0 — Clean Baseline:** Train/evaluate mô hình sạch.
- **E1 — Backdoor Attack:** Attack theo một threat model, đánh giá ACC/ASR.
- **E2 — Poisoning Ratio Analysis:** Thay một biến ratio theo các mức chốt trước, giữ các điều kiện phù hợp cố định.
- **E3 — Defense Evaluation:** Đánh giá trước/sau defense trên tập đo tương ứng.
- **E4 — Optional Extension:** Mở rộng attack/defense/dataset chỉ sau khi các kịch bản cốt lõi hoàn thành.

### 3.8. Chỉ số và giao thức đánh giá
- Clean Accuracy, Attack Success Rate, ΔACC, ΔASR.
- Định nghĩa ASR ứng với kiểu attack cụ thể, quy tắc loại mẫu thuộc target class nếu phù hợp.
- Số lần chạy, cách tổng hợp kết quả và đơn vị đo.

### 3.9. Biến kiểm soát và khả năng tái lập
- Independent/dependent/controlled variables.
- Seeds, data split, model initialization, version, training budget.
- Quy tắc chọn checkpoint và cấm dùng test set để chọn hyperparameters.
- Quy trình ghi logs, configs, artifacts và bảo toàn bằng chứng.

### 3.10. Môi trường thực nghiệm
- Phiên bản Python/framework/library.
- CPU/GPU, RAM, OS, thời gian huấn luyện.
- Repo commit, commands và hướng dẫn chạy lại.

**Đầu ra Chương 3:** Experimental Protocol được chốt trước khi chạy chính thức và có thể được thành viên khác kiểm tra.

---

## Chương 4. Kết quả và thảo luận

**Dự kiến: 8–10 trang.** Chỉ điền số liệu sau khi thực nghiệm; phân biệt quan sát và diễn giải.

### 4.1. Tổng quan tiến trình thực nghiệm
- Các kịch bản thực tế đã chạy và khác biệt so với kế hoạch.
- Bảng tổng hợp cấu hình, lần chạy và tài nguyên.

### 4.2. Kết quả Clean Baseline (E0)
- Clean Accuracy, training/validation curves, tính phù hợp baseline.

### 4.3. Kết quả Backdoor Attack (E1)
- ACC và ASR, bảng đối chiếu clean/backdoored.
- Ví dụ dự đoán; trả lời RQ1 dựa trên bằng chứng.

### 4.4. Ảnh hưởng của Poisoning Ratio (E2)
- Bảng/đồ thị ACC, ASR theo mức poisoning.
- Xu hướng, sai khác giữa lần chạy, ngoại lệ; trả lời RQ2.

### 4.5. Kết quả Defense (E3)
- ACC/ASR trước–sau defense, ΔACC/ΔASR.
- Lưu ý về dữ liệu defender được sử dụng; trả lời RQ3.

### 4.6. Đối chiếu công trình liên quan
- So sánh xu hướng với literature trong khả năng điều kiện tương đương.
- Ghi rõ khi không thể so trực tiếp số liệu.

### 4.7. Khả năng khái quát
- Giới hạn theo dataset, model, trigger, defense, số lần chạy và tài nguyên.

### 4.8. Threats to Validity
- **Internal:** yếu tố gây nhiễu hoặc lỗi triển khai.
- **External:** giới hạn khái quát.
- **Construct:** thước đo có phản ánh mục tiêu không.
- **Reproducibility:** phiên bản, hạt giống ngẫu nhiên, điều kiện tính toán.

**Đầu ra Chương 4:** Bảng số liệu, đồ thị, phân tích và câu trả lời định lượng đối với RQ1–RQ3.

---

## Chương 5. Kết luận và hướng nghiên cứu tiếp theo

**Dự kiến: 2–3 trang.** Chỉ kết luận những gì được dữ liệu hỗ trợ.

### 5.1. Tổng kết nghiên cứu
- Công việc, phương pháp và các thí nghiệm đã thực hiện.

### 5.2. Trả lời câu hỏi nghiên cứu
- RQ1, RQ2, RQ3: kết luận có dẫn chiếu bảng/hình và điều kiện.
- Phân biệt câu hỏi đã trả lời và còn thiếu bằng chứng.

### 5.3. Đóng góp và ý nghĩa
- Kiến thức, pipeline, kết quả thực nghiệm và những quan sát có giá trị.

### 5.4. Hạn chế
- Phạm vi dữ liệu, mô hình, trigger, defense, tài nguyên, số lần chạy.

### 5.5. Hướng nghiên cứu tiếp theo
- Mở rộng model/dataset/attack/defense, threat model và thử nghiệm độ bền vững.

---

## Phần cuối

### Tài liệu tham khảo
- Theo chuẩn giảng viên quy định; có thể dùng IEEE khi chưa có yêu cầu cụ thể.
- Trích dẫn trực tiếp nguồn gốc cho khái niệm, phương pháp, bảng và số liệu kế thừa.
- Thông tin bibliographic phải được kiểm tra trước khi nộp.

### Phụ lục
- **A.** Cấu hình và siêu tham số.
- **B.** Kết quả chi tiết cho từng lần chạy.
- **C.** Hình, logs và bảng bổ sung.
- **D.** Reproduction Guide: commands, môi trường, dataset, seeds.
- **E.** Repository link, commit/release và vị trí artifacts.
