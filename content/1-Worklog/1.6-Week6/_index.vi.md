---
title: "Worklog Tuần 6"
date: 2026-11-02
weight: 6
chapter: false
pre: " <b> 1.6. </b> "
---

**Từ mã nguồn đến container của Retail Store** · 02/11/2026 – 08/11/2026

### Mục tiêu tuần 6

- Tìm hiểu cách đóng gói một ứng dụng và cách Kubernetes lấy image từ registry.
- Xác định những cấu hình có thể thay đổi khi triển khai cùng một image ở môi trường khác.

### Công việc thực hiện trong tuần

| Thứ | Công việc | Ngày bắt đầu | Ngày hoàn thành | Nguồn tài liệu |
| :--: | :-- | :--: | :--: | :-- |
| 2 | **Vòng đời container**<br>Phân biệt tệp Dockerfile, image được tạo từ tệp đó và tiến trình chạy trong container. Xác định lệnh khởi động ứng dụng. | 02/11/2026 | 02/11/2026 | [Docker](https://docs.docker.com/get-started/docker-overview/) |
| 3 | **Địa chỉ image**<br>Tách địa chỉ image trên Amazon ECR Public thành registry, tên repository và tag. Tìm cách chỉ định phiên bản khi triển khai. | 03/11/2026 | 03/11/2026 | [Amazon ECR Public](https://docs.aws.amazon.com/AmazonECR/latest/public/what-is-ecr.html)<br>[Container images](https://kubernetes.io/docs/concepts/containers/images/) |
| 4 | **Các thành phần Retail Store**<br>Theo dõi một lượt mua hàng từ UI đến Catalog và Carts, sau đó đến Checkout và Orders. Xác định dịch vụ nào nhận yêu cầu từ trình duyệt. | 04/11/2026 | 04/11/2026 | [Retail Store](https://github.com/aws-containers/retail-store-sample-app) |
| 5 | **Biến môi trường**<br>Tìm hiểu cách ứng dụng nhận địa chỉ backend qua biến môi trường. So sánh trường hợp UI dùng dữ liệu mẫu và trường hợp UI gọi Service trong cụm. | 05/11/2026 | 05/11/2026 | [ConfigMap](https://kubernetes.io/docs/concepts/configuration/configmap/)<br>[Retail Store](https://github.com/aws-containers/retail-store-sample-app) |
| 6 | **Điều kiện nhận lưu lượng**<br>Phân biệt thời điểm tiến trình khởi động với thời điểm ứng dụng có thể trả lời yêu cầu. Chọn đường dẫn kiểm tra theo từng dịch vụ. | 06/11/2026 | 06/11/2026 | [Readiness probes](https://kubernetes.io/docs/concepts/configuration/liveness-readiness-startup-probes/) |

### Kết quả đạt được tuần 6

- Em xác định phạm vi thực hành là triển khai các image có sẵn trên ECR Public. Mã nguồn giúp em tra cứu tên biến, cổng và hành vi của ứng dụng.
- Em có thể lần theo một lỗi giao diện từ cấu hình địa chỉ backend đến dịch vụ đang xử lý yêu cầu.
