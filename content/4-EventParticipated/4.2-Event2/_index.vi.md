---
title: "Event 2"
date: 2026-10-24T09:00:00+07:00
weight: 2
chapter: false
pre: " <b> 4.2. </b> "
---

## Bài thu hoạch “First Cloud AI Journey (FCAJ) Meetup”

Sáng thứ Bảy, ngày **24/10/2026**, em tham dự buổi gặp mặt của cộng đồng First Cloud AI Journey tại tầng 26, Bitexco Financial Tower, TP. Hồ Chí Minh. Chương trình diễn ra từ **09:00 đến 12:00** với năm phiên chia sẻ về AWS và AI Agent.

### Mục đích của sự kiện

- Tìm hiểu cách xây dựng tổng đài AI có thể trò chuyện bằng tiếng Việt.
- Học cách chia sẻ tài nguyên giữa các tài khoản AWS và kiểm tra bảo mật trước khi triển khai ứng dụng.
- Tìm hiểu cách vận hành AI Agent, quản lý ngữ cảnh hội thoại và ứng dụng AI vào công việc lập trình.

### Nội dung nổi bật

1. **Hear, Think, Speak – Building a Vietnamese Voice-AI Contact Center on AWS**

   - Anh **Kiệt Trần** (Revve AI) giới thiệu kiến trúc tổng đài AI trên AWS. Một trong những mục tiêu của nhóm là giảm độ trễ phản hồi xuống khoảng **1,8 giây** để cuộc trò chuyện diễn ra tự nhiên hơn.
   - Trong phần demo trực tiếp, AI gọi điện và thực hiện một cuộc phỏng vấn sơ tuyển vị trí Cloud Engineer bằng tiếng Việt.

2. **AWS Resource Access Manager**

   - Anh **Long Huỳnh** (Styl Solution) trình bày cách dùng [AWS RAM](https://docs.aws.amazon.com/ram/latest/userguide/getting-started-sharing.html) để chia sẻ tài nguyên giữa các tài khoản trong AWS Organizations. Nhờ đó, đội hạ tầng có thể quản lý mạng tập trung và tiết kiệm chi phí khi nhiều tài khoản dùng chung tài nguyên.
   - Anh cũng giải thích vai trò của chính sách IAM và [Service Control Policy (SCP)](https://docs.aws.amazon.com/organizations/latest/userguide/orgs_manage_policies_scps.html). Một thao tác đã được IAM cho phép vẫn có thể bị từ chối nếu vượt quá giới hạn mà SCP đặt ra cho tài khoản thành viên.

3. **AWS Pentest với AWS Continuum và AWS Security Agent**

   - Anh **Thịnh Nguyễn** (Styl Solution) giới thiệu cách rà soát mã Terraform và xem kết quả kiểm tra bảo mật ngay trên pull request của GitHub hoặc merge request của GitLab.
   - Trước khi đưa ứng dụng vào vận hành, nhóm có thể dùng [AWS Security Agent](https://docs.aws.amazon.com/securityagent/latest/userguide/what-is.html) để kiểm thử xâm nhập tự động trên môi trường kiểm thử tích hợp (SIT) hoặc nghiệm thu (UAT).

4. **Amazon Bedrock AgentCore**

   - Anh **Xuân An** (Trưởng nhóm AWS Student Builder Group HCMUTE) giới thiệu [AgentCore Runtime](https://docs.aws.amazon.com/bedrock-agentcore/latest/devguide/agents-tools-runtime.html) và cách tách biệt từng phiên làm việc của agent bằng máy ảo nhỏ (microVM). Anh cũng đề cập đến EC2 Spot khi trao đổi về chi phí vận hành.
   - Với [AgentCore Memory](https://docs.aws.amazon.com/bedrock-agentcore/latest/devguide/memory-types.html), bộ nhớ ngắn hạn lưu các lượt trao đổi trong phiên hiện tại. Bộ nhớ dài hạn xử lý thông tin ở chế độ nền để agent có thể dùng lại những chi tiết cần thiết trong các phiên sau.

5. **Kiro Crew**

   - Anh **Khoa Kiều** (Tech Lead tại ACB) và anh **Nghi Danh** (AWS Community Builder) chia sẻ cách vận hành AI Agent 24/7 để hỗ trợ rà soát mã nguồn và kiểm tra hệ thống.
   - Trong phần hỏi đáp, hai anh minh họa tính năng **Artifacts** bằng cách cho Kiro Crew thu thập dữ liệu tuyển dụng và tạo biểu đồ thống kê ngay trong khung chat.
   - Hai anh cũng giải thích cách xem số token mà từng thành phần sử dụng qua **Break down context**. Khi mức sử dụng cửa sổ ngữ cảnh đạt ngưỡng đã đặt, [Auto Compact](https://kiro.dev/docs/crew/chat/sessions/) sẽ tóm tắt phần trao đổi trước đó. Khoảng **70–90%** được nhắc đến trong phần hỏi đáp là ví dụ về ngưỡng này.

### Những điều em học được

- Với ứng dụng giọng nói, thời gian chờ giữa hai lượt nói ảnh hưởng trực tiếp đến trải nghiệm của người nghe. Qua cuộc gọi thử, em hiểu vì sao nhóm phát triển quan tâm đến từng giây phản hồi.
- Khi làm việc với AI Agent, em phân biệt được hai việc dễ nhầm lẫn. Bộ nhớ giúp agent dùng lại thông tin từ các lần trao đổi trước, còn việc rút gọn ngữ cảnh giúp dành chỗ cho nội dung mới trong cuộc trò chuyện đang diễn ra.

### Ứng dụng vào quá trình thực tập

- Trong [tuần 2](../../1-Worklog/1.2-Week2/), em từng tìm hiểu trường hợp một thao tác được IAM cho phép nhưng vẫn bị từ chối tại một vùng AWS. Sau phần chia sẻ về AWS RAM, em biết cần xem thêm các giới hạn của tổ chức khi kiểm tra quyền của tài khoản.
- Khi học Terraform ở [tuần 9](../../1-Worklog/1.9-Week9/), em tập đọc kết quả `terraform plan` để biết tài nguyên nào sẽ được thêm, sửa hoặc xóa. Nếu dùng AI để rà soát mã, em có thể nhờ agent giải thích một thay đổi cụ thể rồi đối chiếu với kế hoạch trước khi áp dụng.

### Trải nghiệm tại sự kiện

Em thấy thú vị vì cả phiên đầu lẫn phiên cuối đều lấy ví dụ về tuyển dụng. Đầu buổi, em được nghe AI phỏng vấn ứng viên bằng tiếng Việt. Cuối buổi, em lại thấy Kiro Crew tổng hợp tin tuyển dụng thành biểu đồ.

Phần em thích nhất là lúc hai anh trả lời câu hỏi về cách quản lý ngữ cảnh trong **Kiro Crew**. Em muốn thử đưa mã nguồn, tài liệu và nhật ký lỗi vào cùng một phiên rồi dùng **Break down context** để xem phần nào chiếm nhiều token nhất.
