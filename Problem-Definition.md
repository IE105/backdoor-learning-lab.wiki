**Research area:** Adversarial Machine Learning  
**Research focus:** Backdoor Attacks and Defenses  

## 1. Bối cảnh

Machine Learning (ML) và Deep Learning (DL) được ứng dụng trong nhận dạng, phân loại và hỗ trợ ra quyết định. Trong nhiều bài toán, mô hình được đánh giá chủ yếu dựa trên chất lượng dự đoán với dữ liệu kiểm thử sạch.

Tuy nhiên, hiệu năng dự đoán và tính an toàn bảo mật là những thuộc tính khác nhau. Mô hình có thể chịu ảnh hưởng từ dữ liệu huấn luyện bị chỉnh sửa, quy trình huấn luyện không đáng tin cậy hoặc mô hình được cung cấp bởi bên thứ ba.

**Backdoor Attack** là nhóm tấn công tìm cách tạo ra hành vi sai lệch có điều kiện: mô hình thường vẫn hoạt động gần như bình thường trên dữ liệu sạch nhưng đổi dự đoán khi gặp một *trigger* được thiết kế trước. Đây là một nguy cơ đối với tính toàn vẹn của mô hình và quy trình phát triển hệ thống ML.

## 2. Phát biểu vấn đề

Một quy trình chỉ đo Clean Accuracy có thể không phát hiện được hành vi backdoor. Cần có thiết kế thí nghiệm đánh giá cả dữ liệu sạch lẫn dữ liệu được gắn trigger, trong một **mô hình đe dọa (threat model)** có giả định rõ ràng.

**Vấn đề nghiên cứu trọng tâm:**

> Làm thế nào để kiểm chứng tác động của Backdoor Attack đối với mô hình học sâu phân loại ảnh, khảo sát ảnh hưởng của tỷ lệ đầu độc dữ liệu và đánh giá khả năng giảm thiểu hành vi backdoor của một phương pháp phòng thủ?

## 3. Giả thuyết ban đầu

### 3.1. Hiệu năng không đồng nghĩa an toàn

Clean Accuracy cao không chứng minh mô hình an toàn trước một trigger cụ thể. Kiểm tra dữ liệu sạch và có trigger là hai phép đánh giá phục vụ hai mục đích khác nhau.

### 3.2. Rủi ro trong chuỗi cung ứng ML

Dữ liệu hoặc mô hình từ các nguồn bên ngoài có thể mang theo hành vi không mong muốn. Nghiên cứu backdoor giúp hiểu vì sao nguồn gốc và tính toàn vẹn của dữ liệu/mô hình cần được xem xét.

### 3.3. Phòng thủ có thể tạo ra đánh đổi

Làm giảm ASR chưa đủ để khẳng định phòng thủ hiệu quả. Phương pháp phòng thủ còn phải được đánh giá về Clean Accuracy, điều kiện áp dụng và tài nguyên dữ liệu sạch mà bên phòng thủ được phép sử dụng.

## 4. Định vị so với nghiên cứu trước

Những công trình như **BadNets**, **Fine-Pruning**, **Neural Cleanse** và **BackdoorBench** đã nghiên cứu cơ chế tấn công, phòng thủ và chuẩn hóa đánh giá. Vì vậy, đề tài **không khẳng định phát hiện một lỗ hổng chưa từng được nghiên cứu**.

Đóng góp dự kiến là một bản tái hiện và phân tích **có phạm vi**, có mô hình đe dọa cụ thể, đối chứng, cấu hình ghi nhận và khả năng chạy lại. Giá trị nằm ở việc thiết kế và giải thích thực nghiệm hợp lý, không nằm ở số lượng thuật toán triển khai.

Các tài liệu nền tảng: xem [[Literature Overview]].

## 5. Mục tiêu

### Mục tiêu tổng quát

Nghiên cứu cơ chế Backdoor Attack và đánh giá thực nghiệm tác động của tấn công cùng hiệu quả của một phương pháp phòng thủ trên mô hình học sâu phân loại ảnh.

### Mục tiêu cụ thể

- **SO1:** Hệ thống hóa lý thuyết và các hướng attack/defense liên quan.
- **SO2:** Thiết lập mô hình sạch làm đối chứng (E0).
- **SO3:** Tái hiện ít nhất một kịch bản backdoor và đo ACC/ASR (E1).
- **SO4:** Khảo sát Poisoning Ratio trong điều kiện kiểm soát (E2).
- **SO5:** Đánh giá một phương pháp phòng thủ và đánh đổi hiệu năng (E3).
- **SO6:** Phân tích kết quả, giới hạn và khả năng tái lập.

## 6. Phương pháp nghiên cứu

1. **Literature Review:** Tìm đọc và so sánh các công trình học thuật để xác định khái niệm, giả định, phương pháp và chỉ số.
2. **Controlled Experiment:** Thiết lập baseline, thay đổi biến có chủ đích, ghi nhận dữ liệu và đánh giá trên tập thử độc lập.
3. **Comparative Analysis:** So sánh trước/sau tấn công và phòng thủ; đối chiếu xu hướng với nghiên cứu trước khi điều kiện so sánh phù hợp.
4. **Validity Assessment:** Xem xét rủi ro gây nhiễu, khả năng khái quát, độ phù hợp của thước đo và khả năng tái lập.

## 7. Đóng góp kỳ vọng và giới hạn

**Kỳ vọng:** Quy trình thực nghiệm có thể kiểm chứng; kết quả định lượng về hành vi backdoor, tham số poisoning và phòng thủ; thảo luận có căn cứ về giới hạn.

**Giới hạn:** Một bài toán phân loại ảnh, một dataset và kiến trúc chính, tối thiểu một attack và một defense. Không suy rộng kết quả sang mọi loại mô hình, dữ liệu và threat model; không tiến hành tấn công hệ thống bên ngoài.

Đóng góp kỳ vọng chỉ trở thành **kết quả thực tế** sau khi hoàn thành thí nghiệm và có bằng chứng.đầ