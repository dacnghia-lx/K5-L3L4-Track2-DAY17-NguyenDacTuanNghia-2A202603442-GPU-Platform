# Thí nghiệm ResNet-18 trên RTX 2060
Bản tham khảo do Codex soạn. Mỗi hàng là một benchmark đầy đủ trên 10.000 ảnh train và 2.000 ảnh test. Các thay đổi tích lũy từ trên xuống. [Profile baseline](../../results/s1/profile_baseline_summary.json) · [Số liệu gốc theo tag](../../results/s1/)

| Tag | Thay đổi được thử và lý do | Train ảnh/s | Infer ảnh/s | p95 batch (ms) | Loss cuối¹ | Agreement |
|---|---|---:|---:|---:|---:|---:|
| baseline | FP32, batch 16. Chờ dữ liệu 3,51 ms, truyền + tính 13,64 ms mỗi bước train | 1001 | 2401 | 4,25 | 1,873 | 100% |
| channels_last | Thử layout phù hợp convolution. Train giảm 37% khi dùng riêng layout với FP32 | 635 | 2527 | 4,33 | 1,864 | 100% |
| amp | Dùng autocast và scale gradient để khai thác Tensor Core. Train phục hồi một phần | 911 | 2627 | 6,12 | 1,870 | 100% |
| batch_norm_input | Gom các phép chuẩn hóa từng ảnh vào một phép xử lý theo batch, giữ phép resize PIL | 1026 | 4009 | 2,72 | 1,870 | 100% |
| infer64 | Tăng batch inference 16 lên 64 để giảm số lần gọi model cho cùng 2.000 ảnh | 1027 | 6393 | 4,62 | 1,870 | 100% |
| train32 | Giảm số bước SGD mỗi epoch bằng batch train 32 | 1145 | 6478 | 4,63 | 1,782 | 99,95% |
| train64 | Kiểm tra liệu tăng tiếp batch train còn có ích | 1183 | 6390 | 4,53 | 1,643 | 100% |
| fused_sgd | Gộp phép cập nhật tham số trên CUDA để giảm chi phí optimizer | 1223 | 6000 | 4,45 | 1,680 | 100% |

¹ Trung bình loss trong 20% số bước cuối của epoch. Agreement so với model FP32 dùng cùng weights của từng lượt. Chỉ số này kiểm tra pipeline inference, còn độ chính xác phân loại ngoài thực tế cần tập đánh giá riêng.

Layout thử riêng là bước không giúp train. Profile ban đầu gợi ý tối ưu convolution nhưng không đo chi phí đổi layout sau khi sửa, nên nguyên nhân cụ thể của mức giảm vẫn cần profile đối chứng. Với infer64, p95 mỗi batch tăng dù số ảnh/giây tăng. Batch lớn hơn xử lý nhiều ảnh trong một lần gọi. Mỗi cấu hình chỉ có một lượt, nên các chênh lệch nhỏ có thể do dao động giữa lần chạy.

Chọn [fused_sgd](../../results/s1.json) để cân bằng train và inference. Train nhanh 1,22×, inference nhanh 2,50× so với baseline. Nếu chỉ ưu tiên throughput inference, train32 có kết quả cao nhất trong các lượt này. Cold start 0,1104 s của tag đã chọn gồm nạp weights, chuẩn bị model và batch đầu tiên sau khi đã có process.
