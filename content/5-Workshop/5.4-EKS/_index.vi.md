---
title: "Tạo cụm Amazon EKS"
date: 2026-12-20T00:00:00+07:00
weight: 4
chapter: false
pre: " <b> 5.4. </b> "
---

### Bước 1. Tạo cụm cho Retail Store

Trong phần trước, chúng ta đã chuẩn bị ba subnet riêng. Bây giờ, chúng ta sẽ đặt các máy EC2 chạy ứng dụng vào những subnet này và để Amazon EKS quản lý Kubernetes.

Mở Terminal trong thư mục `03_EKS_terraform-manifests_with_addons`. Chúng ta dùng lại tên bucket ở [bài 5.3](../5.3-Network/_index.vi.md) tại hai vị trí vì Terraform vừa lưu state của EKS, vừa đọc thông tin mạng của VPC.

| File | Nội dung cần kiểm tra |
| --- | --- |
| `c1_versions.tf` | Đặt `bucket` cho backend của EKS. Giữ `key = "eks/dev/terraform.tfstate"`. |
| `c3_remote-state.tf` | Đặt cùng tên `bucket` để đọc state của VPC. Giữ nguyên đường dẫn bắt đầu bằng `vpc/`. |
| `terraform.tfvars` | Thay IP mẫu trong `admin_ipv4s` bằng IPv4 công khai của máy quản trị. File `c7_eks_cluster.tf` tự thêm `/32`. Đối chiếu `cluster_version` với [các phiên bản EKS được hỗ trợ](https://docs.aws.amazon.com/eks/latest/userguide/kubernetes-versions.html) tại `us-east-1`. |
| `lab.tfvars` | Với cụm mới, bật cụm và hai nhóm máy, đặt `spot_desired_size = 3` và đổi `enable_eks_addons` từ `true` trong mẫu sang `false`. Chúng ta sẽ bật lại ở bước 4 sau khi kết nối được với cụm. |

> Nếu cụm đã có add-on, giữ `enable_eks_addons = true` để tránh gỡ các thành phần đang dùng.

{{< lab-commands "eks" "Cấu hình và tạo cụm mới cùng hai nhóm máy" >}}

### Bước 2. Kiểm tra cụm trên AWS Console

Mở [Amazon EKS](https://console.aws.amazon.com/eks/home?region=us-east-1#/clusters) → **Clusters** và chọn retail-dev-eksdemo1. Trong Cluster info, đợi Status chuyển sang Active.

![Tên cụm retail-dev-eksdemo1 và trạng thái Active](../../../static/images/5-Workshop/retail-store/guide-eks-active.png)

Active cho biết bộ phận điều khiển Kubernetes đã sẵn sàng. Để biết cụm đã dùng đúng mạng chưa, mở **Networking** trong trang thông tin cụm.

![Vị trí VPC, ba Subnets và Cluster security group trên trang thông tin EKS](../../../static/images/5-Workshop/retail-store/guide-eks-net.png)

Đối chiếu VPC và ba Subnets với kết quả ở 5.3. Ghi lại Cluster security group của cụm hiện tại. Chúng ta sẽ dùng thông tin này để kiểm tra quyền kết nối đến MySQL. ID có thể thay đổi khi tạo lại cụm.

### Bước 3. Xem các máy chạy ứng dụng

Trước khi xem danh sách máy, nhìn hai ô Cluster health và Node health issues. Số 0 trong ảnh là số sự cố EKS ghi nhận tại thời điểm chụp.

![Cụm và node đều không có sự cố được EKS báo cáo tại thời điểm chụp](../../../static/images/5-Workshop/retail-store/guide-node-health.png)

Để xem số máy thực tế, chọn **Compute → Node groups**. Nhóm On-Demand duy trì một máy. Nhóm Spot yêu cầu ba máy và có thể thay đổi trong khoảng một đến năm. Giới hạn này chưa tự động tăng số máy theo lượng truy cập.

Lệnh dưới đây chọn `retail-dev-eksdemo1` làm cụm hiện tại của kubectl. Kiểm tra tên cụm trước khi triển khai.

{{< lab-commands "context" "Kết nối kubectl và xem loại máy của từng node" >}}

Mở K9s, gõ `:nodes` và nhấn **Enter**. Khi đủ công suất, chúng ta sẽ thấy 4 node Ready. Nếu cụm vừa được tạo lại, cập nhật kubeconfig để K9s nhận đúng địa chỉ mới.

### Bước 4. Cài add-on và kiểm tra chỗ trống cho Pod

Trong 03 → lab.tfvars, bật `enable_eks_addons = true`. Sau khi xem kế hoạch và áp dụng, mở K9s, chọn namespace kube-system rồi gõ `:pods`.

{{< lab-commands "addons" "Cài add-on và kiểm tra sức chứa của cụm" >}}

- CoreDNS, aws-node và kube-proxy giúp các Pod tìm và kết nối với nhau.
- AWS Load Balancer Controller tạo cổng truy cập web khi chúng ta triển khai Ingress.
- Pod Identity Agent, Secrets Store CSI Driver và ASCP giúp ứng dụng lấy thông tin đăng nhập. EBS CSI hỗ trợ gắn ổ đĩa cho Pod.

Bốn máy có đủ chỗ cho cửa hàng không? Trong lần thực hành, tổng giới hạn của bốn máy là 35 Pod. Các thành phần hệ thống đã chiếm 30 chỗ.

![Trong 35 chỗ, 30 dành cho Pod hệ thống và 5 còn lại đủ cho năm dịch vụ](../../../static/images/5-Workshop/retail-store/guide-pods-vi.svg)

Chúng ta còn vừa đủ 5 chỗ để mỗi dịch vụ chạy một Pod. Nếu Pod ở trạng thái Pending, mở **Events** để kiểm tra giới hạn Pod, CPU và bộ nhớ trên từng máy.

[Tiếp theo, chuẩn bị dữ liệu cho cửa hàng](../5.5-Data/_index.vi.md).
