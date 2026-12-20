---
title: "Chuẩn bị môi trường"
date: 2026-12-20T00:00:00+07:00
weight: 2
chapter: false
pre: " <b> 5.2. </b> "
---

Chúng ta sẽ tải mã nguồn, kiểm tra tài khoản AWS và chuẩn bị cấu hình. Trước khi tạo tài nguyên ở bài 5.3, hãy xem [dự toán chi phí](../../2-Proposal/_index.vi.md) và [cách dọn dẹp](../5.8-Cleanup/_index.vi.md).

### Bước 1. Mở cửa sổ dòng lệnh

Các lệnh trong workshop dùng Bash. Chúng ta chọn cách mở phù hợp với hệ điều hành đang dùng.

| Hệ điều hành | Cách bắt đầu |
| --- | --- |
| Windows | Cài [Windows Subsystem for Linux (WSL)](https://learn.microsoft.com/en-us/windows/wsl/install) rồi mở Ubuntu từ menu Start. Tải dự án và cài công cụ trong Ubuntu. |
| macOS | Mở Terminal, gõ `bash` rồi nhấn Enter. |
| Linux | Mở Terminal. Nếu đang dùng shell khác, gõ `bash` để chuyển sang Bash. |

### Bước 2. Tải mã nguồn từ GitHub

Mở [kho mã nguồn của workshop](https://github.com/LuanThanh2/Deploying-a-Microservices-Based-Application-on-Amazon-EKS) và chọn **Code** trên nhánh `main`. Chúng ta chỉ cần chọn một trong hai cách tải dưới đây.

![Menu Code trên GitHub với nút sao chép địa chỉ HTTPS và tùy chọn Download ZIP](../../../static/images/5-Workshop/retail-store/guide-github-download.png)

#### Cách 1. Dùng Git

Nếu đã cài [Git](https://git-scm.com/downloads), mở Terminal tại nơi muốn lưu dự án và chạy hai lệnh sau. Lệnh đầu tải mã nguồn vào thư mục mới có tên `retail-store-eks`. Lệnh sau đưa chúng ta vào thư mục đó.

```bash
git clone https://github.com/LuanThanh2/Deploying-a-Microservices-Based-Application-on-Amazon-EKS.git retail-store-eks
cd retail-store-eks
```

#### Cách 2. Tải file ZIP

Chọn **Download ZIP** như trong hình hoặc [tải trực tiếp bản ZIP của nhánh main](https://github.com/LuanThanh2/Deploying-a-Microservices-Based-Application-on-Amazon-EKS/archive/refs/heads/main.zip). Giải nén, mở thư mục có tên kết thúc bằng `-main` và mở Terminal tại đây. Nếu dùng VS Code, chọn **File → Open Folder** để mở thư mục vừa giải nén, sau đó chọn **Terminal → New Terminal** và dùng Bash.

#### Kiểm tra thư mục vừa mở

Gõ `ls`. Nếu chỉ thấy một thư mục dài kết thúc bằng `-main`, chúng ta cần vào thêm một cấp. Khi mở đúng thư mục, chúng ta sẽ thấy cả năm phần như hình dưới.

![Năm thư mục của dự án từ 01 lưu Terraform state đến 05 triển khai Retail Store](../../../static/images/5-Workshop/retail-store/guide-folders.png)

Các thư mục `01` đến `04` chứa cấu hình Terraform để tạo S3, mạng VPC, cụm EKS và các dịch vụ dữ liệu. Thư mục `05` chứa các file YAML để triển khai năm dịch vụ của cửa hàng. Kubernetes tải các image phiên bản `1.3.0` từ Amazon ECR Public nên chúng ta có thể dùng ngay các manifest trong dự án.

### Bước 3. Cài và kiểm tra công cụ

Nhấn vào tên công cụ để mở hướng dẫn cài đặt. Trên Windows, chọn bản Linux cho môi trường WSL đã mở ở bước 1.

| Công cụ | Dùng trong workshop |
| --- | --- |
| [AWS CLI v2](https://docs.aws.amazon.com/cli/latest/userguide/getting-started-install.html) | Kiểm tra tài khoản và cấu hình kết nối đến EKS. |
| [Terraform](https://developer.hashicorp.com/terraform/install) | Tạo hạ tầng AWS. Bài 03 và 04 yêu cầu phiên bản từ `1.12.0`. |
| [kubectl](https://docs.aws.amazon.com/eks/latest/userguide/install-kubectl.html) | Triển khai và kiểm tra ứng dụng. Chọn phiên bản cùng nhánh với Kubernetes trên EKS hoặc chênh tối đa một phiên bản phụ. |
| [jq](https://jqlang.org/download/) và [curl](https://curl.se/download.html) | Đọc dữ liệu JSON và kiểm tra phản hồi của cửa hàng. |
| [K9s](https://k9scli.io/topics/install/) | Tùy chọn để quan sát các Node và Pod trong cụm. |

```bash
aws --version
terraform version
kubectl version --client
command -v jq curl
```

Ba lệnh đầu hiển thị phiên bản. Lệnh cuối cần trả về đường dẫn của cả `jq` và `curl`.

### Bước 4. Kiểm tra tài khoản và vùng AWS

Đăng nhập [AWS Management Console](https://console.aws.amazon.com/console/home?region=us-east-1) bằng tài khoản thực hành. Mở **Region** ở góc trên bên phải và chọn United States (N. Virginia), mã vùng `us-east-1`.

![Vị trí chọn vùng Bắc Virginia trên AWS Console](../../../static/images/5-Workshop/retail-store/guide-region.png)

Trong Terminal, chúng ta cần [cấu hình thông tin đăng nhập cho AWS CLI](https://docs.aws.amazon.com/cli/latest/userguide/cli-chap-authentication.html). Việc đăng nhập trên trình duyệt chưa cho biết dòng lệnh đang dùng tài khoản nào.

<details>
<summary>Đăng nhập nếu tổ chức sử dụng IAM Identity Center</summary>

Nếu chưa có profile, chạy `aws configure sso` theo [hướng dẫn của AWS](https://docs.aws.amazon.com/cli/latest/userguide/cli-configure-sso.html). Dùng địa chỉ đăng nhập và vùng IAM Identity Center do tổ chức cung cấp. Vùng này có thể khác vùng triển khai EKS.

Trong ví dụ dưới đây, thay `lab` bằng tên profile đã tạo.

```bash
export AWS_PROFILE=lab
aws sso login --profile "$AWS_PROFILE"
```

</details>

Kiểm tra tài khoản đang dùng trong Terminal.

```bash
aws sts get-caller-identity --region us-east-1
```

Đối chiếu `Account` với số tài khoản trên Console và `Arn` với danh tính được cấp. Nếu khác tài khoản, chúng ta kiểm tra lại profile trước khi tiếp tục.

<details>
<summary>Quyền cần có cho các bài tiếp theo</summary>

- Quản lý S3, VPC, EC2, EKS, Elastic Load Balancing, RDS, DynamoDB, ElastiCache, SQS và Secrets Manager.
- Tạo IAM Role, gắn chính sách và chuyển vai trò cho dịch vụ qua `iam:PassRole`.
- Truy cập cụm EKS để triển khai ứng dụng, đọc log và dùng `services/proxy` khi kiểm thử. Nếu Terraform và kubectl dùng hai danh tính khác nhau, cả hai cần được cấp quyền tương ứng.
- Xem chỉ số CloudWatch. Chỉ cần quyền tạo cảnh báo khi thực hiện phần tùy chọn ở bài 5.7.

</details>

### Bước 5. Chuẩn bị file cấu hình

Trong từng thư mục `02`, `03` và `04`, chúng ta sao chép hai file mẫu rồi bỏ đuôi `.example` ở bản sao. Nếu đã có `terraform.tfvars` và `lab.tfvars`, bỏ qua bước sao chép.

![Hai file lab.tfvars.example và terraform.tfvars.example trong thư mục EKS trên GitHub](../../../static/images/5-Workshop/retail-store/guide-github-tfvars.png)

Ở bài 5.3, chúng ta chuẩn bị bucket S3 trong thư mục `01` trước. Thư mục này dùng `terraform apply` không kèm `-var-file`.

Với ba thư mục có `lab.tfvars`, sau khi cấu hình xong từng phần, chúng ta mở Terminal trong thư mục đó và chạy lần lượt ba lệnh sau.

```bash
terraform init
terraform plan -var-file=lab.tfvars
terraform apply -var-file=lab.tfvars
```

Kiểm tra các tài nguyên Terraform sẽ tạo, sửa hoặc xóa trước khi nhập `yes`.

[Tiếp theo · 5.3. Tạo S3 backend và VPC](../5.3-Network/_index.vi.md)
