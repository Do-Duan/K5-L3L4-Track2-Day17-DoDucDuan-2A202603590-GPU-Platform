# DESIGN — Phân loại kiện hàng

## 1. Ứng dụng và tải
Camera tại kho gửi ảnh kiện; API xác thực/trả trạng thái, hàng đợi hấp thụ burst, model phân loại tuyến, bộ điều khiển điều hướng kiện và dashboard hiển thị tình trạng. Giả định tải theo dàn ý: 200 camera × 2 kiện/s × 10 ảnh/kiện = 4,000 ảnh/s, tương đương 400 request/s nếu một request chứa 10 ảnh. Peak/average 1.5, SLO p95 300 ms. Đây là giả định kịch bản, cần xác nhận bằng telemetry tại kho; nếu tải gấp đôi phải tăng replica hoặc GPU song song và đo lại batch serving.

## 2. Nút thắt
S1 đo RTX 3050: 17,911 ảnh/s ở batch 256, p95 11.95 ms; đây là throughput ảnh, không phải request. CPU API/tiền xử lý là CPU-bound; S2 W1 processes bão hòa khoảng 3.65× ở 4–8 process. I/O tới queue/model service hợp với async/thread: W3 đạt ~7.9×. S2 queue autoscaler giảm p95 wait từ 114 s (CPU policy) xuống 1 s.

## 3. Sizing
`design.yaml` ghi sizing ban đầu dựa trên ảnh/request; tải request và tải ảnh cần được quy đổi thống nhất trước production. Với mô hình 10 ảnh/request, GPU capacity phải tính theo 4,000 ảnh/s, không lấy thẳng 400 request/s so với X_gpu_img_s. Công thức replica là `ceil(λ·share/(X·ρ))`; Little là `L=λW`; headroom khởi động là `λ·T_cold`. S1 cold start 0.358 s tương ứng khoảng 1,433 ảnh đang đến trong lúc khởi động ở 4,000 ảnh/s, chưa tính pull image/pod startup (manifest startup probe có thể chờ tới 120 s). Không dùng số sizing hiện tại làm cam kết production trước khi sửa đơn vị và benchmark batch-serving.

## 4. Kiến trúc và scale
Camera → API Deployment → queue → KServe InferenceService → bộ chia tuyến; dashboard đọc metric/status. API scale theo CPU/request rate; model scale theo queue depth vì CPU không phản ánh backlog IO/GPU. S2 cho thấy queue policy p95 1 s, CPU policy 114 s. Queue là buffer có giới hạn; quá ngưỡng thì ưu tiên/điều tiết thay vì nhận vô hạn.

## 5. GPU
Thí nghiệm chạy RTX 3050 Laptop 4 GiB, nhưng đây không phải lựa chọn production. Dùng GPU cloud/server được hỗ trợ Kubernetes, một GPU cho mỗi replica để đơn giản quota và tránh tranh chấp; ResNet-18 nhỏ, có thể thử time-slicing/MIG nếu GPU hỗ trợ và isolation không nghiêm ngặt. Giới hạn quota theo trạm/team qua Kueue; ưu tiên inference vận hành hơn batch training.

## 6. Manifest
- [`api-deployment.yaml`](manifests/api-deployment.yaml): API, readiness/liveness/startup probes.
- [`model-inferenceservice.yaml`](manifests/model-inferenceservice.yaml): serving model; readiness chỉ thành công sau khi model sẵn sàng.
- [`model-keda-scaledobject.yaml`](manifests/model-keda-scaledobject.yaml): scale theo backlog queue.

Startup probe cho thời gian tải model/pod; readiness ngăn gửi traffic trước khi model load xong; liveness khởi động lại process bị treo. Ngưỡng queue phải hiệu chỉnh theo SLA và tốc độ xử lý đo được; hiện tại 250 là ngưỡng cấu hình, chưa phải kết quả benchmark.

## 7. Failure modes
Ảnh nhòe: theo dõi confidence/blur, đưa kiện không chắc chắn sang kiểm tra thủ công và cảnh báo camera. Ánh sáng/góc camera drift: theo dõi phân bố ảnh và sai nhãn, cô lập nguồn lỗi, canary model mới. Burst xe tải: cảnh báo queue depth/age và scale theo queue; điều tiết hoặc ưu tiên băng chuyền. Sai mapping nhãn model: kiểm tra nhãn hợp lệ/confusion, rollback và chuyển kiện bất thường sang xác minh.

## 8. Chi phí và đánh đổi
Theo giả định `design.yaml`: tối thiểu 24 GPU-giờ/ngày, peak 24 GPU-giờ/ngày, $0.35/GPU-giờ. Nếu phục vụ liên tục 400 request/s, có 1,440 nghìn request/giờ; chi phí GPU lý thuyết là $0.35/1,440 = $0.000243/1,000 request. Đây là ước lượng, chưa gồm CPU, lưu trữ, mạng và idle/burst. Phương án rẻ hơn là queue lâu hơn và gom batch lớn/scale-to-zero; đổi lại tăng latency và cold start, không phù hợp kiện cần phân tuyến tức thời.
