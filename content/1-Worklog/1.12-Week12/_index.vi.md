---
title: "Worklog Tuần 12"
date: 2026-12-14
weight: 12
chapter: false
pre: " <b> 1.12. </b> "
---

**Bài 03–05 · Dựng EKS, kết nối dữ liệu và triển khai UI** · 14/12/2026 – 19/12/2026

### Mục tiêu tuần 12

- Dựng cụm EKS trong VPC đã có và kiểm tra các thành phần hệ thống trên K9s.
- Chuẩn bị dịch vụ dữ liệu cho bốn backend và bắt đầu triển khai Retail Store lên Kubernetes.

### Công việc thực hiện trong tuần

| Thứ | Công việc | Ngày bắt đầu | Ngày hoàn thành | Nguồn tài liệu |
| :--: | :-- | :--: | :--: | :-- |
| 2 | **Bài 03 · Kết nối với VPC**<br>Đọc `vpc_id`, `public_subnet_ids` và `private_subnet_ids` từ state bài 02. Gắn thẻ để controller nhận diện subnet cho bộ cân bằng tải công khai và nội bộ. | 14/12/2026 | 14/12/2026 | [Remote state](https://developer.hashicorp.com/terraform/language/state/remote-state-data)<br>[ALB on EKS](https://docs.aws.amazon.com/eks/latest/userguide/alb-ingress.html) |
| 3 | **Tạo cụm và worker node**<br>Tách IAM Role của control plane và node. Giới hạn endpoint công khai theo IP quản trị. Tạo một node On-Demand và hai node Spot trong subnet private. Kiểm tra trạng thái `Ready` bằng K9s. | 15/12/2026 | 15/12/2026 | [Managed node groups](https://docs.aws.amazon.com/eks/latest/userguide/managed-node-groups.html)<br>[kubeconfig](https://docs.aws.amazon.com/eks/latest/userguide/create-kubeconfig.html) |
| 4 | **Cài add-on và xử lý kết nối**<br>Cài EKS Pod Identity Agent và AWS Load Balancer Controller. Dùng `exec` để Helm và Kubernetes provider gọi `aws eks get-token`. Khi gặp lỗi kết nối, đối chiếu IP được phép và cập nhật kubeconfig sau khi tạo lại cụm. | 16/12/2026 | 16/12/2026 | [EKS Pod Identity](https://docs.aws.amazon.com/eks/latest/userguide/pod-identities.html)<br>[ALB on EKS](https://docs.aws.amazon.com/eks/latest/userguide/alb-ingress.html) |
| 5 | **Chuẩn bị ổ đĩa và thông tin đăng nhập**<br>Kiểm tra EBS CSI Driver, Secrets Store CSI Driver và AWS Secrets and Configuration Provider (ASCP). Trong bài 04, đọc state VPC và EKS để lấy thông tin kết nối. | 17/12/2026 | 17/12/2026 | [ASCP & EKS](https://docs.aws.amazon.com/eks/latest/userguide/manage-secrets.html)<br>[EKS add-ons](https://docs.aws.amazon.com/eks/latest/userguide/eks-add-ons.html) |
| 6 | **Bài 04 · MySQL cho Catalog**<br>Tạo DB subnet group và cho phép TCP 3306 từ nhóm bảo mật EKS. Dùng `ephemeral` và `password_wo` để cấp mật khẩu khi tạo RDS. Liên kết IAM Role với ServiceAccount `catalog` qua Pod Identity. | 18/12/2026 | 18/12/2026 | [RDS in a VPC](https://docs.aws.amazon.com/AmazonRDS/latest/UserGuide/USER_VPC.WorkingWithRDSInstanceinaVPC.html)<br>[Sensitive data](https://developer.hashicorp.com/terraform/language/manage-sensitive-data) |
| 7 | **Quyền theo vùng và các dịch vụ dữ liệu**<br>Sau khi gặp giới hạn SCP tại Oregon, đặt bảng `Items` cùng vùng `us-east-1` với EKS. Gắn Gateway Endpoint của S3 và DynamoDB vào bảng định tuyến private. Kiểm tra Redis cho Checkout, PostgreSQL và hàng đợi SQS cho Orders. | 19/12/2026 | 19/12/2026 | [Gateway endpoints](https://docs.aws.amazon.com/vpc/latest/privatelink/gateway-endpoints.html)<br>[DynamoDB](https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/HowItWorks.CoreComponents.html) |
| 7 | **Bài 05 · Triển khai giao diện**<br>Chuẩn bị hai `SecretProviderClass` cho Catalog và Orders. Kiểm tra context khi kubectl trỏ tới `localhost:8080`. Áp dụng các manifest ServiceAccount, ConfigMap, Deployment và Service của UI trong namespace `default`. | 19/12/2026 | 19/12/2026 | [ASCP & EKS](https://docs.aws.amazon.com/eks/latest/userguide/manage-secrets.html)<br>[Deployment](https://kubernetes.io/docs/concepts/workloads/controllers/deployment/) |

### Kết quả đạt được tuần 12

- Em quan sát được ba worker node ở trạng thái `Ready` và kiểm tra CoreDNS, `aws-node`, `kube-proxy` trong `kube-system`. Khi tính chỗ cho ứng dụng, em phải trừ cả số Pod hệ thống chạy trên từng máy.
- Bài 04 đã cung cấp endpoint MySQL, Redis và PostgreSQL, tên bảng DynamoDB và thông tin hàng đợi SQS. Em đã xác định đầu ra tương ứng với từng ConfigMap của ứng dụng.
- Đến ngày 19/12, em đã tạo các tài nguyên của UI. Bước kiểm tra tiếp theo là kết nối bốn backend, mở trang qua Ingress và đối chiếu mã đơn hàng với dữ liệu đã lưu.
