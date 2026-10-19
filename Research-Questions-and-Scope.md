**Status:** RQ1–RQ3 đã chốt; các lựa chọn triển khai vẫn *provisional*.

## 1. Câu hỏi nghiên cứu

### RQ1 — Backdoor Behavior

**Backdoor Attack ảnh hưởng như thế nào đến hành vi dự đoán của mô hình phân loại ảnh trên dữ liệu sạch và dữ liệu chứa trigger?**

- **Mục tiêu:** Phân biệt hiệu năng dự đoán thông thường với hành vi khi trigger xuất hiện.
- **Thí nghiệm:** E0 (Clean Baseline), E1 (Backdoor Attack).
- **Bằng chứng:** ACC sạch trước/sau tấn công, ASR trên tập thử gắn trigger và ví dụ dự đoán minh họa.

### RQ2 — Poisoning Ratio

**Poisoning Ratio ảnh hưởng như thế nào đến hiệu quả Backdoor Attack trong điều kiện thực nghiệm đã chọn?**

- **Mục tiêu:** Quan sát tác động của tỷ lệ mẫu huấn luyện bị đầu độc.
- **Thí nghiệm:** E2 (Poisoning Ratio Analysis).
- **Bằng chứng:** Bảng/đồ thị ASR và ACC theo từng mức poisoning; sai khác giữa các lần chạy khi có thể.
- **Lưu ý:** Không giả định trước quan hệ tuyến tính hoặc đơn điệu.

### RQ3 — Defense Effectiveness

**Phương pháp phòng thủ được lựa chọn có thể giảm hiệu quả Backdoor Attack đến mức nào, và ảnh hưởng ra sao đến Clean Accuracy?**

- **Mục tiêu:** Đánh giá giảm ASR đồng thời đo sự thay đổi hiệu năng trên ảnh sạch.
- **Thí nghiệm:** E3 (Defense Evaluation).
- **Bằng chứng:** ASR/ACC trước–sau phòng thủ, cùng tập kiểm thử và giao thức so sánh hợp lệ.

## 2. Giả thuyết nghiên cứu

- **H1:** Một kịch bản backdoor có thể tạo ASR đáng kể trong khi mô hình vẫn giữ ACC tương đối tốt trên dữ liệu sạch.
- **H2:** Thay đổi Poisoning Ratio có thể làm thay đổi ASR và/hoặc Clean Accuracy.
- **H3:** Phòng thủ có thể giảm ASR nhưng có thể gây giảm Clean Accuracy.

**Chú ý:** Giả thuyết không phải kết luận. Kết quả trái kỳ vọng vẫn phải báo cáo.

## 3. Ma trận câu hỏi – thực nghiệm – bằng chứng

| RQ | Experiment | Điều thay đổi | Chỉ số | Đầu ra |
| --- | --- | --- | --- | --- |
| RQ1 | E0 + E1 | Clean so với backdoored model | ACC, ASR | Bảng, ví dụ dự đoán |
| RQ2 | E2 | Poisoning Ratio | ACC, ASR | Đồ thị xu hướng |
| RQ3 | E3 | Trước và sau defense | ΔACC, ΔASR | Bảng so sánh, thảo luận |

Nếu không triển khai được E2 thì **RQ2 chưa được trả lời**. Khi cắt giảm phạm vi, cần cập nhật RQ và ghi nhận lý do, không được tuyên bố đã hoàn thành cả ba câu hỏi.

## 4. Phạm vi

### In scope

- Phân loại ảnh bằng mô hình học sâu.
- Kịch bản backdoor phù hợp với một threat model cụ thể.
- Clean Baseline, ít nhất một attack, một defense.
- Khảo sát một biến attack chính: Poisoning Ratio.
- Đánh giá dựa trên ACC, ASR, thay đổi ACC/ASR và điều kiện thí nghiệm.
- Ghi cấu hình và bằng chứng để tái lập.

### Out of scope giai đoạn đầu

- Backdoor trong NLP, LLM, âm thanh hoặc đa phương thức.
- Nhiều dataset/kiến trúc/attack/defense đồng thời nếu vượt tài nguyên.
- Phát minh thuật toán mới hoặc benchmark quy mô lớn.
- Xâm nhập hệ thống ML ngoài phạm vi môi trường thử nghiệm được phép.
- Phát triển ứng dụng web hoặc giao diện trình diễn phức tạp.

## 5. Threat model sơ bộ — chưa chốt triển khai

| Thành phần | Mô tả dự kiến |
| --- | --- |
| Attacker objective | Ép mô hình dự đoán một target class khi trigger hiện diện |
| Attacker capability | Chỉnh sửa một phần dữ liệu huấn luyện, mức độ chính xác cần chốt |
| Attack stage | Training time |
| Attacker knowledge | Chưa chốt (white-box / partial / black-box assumptions) |
| Trigger / target class | Chưa chốt |
| Defender resources | Quyền truy cập mô hình và lượng dữ liệu sạch cần chốt |
| Test setting | Clean test set + triggered test set tách biệt dữ liệu train |

Cần xác định rõ khả năng sửa nhãn (clean-label/dirty-label), tỷ lệ đầu độc, phép biến đổi ảnh và cơ chế trigger **trước khi triển khai**.

## 6. Chỉ số và nguyên tắc đo

**Clean Accuracy (ACC)** = số ảnh sạch dự đoán đúng / tổng số ảnh sạch dùng đánh giá.

Với **targeted all-to-one attack** và lớp mục tiêu `t`, một định nghĩa ASR phù hợp là:

```text
ASR = số ảnh có nhãn gốc khác t, sau khi gắn trigger được dự đoán là t
      ----------------------------------------------------------------
                tổng số ảnh kiểm thử có nhãn gốc khác t
```

Điều này tránh tính những ảnh vốn thuộc lớp mục tiêu như thành công của tấn công. Nếu dùng một kiểu attack khác, phải công bố lại định nghĩa ASR tương ứng.

Đánh giá phải kiểm soát việc dùng test set, quy tắc chọn checkpoint, seed, training budget, data split và dữ liệu mà defense được phép dùng. Nên chạy nhiều seed nếu đủ nguồn lực; nếu không, báo cáo rõ giới hạn độ tin cậy.

## 7. Trạng thái lựa chọn

| Hạng mục | Trạng thái |
| --- | --- |
| Phân loại ảnh, RQ1–RQ3, E0–E3, ACC/ASR | **Đã chốt** |
| Dataset: CIFAR-10 hay GTSRB | **Ứng viên** |
| Model: CNN nhỏ / ResNet18 | **Ứng viên** |
| Attack: BadNets | **Ứng viên** |
| Defense: Fine-Tuning / Fine-Pruning | **Ứng viên** |
| Trigger, ratio levels, seeds, GPU | **Chưa chốt** |

