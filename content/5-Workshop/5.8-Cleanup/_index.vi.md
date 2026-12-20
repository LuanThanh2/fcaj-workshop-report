---
title: "Dọn lab và kiểm soát chi phí"
date: 2026-12-20T00:00:00+07:00
weight: 8
chapter: false
pre: " <b> 5.8. </b> "
---

### Lập danh sách trước khi gỡ

Chỉ thao tác sau khi quyết định kết thúc demo và xác nhận tài nguyên thuộc về lab. Các lệnh bên dưới chỉ đọc. Lưu bằng chứng, sao lưu dữ liệu cần giữ và kiểm tra đúng tài khoản trước mỗi bước.

```bash
kubectl config current-context
kubectl -n default get ingress,svc,deploy
terraform -chdir="$DATA" state list
terraform -chdir="$EKS" state list
terraform -chdir="$VPC" state list
```

1. **Bài 05.** Gỡ Ingress do lab quản lý trong namespace default. Đợi ALB, listener và target group tương ứng biến mất trong EC2. Giữ controller hoạt động đến khi hoàn thành. Gỡ các manifest ứng dụng đã áp dụng, sau đó hai SecretProviderClass. Giữ lại namespace dùng chung.
2. **Bài 04.** Kiểm tra kế hoạch gỡ bằng `terraform plan -destroy -var-file=lab.tfvars` trong đúng thư mục khi mục tiêu là gỡ toàn bộ state đó. Trước khi chấp thuận, xác nhận tác động tới bảng, hàng đợi, cache và cơ sở dữ liệu. Kiểm tra hai tên final snapshot trong c6 và c9. Nếu tên đã tồn tại, chọn tên duy nhất và xác nhận Terraform ghi nhận cấu hình mới trước khi xóa DB. Không tự xóa snapshot cũ. Secret do người vận hành tạo riêng cần xử lý riêng.
3. **Bài 03.** Khi API EKS còn hoạt động, gỡ các Helm release và add-on do lab sở hữu. Kiểm tra node group, instance, EBS rồi cụm EKS. Nếu dùng cờ thay đổi từng phần, giữ nguyên các cờ khác và đọc plan giữa từng lượt.
4. **Bài 02.** Sau khi DB, ALB và EKS đã giải phóng các ENI, kiểm tra kế hoạch gỡ NAT, Elastic IP, endpoint và mạng riêng của lab. Xác minh NAT đã xóa và địa chỉ đã giải phóng.
5. **Bài 01.** Giữ S3 backend khi các stack còn cần state. Nếu ngừng dùng toàn bộ, lập phương án lưu và di chuyển state trước khi xử lý bucket và các phiên bản.

**Kiểm tra cuối.** Đối chiếu tài nguyên tính phí ở Console, snapshot giữ lại và Cost Explorer khi dữ liệu cập nhật. Dừng EC2 thủ công có thể khiến node group tạo máy thay thế.

[Hướng dẫn gỡ cụm](https://docs.aws.amazon.com/eks/latest/userguide/delete-cluster.html) · [Xóa RDS và snapshot](https://docs.aws.amazon.com/AmazonRDS/latest/UserGuide/USER_DeleteInstance.html)
