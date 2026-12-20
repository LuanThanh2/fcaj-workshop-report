---
title: "Event 3"
date: 2026-11-14T09:00:00+07:00
weight: 3
chapter: false
pre: " <b> 4.3. </b> "
---

## First Cloud AI Journey (FCAJ) Meetup

### Thông tin sự kiện

| Thông tin | Chi tiết |
| :-- | :-- |
| Thời gian | 09:00 – 12:00, thứ Bảy, ngày 14/11/2026 |
| Địa điểm | Tầng 26, Bitexco Financial Tower, số 02 Hải Triều, phường Sài Gòn, TP. Hồ Chí Minh |
| Vai trò của em | Người tham dự |

### Mục đích của sự kiện

- Tìm hiểu những việc cần làm để đưa một ứng dụng AI từ bản thử nghiệm vào sử dụng trong doanh nghiệp.
- Xem cách Cox Automotive và Mobileye cấp quyền, kết nối dữ liệu và đánh giá kết quả làm việc của AI Agent.
- Theo dõi cách một trợ lý nội bộ dùng nhiều agent xử lý yêu cầu của nhân viên và cách nhóm triển khai hệ thống trên AWS.

### Danh sách diễn giả

| Diễn giả | Chủ đề chia sẻ |
| :-- | :-- |
| Khang Duong (thành viên FCAJ) | Đưa ứng dụng AI từ bản thử nghiệm vào vận hành |
| Phương Huyền | Cách Cox Automotive và Mobileye sử dụng AI Agent |
| Lâm Anh (AI Engineer) | Strands Agents và Amazon Bedrock AgentCore |
| Khuong Huynh và Bao Nguyen | Trợ lý nội bộ dùng nhiều agent và cách theo dõi yêu cầu bằng Langfuse |

### Nội dung chính em tiếp thu

#### 1. From Prototype to Production – Secure, Reliable, Scalable Enterprise AI on the Cloud

Khang Duong ví một dự án AI ở trường với căn bếp gia đình, còn hệ thống AI của doanh nghiệp giống một chuỗi nhà hàng. Mô hình AI là công thức nấu ăn. Khi phục vụ nhiều khách cùng lúc, nhà hàng còn phải tính đến giờ cao điểm, thiết bị dự phòng và chi phí cho mỗi món.

- Với ứng dụng AI, nhóm phát triển cần bảo vệ dữ liệu, đáp ứng lượng yêu cầu tăng cao và có phương án xử lý khi hệ thống gặp sự cố. Nếu tính theo một năm 365 ngày, mức sẵn sàng 99,9% vẫn cho phép hệ thống ngừng hoạt động khoảng 8 giờ 46 phút.
- Một mô hình lớn có thể chia việc cho các mô hình nhỏ để giảm chi phí. Với một yêu cầu đơn giản, việc chuyển qua nhiều agent lại có thể làm tăng thời gian chờ và số lần gọi mô hình.

#### 2. AI Agent tại Cox Automotive và Mobileye

Phương Huyền trình bày hai trường hợp doanh nghiệp sử dụng Amazon Bedrock AgentCore.

- Tại [Cox Automotive](https://aws.amazon.com/solutions/case-studies/cox-auto-case-study/), các agent cần truy cập dữ liệu nhạy cảm của nhiều thương hiệu. Mỗi agent chỉ được cấp những quyền cần cho nhiệm vụ của mình. Theo số liệu được chia sẻ tại sự kiện, công ty đã đưa 17 giải pháp vào vận hành.
- Tại [Mobileye](https://aws.amazon.com/blogs/machine-learning/how-mobileye-transformed-support-operations-using-amazon-bedrock-agentcore/), hệ thống quản lý phiếu hỗ trợ nằm trong mạng nội bộ. Một chương trình trong mạng chủ động gửi yêu cầu đến agent trên AWS và nhận kết quả trả về. Nhờ vậy, công ty không phải mở kết nối từ bên ngoài vào mạng nội bộ.
- Mobileye tự động hóa 66% tổng số phiếu hỗ trợ và ghi nhận tỷ lệ thành công chung là 98%. Một agent vẫn có thể trả lời sai dù các bước xử lý đều chạy xong. Vì vậy, nhóm cần xem lại từng bước và đánh giá kết quả thực tế của yêu cầu.

#### 3. Strands Agents và AgentCore Runtime

Lâm Anh chia hệ thống thành ba lớp để giải thích phần việc của từng bên.

- Mô hình tiếp nhận thông tin và đề xuất câu trả lời hoặc công cụ cần gọi.
- Ứng dụng dùng [Strands Agents](https://strandsagents.com/latest/documentation/docs/) để điều phối các lần gọi mô hình và công cụ.
- Nền tảng vận hành dùng [AgentCore Runtime](https://docs.aws.amazon.com/bedrock-agentcore/latest/devguide/agents-tools-runtime.html) để quản lý môi trường chạy, tách biệt từng phiên và điều chỉnh tài nguyên theo tải.

Nhóm phát triển vẫn chịu trách nhiệm xác định quy tắc nghiệp vụ, phân quyền truy cập dữ liệu và kiểm thử ứng dụng.

#### 4. Identity, Gateway, Memory và Observability

- Identity gắn danh tính của agent với người dùng mà agent đang đại diện. Trong ví dụ tại buổi chia sẻ, [Workload Access Token](https://docs.aws.amazon.com/bedrock-agentcore/latest/devguide/obtain-credentials.html) mang thông tin về cả hai, nên agent không cần giữ mật khẩu của người dùng.
- Gateway là [điểm kết nối giữa agent và các công cụ](https://docs.aws.amazon.com/bedrock-agentcore/latest/devguide/gateway.html). Trong ví dụ hoàn tiền, hệ thống tự xử lý khoản dưới 100 USD và chuyển yêu cầu hoàn 200 USD cho nhân viên quyết định.
- Memory cần cập nhật thông tin khi người dùng thay đổi ý định để agent không tiếp tục dựa vào lựa chọn cũ.
- Observability giúp nhóm xem agent đã gọi công cụ nào, sử dụng bao nhiêu token và mất nhiều thời gian nhất ở bước nào.

#### 5. Trợ lý nội bộ dùng nhiều agent và Langfuse

Khuong Huynh và Bao Nguyen mở đầu bằng câu hỏi liệu doanh nghiệp có bắt buộc phải dùng AgentCore để vận hành AI Agent hay không. Hai anh giới thiệu một cách triển khai khác và giải thích cách nhóm cân nhắc bảo mật, khả năng mở rộng, độ tin cậy và chi phí.

- Khi nhân viên hỏi về quy định công ty, trợ lý tra cứu tài liệu nội bộ để trả lời.
- Khi nhân viên báo lỗi VPN, trợ lý soạn phiếu hỗ trợ. Người dùng đọc và xác nhận nội dung trước khi trợ lý gửi phiếu sang Slack.
- Nhóm triển khai ứng dụng trên Amazon ECS với AWS Fargate tại hai vùng sẵn sàng, phía sau Application Load Balancer (ALB). [Langfuse](https://langfuse.com/docs/observability/overview) ghi lại từng bước xử lý, độ trễ và chi phí của mỗi yêu cầu.

### Bài học em rút ra

- Khi xem lại một thao tác, em cần biết agent nào đã thực hiện và thực hiện thay cho ai. Hai thông tin này giúp em xác định quyền nào đã được sử dụng.
- Với các thao tác khó thu hồi như gửi phiếu hoặc hoàn tiền, em cần xác định rõ trường hợp nào có thể tự động xử lý và trường hợp nào cần người xác nhận.
- Một câu trả lời có vẻ hợp lý vẫn có thể dựa trên dữ liệu sai. Khi kiểm tra kết quả, em cần xem cả nguồn dữ liệu mà agent đã đọc và kết quả từng công cụ trả về.

### Ứng dụng vào quá trình thực tập

Buổi gặp mặt diễn ra trong [tuần 7](../../1-Worklog/1.7-Week7/_index.vi.md), khi em đang học cách lần theo một yêu cầu từ Service đến Pod trong Kubernetes. Sau đó, khi triển khai Retail Store, em liên hệ được ba điểm với nội dung buổi chia sẻ.

- Phân quyền. Trong [kiến trúc Retail Store](../../2-Proposal/_index.vi.md), Carts và Orders nhận hai IAM Role riêng qua EKS Pod Identity. Carts thao tác với bảng giỏ hàng trên DynamoDB, còn Orders có quyền gửi thông báo đến SQS. Mỗi dịch vụ chỉ cần quyền cho phần việc của mình.
- Độ sẵn sàng. Trong môi trường thực hành, mỗi dịch vụ có một Pod và hai cơ sở dữ liệu RDS đều chạy Single-AZ. Nếu đặt mục tiêu sẵn sàng 99,9%, em sẽ xem xét trước khả năng phục vụ khi một Pod dừng hoặc một vùng sẵn sàng gặp sự cố.
- Kiểm tra giao dịch. Khi [kiểm thử đặt hàng](../../5-Workshop/5.7-Verify/_index.vi.md), em dùng mã xác nhận trên giao diện để tra lại đơn qua Orders API và kiểm tra giỏ hàng sau khi đặt. Giỏ hàng trống chưa đủ để kết luận đơn đã được lưu. Đây cũng là lý do em thấy việc theo dõi từng bước bằng Langfuse hữu ích khi đánh giá agent.

### Trải nghiệm tại sự kiện

Em tham dự buổi này cùng bạn Cao Cự Giang trong nhóm thực tập. Em nhớ nhất phần demo báo lỗi VPN. Trợ lý đã soạn xong phiếu nhưng vẫn chờ nhân viên đọc lại và đồng ý gửi. Qua thao tác đó, em thấy rõ lúc nào người dùng có thể kiểm tra và sửa thông tin trước khi yêu cầu đến bộ phận hỗ trợ.

Cuối buổi, cả hội trường cùng tham gia một bài quiz trực tuyến. Sau đó, ban tổ chức gửi biểu mẫu để mọi người góp ý cho chương trình.

### Hình ảnh check-in tại sự kiện

![Ảnh chụp cùng các bạn trong hội trường tại buổi FCAJ Meetup](../../../static/images/4-EventParticipated/4.3-Event3/image.png?featherlight=true)
Ảnh check-in
