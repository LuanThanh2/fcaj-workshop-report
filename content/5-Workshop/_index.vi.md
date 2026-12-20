---
title: "Workshop"
date: 2026-12-20T00:00:00+07:00
weight: 5
chapter: false
pre: " <b> 5. </b> "
---

## Triển khai ứng dụng theo kiến trúc microservices trên Amazon EKS

Khi mở cửa hàng, chúng ta thấy danh mục sản phẩm, giỏ hàng và trang thanh toán trên cùng một giao diện. Phía sau giao diện đó, năm dịch vụ phối hợp để xử lý một đơn hàng.

Trong workshop này, chúng ta sẽ triển khai [Retail Store Sample App](https://github.com/aws-containers/retail-store-sample-app) trên Amazon EKS và đặt thử một đơn để kiểm tra kết quả.

### Cửa hàng sau khi triển khai

Mở [Retail Store](http://retail-store-http-ip-mode-1259408925.us-east-1.elb.amazonaws.com/) và chọn **Explore** để xem danh mục sản phẩm.

![Nút Explore trên trang chủ Retail Store](../../static/images/5-Workshop/retail-store/guide-store.png)

Trong phần kiểm thử, chúng ta sẽ chọn chiếc xe Aqua Ace GT, thêm vào giỏ rồi dùng mã xác nhận để tra lại đơn hàng.

> Cửa hàng dùng HTTP. Chúng ta chỉ dùng dữ liệu giả. Sau khi gỡ hạ tầng, có thể xem lại [ảnh và kết quả kiểm thử](5.7-Verify/_index.vi.md).

### Nội dung thực hành

1. [Tìm hiểu kiến trúc và luồng dữ liệu](5.1-Overview/_index.vi.md)
2. [Chuẩn bị tài khoản AWS, công cụ và mã nguồn](5.2-Setup/_index.vi.md)
3. [Lưu trạng thái Terraform trên S3 và tạo mạng VPC](5.3-Network/_index.vi.md)
4. [Tạo cụm EKS và kết nối các máy chủ](5.4-EKS/_index.vi.md)
5. [Chuẩn bị nơi lưu dữ liệu cho từng dịch vụ](5.5-Data/_index.vi.md)
6. [Đưa ứng dụng lên EKS và mở cửa hàng qua ALB](5.6-App/_index.vi.md)
7. [Đặt đơn thử, đọc nhật ký và theo dõi CloudWatch](5.7-Verify/_index.vi.md)
8. [Dọn dẹp tài nguyên](5.8-Cleanup/_index.vi.md)

Ở mỗi bước, chúng ta mở phần **Lệnh thực hành** và chạy lệnh trong thư mục được chỉ dẫn.
