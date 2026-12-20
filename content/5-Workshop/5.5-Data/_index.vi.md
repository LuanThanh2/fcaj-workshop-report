---
title: "Cấu hình dịch vụ dữ liệu"
date: 2026-12-20T00:00:00+07:00
weight: 5
chapter: false
pre: " <b> 5.5. </b> "
---

### Bước 1. Chuẩn bị thông tin đăng nhập

Chúng ta cần hai cơ sở dữ liệu. Catalog đọc danh mục sản phẩm từ MySQL, còn Orders lưu đơn hàng vào PostgreSQL. Trong bài thực hành, hai dịch vụ dùng chung một secret.

1. Mở [AWS Secrets Manager](https://console.aws.amazon.com/secretsmanager/home?region=us-east-1) ở Bắc Virginia. Chọn **Store a new secret → Other type of secret**.
2. Trong Key/value pairs, thêm hai khóa `username` và `password`. Đặt tên đăng nhập theo `local.catalog_db_username` trong file `c6_03` của bài 04. Tạo mật khẩu ngẫu nhiên hợp lệ cho cả hai hệ quản trị.
3. Chọn **Next**, đặt tên retailstore-db-secret-1 rồi chọn **Store**. Nếu secret đã có, kiểm tra tên và hai khóa trước khi dùng lại. Giữ kín giá trị khi chụp ảnh.

### Vì sao chúng ta cần secret ở hai thời điểm?

![Terraform dùng secret khi tạo RDS. ASCP và CSI cung cấp thông tin đăng nhập khi Pod khởi động](../../../static/images/5-Workshop/retail-store/guide-secret-vi.svg)

- Khi tạo cơ sở dữ liệu, Terraform đọc mật khẩu tạm thời và truyền cho RDS qua `password_wo`.
- Khi ứng dụng khởi động, ASCP dùng quyền của từng dịch vụ để đọc secret. Khi Pod gắn volume, CSI Driver đồng bộ thông tin vào `catalog-db` và `orders-db`.

### Bước 2. Tạo các kho dữ liệu

Mở Terminal trong thư mục `04_AWS_Data_Plane_terraform-manifests`. Dùng tên bucket đã xác nhận ở [bài 5.3](../5.3-Network/_index.vi.md) để Terraform đọc đúng VPC và cụm EKS vừa tạo.

| File | Nội dung cần kiểm tra |
| --- | --- |
| `c1_versions.tf` | Đặt `bucket` cho state của phần dữ liệu. Giữ `key = "retail-persistent-endpoints/dev/terraform.tfstate"`. |
| `c4_datasources_and_locals.tf` | Đặt `state_bucket` bằng cùng tên bucket. Hai file `c3_01_vpc_remote_state.tf` và `c3_02_eks_remote_state.tf` dùng giá trị này để đọc state VPC và EKS. |
| `terraform.tfvars` | Đối chiếu `aws_region`, `environment_name` và `business_division` với cấu hình EKS. Trong bài này, các giá trị lần lượt là `us-east-1`, `dev` và `retail`. |
| `lab.tfvars` | Kiểm tra năm tùy chọn trong mẫu đều là `true` để tạo MySQL, DynamoDB, Redis, PostgreSQL và SQS. |

Khi xem kế hoạch, kiểm tra hai DB đều dùng Single-AZ, mỗi DB có 20 GiB, đã tắt truy cập công khai và tên tài nguyên chưa thuộc môi trường khác.

{{< lab-commands "stores" "Xem cấu hình và kế hoạch tạo các kho dữ liệu" >}}

{{< lab-commands "roles" "Áp dụng kế hoạch và xem các liên kết Pod Identity" >}}

#### Kiểm tra hai cơ sở dữ liệu trên Amazon RDS

Trên AWS Console, mở **Aurora and RDS → Databases**. Tìm mydb3 của Catalog và orders-postgres-db của Orders. Khi cả hai dòng đều hiện Available, chúng ta có thể kiểm tra cấu hình kết nối.

![Hai DB của Retail Store trong danh sách Databases với trạng thái Available](../../../static/images/5-Workshop/retail-store/guide-rds-instances.png)

Chọn **mydb3 → Connectivity & security**. Trong Connect using, chọn Endpoints rồi mở Additional configurations. Kiểm tra DB thuộc dev-vpc và dòng Publicly accessible hiển thị No.

![MySQL thuộc VPC của bài thực hành và không cho truy cập công khai](../../../static/images/5-Workshop/retail-store/guide-rds-private.png)

Làm tương tự với orders-postgres-db. Cả hai dịch vụ đều kết nối từ bên trong VPC.

#### Tìm bảng giỏ hàng trên DynamoDB

Mở **DynamoDB → Tables**, chọn dòng Items. Cột Status hiển thị Active và cột Partition key hiển thị id (S). Chữ S cho biết khóa này có kiểu chuỗi.

![Vị trí Tables và dòng Items có khóa phân vùng id](../../../static/images/5-Workshop/retail-store/guide-dynamodb-items.png)

Mở **Indexes**, kéo xuống Global secondary indexes và tìm idx_global_customerId. Chỉ mục này giúp Carts tìm các sản phẩm trong giỏ theo mã khách hàng.

![Chỉ mục idx_global_customerId đang Active với khóa phân vùng customerId](../../../static/images/5-Workshop/retail-store/guide-dynamodb-gsi.png)

#### Kiểm tra phiên mua hàng và hàng đợi

- Trong ElastiCache, tìm retail-dev-checkout-redis. Đợi node Redis OSS chuyển sang Available trước khi chạy Checkout.
- Trong **SQS → Queues**, tìm retail-dev-orders-queue ở Bắc Virginia. Chúng ta sẽ quay lại hàng đợi này sau khi đặt đơn thử.

### Bước 3. Kiểm tra quyền kết nối từ EKS

Trong **EC2 → Security Groups**, chọn retail-dev-rds-mysql-sg rồi mở **Inbound rules**. Tìm dòng TCP 3306. Cột Source phải trùng với Cluster security group đã ghi ở [bước 5.4](../5.4-EKS/_index.vi.md).

Điều này cho phép máy chạy Catalog kết nối tới MySQL. Kiểm tra tương tự với PostgreSQL 5432 và Redis 6379.

Tiếp theo, mở **EKS → Clusters → retail-dev-eksdemo1 → Access**. Trong Pod Identity associations, tìm `catalog`, `carts` và `orders` thuộc namespace `default`. Chúng ta có thể tạo các liên kết IAM trước khi triển khai Pod.

### Bước 4. Chỉ cho từng dịch vụ biết nơi lưu dữ liệu

Ví dụ, khi khách thêm một chiếc xe vào giỏ, Carts cần tìm đúng bảng Items. Hình dưới là kết quả chúng ta sẽ thấy trên trang Topology sau khi ứng dụng chạy.

![Carts dùng DynamoDB và bảng Items trong lần triển khai thử](../../../static/images/5-Workshop/retail-store/guide-cart-table.png)

{{< lab-commands "config" "Lấy địa chỉ kết nối và tên tài nguyên từ Terraform" >}}

Mở 05 → 02_RetailStore_Microservices, đối chiếu với kết quả vừa lấy và cập nhật bốn thư mục sau.

<details>
<summary>Các trường cần điền trong từng file cấu hình</summary>

| File | Giá trị cần dùng |
| --- | --- |
| `01_catalog/05_catalog_mysql_externalname_service.yaml` | `spec.externalName` là hostname của MySQL, bỏ phần cổng. Catalog gọi `catalog-mysql:3306`. |
| `02_cart/02_cart_configmap.yaml` | Theo `cart_configmap_yaml`, dùng `Items`, vùng `us-east-1`, tắt tạo bảng và để trống endpoint. |
| `03_checkout/02_checkout_configmap.yaml` | `RETAIL_CHECKOUT_PERSISTENCE_REDIS_URL` theo dạng `redis://HOST:6379`. |
| `04_orders/02_orders_configmap.yaml` | Endpoint PostgreSQL gồm `:5432`, DB `ordersdb` và tên hàng đợi cho `RETAIL_ORDERS_MESSAGING_SQS_TOPIC`. |

</details>

Nếu vừa tạo lại cơ sở dữ liệu, lấy địa chỉ mới trước khi [triển khai ứng dụng](../5.6-App/_index.vi.md).
