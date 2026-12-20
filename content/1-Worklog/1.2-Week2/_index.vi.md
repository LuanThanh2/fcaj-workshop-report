---
title: "Worklog Tuần 2"
date: 2026-10-06
weight: 2
chapter: false
pre: " <b> 1.2. </b> "
---

**Xác định tài khoản, vùng và quyền truy cập AWS** · 06/10/2026 – 11/10/2026

### Mục tiêu tuần 2

- Kiểm tra tài khoản và vùng đang sử dụng trước khi thực hành trên Fedora.
- Phân biệt quyền của người vận hành với quyền mà một dịch vụ AWS cần khi chạy.

### Công việc thực hiện trong tuần

| Thứ | Công việc | Ngày bắt đầu | Ngày hoàn thành | Nguồn tài liệu |
| :--: | :-- | :--: | :--: | :-- |
| 3 | **Tài khoản đang sử dụng**<br>Đọc kết quả `aws sts get-caller-identity`. Đối chiếu trường `Account` và `Arn` với phiên đăng nhập trên Console. | 06/10/2026 | 06/10/2026 | [get-caller-identity](https://docs.aws.amazon.com/cli/latest/reference/sts/get-caller-identity.html) |
| 4 | **Vùng làm việc**<br>Xem nguồn cấu hình bằng `aws configure list`. So sánh vùng mặc định với vùng được chỉ định qua `--region` khi liệt kê EC2. | 07/10/2026 | 07/10/2026 | [AWS CLI](https://docs.aws.amazon.com/cli/latest/userguide/cli-chap-configure.html) |
| 5 | **IAM Role và chính sách**<br>Đọc một trust policy để tìm bên có thể nhận role. Đối chiếu với `Action` và `Resource` trong chính sách quyền gắn vào role. | 08/10/2026 | 08/10/2026 | [IAM roles](https://docs.aws.amazon.com/IAM/latest/UserGuide/id_roles.html)<br>[IAM policies](https://docs.aws.amazon.com/IAM/latest/UserGuide/access_policies.html) |
| 6 | **Giới hạn của tài khoản thành viên**<br>Tìm hiểu cách AWS Organizations áp dụng SCP. Xét trường hợp một thao tác được IAM cho phép nhưng bị từ chối tại một vùng. | 09/10/2026 | 09/10/2026 | [Service control policies](https://docs.aws.amazon.com/organizations/latest/userguide/orgs_manage_policies_scps.html) |

### Kết quả đạt được tuần 2

- Khi không thấy tài nguyên trên Console, em kiểm tra tài khoản, vùng và bộ lọc trước khi kết luận tài nguyên chưa được tạo.
- Em đã biết tìm riêng hai thông tin trong IAM là bên nào được nhận role và role đó được làm gì. Cách đọc này giúp em phân tích các role của EKS ở những tuần sau.
