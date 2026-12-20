---
title: "Bài 01–02 · State và VPC"
date: 2026-12-20T00:00:00+07:00
weight: 3
chapter: false
pre: " <b> 5.3. </b> "
---

### 01 · Chọn đúng trường hợp ban đầu

**Bucket đã có và đang quản lý môi trường này.** Xác minh tên bucket, vùng và key trong `c1-versions.tf`. Nếu Terraform hỏi chuyển hoặc thay backend ngoài dự kiến, dừng để kiểm tra. Với môi trường đúng, chạy nhóm lệnh kiểm tra rồi chuyển tới phần 02 nếu plan khớp.

**Tạo từ đầu trong bản sao riêng.** Khối backend đã trỏ tới bucket cụ thể. Trước lần init đầu, tạm bỏ riêng khối `backend "s3"` trong bản sao sạch bài 01, giữ provider và cấu hình phiên bản. Lần đầu Terraform sẽ dùng state local.

```bash
cd "$BOOT" || exit 1
terraform init
terraform validate
terraform plan
```

Với lần tạo mới, kiểm tra plan có bucket, Versioning, SSE-S3 và Block Public Access. Sau đó tạo và lấy tên thật.

```bash
terraform apply
terraform output -raw tfstate_bucket_id
```

Khôi phục khối backend với tên mới, key `bootstrap/dev/terraform.tfstate`, region `us-east-1`, `encrypt = true` và `use_lockfile = true`. Chỉ đồng ý sao chép khi key đích trống hoặc đã xác nhận an toàn.

```bash
terraform init -migrate-state
terraform state list
terraform plan
```

Kiểm tra object trong S3 và plan không thay đổi ngoài dự kiến. Giữ an toàn bản sao state. Cập nhật tên bucket trong c1 bài 02–04, `c3_remote-state.tf` bài 03 và `local.state_bucket` trong c4 bài 04.

### 02 · Tạo mạng

Ở môi trường mới, tách `imports.tf` khỏi bản sao chạy vì ID tuyến cũ thuộc VPC khác. Ở môi trường hiện hữu, kiểm tra đúng route và state trước khi thay đổi import. Xem [Terraform import](https://developer.hashicorp.com/terraform/language/import).

Xác nhận `enable_nat_gateway = true` trong `lab.tfvars` nếu cần đường ra cho node. Việc bổ sung endpoint S3 và DynamoDB không bao phủ tất cả dịch vụ.

```bash
cd "$VPC" || exit 1
terraform init
terraform fmt -check -recursive
terraform validate
terraform plan -var-file=lab.tfvars
```

Chỉ tiếp tục khi plan đúng và không xóa mạng cần giữ.

```bash
terraform apply -var-file=lab.tfvars
terraform output -json private_subnet_ids | jq length
```

**Kiểm chứng.** VPC Console → Resource map có ba public và ba private subnet trên ba AZ. Public route table có tuyến mặc định đến IGW. Private route table có tuyến mặc định đến NAT, hai tuyến prefix list đến gateway endpoint cùng vùng và tuyến local. Lệnh đếm phải trả 3.

[S3 backend](https://developer.hashicorp.com/terraform/language/backend/s3) · [Gateway endpoints](https://docs.aws.amazon.com/vpc/latest/privatelink/gateway-endpoints.html)

Với `use_lockfile = true`, Terraform khóa state ngay trên S3. Bảng DynamoDB `Items` ở bài 04 dùng để lưu giỏ hàng.
