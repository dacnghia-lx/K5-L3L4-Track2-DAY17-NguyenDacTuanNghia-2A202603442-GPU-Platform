# Stack của máy đo
Bản tham khảo do Codex soạn từ [env.json](../../results/env.json).

RTX 2060 có 6 GiB VRAM và compute capability 7.5. Windows 11 dùng driver NVIDIA 616.92. Python 3.12.10 nạp PyTorch 2.8.0+cu126, CUDA runtime 12.6 và cuDNN 9.10.2. ResNet-18 của torchvision gọi PyTorch, các lớp convolution chạy qua cuDNN trên GPU. Baseline đã thực hiện cả forward và backward.

Nếu runtime yêu cầu driver mới hơn mức tương thích, lỗi có thể xuất hiện lúc khởi tạo CUDA với thông báo “CUDA driver version is insufficient for CUDA runtime version”. Phải kiểm tra tương thích giữa driver và runtime của wheel. Phiên bản CUDA mà nvidia-smi hiển thị là khả năng hỗ trợ của driver.

Binary chỉ chứa kernel sm_90 sẽ thiếu kernel cho sm_75 của RTX 2060. Khi gọi kernel có thể gặp “no kernel image is available for execution on the device”. Cần bản build gồm sm_75 hoặc PTX tương thích với thiết bị.
