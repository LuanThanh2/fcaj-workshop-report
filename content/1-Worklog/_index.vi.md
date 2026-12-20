---
title: "Nhật ký công việc"
date: 2026-10-01
weight: 1
chapter: false
pre: " <b> 1. </b> "
---

### Triển khai Retail Store trên Amazon EKS với Terraform

Nhật ký gồm 12 tuần, từ 01/10 đến 19/12/2026. Em bắt đầu với tài khoản AWS, mạng và lưu trữ. Từ những kiến thức này, em dùng Terraform để xây dựng hạ tầng và dùng manifest Kubernetes để triển khai giao diện của ứng dụng bán hàng Retail Store.

Em tổng hợp lại tiến độ từ ghi chú thực hành và mã nguồn dự án. Từ tuần 2, ngày của từng buổi tự học được ước tính theo trình tự thực hiện.

### Nhật ký theo tuần

| Tuần | Thời gian | Nội dung chính |
| :--: | :-- | :-- |
| 1 | 01/10 – 05/10 | [Làm quen với AWS, AWS CLI và Amazon EC2](1.1-Week1/_index.vi.md) |
| 2 | 06/10 – 11/10 | [Xác định tài khoản, vùng và quyền truy cập AWS](1.2-Week2/_index.vi.md) |
| 3 | 12/10 – 18/10 | [Chia subnet và đọc bảng định tuyến trong Amazon VPC](1.3-Week3/_index.vi.md) |
| 4 | 19/10 – 25/10 | [Bảo vệ dữ liệu trên Amazon S3 và tìm hiểu Terraform state](1.4-Week4/_index.vi.md) |
| 5 | 26/10 – 01/11 | [Chọn dịch vụ lưu trữ cho từng bước mua hàng](1.5-Week5/_index.vi.md) |
| 6 | 02/11 – 08/11 | [Từ mã nguồn đến container của Retail Store](1.6-Week6/_index.vi.md) |
| 7 | 09/11 – 15/11 | [Theo dõi đường đi của yêu cầu trong Kubernetes](1.7-Week7/_index.vi.md) |
| 8 | 16/11 – 22/11 | [Thiết kế cụm Amazon EKS cho môi trường thực hành](1.8-Week8/_index.vi.md) |
| 9 | 23/11 – 29/11 | [Tổ chức mã hạ tầng bằng Terraform](1.9-Week9/_index.vi.md) |
| 10 | 30/11 – 06/12 | [Lập kế hoạch triển khai Retail Store theo năm phần](1.10-Week10/_index.vi.md) |
| 11 | 07/12 – 13/12 | [Bài 01–02 · Lưu state trên S3 và triển khai mạng VPC](1.11-Week11/_index.vi.md) |
| 12 | 14/12 – 19/12 | [Bài 03–05 · Dựng EKS, kết nối dữ liệu và triển khai UI](1.12-Week12/_index.vi.md) |

### Tiến độ dự án đến ngày 19/12

| Bài | Kết quả |
| :-- | :-- |
| 01 · S3 | Tách key lưu state cho từng cấu hình Terraform, bật Versioning và khóa state trên S3. |
| 02 · VPC | Tạo ba subnet public và ba subnet private trên ba Availability Zone, bổ sung Gateway Endpoint cho S3 và DynamoDB. |
| 03 · EKS | Dựng cụm với hai nhóm node On-Demand và Spot, cấu hình Pod Identity, AWS Load Balancer Controller và các CSI driver. |
| 04 · Dữ liệu | Chuẩn bị RDS MySQL, RDS PostgreSQL, DynamoDB, ElastiCache cho Redis và SQS. |
| 05 · Retail Store | Khai báo hai SecretProviderClass và triển khai các tài nguyên UI trong namespace `default`. |

### Tài liệu tham khảo

- [Ultimate DevOps Real-World Project Implementation AWS Cloud](https://www.udemy.com/course/aws-eks-kubernetes-karpenter-devops-production/) – Khóa học trên Udemy.
