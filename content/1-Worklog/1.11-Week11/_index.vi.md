---
title: "Worklog Tuần 11"
date: 2026-12-07
weight: 11
chapter: false
pre: " <b> 1.11. </b> "
---

**Bài 01–02 · Lưu state trên S3 và triển khai mạng VPC** · 07/12/2026 – 13/12/2026

### Mục tiêu tuần 11

- Tạo backend S3 để lưu state và quản lý từng phần hạ tầng độc lập.
- Dùng module Terraform để dựng sáu subnet và kiểm tra đường ra Internet.

### Công việc thực hiện trong tuần

| Thứ | Công việc | Ngày bắt đầu | Ngày hoàn thành | Nguồn tài liệu |
| :--: | :-- | :--: | :--: | :-- |
| 2 | **Chuẩn bị môi trường**<br>Rà soát cấu hình AWS CLI trên Fedora, chọn vùng `us-east-1` và môi trường `dev`. Xác định những biến cần dùng chung khi đặt tên tài nguyên. | 07/12/2026 | 08/12/2026 | [terraform init](https://developer.hashicorp.com/terraform/cli/commands/init)<br>[Input variables](https://developer.hashicorp.com/terraform/language/values/variables) |
| 4 | **Thiết kế backend**<br>Tách hai key `bootstrap/dev/terraform.tfstate` và `vpc/dev/terraform.tfstate`. Xác định bước tạo bucket trước khi trỏ backend về chính bucket này. | 09/12/2026 | 09/12/2026 | [S3 backend](https://developer.hashicorp.com/terraform/language/backend/s3) |
| 5 | **Bài 01 · Tạo bucket**<br>Khai báo biến, tên bucket kèm hậu tố ngẫu nhiên và output `tfstate_bucket_id`. Phân biệt tên thật của bucket với giá trị thẻ `Name`. | 10/12/2026 | 10/12/2026 | [Amazon S3](https://docs.aws.amazon.com/AmazonS3/latest/userguide/Welcome.html)<br>[Outputs](https://developer.hashicorp.com/terraform/language/values/outputs) |
| 6 | **Kiểm tra cấu hình S3**<br>Trong `c3-s3bucket.tf`, bật Versioning, mã hóa mặc định SSE-S3 và bốn tùy chọn Block Public Access. Kiểm tra lại các mục Properties và Permissions trên Console. | 11/12/2026 | 11/12/2026 | [S3 Versioning](https://docs.aws.amazon.com/AmazonS3/latest/userguide/Versioning.html)<br>[S3 Block Public Access](https://docs.aws.amazon.com/AmazonS3/latest/userguide/access-control-block-public-access.html) |
| 7 | **Chuyển state và bắt đầu bài 02**<br>Dùng `terraform init -migrate-state` cho cấu hình tạo bucket và bật `use_lockfile`. Trong module VPC, lấy ba Availability Zone và tính các dải subnet bằng `cidrsubnet`. | 12/12/2026 | 12/12/2026 | [S3 backend](https://developer.hashicorp.com/terraform/language/backend/s3)<br>[cidrsubnet](https://developer.hashicorp.com/terraform/language/functions/cidrsubnet) |
| CN | **Kiểm tra mạng trên Console**<br>Đối chiếu ba subnet public và ba subnet private trong Resource map. Tách route mặc định thành tài nguyên riêng và import route public đã có. Bật NAT Gateway qua `lab.tfvars` và xuất danh sách subnet cho EKS. | 13/12/2026 | 13/12/2026 | [Route tables](https://docs.aws.amazon.com/vpc/latest/userguide/VPC_Route_Tables.html)<br>[NAT gateways](https://docs.aws.amazon.com/vpc/latest/userguide/vpc-nat-gateway.html) |

### Kết quả đạt được tuần 11

- Hai phần 01 và 02 cùng dùng một bucket nhưng ghi state vào hai key riêng. Em kiểm tra được tên bucket bằng `terraform output -raw tfstate_bucket_id`.
- VPC dùng dải `10.0.0.0/16`. Ba subnet public có chỉ số 0, 1, 2 và ba subnet private có chỉ số 10, 11, 12. Mỗi subnet có tiền tố `/24`.
- Em xử lý được trường hợp Terraform dự định tạo lại một route đang có trên AWS. Sau khi import, Terraform theo dõi route đó dưới địa chỉ tài nguyên mới.
