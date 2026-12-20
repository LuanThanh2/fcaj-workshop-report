---
title: "Event 2"
date: 2026-10-24T09:00:00+07:00
weight: 2
chapter: false
pre: " <b> 4.2. </b> "
---

## First Cloud AI Journey: Weekly Meet Up

### Thông tin sự kiện

| Thông tin | Chi tiết |
| :-- | :-- |
| Thời gian | 09:00 – 12:00, thứ Bảy, ngày 24/10/2026 |
| Địa điểm | Tầng 26, Bitexco Financial Tower, số 02 Hải Triều, phường Sài Gòn, TP. Hồ Chí Minh |
| Vai trò của em | Người tham dự |

### Mục đích của sự kiện

- Tìm hiểu cách xây dựng tổng đài AI có thể phỏng vấn ứng viên bằng tiếng Việt.
- Tìm hiểu cách các nhóm kỹ thuật chia sẻ tài nguyên AWS giữa nhiều tài khoản và kiểm tra bảo mật trước khi triển khai.
- Xem cách vận hành AI Agent, quản lý bộ nhớ và giới hạn những thao tác agent được tự thực hiện.

### Danh sách diễn giả

| Diễn giả | Đơn vị và vai trò | Chủ đề |
| :-- | :-- | :-- |
| Kiệt Trần | Revve AI | Tổng đài AI tiếng Việt trên AWS |
| Long Huỳnh | Styl Solution | AWS Resource Access Manager |
| Thịnh Nguyễn | Styl Solution | AWS Continuum và AWS Security Agent |
| Xuân An | Trưởng nhóm AWS Student Builder Group HCMUTE | Amazon Bedrock AgentCore |
| Nghị Danh | AI Engineer tại Renova Cloud, AWS Community Builder | Kiểm soát quyền của Kiro Crew |
| Khoa Kiều | Tech Lead tại ACB | Demo Kiro Crew trên Amazon EC2 |

### Nội dung chính em tiếp thu

#### 1. Hear, Think, Speak – Building a Vietnamese Voice-AI Contact Center on AWS

Trong phần demo, tổng đài AI gọi điện phỏng vấn sơ tuyển vị trí Cloud Engineer bằng tiếng Việt. Khi nghe cuộc gọi, em chú ý đến khoảng dừng giữa lúc ứng viên trả lời xong và lúc AI bắt đầu nói.

- Hệ thống chuyển giọng nói thành văn bản, gửi nội dung cho mô hình ngôn ngữ (LLM) rồi chuyển câu trả lời thành giọng nói. Bước xử lý văn bản cho phép nhóm kiểm tra nội dung trước khi phát cho người nghe.
- Theo số liệu anh Kiệt trình bày, hệ thống chờ 0,3–1,8 giây để xác định người gọi đã nói xong. Sau đó, mô hình mất khoảng 0,47 giây để trả về token đầu tiên.
- Trong thử nghiệm của nhóm, tỷ lệ nhận biết đúng thời điểm người nói kết thúc lượt lời đạt 79% với tiếng Việt và 94% với tiếng Anh.

#### 2. AWS Resource Access Manager

Anh Long lấy ví dụ một đội hạ tầng quản lý VPC trong tài khoản riêng và dùng [AWS RAM](https://docs.aws.amazon.com/ram/latest/userguide/getting-started-sharing.html) để chia sẻ subnet. Các đội khác có thể triển khai ứng dụng vào subnet đó mà không cần tạo thêm VPC.

- Khi đối chiếu subnet giữa hai tài khoản, em cần xem [AZ ID](https://docs.aws.amazon.com/ram/latest/userguide/working-with-az-ids.html). Cùng tên `us-east-1a` ở hai tài khoản có thể ứng với hai Availability Zone khác nhau.
- Một thao tác được chính sách IAM cho phép vẫn có thể bị từ chối nếu vượt quá giới hạn của [Service Control Policy (SCP)](https://docs.aws.amazon.com/organizations/latest/userguide/orgs_manage_policies_scps.html) áp dụng cho tài khoản thành viên.

#### 3. AWS Pentest với AWS Continuum và AWS Security Agent

Anh Thịnh nêu ví dụ một đợt kiểm thử xâm nhập thủ công có thể kéo dài vài tuần, với chi phí thuê ngoài khoảng 5.000–20.000 USD. Anh trình bày hai thời điểm nhóm có thể kiểm tra bảo mật.

- Khi rà soát mã nguồn, [AWS Security Agent](https://docs.aws.amazon.com/securityagent/latest/userguide/what-is.html) có thể đọc mã Terraform và nhận xét trực tiếp trên pull request của GitHub hoặc merge request của GitLab.
- Khi ứng dụng đã chạy, nhóm có thể kiểm thử trên môi trường tích hợp (SIT) hoặc nghiệm thu (UAT) trước khi phát hành.

Trong các tình huống anh trình bày, công cụ phải dừng ở bước xác thực đa yếu tố (MFA), sinh trắc học hoặc mTLS. Với lỗi logic nghiệp vụ, người kiểm thử vẫn cần hiểu quy trình để biết kết quả nào là sai.

#### 4. Amazon Bedrock AgentCore

- Anh Xuân An giới thiệu cách [AgentCore Runtime](https://docs.aws.amazon.com/bedrock-agentcore/latest/devguide/agents-tools-runtime.html) tách biệt các phiên làm việc bằng microVM. Anh cũng đề cập đến EC2 Spot khi trao đổi về chi phí vận hành.
- Trong phần demo, anh chưa tạo được runtime do vướng hạn mức của tài khoản. Anh lưu ý nên kiểm tra trước và gửi yêu cầu tăng hạn mức cho AWS khi cần.
- Với [AgentCore Memory](https://docs.aws.amazon.com/bedrock-agentcore/latest/devguide/memory-types.html), bộ nhớ ngắn hạn lưu các lượt trao đổi trong phiên. Bộ nhớ dài hạn xử lý thông tin ở chế độ nền để agent có thể dùng lại những chi tiết cần thiết trong các phiên sau.

#### 5. Kiro Crew

- Anh Nghị Danh giới thiệu cách giới hạn quyền khi cho agent chạy liên tục. Trong cấu hình được trình bày, agent phải chờ phê duyệt trước khi triển khai CloudFormation. Hệ thống chặn lệnh xóa và che thông tin bí mật.
- Anh Khoa Kiều chạy Kiro Crew trên EC2 và nhắn qua Telegram để hỏi tình trạng cơ sở dữ liệu. Cứ 5 phút, agent kiểm tra các dịch vụ AWS và gửi thông báo vào kênh chung nếu phát hiện sự cố.
- Anh cũng giới thiệu ứng dụng tự viết để rà soát pull request và dùng Artifacts để tổng hợp tin tuyển dụng thành biểu đồ ngay trong khung chat.
- Ở phần hỏi đáp, hai anh dùng Break down context để xem từng thành phần chiếm bao nhiêu token. Khi mức sử dụng cửa sổ ngữ cảnh đạt ngưỡng đã đặt, [Auto Compact](https://kiro.dev/docs/crew/chat/sessions/) tóm tắt nội dung cũ. Hai anh lấy ví dụ về ngưỡng 70–90%.

### Bài học em rút ra

- Tổng đài AI cần nhận biết đúng lúc người gọi nói xong. Nếu chờ quá ngắn, AI dễ ngắt lời người gọi. Nếu chờ quá lâu, cả hai bên đều im lặng dù mô hình có thể trả lời rất nhanh.
- Bộ nhớ và cửa sổ ngữ cảnh giải quyết hai nhu cầu khác nhau. Bộ nhớ giúp agent dùng lại thông tin từ phiên trước, còn việc tóm tắt hội thoại giúp dành chỗ cho nội dung mới trong phiên hiện tại.
- Quyền của agent cần gắn với từng công việc. Em có thể để agent kiểm tra trạng thái dịch vụ theo lịch, còn thay đổi hạ tầng cần có người xem lại và phê duyệt.

### Ứng dụng vào quá trình thực tập

- Ở [tuần 2](../../1-Worklog/1.2-Week2/_index.vi.md), em đã tìm hiểu giới hạn quyền của tài khoản thành viên. Đến [tuần 12](../../1-Worklog/1.12-Week12/_index.vi.md), em gặp giới hạn SCP tại Oregon và đặt bảng DynamoDB `Items` ở `us-east-1`, cùng vùng với cụm EKS. Trường hợp này giúp em hiểu vì sao cần kiểm tra cả vùng triển khai và chính sách của tổ chức.
- Khi đọc `terraform plan` ở [tuần 9](../../1-Worklog/1.9-Week9/_index.vi.md), em tập phân biệt tài nguyên sẽ được tạo, sửa, thay thế hoặc xóa. Nếu dùng AI để rà soát mã, em sẽ đối chiếu phần giải thích của agent với kế hoạch thay đổi trước khi chạy `terraform apply`.

### Trải nghiệm tại sự kiện

Em nhớ nhất hai ví dụ về tuyển dụng. Đầu buổi, em nghe AI phỏng vấn ứng viên bằng tiếng Việt. Cuối buổi, em xem Kiro Crew tổng hợp tin tuyển dụng thành biểu đồ.

Phần em thích nhất là lúc hai anh trả lời câu hỏi về cách quản lý ngữ cảnh trong Kiro Crew. Em muốn thử dùng Break down context để xem giữa mã nguồn, tài liệu và nhật ký lỗi, phần nào chiếm nhiều token nhất trong cùng một phiên làm việc.

### Hình ảnh check-in tại sự kiện

![Ảnh check-in tại hội trường Bitexco trong buổi Weekly Meet Up](../../../static/images/4-EventParticipated/4.2-Event2/image.png?featherlight=true)
Ảnh check-in
