---
title: "Chuẩn bị tài khoản và mã nguồn"
date: 2026-12-20T00:00:00+07:00
weight: 2
chapter: false
pre: " <b> 5.2. </b> "
---

### Dùng một phiên Bash xuyên suốt

Cần bộ mã `devops-on-aws` 01–05 của bài thực hành, Terraform từ 1.12, AWS CLI v2, kubectl tương thích với cụm, jq, curl và Python 3. K9s là tùy chọn. Repository ứng dụng AWS cung cấp mã ứng dụng. Các đường dẫn dưới đây dùng bộ hạ tầng riêng của lab. Đổi `LAB` nếu đặt bản sao ở thư mục khác.

```bash
export AWS_REGION=us-east-1
export LAB="$HOME/Cloud/Workshop/devops-on-aws"
export BOOT="$LAB/01_remote_backend_s3bucket/terraform-manifests"
export VPC="$LAB/02_VPC_terraform_manifests"
export EKS="$LAB/03_EKS_terraform-manifests_with_addons"
export DATA="$LAB/04_AWS_Data_Plane_terraform-manifests"
export APP="$LAB/05_RetailStore_k8s_manifests_with_Data_Plane"
export CLUSTER=retail-dev-eksdemo1
export KUBECONFIG="$HOME/.kube/$CLUSTER.yaml"
terraform version
aws --version
aws sts get-caller-identity
kubectl version --client
for dir in "$BOOT" "$VPC" "$EKS" "$DATA" "$APP"; do
  test -d "$dir" || printf 'Missing directory %s\n' "$dir"
done
for cmd in jq curl python3 bash; do command -v "$cmd"; done
```

Xác nhận tài khoản lab và danh tính có quyền tạo tài nguyên, gán IAM Role và quản lý EKS. Che account ID, ARN và IP khi chụp. Xác minh phiên bản EKS trong `terraform.tfvars` còn được hỗ trợ trong vùng. Nếu bắt đầu ở tài khoản mới, dùng bản sao mã sạch, bỏ state, cache, kế hoạch và thông tin xác thực của lần chạy cũ khỏi bản sao. Giữ nguyên bản gốc.

**Ngân sách.** Kịch bản một On-Demand và ba Spot, tính cả dịch vụ phụ thuộc, ước tính 1,27 USD/4 giờ hoặc 223,48 USD/730 giờ. Giá Spot giả định 0,010 USD/máy/giờ. Thời gian tạo, giữ snapshot và tài nguyên còn chạy ngoài phiên làm tăng chi phí. Bạn có thể dùng [AWS Pricing Calculator](https://calculator.aws/) để ước tính chi phí theo thời gian thực hành.

**Điểm dừng.** Đúng tài khoản, đúng Region, đúng năm thư mục. Các lệnh apply phía sau có thể tính phí. Chỉ xác nhận sau khi đọc lại plan.
