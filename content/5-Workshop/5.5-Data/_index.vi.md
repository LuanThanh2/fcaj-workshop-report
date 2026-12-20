---
title: "Bài 04 · Kết nối dữ liệu"
date: 2026-12-20T00:00:00+07:00
weight: 5
chapter: false
pre: " <b> 5.5. </b> "
---

### Chuẩn bị thông tin đăng nhập

Ở us-east-1, mở Secrets Manager → Store a new secret → Other type of secret. Đối chiếu `c6_03_catalog_rds_mysql_credentials.tf` trước khi tạo. Mã hiện tìm `retailstore-db-secret-1` gồm hai trường `username` và `password`. Đặt `username` trùng với `local.catalog_db_username`. Sinh mật khẩu ngẫu nhiên đáp ứng yêu cầu của cả MySQL và PostgreSQL. Nếu đã có secret, kiểm tra quyền và tên trước, tránh ghi đè. Không đưa giá trị vào ảnh hoặc Git.

Ở `lab.tfvars` bài 04, xác nhận năm cờ cho Catalog, Carts, Checkout, PostgreSQL và SQS đều bật. Đảm bảo state EKS trỏ đúng cụm hiện hành.

```hcl
enable_catalog_rds     = true
enable_cart_dynamodb   = true
enable_checkout_redis  = true
enable_orders_postgres = true
enable_orders_sqs      = true
```

```bash
cd "$DATA" || exit 1
terraform init
terraform fmt -check -recursive
terraform validate
terraform plan -var-file=lab.tfvars
```

Đọc plan và chi phí. Hai RDS Single-AZ ở DB subnet group riêng, mỗi máy 20 GiB. Xác nhận `publicly_accessible = false`. Chỉ cho phép nguồn là Security Group của EKS trên các cổng MySQL 3306, Redis 6379 và PostgreSQL 5432.

```bash
terraform apply -var-file=lab.tfvars
terraform output -raw catalog_rds_endpoint
terraform output -raw checkout_redis_endpoint
terraform output -raw orders_rds_postgresql_endpoint
terraform output -raw orders_rds_postgresql_db_name
terraform output -raw orders_sqs_queue_name
terraform output -raw cart_configmap_yaml
aws eks list-pod-identity-associations --cluster-name "$CLUSTER" \
  --region "$AWS_REGION" --namespace default --query 'associations[].serviceAccount'
```

Đối chiếu từng giá trị trong `02_RetailStore_Microservices` của bài 05. Giữ nguyên địa chỉ PostgreSQL đã gồm cổng. ConfigMap Carts dùng AWS SDK chọn endpoint cùng vùng, không điền ID gateway endpoint vào trường URL.

| Dịch vụ | Tệp cần đối chiếu | Giá trị |
| --- | --- | --- |
| Catalog | `01_catalog/05_catalog_mysql_externalname_service.yaml` | `catalog_rds_endpoint` |
| Carts | `02_cart/02_cart_configmap.yaml` | `cart_configmap_yaml` · Items · us-east-1 |
| Checkout | `03_checkout/02_checkout_configmap.yaml` | `redis://<host>:6379` |
| Orders | `04_orders/02_orders_configmap.yaml` | `<host>:5432` · ordersdb · `orders_sqs_queue_name` |

**Điểm dừng.** RDS và Redis Available, bảng Items Active, queue xuất hiện và association khớp `catalog`, `carts`, `orders`. Association có thể có trước ServiceAccount. Sau khi tạo lại cụm phải kiểm tra lại. Hai đường cấp mật khẩu gồm Terraform ephemeral khi tạo RDS và ASCP khi Pod mount volume.

[Secrets Manager](https://docs.aws.amazon.com/secretsmanager/latest/userguide/create_secret.html) · [Pod Identity association](https://docs.aws.amazon.com/eks/latest/userguide/pod-id-association.html)

### Đọc quy tắc kết nối từ Catalog đến MySQL

![Nguồn là Security Group EKS, đích là RDS MySQL cổng 3306](../../../static/images/5-Workshop/retail-store/catalog-mysql.png)

Trong EC2 → Security Groups, chọn nhóm của RDS MySQL rồi xem Inbound rules. `security_group_id` chỉ nhóm đang nhận quy tắc. `referenced_security_group_id` xác định nhóm nguồn được phép kết nối. Kiểm tra nhóm nguồn có thực sự gắn vào giao diện mạng của node trong lab.

[Kiểm tra dữ liệu giỏ hàng và đơn hàng ở bước 5.7](../5.7-verify/)
