---
title: "Dọn dẹp tài nguyên"
date: 2026-12-20T00:00:00+07:00
weight: 8
chapter: false
pre: " <b> 5.8. </b> "
---

### Vì sao cần gỡ ứng dụng trước?

Khi xóa Ingress, chúng ta vẫn cần controller trong EKS để gỡ Load Balancer. Terraform cũng cần đọc state trên S3 cho đến khi các phần còn lại đã được dọn xong. Vì vậy, chúng ta đi ngược từ bài 05 về bài 01.

![Gỡ Ingress và ALB, dịch vụ dữ liệu, EKS, VPC rồi kiểm tra state trên S3](../../../static/images/5-Workshop/retail-store/guide-cleanup-vi.svg)

> **Chỉ thực hiện sau khi kết thúc demo.** Các lệnh trong phần này xóa tài nguyên. Lưu minh chứng, sao lưu dữ liệu và xác nhận tài khoản, vùng, cụm và từng tài nguyên thuộc lab trước khi tiếp tục. Đọc lại từng kế hoạch trước khi nhập `yes`.

Chạy các lệnh dọn dẹp từ thư mục `05_RetailStore_k8s_manifests_with_Data_Plane`. Tùy chọn `-chdir` chỉ rõ thư mục Terraform cần thao tác ở mỗi bước.

{{< lab-commands "inventory" "Kiểm kê tài nguyên trước khi xóa" >}}

### Bước 1. Gỡ cổng truy cập và ứng dụng

Nếu đã tạo cảnh báo ở 5.7, vào **CloudWatch → Alarms** và xóa riêng retail-ui-unhealthy. Giữ nguyên chủ đề SNS dùng chung.

{{< lab-commands "unalb" "Xóa Ingress của cửa hàng" >}}

Mở **EC2 → Load Balancers** và **Target Groups**. Đợi ALB retail-store-http-ip-mode và nhóm đích của cửa hàng biến mất. Nếu chúng vẫn còn, giữ EKS và NAT hoạt động, kiểm tra Events của Ingress và log controller.

Sau đó, gỡ năm dịch vụ và cấu hình đọc secret. Giữ lại namespace default.

{{< lab-commands "unapp" "Gỡ các thành phần đã triển khai ở bài 05" >}}

### Bước 2. Sao lưu và gỡ các dịch vụ dữ liệu

Trong **RDS → Snapshots → Manual**, tìm `retail-dev-catalog-final-01` và `retail-dev-orders-final-01`. Cấu hình hiện tại yêu cầu tạo snapshot cuối cho cả hai DB.

Nếu tên đã tồn tại, đặt tên mới cho `final_snapshot_identifier` trong file `c6_04` hoặc `c9_03` tương ứng. Chạy lại plan và apply thông thường của bài 04 với `lab.tfvars` để lưu thay đổi trước khi xóa. Dừng nếu có yêu cầu thay thế DB ngoài dự kiến.

Sao lưu riêng dữ liệu cần giữ trong DynamoDB, Redis và SQS. Đọc kế hoạch xóa và kiểm tra phạm vi trước khi xác nhận.

{{< lab-commands "checkdb" "Xem trước những tài nguyên bài 04 sẽ xóa" >}}

{{< lab-commands "undb" "Xóa tài nguyên thuộc bài 04 sau khi kiểm tra" >}}

Kiểm tra hai DB, cache, bảng `Items` và hàng đợi đã được gỡ. Secret retailstore-db-secret-1 được tạo thủ công. Chỉ lên lịch xóa khi không còn dịch vụ nào sử dụng.

### Bước 3. Gỡ add-on rồi xóa cụm EKS

Trong 03 → lab.tfvars, tắt riêng `enable_eks_addons`. Giữ cụm và hai nhóm máy hoạt động cho đến khi Helm gỡ xong các add-on.

{{< lab-commands "unaddons" "Kiểm tra và gỡ add-on" >}}

{{< lab-commands "uneks" "Xem kế hoạch và xóa cụm cùng hai nhóm máy" >}}

Mở **EKS → Clusters** và **EC2 → Instances**. Kiểm tra cụm và các máy của lab đã được gỡ. Rà lại ổ đĩa trong **EC2 → Volumes**.

### Bước 4. Gỡ mạng và kiểm tra Elastic IP

Trước khi gỡ mạng, chọn **VPC → Elastic IPs → Tags**. Ghi lại địa chỉ có hai nhãn Name và Project như trong hình.

![Nhãn dev-nat-eip và retail-store dùng để nhận diện Elastic IP trước khi dọn dẹp](../../../static/images/5-Workshop/retail-store/guide-eip.png)

Đợi các dịch vụ giải phóng giao diện mạng và xác nhận VPC không dùng chung với dự án khác.

{{< lab-commands "unvpc" "Gỡ VPC và các tài nguyên mạng của bài 02" >}}

Quay lại Elastic IPs để xác nhận địa chỉ vừa ghi đã được giải phóng. Kiểm tra thêm NAT gateways và Endpoints.

### Bước 5. Rà lại tài nguyên còn giữ

- Trong S3, giữ bucket khi Terraform còn dùng state. Nếu kết thúc toàn bộ dự án, sao lưu và di chuyển state bài 01 sang backend khác trước khi xử lý bucket và các phiên bản object.
- Trong Billing and Cost Management, kiểm tra lại snapshot, ổ EBS và secret còn giữ. Mở **Cost Explorer** sau khi dữ liệu chi phí cập nhật.

Sau khi gỡ ALB, đường dẫn demo ngừng hoạt động. Chúng ta vẫn có thể xem [kết quả kiểm thử đã lưu](../5.7-Verify/_index.vi.md).
