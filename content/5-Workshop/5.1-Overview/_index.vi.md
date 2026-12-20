---
title: "Tổng quan về Workshop"
date: 2026-12-20T00:00:00+07:00
weight: 1
chapter: false
pre: " <b> 5.1. </b> "
---

### 1. Giới thiệu tổng quan

Trong workshop này, chúng ta sẽ đưa một cửa hàng trực tuyến lên AWS bằng ứng dụng mẫu Retail Store Sample App. Cửa hàng sử dụng kiến trúc microservices, trong đó mỗi dịch vụ đảm nhiệm một chức năng và có thể triển khai riêng. Chẳng hạn, chúng ta có thể đổi giao diện mà vẫn giữ nguyên phiên bản của dịch vụ lưu đơn hàng.

Khi triển khai, chúng ta cần bảo đảm các dịch vụ có thể tìm thấy nhau và truy cập đúng kho dữ liệu. Kubernetes giúp các dịch vụ kết nối qua tên nội bộ và duy trì số bản sao cần thiết trên một nhóm máy chủ gọi là cụm. Với Amazon Elastic Kubernetes Service (Amazon EKS), AWS vận hành phần điều khiển của cụm để chúng ta tập trung vào việc triển khai và kết nối các dịch vụ.

Chúng ta dùng Terraform để mô tả mạng, cụm EKS và các kho dữ liệu trong các tệp cấu hình. Cách quản lý hạ tầng bằng mã này gọi là Infrastructure as Code (IaC). Nhờ đó, chúng ta có thể xem trước thay đổi và dựng lại môi trường từ cùng một bộ cấu hình.

### 2. Mục tiêu của Workshop

Ở mỗi giai đoạn, chúng ta sẽ kiểm tra kết quả trước khi chuyển sang bước tiếp theo.

- Thiết kế mạng riêng ảo với Amazon Virtual Private Cloud (Amazon VPC) và dùng Terraform để tạo hạ tầng trên AWS.
- Tạo và quản lý cụm EKS, kiểm tra sức chứa của các máy chủ và triển khai năm dịch vụ bằng Kubernetes.
- Cấu hình kết nối và phân quyền để các dịch vụ truy cập đúng kho dữ liệu, gửi thông điệp đến hàng đợi và phục vụ người mua qua trình duyệt.
- Kiểm thử và giám sát bằng một đơn hàng mẫu, nhật ký ứng dụng và các chỉ số phản hồi. Cuối buổi, chúng ta sẽ gỡ tài nguyên theo thứ tự phụ thuộc.

### 3. Giới thiệu ứng dụng Retail Store

Trong danh mục, chúng ta có thể lọc sản phẩm theo nhóm, xem giá và mở trang chi tiết. Chúng ta sẽ chọn chiếc Aqua Ace GT được khoanh đỏ trong hình và theo dõi đơn hàng từ lúc thêm xe vào giỏ đến khi nhận mã xác nhận. Trên giao diện này, Loadout là giỏ hàng.

![Danh mục Retail Store với chiếc Aqua Ace GT được khoanh đỏ, nút Add to Loadout bên dưới và biểu tượng giỏ hàng ở góc trên bên phải](../../../static/images/5-Workshop/retail-store/guide-choose.png)

| Dịch vụ | Thao tác của chúng ta | Công việc của dịch vụ |
| --- | --- | --- |
| UI (giao diện người dùng) | Mở cửa hàng | Hiển thị các trang và gửi yêu cầu đến bốn dịch vụ nội bộ. |
| Catalog | Chọn Aqua Ace GT | Cung cấp tên, giá và mô tả của chiếc xe. |
| Carts | Chọn **Add to Loadout** | Ghi nhận sản phẩm và số lượng trong giỏ. |
| Checkout | Nhập địa chỉ và chọn cách giao hàng | Giữ thông tin giữa các bước và chuyển yêu cầu đặt hàng đến Orders. |
| Orders | Nhấn **Purchase** | Lưu đơn hàng và trả về mã đơn để chúng ta tra cứu. |

### 4. Kiến trúc tổng thể của hệ thống

Trên sơ đồ, chúng ta bắt đầu từ Shopper ở bên trái, đi theo đường liền đến Retail Store UI, rồi tìm nhánh Checkout → Orders. Mũi tên đỏ cho biết sự kiện tạo đơn được gửi đi đâu.

[![Sơ đồ Retail Store trên AWS. Bộ cân bằng tải chuyển yêu cầu đến UI trên EKS. Checkout gọi Orders để ghi đơn vào PostgreSQL và gửi sự kiện đến Amazon SQS.](../../../static/images/2-Proposal/retail-store-overview.svg)](../../../static/images/2-Proposal/retail-store-overview.svg "Mở sơ đồ ở kích thước đầy đủ")

Nhấn vào sơ đồ để phóng to. Các đường nét đứt màu xanh biểu diễn hoạt động quản lý hạ tầng.

1. Lớp mạng (Network Layer). VPC trải trên ba vùng sẵn sàng (Availability Zone) tại Bắc Virginia. Mỗi vùng có một mạng con (subnet) công khai cho bộ cân bằng tải và một mạng con riêng cho các máy chủ ảo Amazon EC2 chạy ứng dụng.
2. Lớp cân bằng tải (Load Balancing Layer). Quy tắc Ingress mô tả cách truy cập cửa hàng từ bên ngoài cụm. Dựa vào quy tắc này, AWS Load Balancer Controller tạo Application Load Balancer (ALB). ALB nhận yêu cầu HTTP ở cổng 80 và chuyển thẳng đến địa chỉ IP của Pod chạy UI ở cổng 8080.
3. Lớp ứng dụng (Application Layer). Pod là đơn vị Kubernetes dùng để chạy container, nơi đóng gói mã ứng dụng và các thư viện cần thiết. Mỗi dịch vụ có một Deployment quản lý các Pod và một Service cung cấp tên truy cập ổn định. Nhờ vậy, UI vẫn gọi được `http://catalog` khi Pod của Catalog đổi địa chỉ IP.
4. Lớp dữ liệu (Data Layer). Catalog đọc thông tin xe từ MySQL. Khi chúng ta thêm xe vào giỏ, Carts cập nhật bảng `Items` trên DynamoDB. Đến bước đặt hàng, UI lấy danh sách sản phẩm từ Carts và chuyển cho Checkout. Checkout lưu phiên đặt hàng trong Redis.
5. Bảo mật và giám sát (Security and Monitoring). Chúng ta dùng EKS Pod Identity để cấp quyền AWS thông qua tài khoản dịch vụ trong Kubernetes. Carts có quyền đọc và ghi bảng `Items`, còn Catalog có quyền lấy thông tin đăng nhập MySQL từ AWS Secrets Manager. Khi mua hàng thử, chúng ta theo dõi số yêu cầu và thời gian phản hồi trên Amazon CloudWatch.

Khi chúng ta nhấn Purchase, Checkout yêu cầu Orders tạo đơn. Orders ghi đơn vào PostgreSQL và gửi sự kiện tạo đơn đến hàng đợi Amazon Simple Queue Service (Amazon SQS). UI yêu cầu Carts làm trống giỏ hàng và hiển thị mã đơn cho chúng ta.

### 5. Các dịch vụ và công nghệ được sử dụng

Chúng ta có thể dùng bảng này để tra cứu vai trò của từng thành phần khi chuyển từ sơ đồ sang bài thực hành.

| Dịch vụ/Công nghệ | Chức năng | Vai trò trong Workshop |
| --- | --- | --- |
| Terraform | Quản lý hạ tầng bằng mã | Tạo VPC, cụm EKS và các dịch vụ dữ liệu. |
| Amazon S3 | Lưu trữ đối tượng | Lưu tệp trạng thái để Terraform theo dõi tài nguyên đã tạo. |
| Amazon VPC | Tổ chức mạng riêng trên AWS | Phân tách mạng con của ALB và các máy chạy ứng dụng. |
| Amazon EC2 | Cung cấp máy chủ ảo | Chạy các Pod của cửa hàng trong mạng con riêng. |
| Amazon EKS | Vận hành phần điều khiển Kubernetes | Quản lý cụm Retail Store cùng hai nhóm máy EC2 On-Demand và Spot. |
| Kubernetes | Quản lý ứng dụng đóng gói trong container | Duy trì các Pod và cung cấp tên nội bộ cho từng dịch vụ. |
| Application Load Balancer (ALB) | Phân phối yêu cầu web | Chuyển yêu cầu từ trình duyệt đến Pod UI. |
| Amazon RDS | Quản lý cơ sở dữ liệu quan hệ | Chạy MySQL cho Catalog và PostgreSQL cho Orders. |
| Amazon DynamoDB | Lưu dữ liệu theo khóa | Lưu sản phẩm và số lượng trong từng giỏ hàng. |
| Amazon ElastiCache for Redis OSS | Lưu dữ liệu trong bộ nhớ | Giữ thông tin phiên đặt hàng của Checkout. |
| Amazon SQS | Lưu và chuyển tiếp thông điệp qua hàng đợi | Nhận sự kiện tạo đơn từ Orders. |
| AWS Identity and Access Management (IAM) | Quản lý danh tính và quyền truy cập | Cấp quyền riêng cho Catalog, Carts và Orders qua EKS Pod Identity. |
| AWS Secrets Manager | Quản lý thông tin đăng nhập | Lưu tên đăng nhập và mật khẩu cơ sở dữ liệu cho Catalog và Orders. |
| Amazon CloudWatch | Theo dõi các chỉ số hoạt động | Hiển thị số yêu cầu, thời gian phản hồi và lỗi máy chủ qua ALB. |

### 6. Kết quả mong đợi

Sau khi triển khai, chúng ta có thể mở cửa hàng bằng địa chỉ của ALB, xem danh mục, thêm một chiếc Aqua Ace GT vào giỏ và hoàn tất đơn thử. Vì cửa hàng dùng HTTP, chúng ta chỉ nhập thông tin giao hàng và thanh toán giả.

Để trả lời câu hỏi đầu bài, chúng ta đối chiếu mã trên trang xác nhận với danh sách đơn mà Orders đọc từ PostgreSQL. Kết quả mong đợi là đúng một đơn trùng mã. Chúng ta kiểm tra riêng giỏ hàng trên DynamoDB để xác nhận số lượng đã trở về 0.

### 7. Nội dung thực hành

Trước khi bắt đầu, chúng ta có thể xem [dự toán chi phí trong Bản đề xuất](../../2-Proposal/_index.vi.md). Các bài dưới đây đi từ việc chuẩn bị môi trường đến khi gỡ cửa hàng.

- [5.2. Chuẩn bị môi trường](../5.2-Setup/_index.vi.md) – Kiểm tra tài khoản AWS, công cụ và mã nguồn.
- [5.3. Tạo S3 backend và VPC](../5.3-Network/_index.vi.md) – Lưu trạng thái Terraform và thiết lập các tuyến mạng.
- [5.4. Tạo cụm Amazon EKS](../5.4-EKS/_index.vi.md) – Kết nối các máy EC2 và kiểm tra số Pod có thể chạy.
- [5.5. Cấu hình dịch vụ dữ liệu](../5.5-Data/_index.vi.md) – Chuẩn bị kho dữ liệu, hàng đợi và quyền truy cập.
- [5.6. Triển khai Retail Store](../5.6-App/_index.vi.md) – Chạy năm dịch vụ và mở cửa hàng qua ALB.
- [5.7. Kiểm thử và đo lường](../5.7-Verify/_index.vi.md) – Đối chiếu mã đơn, đọc nhật ký và xem các chỉ số trên CloudWatch.
- [5.8. Dọn dẹp tài nguyên](../5.8-Cleanup/_index.vi.md) – Gỡ ứng dụng, hạ tầng và rà soát những tài nguyên còn phát sinh phí.
