# STACK — môi trường S1

```mermaid
flowchart BT
  G[RTX 3050 Laptop · sm_86 · 4 GiB] --> D[Driver 546.30]
  D --> C[CUDA runtime 12.6]
  C --> N[cuDNN 9.10]
  N --> P[PyTorch 2.14.1+cu126 / torchvision 0.29.1+cu126]
  P --> L[lab/s1/pipeline.py · Python 3.12 · Windows 11]
```

Số liệu lấy từ `results/env.json`; driver báo CUDA 12.3 trong `nvidia-smi`, còn wheel PyTorch mang runtime 12.6. CUDA minor-version compatibility cho phép runtime CUDA 12 chạy trên driver tương thích trong cùng major version, dù có thể bị giới hạn tính năng mới; vì vậy phép thử hiện tại chạy được. Không thể suy rộng điều này sang CUDA 13 nếu driver không hỗ trợ major version đó. Khi runtime quá mới, lỗi thường xuất hiện lúc khởi tạo CUDA hoặc chạy kernel dưới dạng “CUDA driver version is insufficient for CUDA runtime version”; `torch.cuda.is_available()` thường false hoặc khởi tạo CUDA báo lỗi, tùy thời điểm nạp.

GPU là compute capability 8.6 (`sm_86`). Binary chỉ có cubin `sm_90`, không kèm PTX phù hợp, không có kernel để chạy trên GPU này. Import package có thể vẫn thành công; lỗi thường lộ ra khi gọi kernel đầu tiên, với thông báo kiểu “no kernel image is available for execution on the device”.
