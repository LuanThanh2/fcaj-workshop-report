---
title: "Triển khai Retail Store"
date: 2026-12-20T00:00:00+07:00
weight: 6
chapter: false
pre: " <b> 5.6. </b> "
---

### Bước 1. Xác định các dịch vụ cần triển khai

Mở Terminal tại `05_RetailStore_k8s_manifests_with_Data_Plane`. Trong trình soạn thảo, xem thư mục con `02_RetailStore_Microservices`. Bốn thư mục đầu chứa các dịch vụ xử lý nghiệp vụ. Thư mục cuối là UI, giao diện mà người mua nhìn thấy.

![Bốn dịch vụ nội bộ và giao diện UI trong bài 05](../../../static/images/5-Workshop/retail-store/guide-apps.png)

Trong 03_ingress, mở file `01_ingress_http_ip_mode.yaml`. Kiểm tra chế độ internet-facing, loại đích ip và cổng HTTP 80. Giới hạn `inbound-cidrs` theo IP được phép truy cập. Giá trị `0.0.0.0/0` mở cho mọi IPv4.

{{< lab-commands "dryrun" "Kiểm tra cấu hình trước khi triển khai" >}}

Xác nhận cụm đích là retail-dev-eksdemo1 và kết quả có server dry run. Chỉ áp dụng các thư mục trong hướng dẫn. Thư mục `04_Verification_Pods` tạo thêm năm Pod vượt số chỗ còn trống của lần thực hành này.

### Bước 2. Khởi động các dịch vụ nội bộ

Trước tiên, chúng ta khai báo cách đọc secret để Catalog và Orders đăng nhập được vào cơ sở dữ liệu. Sau đó khởi chạy hai dịch vụ này cùng Carts.

{{< lab-commands "backendpods" "Tạo SecretProviderClass và chạy Catalog, Carts, Orders" >}}

Đợi cả ba dịch vụ báo successfully rolled out. Kiểm tra hai secret `catalog-db` và `orders-db` đã xuất hiện rồi khởi chạy Checkout để chuyển đơn đến Orders.

{{< lab-commands "checkout" "Kiểm tra tên secret và chạy Checkout" >}}

### Bước 3. Triển khai giao diện cửa hàng

Mở 05_ui → 02_ui_configmap.yaml. Bốn địa chỉ nội bộ trỏ đến Catalog, Carts, Checkout và Orders. UI sẽ gọi các địa chỉ này để lấy dữ liệu hiển thị cho người mua.

{{< lab-commands "ui" "Khởi chạy UI và xem trạng thái năm dịch vụ" >}}

Trong K9s, chọn namespace default và gõ `:deploy`. Đối chiếu cột READY với kết quả kiểm thử dưới đây. Mỗi dòng 1/1 nghĩa là dịch vụ đã có đủ một bản sao sẵn sàng.

![Kết quả từ nhật ký kiểm thử với năm Deployment đều có một Pod sẵn sàng](../../../static/images/5-Workshop/retail-store/guide-ready.png)

### Bước 4. Mở cửa hàng từ trình duyệt

Hiện tại UI chỉ truy cập được trong cụm. Khi chúng ta tạo Ingress, AWS Load Balancer Controller sẽ tạo Application Load Balancer và đăng ký IP của Pod UI. ALB bắt đầu phát sinh phí.

![Trình duyệt gọi ALB qua cổng 80 và ALB chuyển đến IP của Pod UI ở cổng 8080](../../../static/images/5-Workshop/retail-store/guide-ingress.svg)

{{< lab-commands "ingress" "Tạo Ingress và theo dõi cột ADDRESS" >}}

Mở **EC2 → Load Balancers** và chọn retail-store-http-ip-mode. Trong phần Details, kiểm tra loại Application và trạng thái Active.

![Tên Application Load Balancer của Retail Store và trạng thái Active](../../../static/images/5-Workshop/retail-store/guide-alb-status.png)

Vậy yêu cầu đi từ ALB đến giao diện bằng đường nào? Mở **Listeners and rules**. Ở dòng HTTP:80, nhấn vào tên nhóm đích dưới Forward to target group. Trong lần triển khai này, tên nhóm bắt đầu bằng `k8s-default-ui-`.

![Listener HTTP cổng 80 chuyển tiếp yêu cầu đến nhóm đích của UI](../../../static/images/5-Workshop/retail-store/guide-alb-listener.png)

Trong trang nhóm đích, mở **Targets** và kéo xuống Registered targets. Chúng ta thấy một địa chỉ IP của Pod UI, cổng 8080 và trạng thái Healthy.

![Đích đã đăng ký của UI phản hồi kiểm tra sức khỏe ở cổng 8080](../../../static/images/5-Workshop/retail-store/guide-alb-ui-target.png)

Trình duyệt gửi yêu cầu đến cổng 80 của ALB. ALB chuyển yêu cầu đến cổng 8080 của Pod. Khi triển khai lại, hãy đối chiếu cổng và trạng thái vì địa chỉ IP của Pod có thể thay đổi.

Khi cột ADDRESS của Ingress đã có giá trị, lấy địa chỉ của lần triển khai này và mở trên trình duyệt.

{{< lab-commands "url" "Lấy đường dẫn cửa hàng và kiểm tra HTTP 200" >}}

### Bước 5. Xem UI đã kết nối đến đâu

Cuộn xuống cuối trang chủ. Tại cột Tools, chọn **Topology**.

![Vị trí liên kết Topology ở cuối trang](../../../static/images/5-Workshop/retail-store/guide-tools.png)

Trong Application Services, kiểm tra cả bốn nhãn HEALTHY.

![Catalog và Carts đều HEALTHY](../../../static/images/5-Workshop/retail-store/guide-catalog-cart.png) ![Checkout và Orders đều HEALTHY](../../../static/images/5-Workshop/retail-store/guide-checkout-orders.png)

Nếu thiếu địa chỉ, mở **Events** của Ingress và kiểm tra log controller. Nếu target chưa Healthy, kiểm tra cổng 8080 và đường dẫn `/actuator/health/readiness`.

Khi cả bốn dịch vụ đều sẵn sàng, chúng ta [đặt thử một đơn hàng](../5.7-Verify/_index.vi.md).
