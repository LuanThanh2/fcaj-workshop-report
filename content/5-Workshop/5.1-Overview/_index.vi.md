---
title: "Theo dõi một đơn hàng"
date: 2026-12-20T00:00:00+07:00
weight: 1
chapter: false
pre: " <b> 5.1. </b> "
---

### Trước khi tạo tài nguyên

![Retail Store · Amazon EKS](../../../static/images/2-Proposal/retail-store.svg)

Trình duyệt gọi ALB công khai qua HTTP 80. Ingress khai báo Service UI ở cổng 80. AWS Load Balancer Controller đăng ký IP Pod UI và cổng đích 8080. UI gọi bốn backend qua tên Service của Kubernetes.

| Khi khách làm gì? | Dịch vụ xử lý | Dấu hiệu cần thấy |
| --- | --- | --- |
| Mở cửa hàng | Catalog → RDS MySQL | Danh mục có sản phẩm |
| Thêm giỏ | Carts → DynamoDB | Đúng giỏ có một sản phẩm |
| Xác nhận giao hàng | Checkout → Redis | Đọc lại được phiên |
| Đặt hàng | Checkout → Orders → RDS PostgreSQL | Tra cứu lại đúng mã đơn |
| Theo dõi sự kiện | Orders → SQS | Phân biệt chỉ số hàng đợi và nội dung tin |

**Điểm dừng.** Xác định rõ việc nào Terraform quản lý (bài 01–04), việc nào dùng Kubernetes YAML (bài 05). Ảnh trên mô tả luồng ứng dụng. NAT dùng cho lưu lượng ra ngoài phù hợp, không nằm trên đường yêu cầu từ trình duyệt tới UI.

Đọc thêm [ALB trên EKS](https://docs.aws.amazon.com/eks/latest/userguide/alb-ingress.html).
