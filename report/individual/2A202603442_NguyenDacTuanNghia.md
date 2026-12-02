# Lab 17 · Hồ sơ thực nghiệm và bản tham khảo

Nguyễn Đắc Tuấn Nghĩa · MSSV 2A202603442 · K5-L3A · Track 2. Email Git của repo: 160333550+dacnghia-lx@users.noreply.github.com. Ngày học chính thức cần đối chiếu lịch LMS. [Repo cá nhân](https://github.com/dacnghia-lx/K5-L3L4-Track2-DAY17-NguyenDacTuanNghia-2A202603442-GPU-Platform)

Học viên cung cấp chín dự đoán ban đầu cho S2. Codex thiết lập môi trường, triển khai code, vận hành các phép đo trên máy học viên, soạn phân tích và đề xuất thiết kế trên nhánh tham khảo. Bản này phục vụ đối chiếu kết quả và luyện vấn đáp. Quy định lớp yêu cầu học viên tự viết phân tích, thiết kế và báo cáo nộp. [Quy định](../../RULES.md)

## S1 · GPU

RTX 2060 chạy PyTorch 2.8.0+cu126 trên Windows 11 và Python 3.12.10. CP1 hoàn tất kiểm tra GPU, spawn và máy chủ IO. CP2 có baseline và bảy lượt thay đổi riêng, chạy trên GPU local. Tag fused_sgd cho 1.223 ảnh/s train và 6.000 ảnh/s inference, với batch inference 64, p95 4,45 ms và agreement 100%. Đây là latency tính model cho mỗi batch. Độ trễ camera tới khi nhận nhãn còn bao gồm giải mã, truyền, chờ gom batch và trả kết quả.

[Môi trường GPU](../../results/env.json) · [Laptop](../../results/local.json) · [Stack](../../submission/s1/STACK.md) · [So sánh các tag](../../submission/s1/OPTIMISE.md) · [Benchmark và profile gốc](../../results/s1/) · [Tag đã export](../../results/s1.json)

## S2 · Song song và autoscaler

Dự đoán commit f9ff2e9, matrix trước sửa b4b782e, sau sửa 82f8d92. Matrix đầu tiên lỗi bốn ô vì lambda không pickle được và thiếu async runner. Matrix sau sửa chạy đủ 12 ô. Đường scaling dùng baseline một process để tính s hiệu dụng xấp xỉ 0,253. Phân vùng ổn định cho 6.000 kiện, không mất hoặc trùng. Trên cùng trace, policy queue hạ p95 chờ từ 145 s còn 1 s khi tiêu tốn thêm 127 worker-giây.

[Dự đoán của học viên](../../submission/s2/predictions.yaml) · [Phân tích](../../submission/s2/FINDINGS.md) · [Spawn](../../lab/s2/demo_spawn.py) · [Ma trận, scaling, shard và hai replay](../../results/s2/) · [S2 export](../../results/s2.json)

## S3 · 100 trạm phân loại

Thiết kế giả định đỉnh 6.000 ảnh/s và dùng năng lực theo tag đã export. Một worker phục vụ khoảng 4.200 ảnh/s khi giữ mục tiêu 70% công suất. Hai GPU đáp ứng đỉnh theo mô hình này. Nếu năng lực thực tế giảm một nửa, cần ba GPU. Các phép tính và điều kiện triển khai được trình bày trong thiết kế.

[Thiết kế tám mục](../../submission/s3/DESIGN.md) · [Đầu vào và sizing](../../submission/s3/design.yaml) · [Deployment](../../submission/s3/manifests/worker.yaml) · [Autoscaler](../../submission/s3/manifests/hpa.yaml)

## Tự kiểm và giới hạn

CP1–CP5 có bằng chứng kỹ thuật trên nhánh tham khảo. Status 14/14, checker thiết kế 19/19, self-check công khai 67/67 điểm script, 11 kiểm thử starter đạt. Ngưỡng GPU còn tạm thời. TA chấm nội dung cá nhân và vấn đáp riêng. Mỗi tag S1 chỉ có một lượt đo. Các giả định về API, chi phí và SLO ở S3 cần được kiểm chứng khi triển khai. [Điểm công khai](../../results/score_public.json) · [Rubric](../../RUBRIC.md)

## Nguồn

- Dữ liệu ảnh được trích từ CIFAR-10 bằng script chuẩn bị của lab. [CIFAR-10](https://www.cs.toronto.edu/~kriz/cifar.html)
- Phiên bản CUDA wheel dùng cặp PyTorch 2.8.0 và torchvision 0.23.0. [PyTorch](https://pytorch.org/get-started/previous-versions/)
- Công thức sizing, mô phỏng autoscale và thang điểm theo [yêu cầu bài lab](../../CHECKPOINTS.md).
