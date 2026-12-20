---
title: "Bản đề xuất"
date: 2026-12-20T00:00:00+07:00
weight: 2
chapter: false
pre: " <b> 2. </b> "
---

## Triển khai ứng dụng theo kiến trúc microservices trên Amazon EKS

### 1. Tóm tắt đề xuất

Một cửa hàng trực tuyến thường xuyên thay đổi giao diện và danh mục sản phẩm. Nhóm phát triển cần cập nhật từng dịch vụ mà vẫn giữ nguyên phiên bản của các dịch vụ còn lại. Khi dựng lại môi trường, nhóm vận hành cũng cần bảo đảm từng dịch vụ kết nối đúng cơ sở dữ liệu và có đủ quyền truy cập.

Dự án đề xuất triển khai ứng dụng theo kiến trúc microservices trên Amazon Elastic Kubernetes Service (Amazon EKS). Ứng dụng mẫu [Retail Store của AWS](https://github.com/aws-containers/retail-store-sample-app) gồm năm dịch vụ đảm nhiệm các chức năng của cửa hàng. UI hiển thị giao diện, Catalog cung cấp danh mục sản phẩm, Carts quản lý giỏ hàng, Checkout xử lý các bước đặt hàng và Orders lưu đơn.

Terraform quản lý hạ tầng AWS. Kubernetes quản lý từng dịch vụ trên EKS. Nhóm có thể xem trước thay đổi hạ tầng, triển khai riêng từng dịch vụ và kiểm tra kết nối sau mỗi lần cập nhật.

### 2. Bài toán, mục tiêu và phạm vi

#### Vì sao cần một quy trình triển khai chung?

Khi đổi giao diện, nhóm chỉ cần cập nhật UI. Khi tạo lại cơ sở dữ liệu MySQL, nhóm phải kiểm tra địa chỉ kết nối trong cấu hình Catalog. Nếu Catalog vẫn dùng địa chỉ cũ, trang chủ có thể phản hồi HTTP 200 trong khi khách không xem được sản phẩm. Vì vậy, quy trình triển khai cần xác định rõ thành phần nào thay đổi và cách kiểm tra các dịch vụ liên quan.

#### Mục tiêu và tiêu chí đánh giá

| Mục tiêu | Cách thực hiện | Tiêu chí kiểm tra |
| --- | --- | --- |
| Dựng lại môi trường nhất quán | Quản lý mạng, EKS và các dịch vụ dữ liệu bằng Terraform. | So sánh kế hoạch triển khai với cấu hình và kiểm tra các đầu ra cần thiết. |
| Cập nhật từng dịch vụ | Tách Deployment và Service cho từng microservice. | Thử cập nhật UI và kiểm tra bốn dịch vụ còn lại vẫn giữ nguyên phiên bản. |
| Xác minh hệ thống sau triển khai | Kiểm tra Pod, kết nối nội bộ và giao dịch mẫu. | Năm Deployment sẵn sàng, UI gọi được bốn API và Orders trả về đúng mã đơn thử. |

#### Phạm vi dự án

- Hạ tầng AWS. Dùng Terraform để tạo VPC, cụm Amazon EKS và các dịch vụ dữ liệu tại `us-east-1`.
- Ứng dụng. Triển khai năm dịch vụ của Retail Store trên EKS bằng các tệp cấu hình Kubernetes và image phiên bản `1.3.0` từ Amazon ECR Public.
- Kiểm thử. Kiểm tra truy cập qua Application Load Balancer, kết nối giữa các dịch vụ và quy trình mua hàng từ lúc chọn sản phẩm đến khi xác nhận đơn thử.

### 3. Kiến trúc giải pháp

Khi khách mở cửa hàng, Application Load Balancer (ALB) trong các subnet công khai chuyển yêu cầu đến IP của Pod UI. UI và bốn dịch vụ phía sau chạy trên các node Amazon EKS trong các subnet riêng. Mỗi nhánh ở bên phải sơ đồ cho biết dịch vụ nào đọc hoặc ghi dữ liệu ở đâu.

[![Kiến trúc Retail Store trong VPC trải trên ba vùng sẵn sàng. ALB chuyển yêu cầu đến UI trên EKS. Carts truy cập DynamoDB qua Gateway Endpoint, Catalog dùng MySQL, Checkout dùng Redis và gọi Orders. Orders ghi đơn vào PostgreSQL và gửi sự kiện đến SQS.](../../static/images/2-Proposal/retail-store-overview.svg)](../../static/images/2-Proposal/retail-store-overview.svg "Mở sơ đồ ở kích thước đầy đủ")

Khi khách đặt hàng, Checkout gọi Orders. Orders ghi đơn vào PostgreSQL rồi gửi sự kiện đến Amazon SQS theo mũi tên đỏ nét đứt.

#### 3.1. Kiến trúc ứng dụng

Mỗi dịch vụ có một Deployment để Kubernetes quản lý các Pod và một Service để cung cấp địa chỉ truy cập nội bộ ổn định. UI gọi bốn API qua tên Service. Khi Kubernetes thay thế Pod, địa chỉ IP của Pod có thể thay đổi nhưng tên Service vẫn giữ nguyên.

**Công nghệ và trách nhiệm của từng dịch vụ**

| Dịch vụ | Công nghệ | Trách nhiệm và dữ liệu |
| --- | --- | --- |
| UI | Java, Spring Boot | Hiển thị cửa hàng và gọi bốn API nội bộ qua Kubernetes Service. |
| Catalog | Go, RDS for MySQL | Tra cứu sản phẩm trong cơ sở dữ liệu `catalogdb`. |
| Carts | Java, Spring Boot, DynamoDB | Cập nhật số lượng trong bảng `Items` và tìm giỏ theo mã khách. |
| Checkout | Node.js, NestJS, ElastiCache for Redis OSS | Giữ thông tin phiên giữa các màn hình giao hàng và xác nhận. |
| Orders | Java, Spring Boot, RDS for PostgreSQL, Amazon SQS | Ghi đơn vào `ordersdb`, hỗ trợ tra cứu theo mã và gửi sự kiện để xử lý tiếp. |

Ví dụ khi cập nhật Catalog. Nhóm thay phiên bản image trong Deployment của Catalog và theo dõi trạng thái Pod mới. UI vẫn gọi `http://catalog`. Sau khi Pod sẵn sàng, nhóm kiểm tra lại danh sách sản phẩm để xác nhận cả kết nối đến MySQL.

#### 3.2. Hạ tầng và luồng hoạt động trên AWS

VPC trải trên ba vùng sẵn sàng tại Bắc Virginia. Cấu hình thử nghiệm dùng một máy EC2 On-Demand và ba máy Spot. Hai cơ sở dữ liệu RDS đều chạy Single-AZ.

1. Mở cửa hàng. Trình duyệt gửi HTTP đến Application Load Balancer (ALB) công khai ở cổng 80. AWS Load Balancer Controller đọc Ingress để cấu hình ALB chuyển yêu cầu trực tiếp đến IP của Pod UI ở cổng 8080.
2. Chọn sản phẩm. UI lấy thông tin từ Catalog. Khi khách thêm hàng, Carts ghi vào DynamoDB qua Gateway Endpoint của VPC.
3. Xác nhận thông tin. Checkout lưu phiên trong Redis để khách có thể chuyển qua các bước giao hàng và thanh toán mô phỏng.
4. Đặt hàng. Checkout gọi Orders. Orders ghi đơn vào PostgreSQL và gửi sự kiện đến Amazon SQS. UI hiển thị mã đơn để khách lưu lại.
5. Tra cứu. Người vận hành dùng mã trên màn hình để đối chiếu với Orders API, sau đó kiểm tra lại giỏ hàng và hàng đợi.

Lựa chọn mạng. Các node dùng chung một NAT Gateway tại `us-east-1a` để gọi API công khai của SQS và Secrets Manager. Hai Gateway Endpoint dành cho DynamoDB và S3 định tuyến lưu lượng cùng vùng đến hai dịch vụ này mà không đi qua NAT. Khi NAT gặp sự cố, việc gửi sự kiện hoặc lấy thông tin đăng nhập mới có thể bị gián đoạn.

#### 3.3. Quyền truy cập và bảo vệ dữ liệu

- Quyền ứng dụng. EKS Pod Identity liên kết các ServiceAccount cần truy cập AWS với IAM Role tương ứng. Carts được thao tác trên bảng giỏ hàng. Catalog và Orders được đọc thông tin đăng nhập. Orders có thêm quyền gửi tin đến SQS.
- Thông tin đăng nhập. Terraform dùng `password_wo` khi tạo RDS. Khi Pod khởi động, AWS Secrets and Configuration Provider (ASCP) và Secrets Store CSI Driver đọc một secret dùng chung trong môi trường thử, rồi đồng bộ thành `catalog-db` và `orders-db`.
- Kết nối mạng. Các Security Group đích cho phép kết nối từ Security Group của EKS đến MySQL trên cổng 3306, PostgreSQL trên cổng 5432 và Redis trên cổng 6379.

### 4. Phương án triển khai

Quản lý hạ tầng. Nhóm chia mã Terraform thành bốn phần để tạo nơi lưu trạng thái, mạng VPC, cụm EKS và các dịch vụ dữ liệu. Mỗi phần có một tệp trạng thái riêng trên Amazon S3. Nhóm kiểm tra `terraform plan` trước khi áp dụng thay đổi.

Cấu hình cụm EKS. Hai nhóm máy EC2 chạy trong các subnet riêng. AWS Load Balancer Controller quản lý ALB theo Ingress. Pod Identity Agent và Secrets Store CSI Driver hỗ trợ cấp quyền và cung cấp thông tin đăng nhập cho ứng dụng.

Triển khai ứng dụng. Nhóm đối chiếu địa chỉ cơ sở dữ liệu với đầu ra Terraform, cập nhật ConfigMap, sau đó dùng `kubectl` để áp dụng các manifest Kubernetes. Mỗi dịch vụ có thể được cập nhật riêng bằng manifest tương ứng.

Kiểm tra và bàn giao. Nhóm kiểm tra trạng thái Deployment, đích của ALB và kết nối đến các dịch vụ dữ liệu. Tài liệu bàn giao hướng dẫn cách lặp lại các bước này, chạy thử một giao dịch và dọn tài nguyên.

### 5. Lộ trình và mốc nghiệm thu

| Thời gian | Giai đoạn | Kết quả cần có |
| --- | --- | --- |
| 01/10 – 01/11/2026 | Chuẩn bị | Xác định quyền truy cập AWS, cấu trúc mạng và nơi lưu trạng thái hạ tầng. |
| 02/11 – 06/12 | Thiết kế | Xác định cách năm dịch vụ kết nối với nhau, quyền truy cập và nhu cầu lưu trữ. |
| 07/12 – 13/12 | Xây dựng hạ tầng | Hoàn thành S3, VPC và các subnet cho ứng dụng. |
| 14/12 – 19/12 | Tích hợp | Dựng EKS, kết nối dịch vụ dữ liệu và triển khai UI. |
| 20/12 | Đánh giá | Kiểm tra cả năm Deployment, xác nhận kết nối qua ALB và thử đặt hàng. |

### 6. Dự toán chi phí

Nhóm đề xuất chỉ mở môi trường trong thời gian thử nghiệm. Bảng dưới đây so sánh một phiên bốn giờ với phương án duy trì liên tục 730 giờ tại `us-east-1`. Các con số là dự toán theo cấu hình mẫu.

| Hạng mục | Cơ sở tính | 4 giờ (USD) | 730 giờ (USD) |
| --- | --- | ---: | ---: |
| EKS | Một cụm còn thời hạn hỗ trợ tiêu chuẩn | 0,40 | 73,00 |
| EC2 | Một `t3.small` On-Demand và ba máy Spot | 0,20 | 37,08 |
| EBS | Bốn ổ gốc 20 GiB, giả định gp3 | 0,04 | 6,40 |
| RDS | MySQL `db.t3.micro`, PostgreSQL `db.t4g.micro`, mỗi máy 20 GiB gp3, Single-AZ | 0,16 | 28,69 |
| ElastiCache | Một node Redis OSS `cache.t3.micro` | 0,07 | 12,41 |
| ALB | Một ALB, tải trung bình 0,1 LCU | 0,09 | 17,01 |
| NAT Gateway | Một gateway, xử lý lần lượt 1 GB và 20 GB | 0,23 | 33,75 |
| IPv4 công khai | Giả định ba địa chỉ cho ALB và một cho NAT | 0,08 | 14,60 |
| S3, DynamoDB, SQS, Secrets Manager | Một secret, 0,1 GB trên S3 và 0,1 GB trên DynamoDB, cộng phí yêu cầu | < 0,01 | 0,53 |
| Tổng ước tính | Làm tròn sau khi cộng | 1,27 | 223,48 |

Hai khoản cần theo dõi. Riêng EKS và NAT Gateway chiếm khoảng 48% dự toán 730 giờ. Giảm số máy EC2 vẫn để lại hai khoản này. Sau khi lưu minh chứng và xác định dữ liệu cần giữ, nhóm sẽ dọn tài nguyên theo thứ tự phụ thuộc.

[Giá Spot](https://aws.amazon.com/ec2/spot/pricing/) giả định là 0,010 USD/máy/giờ. Nếu giá tăng 0,005 USD/máy/giờ, ba máy chạy 730 giờ sẽ tốn thêm 10,95 USD. Dự toán chưa tính thuế, ưu đãi, CPU credit vượt mức, truyền dữ liệu giữa các vùng sẵn sàng, lưu lượng Internet đi ra và snapshot giữ lại.

### 7. Rủi ro và phương án giảm thiểu

| Rủi ro | Tác động | Phương án xử lý |
| --- | --- | --- |
| Cấu hình cũ sau khi tạo lại EKS hoặc RDS | Công cụ quản trị có thể trỏ sai cụm, hoặc ứng dụng mất kết nối dữ liệu. | Cập nhật kubeconfig, kiểm tra Pod Identity và đối chiếu ConfigMap với đầu ra Terraform. |
| Máy Spot bị thu hồi khi cụm hết chỗ cho Pod | Mỗi dịch vụ chỉ có một bản sao. Pod thay thế có thể phải chờ. | Dự phòng dung lượng, tăng số bản sao và thử thay thế một node trước khi tăng tải. |
| RDS Single-AZ hoặc Redis một node gặp sự cố | Khách có thể mất phiên hoặc tạm thời không tra được đơn. | Thử khôi phục RDS từ bản sao lưu. Đánh giá RDS Multi-AZ và bản sao Redis. |
| HTTP công khai và hai dịch vụ dùng chung một secret | Dữ liệu thật có thể bị lộ nếu sử dụng cấu hình thử nghiệm. | Chỉ dùng dữ liệu giả. Bổ sung HTTPS và tách tài khoản, secret trước khi mở cho khách hàng. |

### 8. Kết quả triển khai và hướng phát triển

Ngày 20/12/2026, nhóm triển khai năm microservice trên Amazon EKS với một máy EC2 On-Demand và ba máy Spot. Nhóm dùng một đơn hàng thử để kiểm tra sự phối hợp giữa các dịch vụ.

| Tiêu chí | Kết quả ghi nhận |
| --- | --- |
| Khả năng chạy ứng dụng | Cả năm Deployment đều có 1/1 Pod sẵn sàng. Cụm đã đạt giới hạn 35 Pod, gồm 30 Pod hệ thống và 5 Pod ứng dụng. |
| Kết nối qua ALB | Trang chủ trả HTTP 200. Trang `/topology` cho thấy UI kết nối được cả bốn API nội bộ. |
| Tích hợp dữ liệu | Khi truy cập UI qua `kubectl port-forward`, nhóm thêm một sản phẩm vào giỏ. DynamoDB và phiên Checkout trên Redis cùng ghi nhận số lượng 1. Orders API trả đúng một đơn trùng mã xác nhận. |
| Gửi sự kiện | Số tin khả dụng ước tính trên SQS tăng từ 0 lên 1. Nhóm chưa kiểm tra nội dung tin. |

Ưu tiên tiếp theo là kiểm chứng khả năng triển khai lại và cập nhật độc lập. Nhóm cần dựng lại môi trường từ mã cấu hình, dự phòng chỗ cho Pod mới, thử thay phiên bản UI và chạy lại giao dịch qua ALB. Trong lúc cập nhật UI, nhóm sẽ theo dõi lỗi HTTP và đối chiếu phiên bản của bốn dịch vụ còn lại.

#### Đội ngũ thực hiện

| Họ và tên | Email |
| --- | --- |
| Võ Đàm Thành Luân | <thanhluanvodam7@gmail.com> |
| Cao Cự Giang | <tigiang2004@gmail.com> |
