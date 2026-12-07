# Lab 00A — Tự dựng Online Boutique bằng Helm trên kind

**Thời gian:** 4–8 giờ, có thể chia nhiều buổi. **Phụ thuộc:** Lab 00; Docker, kind, kubectl và Helm trên máy local. **Chi phí Azure:** không tạo Azure resource. Docker image pull và tài nguyên máy local vẫn cần được tính đến.

## Mục tiêu

Tự viết chart Kubernetes cho Online Boutique, triển khai từ một service đến toàn bộ luồng mua hàng trên kind, rồi chẩn đoán và khôi phục lỗi. Đây là bài học Kubernetes/Helm trước khi tạo AKS.

Trong lab này, “viết service” nghĩa là viết Kubernetes `Service` và `Deployment` cho các ứng dụng có sẵn. Không cần viết lại mã nguồn của 11 microservice. Giữ chart trong repo `k8s` nếu đã tách repo; nếu chưa, tiếp tục dùng chart tự viết hiện có dưới `microservices-demo/k8s-manifests/online-boutique`. Không sửa chart upstream `helm-chart/` hay manifests gốc.

## Chuẩn bị

1. Xem `git status` ở từng repo và tạo branch học tập; không ghi đè thay đổi chưa commit.
2. Đọc `flow.md`, README, `kubernetes-manifests/` và `release/kubernetes-manifests.yaml` trong repo Online Boutique. Dùng source manifests để hiểu probes, security context, ports và env; dùng release manifest để tra image đã build sẵn.
3. Vẽ dependency map và ghi lại Service DNS, Service port, container port và image của từng workload. Chú ý `emailservice` có Service port 5000 nhưng container port 8080.
4. Kiểm tra `helm version`, `kubectl version --client`, `kind version`, Docker và context hiện tại. Chỉ deploy lên cluster lab `kind-boutique-demo`; kiểm tra context trước mỗi lần chạy Helm.
5. Tạo hoặc chọn chart riêng. Mỗi template sinh một resource; Deployment và Service là hai resource riêng. Dùng image tag cụ thể, không dùng `latest`.

## Bài tập

### 1. Dựng chart và render

- Tạo `Chart.yaml`, `values.yaml` và `templates/`; thêm `values-kind.yaml` cho cấu hình local.
- Khai báo values cho image, replica, port, env, resources, probes và Service. Không đưa secret vào values.
- Chạy `helm lint` và `helm template`; đọc YAML đã render trước khi cài. Kiểm tra chart không render namespace/resource ngoài phạm vi lab.

**Checkpoint:** chart lint được; người học có thể lần theo một giá trị từ `values.yaml` tới resource render.

### 2. Triển khai service đầu tiên

- Viết Deployment và ClusterIP Service cho `productcatalogservice`.
- Đặt selector Service khớp Pod labels; kiểm tra container port 3550, Service port 3550, image, probes, security context và resources.
- Cài chart vào namespace `online-boutique`, kiểm tra rollout, Pod readiness, Service và EndpointSlice.

**Checkpoint:** Pod Ready và EndpointSlice trỏ tới Pod đúng cổng.

### 3. Thêm backend theo dependency

Thêm mỗi workload riêng lẻ, render và kiểm tra trước khi nâng release:

1. `currencyservice`, `shippingservice`, `paymentservice`, `emailservice` và `adservice`.
2. `recommendationservice`, với `PRODUCT_CATALOG_SERVICE_ADDR=productcatalogservice:3550`.
3. Redis và `cartservice`, ưu tiên giữ Service DNS `redis-cart` như manifest tham khảo, với `REDIS_ADDR=redis-cart:6379`. Nếu chọn tên khác, cập nhật env và ghi rõ lý do.
4. `checkoutservice`, cấu hình địa chỉ của các backend mà nó gọi.

Với từng workload, kiểm tra Deployment selector, Pod labels, Service selector, `port`/`targetPort`, env, probes, image và resources. Redis dùng dữ liệu tạm thời trong lab này; ghi rõ dữ liệu mất khi Pod/storage bị thay.

**Checkpoint:** các Service cần thiết có endpoints; cart kết nối Redis; recommendation kết nối product catalog.

### 4. Thêm frontend và thử luồng mua hàng

- Thêm frontend Deployment và ClusterIP Service; cấu hình đúng địa chỉ backend, probe `/_healthz`, security context và resources.
- Khai báo `SHOPPING_ASSISTANT_SERVICE_ADDR` theo phiên bản ứng dụng dù không triển khai shopping assistant; giữ assistant tắt nếu service đó không nằm trong lab.
- Truy cập bằng `kubectl port-forward`, không tạo LoadBalancer.
- Dùng cùng session/cookie để xem sản phẩm, thêm sản phẩm vào cart và hoàn tất checkout. Ghi kết quả và log/bằng chứng khi lỗi.
- Chỉ bật `loadgenerator` tùy chọn sau khi luồng thủ công chạy được.

**Checkpoint:** smoke test hoàn tất đơn và trả mã thành công; mọi Service cần dùng có EndpointSlice đúng.

### 5. Tạo lỗi và phục hồi

Thực hiện từng lỗi trên branch lab, ghi triệu chứng và ít nhất hai bằng chứng, rồi khôi phục cấu hình tốt:

- Đổi selector Service để không còn khớp Pod labels; kiểm tra EndpointSlice và request tới Service.
- Đổi `targetPort` của một backend sang cổng sai; kiểm tra vì sao Pod vẫn Ready nhưng luồng checkout lỗi.
- Đổi image tag sang tag không tồn tại; quan sát `ImagePullBackOff`, sửa tag và đợi rollout thành công.

Sau mỗi lần khôi phục, chạy lại smoke test. Không xóa namespace, log hay resource ngoài lab.

## Kết quả cần lưu

- Helm chart và values local trong repo Kubernetes đã chọn.
- Dependency map, lệnh render/install/port-forward, kết quả smoke test và runbook ngắn cho ba lỗi.
- Commit/tag của chart dùng để bắt đầu Lab 06; ghi repo và commit rõ ràng để AKS dùng đúng artifact.

## Dọn dẹp và câu hỏi

- Kiểm tra context và namespace trước khi gỡ release. `helm uninstall` không tự xóa namespace; xem tài nguyên còn lại trước khi xóa namespace riêng.
- Vì sao Deployment không tự tạo Service? Vì sao Pod Ready chưa đủ để chứng minh Service DNS hay checkout hoạt động?
- Khác biệt nào là cấu hình Kubernetes portable, và khác biệt nào chỉ cần ở AKS/EKS?

## Tham khảo

- [Helm chart templates](https://helm.sh/docs/topics/charts/)
- [Helm upgrade/install](https://helm.sh/docs/helm/helm_upgrade/)
- Repo `microservices-demo`: `flow.md`, `kubernetes-manifests/`, `release/kubernetes-manifests.yaml` và `helm-chart/` (chỉ dùng để đối chiếu).
