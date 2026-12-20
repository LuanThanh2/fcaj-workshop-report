---
title: "Event 4"
date: 2026-11-21
weight: 4
chapter: false
pre: " <b> 4.4. </b> "
---

## Bài thu hoạch “AWS Student Community Day Vietnam 2026”

Sáng thứ Bảy, ngày 21/11/2026, em tham dự AWS Student Community Day Vietnam 2026 tại tầng 26, Bitexco Financial Tower, TP. Hồ Chí Minh. Sự kiện kéo dài ba tiếng, do các AWS Student Builder Group của bốn trường HUFLIT, HCMUTE, PTIT và SGU phối hợp tổ chức.

### Mục đích của sự kiện

- Giúp sinh viên tìm hiểu cách các doanh nghiệp bảo mật hệ thống trên nền tảng đám mây.
- Tạo cơ hội để sinh viên các trường trình bày những chủ đề công nghệ mà mình quan tâm.
- Kết nối sinh viên quan tâm đến Cloud và AI tại TP. Hồ Chí Minh.

### Nội dung nổi bật

1. Bảo mật trong môi trường đám mây của doanh nghiệp

   - Các anh chị diễn giả chia sẻ kinh nghiệm thực tế về bảo mật khi vận hành hệ thống trên Cloud.
   - Phần này khiến em nghĩ đến một vấn đề trong bài thực hành AWS của mình. Khi nhiều ứng dụng cùng chạy trên một cụm máy chủ, mỗi ứng dụng cần quyền truy cập vào những tài nguyên nào?

2. Đồng hành cùng các lập trình viên trẻ

   - Các anh chị kể về quá trình hỗ trợ các bạn trẻ học tập và phát triển kỹ năng lập trình.
   - Em thấy mình có thể bắt đầu từ những việc nhỏ ở trường như cùng các bạn làm một bài thực hành rồi chia sẻ cách xử lý những lỗi đã gặp.

3. Phần trình bày của bốn AWS Student Builder Group

   - Đại diện từng trường lên sân khấu chia sẻ về chủ đề công nghệ mà nhóm mình đã tìm hiểu.
   - Ngoài nội dung kỹ thuật, em còn chú ý đến cách các bạn chọn ý chính và giải thích cho sinh viên đến từ những trường khác.

4. Quiz Quest và Word Quest

   - Ban tổ chức chuẩn bị hai trò chơi để các bạn trong hội trường cùng tham gia trả lời câu hỏi và nhận quà.

### Những điều em học được

- Khi đọc sơ đồ kiến trúc, em có thể lần theo từng kết nối để xem ứng dụng nào đang gửi yêu cầu, cần đọc hay ghi dữ liệu và cần quyền gì để thực hiện thao tác đó.
- Khi chia sẻ một bài thực hành, em thấy nên bắt đầu từ một tình huống quen thuộc, sau đó mới giải thích các dịch vụ AWS liên quan. Cách này giúp người nghe dễ hình dung mỗi dịch vụ dùng để làm gì.

### Ứng dụng vào quá trình thực tập

Buổi chia sẻ về bảo mật diễn ra đúng [tuần thực tập thứ 8](../../1-Worklog/1.8-Week8/_index.vi.md), khi em đang tìm hiểu cách cấp quyền cho ứng dụng trên Amazon EKS. Trong [đề xuất dự án Retail Store](../../2-Proposal/_index.vi.md), em có thể giải thích phần này qua hai thao tác của người mua hàng.

- Thêm sản phẩm vào giỏ hàng – Dịch vụ Carts cần quyền đọc và cập nhật dữ liệu giỏ hàng trong DynamoDB.
- Đặt hàng – Dịch vụ Orders cần quyền gửi thông báo về đơn hàng đến hàng đợi Amazon SQS.

Hai dịch vụ cùng chạy trên một cụm EKS nhưng cần những quyền khác nhau. Qua ví dụ này, em hiểu rõ hơn vì sao dự án dùng hai IAM Role riêng cho Carts và Orders.

### Trải nghiệm tại sự kiện

Điều em thích nhất ở buổi này là các bạn sinh viên vừa tổ chức sự kiện vừa trực tiếp trình bày. Khi nghe các bạn nói, em cũng tự hỏi nếu chỉ có vài phút giới thiệu bài thực hành của mình thì em sẽ chọn phần nào. Với Retail Store, em sẽ bắt đầu từ lúc khách bấm Thêm vào giỏ hàng và giải thích xem dữ liệu được lưu ở đâu.

Không khí trong hội trường sôi nổi hơn hẳn khi đến phần Quiz Quest và Word Quest. Đây cũng là dịp để em làm quen và trao đổi với các bạn cùng quan tâm đến Cloud và AI ở những trường khác.

### Hình ảnh check-in tại sự kiện

![Ảnh check-in trong hội trường AWS Student Community Day Vietnam 2026](../../../static/images/4-EventParticipated/4.4-Event4/image.png?featherlight=true)
Ảnh check-in
