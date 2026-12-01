# FINDINGS — S2

## Matrix: dự đoán và đo (8 worker)

Speed-up đo = thời gian tuần tự / thời gian song song; số tuần tự lấy từ `results/s2/matrix.json`.

| Workload | Mode | Dự đoán | Đo | Giải thích |
|---|---|---:|---:|---|
| W1 Python | threads | 1× | 0.82× | GIL giữ phần lớn bytecode Python; thêm thread gây overhead. |
| W1 Python | processes | 8× | 2.66× | Tách GIL nhưng spawn, import, pickle và chia task tốn chi phí. |
| W1 Python | async | 8× | 0.95× | Async không song song CPU-bound Python. |
| W2 SHA-256 | threads | 1× | 9.61× | Hàm hashlib chạy C/nhả GIL; 0.25 s ngắn nên nhiễu/cache khiến vượt 8× không phải mở rộng tuyến tính bền vững. |
| W2 SHA-256 | processes | 8× | 3.06× | Copy/chia dữ liệu và khởi tạo process làm giảm lợi ích. |
| W2 SHA-256 | async | 8× | 1.00× | CPU-bound, event loop không tạo thêm năng lực tính. |
| W3 IO | threads | 1× | 7.87× | Thread chờ I/O độc lập, gần giới hạn 8 worker. |
| W3 IO | processes | 8× | 5.35× | Spawn và IPC làm giảm tốc độ so với thread/async. |
| W3 IO | async | 8× | 7.88× | Event loop tận dụng thời gian chờ mà không cần process riêng. |

Bản đầu gặp lỗi pickle lambda vì hàm cục bộ không serialize được dưới `spawn`; chuyển worker thành hàm module-level và đặt entry point dưới `if __name__ == "__main__"` giúp process con import an toàn. Async cần coroutine và điều phối event loop thay vì API chưa được triển khai.

## Amdahl — W1 processes

Đo n=1/2/4/8 lần lượt 3.45/1.45/0.94/0.94 giây; speed-up 1.00/2.38/3.66/3.65. Fit gần đúng từ n=8: `s ≈ (1/S−1/n)/(1−1/n) ≈ 0.16`. Đây là ước lượng thô vì n=1 có thể chậm bất thường; 2 process cho efficiency >100% phản ánh baseline biến động, không phải khả năng mở rộng siêu tuyến tính ổn định. Từ 4 lên 8 không nhanh thêm: chỉ 16 task, overhead process và phần tuần tự chiếm đáng kể.

## Sharding

Starter xử lý đúng 3,934/6,000, trùng 294, mất 1,772, imbalance 2.04×. `hash()` có salt theo process nên cùng khóa có thể vào shard khác nhau giữa các process; thay bằng CRC32 ổn định cho kết quả 6,000 đúng một lần, nhưng shard theo kho làm tải lệch 3.41×. Khóa toàn bộ mã kiện phân phối đều hơn: imbalance 1.02×, không trùng/mất.

## Autoscaling (seed 1424)

| Policy | p95 wait | Vi phạm SLO | Worker-s | Late-task-s | Cost | Scale |
|---|---:|---:|---:|---:|---:|---:|
| CPU | 114 s | 90.7% | 196 | 81,815 | 16,559 | 0 |
| Queue | 1 s | 0% | 325 | 0 | 325 | 7 |

CPU policy không scale vì workload IO-bound chỉ dùng CPU khoảng 0.15; hàng đợi dài không làm CPU vượt ngưỡng. Queue policy tốn thêm 129 worker-giây nhưng loại bỏ late-task cost nên tổng cost thấp hơn khoảng 51 lần. Queue depth phản ánh backlog trực tiếp hơn CPU. Kết quả mô phỏng dùng cold start 0.358 s; grader dùng 10–40 s nên cần tính worker đang khởi động, dự báo tốc độ đến và tránh scale-down sớm.
