---
title: "Worklog Tuần 3"
date: 2026-10-12
weight: 3
chapter: false
pre: " <b> 1.3. </b> "
---

**Chia subnet và đọc bảng định tuyến trong Amazon VPC** · 12/10/2026 – 18/10/2026

### Mục tiêu tuần 3

- Phác thảo mạng cho ứng dụng có giao diện công khai và cơ sở dữ liệu nội bộ.
- Xác định đường đi của gói tin theo địa chỉ đích và bảng định tuyến của subnet.

### Công việc thực hiện trong tuần

| Thứ | Công việc | Ngày bắt đầu | Ngày hoàn thành | Nguồn tài liệu |
| :--: | :-- | :--: | :--: | :-- |
| 2 | **Dải địa chỉ VPC**<br>Lấy `10.0.0.0/16` làm ví dụ. Chia thành các dải `/24` và kiểm tra hai subnet không dùng chung địa chỉ. | 12/10/2026 | 12/10/2026 | [Amazon VPC](https://docs.aws.amazon.com/vpc/latest/userguide/what-is-amazon-vpc.html) |
| 3 | **Bố trí theo Availability Zone**<br>Với mỗi vùng sẵn sàng, ghép một subnet public và một subnet private. Đánh dấu vị trí dự kiến của bộ cân bằng tải và máy chạy ứng dụng. | 13/10/2026 | 13/10/2026 | [Amazon VPC](https://docs.aws.amazon.com/vpc/latest/userguide/what-is-amazon-vpc.html) |
| 4 | **Bảng định tuyến chính**<br>Tìm hiểu subnet sử dụng bảng nào khi chưa có liên kết riêng. Theo dõi tuyến `local` giữa hai địa chỉ thuộc cùng VPC. | 14/10/2026 | 14/10/2026 | [Route tables](https://docs.aws.amazon.com/vpc/latest/userguide/VPC_Route_Tables.html) |
| 5 | **Đường ra Internet**<br>So sánh tuyến mặc định qua Internet Gateway với tuyến qua NAT Gateway. Lần ngược từ NAT về subnet public chứa nó. | 15/10/2026 | 15/10/2026 | [NAT gateways](https://docs.aws.amazon.com/vpc/latest/userguide/vpc-nat-gateway.html)<br>[Route tables](https://docs.aws.amazon.com/vpc/latest/userguide/VPC_Route_Tables.html) |
| 6 | **Kết nối tới cơ sở dữ liệu**<br>Xét một yêu cầu MySQL trên TCP 3306. Xác định nhóm bảo mật nhận kết nối và nhóm bảo mật được tham chiếu làm nguồn. | 16/10/2026 | 16/10/2026 | [Security group rules](https://docs.aws.amazon.com/vpc/latest/userguide/security-group-rules.html) |

### Kết quả đạt được tuần 3

- Em lập được phương án dùng ba cặp subnet trên ba Availability Zone. Cách chia dải này được dùng lại khi viết module VPC ở bài 02.
- Em hiểu vì sao subnet public vẫn có thể liên lạc nội bộ. Bảng định tuyến riêng của nó vẫn có tuyến `local`, còn tuyến mặc định xử lý các đích bên ngoài khi không có tuyến cụ thể hơn.
