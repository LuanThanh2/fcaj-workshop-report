---
title: "Bài 03 · EKS và quyền của Pod"
date: 2026-12-20T00:00:00+07:00
weight: 4
chapter: false
pre: " <b> 5.4. </b> "
---

### Cụm và worker node

Trong `terraform.tfvars`, thay `admin_ipv4s` bằng danh sách IPv4 công khai được phép của người quản trị. C7 tự thêm /32. Kiểm tra tên cụm ghép từ bộ phận, môi trường và tên ngắn. `verify.sh` của bài 05 dùng context cố định `retail-dev-eksdemo1`.

Với lab **tạo từ đầu**, bật `enable_eks_cluster`, `enable_ondemand_nodegroup`, `enable_spot_nodegroup` và đặt `spot_desired_size = 3` trong `lab.tfvars`. Tạm để `enable_eks_addons = false` trong lượt đầu để kiểm tra API trước khi cài Helm. **Cụm đã có add-on thì giữ nguyên cờ đang bật** để tránh lên kế hoạch gỡ chúng.

```bash
cd "$EKS" || exit 1
terraform init
terraform fmt -check -recursive
terraform validate
terraform plan -var-file=lab.tfvars
```

Kiểm tra hai nhóm node ở private subnet và các hành động thay thế trước khi nhập yes.

```bash
terraform apply -var-file=lab.tfvars
aws eks update-kubeconfig --region "$AWS_REGION" --name "$CLUSTER" \
  --alias "$CLUSTER" --kubeconfig "$KUBECONFIG"
kubectl config current-context
kubectl get nodes -L eks.amazonaws.com/capacityType
```

EKS Console → Clusters → Compute cần khớp với K9s `:nodes`. Cấu hình demo yêu cầu một On-Demand và ba Spot. Spot có thể thiếu công suất. Khi dùng lại cụm có sẵn, chỉ cập nhật kubeconfig và kiểm tra nếu hạ tầng đã đúng.

### Add-on

Trên cụm vừa tạo, bật lại `enable_eks_addons = true`, giữ nguyên các cờ khác. Đọc plan trước apply.

```bash
terraform plan -var-file=lab.tfvars
terraform apply -var-file=lab.tfvars
kubectl -n kube-system get deploy,ds,pods
kubectl get csidriver
kubectl get nodes -o custom-columns='NAME:.metadata.name,PODS:.status.allocatable.pods'
```

Xác minh CoreDNS, aws-node, kube-proxy, Pod Identity Agent, Load Balancer Controller, EBS CSI và cặp Secrets Store CSI/ASCP. EBS CSI được cài sẵn cho lab. Đơn hàng lưu trong RDS, không có yêu cầu PVC cho năm dịch vụ ở đây.

**Nếu bị kẹt.** `localhost:8080` → kiểm tra context và tệp KUBECONFIG. `no such host` → so endpoint với EKS và kiểm tra DNS. Timeout → kiểm tra mạng và IP /32. Provider trong c12 lấy endpoint và CA từ Terraform, còn K9s đọc kubeconfig. Dùng `kubectl describe pod` và Events để xác định lý do Pending trước khi tăng node.

[Kubeconfig](https://docs.aws.amazon.com/eks/latest/userguide/create-kubeconfig.html) · [EKS Pod Identity](https://docs.aws.amazon.com/eks/latest/userguide/pod-identities.html)

[Kiến trúc EKS và dự toán chi phí](../../2-proposal/) · [Kiểm tra sức chứa Pod](../5.7-verify/)
