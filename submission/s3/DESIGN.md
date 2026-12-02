# Phân loại ảnh kiện hàng cho 100 trạm

Bản thiết kế tham khảo do Codex soạn. Hệ thống mới ở mức thiết kế. Các số đo trong lab dùng RTX 2060 và ảnh CIFAR-10. Năng lực xử lý JPEG từ camera và độ chính xác trên ảnh kiện thật cần kiểm thử trước triển khai.

## 1. Người dùng và tải

Tăng từ một trạm lên 100 trạm. Một request mang một ảnh, mã kiện, mã camera và timestamp. Giả định cao điểm có 6 camera/trạm gửi 10 ảnh/s, tương ứng 6.000 request/s. Trong kịch bản ngày làm việc, 4 giờ chạy peak và 20 giờ chạy 600 request/s cho trung bình 1.500 request/s. Mục tiêu p95 từ lúc nhận ảnh đến khi trả nhãn là 200 ms để trạm còn thời gian điều hướng kiện.

## 2. Nút thắt và nguồn số

Ingress xác thực mã kiện, giải mã JPEG, giới hạn kích thước và đưa ảnh vào queue. Giả định 1.000 request/s/replica CPU cần đo lại với camera thật. Worker GPU gom tối đa 64 ảnh hoặc chờ tối đa 10 ms. S1 đạt 5.999,75 ảnh/s với batch 64, p95 tính model 4,45 ms. Batch nhỏ khi ít tải có thể làm throughput giảm. S2 cho thấy policy queue giảm p95 chờ từ 145 s xuống 1 s trong mô phỏng IO. Kết quả đó hỗ trợ lựa chọn tín hiệu backlog. [S1](../../results/s1.json) · [S2](../../results/s2.json)

## 3. Sizing và dự phòng

Dùng đầy tải peak tại cả hai tầng. Với mục tiêu 70% công suất, ingress cần ceil(6000/700) = 9 replica và GPU cần ceil(6000/(5999,75 × 0,7)) = 2. Dự trù thời gian trung bình qua hai tầng lần lượt 20 và 35 ms. Little cho 120 và 210 request đồng thời. Đây là giả định để lập ngân sách, phải đo p95 đầu cuối riêng.

Trong 0,1104 s cold start đã đo có khoảng 663 ảnh đến ở peak. Khởi tạo ingress 2 s theo giả định tương ứng 12.000 ảnh. Đây là tổng ảnh đến trong khoảng chờ, backlog tăng thực tế còn phụ thuộc công suất replica sẵn sàng. Thời gian kéo image và cấp node nằm ngoài benchmark. Giữ ít nhất một GPU nóng và tăng lên hai trước đợt cao điểm. Nếu công suất GPU thực tế chỉ bằng một nửa benchmark thì cần 3 GPU tại peak.

## 4. Kiến trúc

Camera → ingress Deployment → queue có giới hạn tuổi frame → classifier Deployment → trả nhãn theo mã frame → trạm chia chọn.

Ingress scale theo concurrency. GPU scale theo tổng backlog qua adapter external metrics. Ngưỡng ban đầu 64 frame/replica tương ứng một batch. Cần hiệu chỉnh bằng tải replay để đạt SLO. Dùng correlation ID và thời hạn xử lý để kết nối kết quả với request ban đầu. Ghi kết quả idempotent theo mã frame trước khi xác nhận hoàn tất xử lý.

## 5. Cấp GPU

Mỗi worker nhận một RTX 2060 riêng để giữ cấu hình gần phép đo. Giới hạn ví dụ 4 replica cho burst, cần sẵn 2 thiết bị cho peak thiết kế. Trong cụm dùng chung, dành quota cho inference trực tuyến; hàng đợi batch của đội khác dùng phần dư và có thể bị thu hồi theo ưu tiên. Khi cần chịu mất một node ngay tại peak, phải dự phòng thêm một GPU nóng trên node khác và tính lại chi phí.

## 6. Manifest

[Deployment](manifests/worker.yaml) chỉ Ready khi ứng dụng trả 200 sau khi load weights và warm-up thành công. [Autoscaler](manifests/hpa.yaml) cần metrics adapter xuất tổng số frame chờ. Image và endpoint là hợp đồng cho dịch vụ dự kiến xây dựng. Hai manifest giả định node đã có NVIDIA device plugin, nhãn GPU phù hợp và quyền đọc queue.

## 7. Khi có lỗi

- JPEG hỏng liên tiếp từ một camera làm worker phí thời gian decode. Đếm lỗi theo camera, cách ly frame ngay tại ingress và báo trạm kiểm tra thiết bị.
- Khi GPU OOM, theo dõi lỗi CUDA và restart theo pod. Hạ batch, retry request còn hạn với cùng mã frame và chỉ cho pod Ready sau warm-up.
- Khi nhiều xe đến cùng lúc, theo dõi tuổi frame lâu nhất. Tăng replica trước cao điểm; khi frame quá hạn, đánh dấu kiện cần kiểm thủ công, bỏ dự đoán đến muộn để tránh điều hướng nhầm.

## 8. Chi phí

Giả định nội bộ 0,50 USD/GPU-giờ. Mức sàn một GPU suốt ngày là 24 GPU-giờ. Duy trì hai GPU suốt ngày là 48 GPU-giờ. Kịch bản 4 giờ peak và 20 giờ tải thường tiêu thụ 28 GPU-giờ, tức 14 USD cho 129,6 triệu request/ngày, khoảng 0,000108 USD/1.000 request riêng phần GPU. CPU, broker, lưu trữ, mạng và dự phòng sự cố cần dự toán riêng.

Chạy một GPU cả ngày giảm 2 USD/ngày so với kịch bản trên. Khi giữ mục tiêu 70%, một GPU chỉ phục vụ khoảng 4.200 ảnh/s. Muốn tiết kiệm theo cách này phải giảm tần suất lấy ảnh tại peak hoặc chấp nhận queue tăng khoảng 1.800 ảnh/s.
