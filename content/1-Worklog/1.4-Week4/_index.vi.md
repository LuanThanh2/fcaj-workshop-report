---
title: "Worklog Tuần 4"
date: 2026-10-19
weight: 4
chapter: false
pre: " <b> 1.4. </b> "
---

**Bảo vệ dữ liệu trên Amazon S3 và tìm hiểu Terraform state** · 19/10/2026 – 25/10/2026

### Mục tiêu tuần 4

- Tìm hiểu cách S3 phân biệt các tệp và lưu các phiên bản của cùng một tệp.
- Chọn cấu hình lưu trạng thái hạ tầng cho các phần của dự án.

### Công việc thực hiện trong tuần

| Thứ | Công việc | Ngày bắt đầu | Ngày hoàn thành | Nguồn tài liệu |
| :--: | :-- | :--: | :--: | :-- |
| 2 | **Bucket và object key**<br>Tách một đường dẫn S3 thành tên bucket và key. So sánh hai tệp `terraform.tfstate` có cùng tên cuối nhưng nằm ở hai tiền tố khác nhau. | 19/10/2026 | 19/10/2026 | [Amazon S3](https://docs.aws.amazon.com/AmazonS3/latest/userguide/Welcome.html) |
| 3 | **Quản lý phiên bản**<br>Theo dõi ví dụ ghi hai lần vào cùng một key. Tìm vị trí xem các version ID trên S3 Console và cách nhận biết phiên bản hiện tại. | 20/10/2026 | 20/10/2026 | [S3 Versioning](https://docs.aws.amazon.com/AmazonS3/latest/userguide/Versioning.html) |
| 4 | **Chặn truy cập công khai**<br>Đọc bốn tùy chọn Block Public Access. Phân biệt các tùy chọn xử lý ACL với các tùy chọn xử lý bucket policy. | 21/10/2026 | 21/10/2026 | [S3 Block Public Access](https://docs.aws.amazon.com/AmazonS3/latest/userguide/access-control-block-public-access.html) |
| 5 | **Mã hóa mặc định**<br>Đối chiếu hai mục Encryption type và Blocked encryption types trên Console. Xác định ý nghĩa của SSE-S3 và SSE-C khi xuất hiện cùng màn hình. | 22/10/2026 | 22/10/2026 | [SSE-S3](https://docs.aws.amazon.com/AmazonS3/latest/userguide/UsingServerSideEncryption.html) |
| 6 | **Khóa state**<br>Phân tích trường hợp hai người cùng chạy `terraform apply` trên một state. Tìm hiểu cách backend S3 dùng `use_lockfile` để điều phối hai lần ghi. | 23/10/2026 | 23/10/2026 | [S3 backend](https://developer.hashicorp.com/terraform/language/backend/s3)<br>[Terraform state](https://developer.hashicorp.com/terraform/language/state) |

### Kết quả đạt được tuần 4

- Em chọn một bucket dùng chung và tách key cho từng phần. Nhờ đó, phần tạo bucket và phần tạo mạng có thể quản lý tài nguyên theo hai state riêng.
- Em phân biệt được hai tình huống cần xử lý. Versioning giúp tìm lại nội dung trước đó, còn khóa state giúp tránh hai tiến trình ghi đồng thời.
