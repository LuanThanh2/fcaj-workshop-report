---
title: "Workshop"
date: 2026-12-20T00:00:00+07:00
weight: 5
chapter: false
pre: " <b> 5. </b> "
---

## Triển khai ứng dụng theo kiến trúc microservices trên Amazon EKS

Trong workshop này, bạn sẽ dùng Terraform để tạo hạ tầng AWS, triển khai năm dịch vụ của Retail Store trên Amazon EKS và kiểm tra kết nối với các dịch vụ dữ liệu. Cuối cùng, bạn sẽ đặt một đơn thử để kiểm chứng kết quả. Bạn cần biết sử dụng Terminal và có quyền tạo tài nguyên trong tài khoản AWS thực hành.

| Phần | Việc cần hoàn thành |
| --- | --- |
| [5.1 · Tổng quan](5.1-overview/) | Xác định đường đi của yêu cầu và năm dịch vụ. |
| [5.2 · Chuẩn bị](5.2-setup/) | Xác nhận tài khoản, công cụ và dự toán buổi học. |
| [5.3 · S3 và VPC](5.3-network/) | Tách bốn state và kiểm tra route cho các subnet. |
| [5.4 · EKS](5.4-eks/) | Kết nối đúng cụm và đếm chỗ cho Pod. |
| [5.5 · Dữ liệu](5.5-data/) | Liên kết cơ sở dữ liệu, cache, bảng và hàng đợi. |
| [5.6 · Ứng dụng](5.6-app/) | Đưa năm ứng dụng lên cụm và kiểm tra ALB. |
| [5.7 · Kiểm thử](5.7-verify/) | Đối chiếu một đơn thử qua Orders và giỏ hàng. |
| [5.8 · Dọn lab](5.8-cleanup/) | Giải phóng tài nguyên theo thứ tự phụ thuộc. |

**Trước khi bắt đầu**, đọc cả mục 5.8. Nếu chỉ muốn học từ kết quả có sẵn, xem mục 5.7 trước. Việc tạo EKS, NAT, ALB, EC2 và các kho dữ liệu phát sinh chi phí. Môi trường HTTP chỉ dùng dữ liệu giả.

[Kiến trúc và chi phí trong Proposal](../2-proposal/) · [Ứng dụng mẫu của AWS](https://github.com/aws-containers/retail-store-sample-app)

![Retail Store · Aqua Ace GT](../../static/images/5-Workshop/retail-store/home.png)

*Trang chủ chụp trong lần kiểm tra ngày 20/12/2026. Dùng sản phẩm Aqua Ace GT để đối chiếu cùng một giao dịch ở phần 5.7.*
