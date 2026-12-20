---
title: "Worklog Tuần 10"
date: 2026-11-30
weight: 10
chapter: false
pre: " <b> 1.10. </b> "
---

**Lập kế hoạch triển khai Retail Store theo năm phần** · 30/11/2026 – 06/12/2026

### Mục tiêu tuần 10

- Đối chiếu các bài mẫu với phạm vi có thể triển khai trên tài khoản thực hành.
- Xác định dữ liệu mỗi phần hạ tầng cần chuyển cho phần kế tiếp.

### Công việc thực hiện trong tuần

| Thứ | Công việc | Ngày bắt đầu | Ngày hoàn thành | Nguồn tài liệu |
| :--: | :-- | :--: | :--: | :-- |
| 2 | **Phạm vi dự án**<br>Chọn ứng dụng mẫu Retail Store để thực hành triển khai microservice. Xác định luồng cần trình bày từ xem sản phẩm đến ghi nhận đơn hàng. | 30/11/2026 | 30/11/2026 | [Retail Store](https://github.com/aws-containers/retail-store-sample-app) |
| 3 | **Chia trách nhiệm giữa các thư mục**<br>Sắp xếp phần tạo bucket, VPC, EKS và dịch vụ dữ liệu thành bốn cấu hình Terraform. Dành phần thứ năm cho manifest Kubernetes. | 01/12/2026 | 01/12/2026 | [Remote state](https://developer.hashicorp.com/terraform/language/state/remote-state-data) |
| 4 | **Đối chiếu hai cách viết VPC**<br>So sánh bài mẫu `06_06` và `06_07`. Xác định phần giữ ở module gốc và phần chuyển vào `modules/vpc`, gồm biến, cách tính subnet, tài nguyên và output. | 02/12/2026 | 02/12/2026 | [Terraform modules](https://developer.hashicorp.com/terraform/language/modules)<br>[cidrsubnet](https://developer.hashicorp.com/terraform/language/functions/cidrsubnet)<br>[Khóa học Udemy](https://ifg.udemy.com/course/aws-eks-kubernetes-karpenter-devops-production/learn/lecture/54201479#overview) |
| 5 | **Chọn phiên bản ứng dụng**<br>Đối chiếu mã nguồn mẫu với trường `image` trong các manifest. Chọn tag `1.3.0` để tên biến cấu hình khớp với phiên bản dùng trong bài thực hành. | 03/12/2026 | 03/12/2026 | [Retail Store](https://github.com/aws-containers/retail-store-sample-app)<br>[Container images](https://kubernetes.io/docs/concepts/containers/images/) |
| 6 | **Sơ đồ kết nối dữ liệu**<br>Ghép Catalog với MySQL, Carts với DynamoDB, Checkout với Redis và Orders với PostgreSQL cùng SQS. Ghi lại dịch vụ nào cần đọc mật khẩu và dịch vụ nào gọi AWS API. | 04/12/2026 | 04/12/2026 | [EKS Pod Identity](https://docs.aws.amazon.com/eks/latest/userguide/pod-identities.html)<br>[RDS in a VPC](https://docs.aws.amazon.com/AmazonRDS/latest/UserGuide/USER_VPC.WorkingWithRDSInstanceinaVPC.html) |

### Kết quả đạt được tuần 10

- Em xác định được thứ tự triển khai. Cụm EKS sử dụng các subnet của VPC. Phần dữ liệu cần thêm tên cụm và ID nhóm bảo mật. Manifest ứng dụng sử dụng các endpoint và tên tài nguyên đã tạo.
- Em chọn triển khai bằng các image có sẵn và quản lý hạ tầng bằng Terraform. Việc tự động build image và phát hành qua CI/CD nằm ngoài phạm vi đợt thực hành này.
