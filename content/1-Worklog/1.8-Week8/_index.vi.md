---
title: "Worklog Tuần 8"
date: 2026-11-16
weight: 8
chapter: false
pre: " <b> 1.8. </b> "
---

**Thiết kế cụm Amazon EKS cho môi trường thực hành** · 16/11/2026 – 22/11/2026

### Mục tiêu tuần 8

- Xác định phần AWS quản lý và phần cần tự cấu hình trong cụm EKS.
- Chọn số máy ban đầu và xem xét ảnh hưởng khi một máy Spot bị thu hồi.

### Công việc thực hiện trong tuần

| Thứ | Công việc | Ngày bắt đầu | Ngày hoàn thành | Nguồn tài liệu |
| :--: | :-- | :--: | :--: | :-- |
| 2 | **Kết nối control plane**<br>Tìm hiểu Kubernetes API endpoint, chứng chỉ cụm và context trong kubeconfig. Phân biệt công cụ `kubectl` trên Fedora với API server do EKS quản lý. | 16/11/2026 | 16/11/2026 | [Amazon EKS](https://docs.aws.amazon.com/eks/latest/userguide/what-is-eks.html)<br>[kubeconfig](https://docs.aws.amazon.com/eks/latest/userguide/create-kubeconfig.html) |
| 3 | **Nhóm máy EC2**<br>So sánh hai phương án dùng toàn bộ On-Demand và kết hợp On-Demand với Spot. Xác định các subnet private nơi worker node sẽ chạy. | 17/11/2026 | 17/11/2026 | [Managed node groups](https://docs.aws.amazon.com/eks/latest/userguide/managed-node-groups.html) |
| 4 | **Giới hạn nhóm Spot**<br>Đọc ba giá trị `min_size`, `desired_size` và `max_size`. Xét trường hợp số yêu cầu tăng khi cụm chưa cài công cụ tự động điều chỉnh số node. | 18/11/2026 | 18/11/2026 | [Managed node groups](https://docs.aws.amazon.com/eks/latest/userguide/managed-node-groups.html) |
| 5 | **Dung lượng cho Pod**<br>Liệt kê các Pod hệ thống cần chạy trên từng node. So sánh giới hạn số Pod với tài nguyên CPU và bộ nhớ còn trống. | 19/11/2026 | 19/11/2026 | [EKS add-ons](https://docs.aws.amazon.com/eks/latest/userguide/eks-add-ons.html)<br>[Pod resources](https://kubernetes.io/docs/concepts/configuration/manage-resources-containers/) |
| 6 | **Quyền của ứng dụng**<br>Tìm hiểu cách liên kết ServiceAccount với IAM Role qua EKS Pod Identity. Xét quyền mà AWS Load Balancer Controller cần khi xử lý Ingress. | 20/11/2026 | 20/11/2026 | [EKS Pod Identity](https://docs.aws.amazon.com/eks/latest/userguide/pod-identities.html)<br>[ALB on EKS](https://docs.aws.amazon.com/eks/latest/userguide/alb-ingress.html) |

### Kết quả đạt được tuần 8

- Em chọn phương án ban đầu gồm một máy On-Demand và hai máy Spot. Khi một máy bị thu hồi, khả năng chạy lại Pod phụ thuộc vào chỗ trống trên các máy còn lại.
- Em biết cần kiểm tra cả giới hạn Pod và tài nguyên được yêu cầu. Đặt `max_size` cao hơn chỉ mở rộng giới hạn cho nhóm máy, chưa thiết lập cơ chế tự tăng theo tải.
