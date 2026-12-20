---
title: "Tạo S3 backend và VPC"
date: 2026-12-20T00:00:00+07:00
weight: 3
chapter: false
pre: " <b> 5.3. </b> "
---

### Bước 1. Tìm bucket lưu trạng thái Terraform

Mở Terminal tại `01_remote_backend_s3bucket/terraform-manifests` và xem file `c2-variables.tf`. Hai biến đã có giá trị mặc định là `dev` và `us-east-1`, nên thư mục này không cần thêm file `.tfvars`.

Tiếp theo, chúng ta mở [Amazon S3](https://s3.console.aws.amazon.com/s3/buckets). Trong menu bên trái, chọn **General purpose buckets**. Nhập `tfstate` vào ô Find buckets by name.

![Chọn General purpose buckets và tìm bucket theo tên](../../../static/images/5-Workshop/retail-store/guide-buckets.png)

Đây là nơi Terraform lưu thông tin về hạ tầng đã tạo. Nhờ vậy, ở các bước sau, chúng ta có thể lấy lại mã VPC và danh sách subnet để tạo cụm EKS.

Nếu đã có bucket của bài 01, đối chiếu tên, vùng và đường dẫn state trong `c1-versions.tf`. Kiểm tra kế hoạch trước khi đi tiếp. Nếu Terraform yêu cầu tạo lại bucket hoặc di chuyển state ngoài dự kiến, dừng để kiểm tra cấu hình.

{{< lab-commands "existing" "Kiểm tra bucket đang sử dụng" >}}

<details>
<summary>Nếu bắt đầu từ đầu, mở hướng dẫn tạo bucket mới</summary>

1. Mở 01 → terraform-manifests trên bản sao sạch. Tạm bỏ riêng khối `backend "s3"` trong `c1-versions.tf`. Lần đầu, Terraform lưu state trên máy vì bucket chưa tồn tại.
2. Xem kế hoạch và đối chiếu với tài nguyên trong `c3-s3bucket.tf`.

{{< lab-commands "bucket" "Xem kế hoạch tạo bucket" >}}

3. Khi kế hoạch đúng, tạo bucket và ghi lại tên Terraform trả về. Quay lại ô tìm kiếm trong ảnh trên để tìm đúng bucket.

{{< lab-commands "create" "Tạo bucket và lấy tên" >}}

</details>

### Bước 2. Kiểm tra phiên bản và mã hóa

Nhấn vào tên bucket trong kết quả rồi chọn **Properties**.

1. Tại Bucket Versioning, kiểm tra trạng thái Enabled để có thể tra lại các phiên bản state.
2. Kéo xuống Default encryption. Đọc dòng Encryption type trong khung đỏ. Bucket này dùng SSE-S3.

![Dòng Encryption type cho biết S3 quản lý khóa mã hóa](../../../static/images/5-Workshop/retail-store/guide-encrypt.png)

Tiếp theo, chọn **Permissions → Block public access**. Cả bốn tùy chọn chặn truy cập công khai đều phải bật.

### Bước 3. Đưa state lên S3

Với bucket vừa tạo, sao lưu state cục bộ và kiểm tra đường dẫn đích còn trống. Khôi phục khối backend bên trong `terraform` và thay `YOUR_STATE_BUCKET` bằng tên bucket thật. Chỉ xác nhận sao chép sau khi kiểm tra nguồn và đích.

{{< lab-commands "backend" "Cấu hình backend và chuyển state lần đầu" >}}

Trong **S3 → Objects**, mở bootstrap → dev. Khi thấy `terraform.tfstate`, kiểm tra lại kế hoạch. Kết quả mong đợi là No changes.

Ghi lại tên bucket vừa xác nhận. Chúng ta sẽ dùng chung bucket này cho các thư mục còn lại của Terraform. Mỗi thư mục lưu state tại một `key` riêng.

<details>
<summary>Các bài sau tìm state ở đâu?</summary>

| Bài | Đường dẫn đến state |
| --- | --- |
| 01 | `bootstrap/dev/terraform.tfstate` |
| 02 | `vpc/dev/terraform.tfstate` |
| 03 | `eks/dev/terraform.tfstate` |
| 04 | `retail-persistent-endpoints/dev/terraform.tfstate` |

Từng file chỉ xuất hiện sau khi bài tương ứng đã ghi state. Tùy chọn `use_lockfile` cho phép [Terraform khóa state trên S3](https://developer.hashicorp.com/terraform/language/backend/s3).

</details>

### Bước 4. Tạo VPC và tìm sáu subnet

Trong Terminal, chuyển sang thư mục `02_VPC_terraform_manifests`. Trước khi chạy Terraform, chúng ta kiểm tra lần lượt các file sau.

1. Trong `c1-versions.tf`, đặt `bucket` theo tên đã xác nhận ở bước 3 và giữ `key = "vpc/dev/terraform.tfstate"`.
2. Trong `terraform.tfvars`, kiểm tra `vpc_cidr = "10.0.0.0/16"`. File này đặt `enable_nat_gateway = false` theo mặc định.
3. Trong `lab.tfvars`, kiểm tra `enable_nat_gateway = true`. Khi chạy với `-var-file=lab.tfvars`, Terraform dùng giá trị này để tạo NAT Gateway cho buổi thực hành.
4. Nếu tạo VPC mới, chuyển `imports.tf` ra ngoài thư mục thực hành vì file này tham chiếu một route của VPC cũ.

{{< lab-commands "vpc" "Tạo mạng và lấy VPC ID" >}}

Trong [VPC Console](https://console.aws.amazon.com/vpc/home?region=us-east-1), chọn **Your VPCs → dev-vpc → Resource map**. Ở cột Subnets, mỗi vùng có một subnet công khai và một subnet riêng.

![Ba cặp subnet thuộc us-east-1a, us-east-1b và us-east-1c](../../../static/images/5-Workshop/retail-store/guide-vpc-map.png)

Ảnh được chụp khi mới nối các subnet công khai. Ở bước kế tiếp, chúng ta kiểm tra mạng sau khi đã gắn bảng định tuyến riêng.

### Bước 5. Kiểm tra đường ra Internet

Trong menu bên trái, chọn **Internet gateways**. Tìm dev-igw và kiểm tra trạng thái Attached.

![Internet gateways và trạng thái Attached của dev-igw](../../../static/images/5-Workshop/retail-store/guide-igw2.png)

Chọn **Route tables**. Nhìn cột Explicit subnet associations của hai dòng được khoanh. Mỗi bảng phải liên kết với 3 subnet.

![Hai bảng dev-private-rt và dev-public-rt cùng có ba subnet](../../../static/images/5-Workshop/retail-store/guide-vpc-routes.png)

Chọn **dev-public-rt → Routes**. Dòng `0.0.0.0/0` đi đến Internet Gateway, còn dòng `10.0.0.0/16` vẫn đi theo tuyến local để các subnet liên lạc trong VPC.

![Tuyến mặc định đến Internet Gateway có trạng thái Active](../../../static/images/5-Workshop/retail-store/guide-public-route.png)

Quay lại **dev-private-rt → Routes**. Kiểm tra tuyến mặc định đi đến NAT Gateway. Trong NAT gateways, đợi trạng thái Available. Trong Endpoints, kiểm tra hai Gateway Endpoint của S3 và DynamoDB đều liên kết với bảng riêng.

Khi mạng đã sẵn sàng, chúng ta [tạo cụm EKS](../5.4-EKS/_index.vi.md) trong ba subnet riêng.
