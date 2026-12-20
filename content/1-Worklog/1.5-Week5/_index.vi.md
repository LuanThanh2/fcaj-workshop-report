---
title: "Worklog Tuần 5"
date: 2026-10-26
weight: 5
chapter: false
pre: " <b> 1.5. </b> "
---

**Chọn dịch vụ lưu trữ cho từng bước mua hàng** · 26/10/2026 – 01/11/2026

### Mục tiêu tuần 5

- Phân tích dữ liệu cần đọc hoặc ghi khi khách xem sản phẩm, thêm vào giỏ và đặt hàng.
- Xác định cách ứng dụng truy cập từng dịch vụ và nơi giữ thông tin đăng nhập.

### Công việc thực hiện trong tuần

| Thứ | Công việc | Ngày bắt đầu | Ngày hoàn thành | Nguồn tài liệu |
| :--: | :-- | :--: | :--: | :-- |
| 2 | **Cơ sở dữ liệu quan hệ**<br>So sánh dữ liệu sản phẩm với đơn hàng và các dòng chi tiết. Tìm hiểu cách đặt RDS trong subnet private và vai trò của DB subnet group. | 26/10/2026 | 26/10/2026 | [RDS in a VPC](https://docs.aws.amazon.com/AmazonRDS/latest/UserGuide/USER_VPC.WorkingWithRDSInstanceinaVPC.html) |
| 3 | **Giỏ hàng**<br>Xét hai thao tác trên cùng giỏ hàng, cập nhật một sản phẩm và liệt kê toàn bộ sản phẩm của khách. Tìm hiểu khóa chính và chỉ mục phụ của DynamoDB. | 27/10/2026 | 27/10/2026 | [DynamoDB](https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/HowItWorks.CoreComponents.html) |
| 4 | **Phiên thanh toán**<br>Ghi lại dữ liệu cần giữ giữa các màn hình nhập địa chỉ, chọn giao hàng và xác nhận. Tìm hiểu cách lưu phiên theo mã khách trong Redis. | 28/10/2026 | 28/10/2026 | [ElastiCache](https://docs.aws.amazon.com/AmazonElastiCache/latest/dg/WhatIs.html) |
| 5 | **Thông báo đơn hàng**<br>Theo dõi một ví dụ từ lúc dịch vụ gửi sự kiện đến khi hàng đợi nhận tin. Phân biệt bản ghi đơn hàng với tin nhắn trên SQS. | 29/10/2026 | 29/10/2026 | [Amazon SQS](https://docs.aws.amazon.com/AWSSimpleQueueService/latest/SQSDeveloperGuide/welcome.html) |
| 6 | **Thông tin đăng nhập**<br>So sánh cách ứng dụng dùng tên đăng nhập và mật khẩu khi kết nối RDS với cách SDK dùng quyền IAM để gọi DynamoDB và SQS. | 30/10/2026 | 30/10/2026 | [Secrets Manager](https://docs.aws.amazon.com/secretsmanager/latest/userguide/intro.html)<br>[IAM roles](https://docs.aws.amazon.com/IAM/latest/UserGuide/id_roles.html) |

### Kết quả đạt được tuần 5

- Em lập được bảng đối chiếu giữa dữ liệu và dịch vụ AWS. Danh mục và đơn hàng phù hợp với mô hình quan hệ, còn giỏ hàng cần tra cứu nhanh theo khách.
- Em chọn hai dấu hiệu để kiểm tra sau khi đặt hàng là mã đơn được lưu và số tin trong hàng đợi thay đổi. Chỉ xem giao diện xác nhận sẽ bỏ sót bước gửi sự kiện.
