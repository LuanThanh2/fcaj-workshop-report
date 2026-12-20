---
title: "Worklog Tuần 7"
date: 2026-11-09
weight: 7
chapter: false
pre: " <b> 1.7. </b> "
---

**Theo dõi đường đi của yêu cầu trong Kubernetes** · 09/11/2026 – 15/11/2026

### Mục tiêu tuần 7

- Đọc manifest và xác định quan hệ giữa Deployment, Pod và Service.
- Giải thích cách UI tìm và gọi một backend khi địa chỉ IP của Pod thay đổi.

### Công việc thực hiện trong tuần

| Thứ | Công việc | Ngày bắt đầu | Ngày hoàn thành | Nguồn tài liệu |
| :--: | :-- | :--: | :--: | :-- |
| 2 | **Pod và worker node**<br>Theo dõi cách scheduler tìm node phù hợp cho một Pod. Xét tình huống control plane hoạt động nhưng cụm chưa có worker node. | 09/11/2026 | 09/11/2026 | [Pods](https://kubernetes.io/docs/concepts/workloads/pods/)<br>[Kubernetes components](https://kubernetes.io/docs/concepts/overview/components/) |
| 3 | **Deployment và ReplicaSet**<br>Đọc trường `replicas` và cách Deployment duy trì số Pod mong muốn. So sánh việc thay thế một Pod với việc khôi phục dữ liệu ứng dụng. | 10/11/2026 | 10/11/2026 | [Deployment](https://kubernetes.io/docs/concepts/workloads/controllers/deployment/) |
| 4 | **Chọn Pod bằng nhãn**<br>Đối chiếu `selector` trong Service với nhãn trên mẫu Pod. Lần theo cổng 80 của Service đến cổng `http` tương ứng với 8080 trong container. | 11/11/2026 | 11/11/2026 | [Service](https://kubernetes.io/docs/concepts/services-networking/service/) |
| 5 | **Phân giải tên miền**<br>Lấy ví dụ UI gọi `http://catalog`. Tách bước CoreDNS trả lời truy vấn tên khỏi bước các quy tắc do kube-proxy thiết lập chuyển lưu lượng đến một Pod. | 12/11/2026 | 12/11/2026 | [Kubernetes DNS](https://kubernetes.io/docs/concepts/services-networking/dns-pod-service/)<br>[Service](https://kubernetes.io/docs/concepts/services-networking/service/) |
| 6 | **Truy cập từ bên ngoài**<br>Vẽ thứ tự Ingress, Service và Pod. Xác định nơi cần kiểm tra khi có địa chỉ truy cập nhưng ứng dụng chưa sẵn sàng. | 13/11/2026 | 13/11/2026 | [Ingress](https://kubernetes.io/docs/concepts/services-networking/ingress/)<br>[Readiness probes](https://kubernetes.io/docs/concepts/configuration/liveness-readiness-startup-probes/) |

### Kết quả đạt được tuần 7

- Em biết kiểm tra tên Service, nhãn và cổng đích trước khi tìm lỗi ở ứng dụng. Nếu không có Pod sẵn sàng, em kiểm tra thêm EndpointSlice và readiness probe.
- Em phân biệt số bản sao của Pod với số bản sao dữ liệu. Tăng `replicas` chỉ thay đổi số Pod mà Deployment muốn duy trì.
