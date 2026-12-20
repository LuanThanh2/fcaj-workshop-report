---
title: "Bài 05 · Đưa ứng dụng lên EKS"
date: 2026-12-20T00:00:00+07:00
weight: 6
chapter: false
pre: " <b> 5.6. </b> "
---

### Kiểm tra manifest

Mỗi Deployment khai báo một replica và dùng image `1.3.0` trên Amazon ECR Public. Không cần build mã ứng dụng trên Fedora.

Mở `03_ingress/01_ingress_http_ip_mode.yaml`. Bản demo dùng HTTP công khai với `0.0.0.0/0`. Trước khi dựng lại nên giới hạn CIDR vào IP được phép của buổi lab. Chỉ nhập dữ liệu giả. Dừng nếu context không khớp.

```bash
cd "$APP" || exit 1
m=02_RetailStore_Microservices
kubectl config current-context
kubectl -n default apply --dry-run=server -R \
  -f 01_secretproviderclass/ -f "$m/" -f 03_ingress/
```

Dry-run gửi yêu cầu kiểm tra tới API server, chưa tạo tài nguyên. Nếu thiếu SecretProviderClass CRD, quay lại c16. Nếu còn endpoint từ lần triển khai cũ, cập nhật trước khi đi tiếp.

### Triển khai theo thứ tự phụ thuộc

```bash
kubectl -n default apply -f 01_secretproviderclass/
kubectl -n default apply -f "$m/01_catalog/05_catalog_mysql_externalname_service.yaml"
kubectl -n default apply -f "$m/01_catalog/" -f "$m/02_cart/" -f "$m/04_orders/" -f "$m/03_checkout/"
kubectl -n default rollout status deploy/catalog deploy/carts deploy/orders deploy/checkout --timeout=240s
kubectl -n default apply -f "$m/05_ui/"
kubectl -n default rollout status deploy/ui --timeout=180s
kubectl -n default get pods,svc
kubectl -n default get secret catalog-db orders-db -o name
```

Đọc kết quả từng lệnh. Nếu một Deployment không sẵn sàng, xem Events trước. Kiểm tra association, ServiceAccount, quyền đọc secret và volume khi gặp FailedMount. Nếu chỉ cập nhật ConfigMap dạng biến môi trường, cần tạo lại Pod tương ứng để nhận giá trị mới. Khi cụm đầy, cần có chỗ cho Pod thay thế.

### Mở lối vào cho khách

Bước này có thể tạo ALB tính phí.

```bash
kubectl -n default apply -f 03_ingress/
kubectl -n default get ingress retail-store-http-ip-mode
kubectl -n default describe ingress retail-store-http-ip-mode
```

Đợi cột ADDRESS có hostname thật. Trong EC2 → Load Balancers, tìm ALB theo tên khai báo, mở Target Groups và kiểm tra loại IP, cổng 8080 cùng trạng thái Healthy. Dùng đường dẫn kiểm tra `/actuator/health/readiness`. Nếu chưa có ALB, đọc Events, log controller và kiểm tra tag public subnet. Tránh dùng hostname minh họa có chuỗi xxxx.

[Kubectl apply](https://kubernetes.io/docs/reference/kubectl/generated/kubectl_apply/) · [ALB](https://docs.aws.amazon.com/eks/latest/userguide/alb-ingress.html)
