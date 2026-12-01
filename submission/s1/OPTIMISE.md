# OPTIMISE — S1

## Baseline và profile

Profile baseline ghi chờ dữ liệu 7.16 ms/step và chuyển + tính 28.43 ms/step. Trace cho thấy `convolution_backward` chiếm khoảng 42% CUDA time, `nchwToNhwc` khoảng 15%: compute/layout là nút thắt ban đầu, dù đầu vào CPU cũng đáng kể. Baseline đo lại đạt 708 train img/s, 1,865 infer img/s, p95 8.02 ms. Lần đo sớm thấp hơn đáng kể; laptop chịu ảnh hưởng chế độ nguồn/nhiệt và trạng thái GPU. So sánh hợp lý cần cùng nguồn điện, chế độ hiệu năng, warm-up và không có tác vụ GPU cạnh tranh.

## Các thay đổi

| Tag | Nút thắt → đổi | Train img/s | Infer img/s | p95 | Giải thích |
|---|---|---:|---:|---:|---|
| baseline | Mốc đo | 708 | 1,865 | 8.02 ms | Batch 16, NCHW, tiền xử lý CPU. |
| gpu_preproc | CPU resize và PCIe; chuyển uint8 32×32, resize/normalize trên GPU | 1,005 | 4,693 | 4.38 ms | Ít dữ liệu truyền và CPU bớt việc; agreement 0.993 vẫn trên ngưỡng 0.98. |
| batch | GPU chưa đủ việc; train 16→128, infer 16→256 | 2,500 | 9,902 | 23.32 ms | Throughput tăng nhờ amortize overhead, nhưng batch lớn làm p95 tăng; loss tail 1.769 nằm dưới guard 2.10. |
| amp | Tận dụng tensor cores Ampere với fp16 autocast, GradScaler khi train | 3,170 | 13,551 | 16.38 ms | Tính toán ma trận nhanh/ít băng thông hơn; scaler giữ gradient nhỏ khỏi underflow. |
| channels_last | Thử NHWC cho cả train và infer | 1,165 | 17,354 | 11.89 ms | Không giúp train: backward/layout conversion làm train tụt 3,170→1,165; infer lại tăng vì tránh đổi layout nhiều lần. Đây là thay đổi không có lợi toàn cục. |
| cl_infer_only | Giữ train NCHW, dùng NHWC riêng cho inference | 3,255 | 17,911 | 11.95 ms | Tách đường chạy lấy lợi inference mà không trả giá backward; agreement 0.999, loss tail 1.848. |

Batch lớn nhất có throughput cao nhưng p95 cao hơn; với SLO 200 ms, batch inference 256 vẫn thấp hơn SLO trong phép đo này, song nên đánh giá latency end-to-end và tải thật. Chọn `cl_infer_only` để export (commit `3d6fa38`) vì cân bằng train/infer tốt. Cold start kết quả export là 0.3583 s, gồm khởi tạo model/runtime và lần warm-up đo trong benchmark; chưa bao gồm kéo image hay khởi động pod.

Nếu chỉ chọn một thay đổi cho dịch vụ suy luận, chọn GPU preprocessing hoặc channels-last inference tùy workload: profile/benchmark chứng minh cả hai tăng throughput; `cl_infer_only` đạt 17,911 ảnh/s. Các con số là ảnh/giây trên batch, không đồng nghĩa request/giây.
