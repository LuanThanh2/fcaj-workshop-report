---
title: "Worklog Tuần 9"
date: 2026-11-23
weight: 9
chapter: false
pre: " <b> 1.9. </b> "
---

**Tổ chức mã hạ tầng bằng Terraform** · 23/11/2026 – 29/11/2026

### Mục tiêu tuần 9

- Đọc được trình tự từ khai báo Terraform đến thay đổi hạ tầng AWS.
- Tách phần dùng lại khỏi các giá trị phụ thuộc môi trường thực hành.

### Công việc thực hiện trong tuần

| Thứ | Công việc | Ngày bắt đầu | Ngày hoàn thành | Nguồn tài liệu |
| :--: | :-- | :--: | :--: | :-- |
| 2 | **Khởi tạo thư mục làm việc**<br>Xác định phiên bản Terraform, AWS provider và backend trong khối `terraform`. Tìm hiểu những gì `terraform init` chuẩn bị ở mỗi thư mục gốc. | 23/11/2026 | 23/11/2026 | [terraform init](https://developer.hashicorp.com/terraform/cli/commands/init) |
| 3 | **Khai báo và gán biến**<br>So sánh giá trị mặc định trong khối `variable` với cấu hình trong `terraform.tfvars`. Xác định khi nào cần truyền `-var-file=lab.tfvars`. | 24/11/2026 | 24/11/2026 | [Input variables](https://developer.hashicorp.com/terraform/language/values/variables) |
| 4 | **Đọc kế hoạch thay đổi**<br>Phân biệt `validate`, `plan` và `apply`. Đọc các ký hiệu thêm, sửa, thay thế và xóa trước khi chấp nhận thay đổi. | 25/11/2026 | 25/11/2026 | [terraform plan](https://developer.hashicorp.com/terraform/cli/commands/plan) |
| 5 | **Module gốc và module con**<br>Theo dõi một giá trị CIDR đi từ biến ở thư mục gốc đến đầu vào của module VPC. Lần theo chiều ngược lại với `module.vpc.vpc_id`. | 26/11/2026 | 26/11/2026 | [Terraform modules](https://developer.hashicorp.com/terraform/language/modules)<br>[Outputs](https://developer.hashicorp.com/terraform/language/values/outputs) |
| 6 | **State và output**<br>Xét trường hợp state đã có tài nguyên nhưng `terraform output` chưa in giá trị nào. Xác định output nào phải khai báo ở module gốc để phần khác sử dụng. | 27/11/2026 | 27/11/2026 | [Terraform state](https://developer.hashicorp.com/terraform/language/state)<br>[Remote state](https://developer.hashicorp.com/terraform/language/state/remote-state-data) |

### Kết quả đạt được tuần 9

- Em đọc được cấu hình theo các tham chiếu giữa tài nguyên, biến và output. Số thứ tự trong tên tệp giúp em tìm mã, còn Terraform xác định thứ tự tạo từ quan hệ phụ thuộc.
- Em chọn tách cấu hình môi trường và các cờ bật tài nguyên tính phí. Khi đổi tệp biến, em kiểm tra lại kế hoạch để phát hiện tài nguyên có thể bị xóa.
