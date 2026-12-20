---
title: "Kiểm chứng một đơn hàng"
date: 2026-12-20T00:00:00+07:00
weight: 7
chapter: false
pre: " <b> 5.7. </b> "
---

### Tầng 1 · Kiểm tra chỉ đọc

```bash
cd "$APP" || exit 1
kubectl config current-context
./verify.sh
kubectl -n default get ingress retail-store-http-ip-mode \
  -o jsonpath='{.status.loadBalancer.ingress[0].hostname}{"\n"}'
```

Lần kiểm tra ngày 20/12/2026 cho thấy năm Deployment đều đạt 1/1, UI kết nối 4/4 backend, Catalog có 12 sản phẩm và trang chủ trả 200. Script kiểm tra hoạt động và loại dịch vụ lưu trữ, chưa tạo đơn.

### Tầng 2 · Xác nhận giao dịch

1. Trước khi đặt, ghi số tin hàng đợi bằng lệnh dưới đây. Mở cửa hàng qua HTTP với hostname hiện tại. Bắt đầu một giỏ thử riêng.
2. Chọn Aqua Ace GT nếu còn trong danh mục. Thêm một sản phẩm và đối chiếu đúng giỏ trong DynamoDB → Explore items. Ưu tiên truy vấn theo mã khách thử và chỉ mục `idx_global_customerId`.
3. Vào Checkout, chuyển qua giao hàng và thanh toán bằng dữ liệu giả. Kiểm tra tiếp tục được phiên của cùng giỏ.
4. Xác nhận một lần. Ghi mã đơn thử và tra lại qua Orders. So với mã trên giao diện rồi mở lại giỏ. Chạy lại lệnh thống kê SQS.

```bash
QUEUE_URL=$(terraform -chdir="$DATA" output -raw orders_sqs_queue_url)
aws sqs get-queue-attributes --queue-url "$QUEUE_URL" --region us-east-1 \
  --attribute-names ApproximateNumberOfMessages
```

**Kết quả kiểm thử.** Nhóm kết nối với UI qua `kubectl port-forward`. DynamoDB và phiên Checkout trên Redis cùng ghi nhận một sản phẩm. Sau khi đặt hàng, Orders trả về đúng một đơn khớp mã xác nhận và số lượng trong giỏ về 0. [Số tin khả dụng ước tính trên SQS](https://docs.aws.amazon.com/AWSSimpleQueueService/latest/APIReference/API_GetQueueAttributes.html) tăng từ 0 lên 1. Chỉ số này chưa đủ để xác nhận nội dung tin hoặc việc xử lý tin.

#### Tra mã đơn qua Orders API

Dùng mã đầy đủ trên màn hình xác nhận. Lệnh này cần quyền `services/proxy` và đọc danh sách đơn về máy trước khi `jq` lọc kết quả. Chỉ chạy trong lab riêng với dữ liệu giả mà bạn được phép xem.

```bash
set -o pipefail
kubectl config current-context
read -r -p 'Order ID: ' ORDER_ID
kubectl -n default get --raw \
  '/api/v1/namespaces/default/services/http:orders:http/proxy/orders' |
  jq --arg id "$ORDER_ID" '
    if ($id | length) == 0 then error("Missing order ID")
    else [.[] | select(.id == $id)] | length end'
```

Kết quả mong đợi là `1`. Nếu không thấy mã đơn, hãy kiểm tra lại mã và cụm EKS đang kết nối trước khi đặt thêm.

### Tầng 3 · Đối chiếu tài nguyên

Mở K9s ở tất cả namespace. Tại mốc demo, 30 Pod hệ thống và 5 Pod ứng dụng dùng hết 35 chỗ. Năm manifest trong `04_Verification_Pods` chỉ qua server dry-run. Tránh apply toàn bộ thư mục bài 05. Khi báo cáo, ưu tiên ảnh node, target Healthy và kết quả khớp đơn đã che định danh.
