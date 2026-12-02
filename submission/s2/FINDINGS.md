# Từ dự đoán đến số đo
Bản phân tích tham khảo do Codex soạn. Nguyễn Đắc Tuấn Nghĩa cung cấp dự đoán cho 8 worker, được lưu ở commit f9ff2e9 trước lần đo đầu. [Dự đoán](predictions.yaml) · [Matrix](../../results/s2/matrix.json)

Mỗi ô ghi speed-up dự đoán → thực đo, bằng thời gian tuần tự chia thời gian của chế độ trên cùng workload.

| Workload | Threads | Processes | Async |
|---|---:|---:|---:|
| W1, Python | 0,8 → 1,00 | 6 → 2,23 | 1 → 0,97 |
| W2, SHA-256 | 1 → 5,28 | 6–7 → 2,68 | 1 → 1,00 |
| W3, socket | 7 → 8,27 | 6 → 5,83 | 7–8 → 7,85 |

W1 giữ GIL trong vòng lặp. Các process dùng nhiều lõi nhưng phép đo 16 tác vụ tính cả khởi động pool và IPC. W2 xử lý khối 1 MiB trong hashlib, đủ lớn để nhả GIL. Threads do đó vượt dự đoán và vượt cả process trên máy này. Coroutine gọi hàm CPU đồng bộ vẫn chiếm event loop. W3 có 96 yêu cầu, mỗi yêu cầu chờ server khoảng 60 ms. Threads và async chồng lấp các khoảng chờ. Giá trị 8,27× là tỷ số giữa hai lần đo riêng và có biến thiên thời gian thực thi.

## Scaling và phân vùng

Với 1/2/4/8 process, các mốc thời gian lần lượt khoảng 1,81/1,10/0,79/0,64 giây. Lấy lần chạy **một process trong pool** làm mốc, speed-up là 1,00/1,64/2,28/2,81. Hồi quy bình phương nhỏ nhất theo thời gian chuẩn hóa T(n)/T(1) = 1/n + s(1−1/n) cho s = 0,253. Đây là phần tuần tự hiệu dụng bao gồm cả overhead của phép đo. Ở 8 process, hiệu suất còn khoảng 35%. [Scaling](../../results/s2/scale_w1_processes.json)

Windows import lại module khi spawn. Main guard giữ process con khỏi tạo pool lồng nhau. Executor gửi trực tiếp hàm top-level cùng các đối số. Shard dùng BLAKE2b trên toàn bộ mã kiện rồi lấy modulo số worker. Bốn worker xử lý 1525/1447/1481/1547 kiện. Tổng 6.000 kiện, không mất hoặc trùng, max/mean = 1,031. [Kết quả shard](../../results/s2/shard.json)

## Hai chính sách autoscale

Cùng seed 1286, 1.805 yêu cầu và cold start 0,1104 s từ S1. Mô phỏng tiến theo bước 1 s, quyết định mỗi 5 s. Policy CPU dùng 228 worker-giây, p95 chờ 145 s, tổng phạt trễ 130.883 task-giây vượt SLO. Cost = 228 + 0,2 × 130.883 = 26.404,6. [Replay CPU](../../results/s2/autoscale_cpu_sim.json)

Policy queue dùng 355 worker-giây, p95 chờ 1 s, không phát sinh phạt trễ. Chi thêm 127 worker-giây làm p95 giảm 144 s. Khi worker chủ yếu chờ IO, CPU không chạm ngưỡng dù hàng đợi tăng. Policy queue ước lượng tốc độ đến từ tăng trưởng backlog và năng lực worker Ready, trả về tổng worker mong muốn, giữ worker đang khởi động khi có backlog và giảm dần sau burst. Thời gian chờ đo trong mô phỏng không trực tiếp dự báo latency của một API ảnh. [Replay queue](../../results/s2/autoscale_queue_sim.json)
