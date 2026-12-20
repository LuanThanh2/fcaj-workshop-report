---
title: "Tích hợp Amazon ElastiCache for Redis với DynamoDB qua AWS Lambda"
date: 2026-12-20T00:00:00+07:00
weight: 1
chapter: false
pre: " <b> 3.1. </b> "
aliases:
  - "/3-blogstranslated/3.1-blog1/"
---

[Xem bài đăng trong nhóm AWS Study Group VN](https://www.facebook.com/groups/660548818043427/posts/2376810173083941/) · [Ảnh trên Facebook](https://www.facebook.com/photo?fbid=1737262281148239&set=gm.2376810173083941&idorvanity=660548818043427&locale=vi_VN)

## Vì sao một giải pháp serverless vẫn cần EC2?

Khi đọc [bài viết của Nir Mashkowski trên AWS Database Blog](https://aws.amazon.com/vi/blogs/database/the-serverless-way-integrating-amazon-elasticache-with-other-aws-services/), mình chú ý đến một chi tiết trong sơ đồ. Giữa Amazon ElastiCache và AWS Lambda có một máy EC2. Nếu Lambda đã đảm nhiệm việc ghi dữ liệu vào DynamoDB, máy EC2 còn làm gì?

Câu trả lời nằm ở cách Redis thông báo khi dữ liệu thay đổi. Để hiểu rõ hơn, mình đọc mã Go của chương trình chạy trên EC2 và hàm Lambda, rồi đối chiếu với kết quả minh họa trong bài AWS.

### 1. Vì sao cần đưa dữ liệu từ Redis sang DynamoDB?

Giả sử một cửa hàng muốn biết khách đã thêm những sản phẩm nào vào giỏ, kể cả khi họ rời trang mà chưa mua. Nếu chỉ xem các đơn hàng đã thanh toán, cửa hàng sẽ bỏ sót những lựa chọn đó.

Trong ví dụ của AWS, ứng dụng lưu giỏ hàng trong Redis để phục vụ các thao tác thêm và cập nhật sản phẩm. Để phân tích dữ liệu sau khi phiên mua sắm kết thúc, tác giả dùng DynamoDB làm nơi lưu trữ lâu dài. Câu hỏi tiếp theo là nên chuyển dữ liệu vào thời điểm nào.

### 2. Kiến trúc giải pháp

![Dữ liệu đi từ website đến ElastiCache. Chương trình Go trên EC2 nhận thông báo từ Redis và gọi Lambda để ghi dữ liệu vào DynamoDB.](../../../static/images/3-BlogsPosted/3.1-Blog1/aws-elasticache-architecture.jpg)

Hình 1. Kiến trúc tích hợp ElastiCache với DynamoDB. Ảnh của [Nir Mashkowski trên AWS Database Blog](https://d2908q01vomqb2.cloudfront.net/887309d048beef83ad3eabf2a79a64a389ab1c9f/2020/10/30/Capture-1.jpg).

Chương trình trên EC2 đăng ký nhận thông báo từ Redis để xử lý mỗi khi dữ liệu thay đổi. Mỗi thành phần trong sơ đồ đảm nhiệm một công việc.

| Thành phần | Công việc |
| --- | --- |
| Amazon ElastiCache for Redis | Lưu dữ liệu và phát thông báo khi một thao tác được theo dõi xảy ra. |
| Amazon EC2 | Chạy chương trình Go duy trì kết nối với Redis, đọc dữ liệu vừa thay đổi và gọi Lambda. |
| AWS Lambda | Nhận dữ liệu từ chương trình Go và gọi API `PutItem`. |
| Amazon DynamoDB | Lưu bản ghi để ứng dụng khác có thể truy vấn về sau. |

EC2 duy trì kết nối để nhận thông báo. Lambda xử lý từng lần ghi. Trong kiến trúc này, phần ghi dữ liệu chạy theo mô hình serverless. Người vận hành vẫn cần theo dõi tiến trình trên EC2 và khởi động lại nếu nó dừng.

### 3. Điều gì xảy ra sau một lệnh HSET?

Redis có thể lưu nhiều cặp trường và giá trị dưới cùng một khóa. Cấu trúc này gọi là hash. Mình lấy ví dụ một giỏ hàng có mã `cart:42` để minh họa.

```redis
HSET cart:42 sku B01 quantity 1
```

Lệnh trên lưu mã sản phẩm `B01` và số lượng `1`. Để chuyển dữ liệu sang DynamoDB, mã mẫu thực hiện ba bước.

**Bước 1. Nhận tên khóa vừa thay đổi**

[Mẫu AWS SAM](https://github.com/nirmash/dynamo-lambda-blog/blob/master/template.yaml) cấu hình tham số `notify-keyspace-events` với giá trị `EA`. Trong trường hợp này, Redis có thể phát thông báo trên kênh `__keyevent@0__:hset` của cơ sở dữ liệu số 0. Nội dung thông báo chỉ là `cart:42`. Số lượng và mã sản phẩm vẫn nằm trong Redis.

**Bước 2. Đọc dữ liệu và gọi Lambda**

Trong [mã nguồn Redis Listener](https://github.com/nirmash/redis-listener-blog/blob/master/main.go), hàm `PubSubListen` dùng `PSubscribe` để đăng ký nhận thông báo. Chương trình kiểm tra loại lệnh và đối chiếu tên khóa với quy tắc trong [tệp cấu hình](https://github.com/nirmash/redis-listener-blog/blob/master/functionCfg) để chọn hàm Lambda cần gọi.

Với khóa phù hợp, hàm `LambdaInvoke` đọc toàn bộ các trường bằng `HGETALL`. Dưới đây là ví dụ về dữ liệu chương trình có thể gửi cho Lambda.

```json
{
  "id": "cart:42",
  "obj_name": "cart:42",
  "body": "{\"sku\":\"B01\",\"quantity\":\"1\"}"
}
```

Trường `body` chứa một chuỗi JSON. Điểm này giúp mình hiểu vì sao trong ảnh DynamoDB ở phần sau, các trường của Redis cùng xuất hiện trong một cột.

**Bước 3. Ghi bản ghi vào DynamoDB**

[Hàm Lambda viết bằng Go](https://github.com/nirmash/dynamo-lambda-blog/blob/master/dynamo-go/main.go) chuyển dữ liệu nhận được sang định dạng thuộc tính của DynamoDB rồi gọi `PutItem`. Tên bảng được lấy từ biến môi trường `DYNAMO_TABLE_NAME`. Bảng trong mẫu SAM dùng `id` làm khóa phân vùng duy nhất.

### 4. Đối chiếu dữ liệu đầu vào và kết quả trong bài AWS

Để minh họa cơ chế này, tác giả dùng hai khóa `person1` và `person2`. Mỗi khóa chứa hai trường là `firstName` và `lastName`.

![Hai lệnh HSET tạo hai hash person1 và person2 trong Redis.](../../../static/images/3-BlogsPosted/3.1-Blog1/aws-redis-hset.jpg)

Hình 2. Hai lệnh HSET trong Redis CLI. Ảnh từ [AWS Database Blog](https://d2908q01vomqb2.cloudfront.net/887309d048beef83ad3eabf2a79a64a389ab1c9f/2020/10/30/Integrating-Amazon-ElastiCache-with-other-AWS-services-The-serverless-way-9.jpg).

![Bảng DynamoDB hiển thị hai bản ghi có id là person1 và person2. Tên và họ nằm trong cột body.](../../../static/images/3-BlogsPosted/3.1-Blog1/aws-dynamodb-items.jpg)

Hình 3. Hai bản ghi tương ứng trong DynamoDB. Ảnh từ [AWS Database Blog](https://d2908q01vomqb2.cloudfront.net/887309d048beef83ad3eabf2a79a64a389ab1c9f/2020/10/30/Integrating-Amazon-ElastiCache-with-other-AWS-services-The-serverless-way-10.jpg).

Điểm cần đối chiếu là tên khóa ở Hình 2 với cột `id` ở Hình 3. Hai tên khóa khác nhau tạo ra hai bản ghi riêng. Ví dụ này cho thấy dữ liệu đã được chuyển sang DynamoDB, nhưng nếu cùng một khóa thay đổi hai lần thì sao?

### 5. Một bản ghi có cho biết toàn bộ lịch sử thay đổi?

Giả sử lần ghi đầu tiên của `cart:42` đã hoàn tất. Sau đó khách tăng số lượng sản phẩm từ 1 lên 3.

```redis
HSET cart:42 quantity 3
```

Lần gọi Lambda tiếp theo vẫn dùng `id = cart:42`. Theo [cách hoạt động của PutItem](https://docs.aws.amazon.com/amazondynamodb/latest/APIReference/API_PutItem.html), khi khóa chính trùng nhau, bản ghi mới thay thế bản ghi cũ. Nếu hai lần ghi hoàn tất theo thứ tự trên, bảng chỉ còn một bản ghi với số lượng 3.

Đây là điều mình thấy quan trọng nhất khi dùng dữ liệu này để báo cáo. Muốn biết khách đã chọn bao nhiêu sản phẩm ở lần cập nhật gần nhất, mình có thể đọc bản ghi vừa lưu. Muốn biết khách đã đổi số lượng bao nhiêu lần, mình cần lưu riêng từng sự kiện, chẳng hạn dùng mã giỏ hàng làm khóa phân vùng và mã sự kiện làm khóa sắp xếp.

Còn một giới hạn nữa. Nếu khách cập nhật liên tiếp trước khi chương trình trên EC2 kịp gọi `HGETALL`, hai lần đọc có thể cùng trả về số lượng 3. Thêm khóa sắp xếp ở DynamoDB cũng không khôi phục được giá trị 1 đã bị bỏ qua. Muốn lưu đầy đủ lịch sử, mình sẽ ghi lại giá trị ngay khi ứng dụng phát sinh thay đổi.

### 6. Những điểm cần lưu ý khi áp dụng

- Khi kết nối bị gián đoạn. [Redis Pub/Sub](https://redis.io/docs/latest/develop/pubsub/keyspace-notifications/) không phát lại các thông báo đã bỏ lỡ trong thời gian chương trình ngắt kết nối. Nếu cần đọc lại sự kiện sau sự cố, mình sẽ cân nhắc ghi sự kiện vào Redis Streams từ phía ứng dụng.
- Khi dữ liệu bị xóa. Mã mẫu xử lý `HSET`. Xóa một khóa trong Redis chưa làm bản ghi tương ứng biến mất khỏi DynamoDB. Người thiết kế cần quyết định giữ bản ghi để phân tích hay xóa theo dữ liệu gốc.
- Khi dùng lại mã mẫu. Bài AWS được đăng năm 2020. Mẫu SAM còn khai báo `go1.x`, một runtime Lambda đã ngừng được hỗ trợ. Khi triển khai mới, cần cập nhật cách đóng gói và chọn runtime phù hợp như `provided.al2023` theo [hướng dẫn AWS Lambda cho Go](https://docs.aws.amazon.com/lambda/latest/dg/lambda-golang.html).

### Kết luận

Trước khi chọn cách tích hợp Redis với DynamoDB, mình sẽ hỏi nhóm phân tích cần biết trạng thái của giỏ hàng ở lần ghi gần nhất hay từng thay đổi đã xảy ra. Hai yêu cầu này dẫn đến hai cách thu thập dữ liệu khác nhau. Ví dụ của AWS giúp mình thấy rõ sự khác biệt ngay từ lúc chương trình nhận thông báo và đọc lại khóa Redis.

Bài viết phân tích mã nguồn và kết quả do tác giả AWS công bố. Ví dụ `cart:42` minh họa cách xử lý dữ liệu, chưa được chạy trên một môi trường AWS riêng.

### Tài liệu tham khảo

- [Nir Mashkowski, Integrating Amazon ElastiCache with other AWS services: The serverless way, AWS Database Blog, 11/11/2020](https://aws.amazon.com/vi/blogs/database/the-serverless-way-integrating-amazon-elasticache-with-other-aws-services/)
- [Mã nguồn chương trình Go trên EC2](https://github.com/nirmash/redis-listener-blog) · [Mẫu AWS SAM và hàm Lambda](https://github.com/nirmash/dynamo-lambda-blog)
- [Redis Keyspace Notifications](https://redis.io/docs/latest/develop/pubsub/keyspace-notifications/) · [Amazon DynamoDB PutItem](https://docs.aws.amazon.com/amazondynamodb/latest/APIReference/API_PutItem.html)
