---
title: "Kiểm thử và đo lường"
date: 2026-12-20T00:00:00+07:00
weight: 7
chapter: false
pre: " <b> 5.7. </b> "
---

### Bước 1. Kiểm tra cửa hàng trước khi đặt hàng

Trong thư mục `05`, kiểm tra năm Deployment. Mở địa chỉ cửa hàng ở bài 5.6 và thêm `/topology` vào cuối đường dẫn để xem trạng thái bốn dịch vụ nội bộ.

{{< lab-commands "verify" "Xem các Deployment và số sản phẩm" >}}

Trong lần kiểm thử ngày 20/12/2026, trang chủ trả về HTTP 200, danh mục có 12 sản phẩm và [Topology](http://retail-store-http-ip-mode-1259408925.us-east-1.elb.amazonaws.com/topology) ghi nhận 4/4 dịch vụ HEALTHY.

Trước khi đặt hàng, mở **Amazon SQS → Queues → retail-dev-orders-queue**. Ghi lại số tin đang chờ để so sánh sau khi xác nhận.

{{< lab-commands "sqs" "Đọc số tin đang chờ trên SQS" >}}

### Bước 2. Chọn sản phẩm và thêm vào giỏ

Mở [Retail Store](http://retail-store-http-ip-mode-1259408925.us-east-1.elb.amazonaws.com/) trong một cửa sổ riêng, chọn **Explore** rồi nhấn vào ảnh chiếc xe Aqua Ace GT.

![Vị trí chọn Aqua Ace GT trong danh mục](../../../static/images/5-Workshop/retail-store/guide-choose.png)

Giữ Quantity ở mức 1, chọn **Add to Loadout** một lần rồi mở biểu tượng giỏ hàng ở góc trên bên phải.

![Số lượng, nút Add to Loadout và biểu tượng giỏ hàng trước khi thêm sản phẩm](../../../static/images/5-Workshop/retail-store/guide-add.png)

Loadout là giỏ hàng của cửa hàng này. Tại đây, chúng ta cần thấy đúng tên xe và số lượng vừa chọn.

Để đối chiếu với giỏ trên web, mở **DynamoDB → Tables → Items**. Trong tab Indexes, kiểm tra lại tên chỉ mục ở phần 5.5 rồi chọn **Explore table items** ở góc trên bên phải.

![Tab Indexes và nút Explore table items của bảng Items](../../../static/images/5-Workshop/retail-store/guide-dynamodb-query.png)

Nếu có mã khách thử, chọn **Query**, chọn chỉ mục `idx_global_customerId` và nhập đúng `customerId` của phiên này. Kiểm tra số lượng của sản phẩm vừa thêm. Chúng ta chỉ cần xem dữ liệu của giỏ thử.

### Bước 3. Xác nhận đơn hàng

1. Quay lại giỏ hàng, chọn **Start Equipment Requisition** để bắt đầu thanh toán.
2. Nhập địa chỉ giả, chọn phương thức giao hàng và kiểm tra lại sản phẩm. Chỉ dùng dữ liệu thanh toán thử nghiệm.
3. Chọn **Purchase** một lần. Lưu mã đơn hàng trên trang xác nhận.

> Nếu trang phản hồi chậm, kiểm tra đơn và log trước khi thử lại để tránh đặt trùng.

### Bước 4. Đối chiếu mã đơn với Orders

Trong môi trường thực hành riêng, nhập đầy đủ mã vừa nhận vào lệnh tra cứu. Thao tác này cần quyền `services/proxy` và đọc danh sách đơn trước khi lọc theo mã.

{{< lab-commands "order" "Tra mã đơn qua Orders API" >}}

Hình dưới đây cho thấy kết quả tra cứu đơn hàng và số sản phẩm còn lại trong giỏ.

![Orders tìm thấy một đơn trùng mã và số lượng trong giỏ trở về 0](../../../static/images/5-Workshop/retail-store/guide-result.png)

- Dòng trên cho biết Orders tìm thấy đúng 1 đơn có mã trùng khớp.
- Dòng dưới cho biết số lượng trong giỏ trên DynamoDB đã về 0.

Trước đó, giỏ hàng và phiên Checkout đọc từ Redis đều có một sản phẩm. Kiểm tra lại SQS như bước 1. Trong lần thử, số tin chờ tăng từ 0 lên 1. Đây là [số liệu ước tính](https://docs.aws.amazon.com/AWSSimpleQueueService/latest/APIReference/API_GetQueueAttributes.html). Để biết sự kiện cụ thể đã được xử lý hay chưa, cần đối chiếu thêm với bên nhận.

<details>
<summary>Kiểm thử nội bộ qua giao diện của cụm</summary>

Nhóm đã thử giao dịch qua cổng chuyển tiếp tới Service UI. Để làm lại, mở Terminal thứ hai có cùng kubeconfig, chạy lệnh bên dưới rồi dùng `http://127.0.0.1:8080/` từ đầu đến cuối phiên. Nhấn **Ctrl+C** để kết thúc. Hãy đo phản hồi của ALB riêng ở bước 5.

{{< lab-commands "forward" "Mở cổng tạm đến UI khi thử nội bộ" >}}

</details>

### Bước 5. Đọc log và đo thời gian phản hồi

Trong K9s, chọn namespace default, gõ `:pods`, chọn Pod checkout và nhấn **l** để mở log. Đối chiếu với orders trong cùng khoảng thời gian. Nếu chưa thấy đơn, kiểm tra kết nối PostgreSQL và các lỗi gửi sự kiện đến SQS.

{{< lab-commands "logs" "Đọc log và sự kiện trong 10 phút gần nhất" >}}

Bây giờ, chúng ta đo thời gian tải trang chủ qua ALB. Gửi năm yêu cầu liên tiếp, mỗi lần cách nhau một giây.

{{< lab-commands "latency" "Đo năm lần từ máy thực hành" >}}

![Năm lần gọi qua ALB mất 837, 872, 824, 766 và 766 mili giây](../../../static/images/5-Workshop/retail-store/guide-latency-vi.svg)

Cả năm lần đều trả HTTP 200. Trung vị là 824 ms. Số đo từ máy khách bao gồm cả thời gian kết nối và tải phản hồi. Năm lần gọi này chỉ mô tả buổi thử.

### Bước 6. Theo dõi trên CloudWatch

Sau khi kiểm tra cửa hàng trên trình duyệt, chúng ta sẽ xem ALB đã nhận bao nhiêu yêu cầu trong mỗi phút.

Trong CloudWatch, mở **Metrics → Classic metrics**. Tại tab Browse, chọn ApplicationELB.

![Mở Classic metrics và chọn ApplicationELB trong tab Browse](../../../static/images/5-Workshop/retail-store/guide-cw-browse.png)

Chọn **Per AppELB Metrics**. Trong cột LoadBalancer, tìm dòng chứa `retail-store-http-ip-mode` và đánh dấu RequestCount.

![Chọn RequestCount của ALB phục vụ Retail Store](../../../static/images/5-Workshop/retail-store/guide-cw-alb.png)

Mở **Graphed metrics**. Đặt Statistic là Sum, Period là 1 minute và chọn khoảng thời gian cần xem. Mỗi điểm trên biểu đồ là tổng số yêu cầu trong một phút.

![Biểu đồ RequestCount của ALB với thống kê Sum theo từng phút và đỉnh 13 yêu cầu](../../../static/images/5-Workshop/retail-store/guide-cw-requests.png)

Trong khung ba giờ trên ảnh, phút có nhiều yêu cầu nhất là 08:11 UTC, tức 15:11 giờ Việt Nam ngày 20/12/2026, với 13 yêu cầu. Biểu đồ tính toàn bộ lưu lượng qua ALB trong khoảng đó, bao gồm cả các yêu cầu khác ngoài năm lần đo ở bước 5.

Để kiểm tra thêm thời gian phản hồi hoặc lỗi của ứng dụng, chúng ta chọn chỉ số tương ứng trong cùng danh sách.

| Cần biết | Chỉ số | Thống kê |
| --- | --- | --- |
| ALB đã chuyển bao nhiêu yêu cầu? | `RequestCount` | Sum |
| Mất bao lâu để target bắt đầu trả header? | `TargetResponseTime` | Average |
| Target trả bao nhiêu lỗi 5xx? | `HTTPCode_Target_5XX_Count` | Sum |

Thực hành tùy chọn. Để phát hiện target lỗi liên tiếp, mở **Alarms → Create alarm**. Chọn `UnHealthyHostCount` theo đúng ALB và Target Group. Đặt Minimum > 0, chu kỳ một phút, 2 trên 2 kỳ và giữ dữ liệu thiếu ở `missing`.

Đặt tên retail-ui-unhealthy. Kiểm tra chi phí trước khi tạo. Đối chiếu History với **EC2 → Target Groups → Targets**. Đây là cấu hình đề xuất, buổi thử chưa ghi nhận cảnh báo kích hoạt.

Sau khi lưu minh chứng đã che dữ liệu riêng, chúng ta [dọn dẹp tài nguyên](../5.8-Cleanup/_index.vi.md).
