---
title: "Chia sẻ và góp ý"
date: 2026-12-20T00:00:00+07:00
weight: 7
chapter: false
pre: " <b> 7. </b> "
---

## Một câu hỏi em muốn giữ lại sau kỳ thực tập

**Vì sao Security Group của MySQL lại tham chiếu Security Group của EKS?**

Khi làm bài 04, em từng muốn điền thẳng tên EC2 hoặc VPC vào quy tắc cho MySQL. Hai dòng `security_group_id` và `referenced_security_group_id` trông gần giống nhau. Chỉ đến khi mở phần Inbound rules và xác định bên nào nhận kết nối, em mới có cách đọc dễ nhớ. Em đang sửa quy tắc của MySQL. Nguồn được phép là các giao diện mạng mang nhóm bảo mật đã chỉ định, ở cổng TCP 3306.

Từ đó, mỗi khi ứng dụng không kết nối được, em tách vấn đề thành ba câu hỏi. Có đường mạng tới đích chưa? Nguồn nào được phép kết nối? Ứng dụng lấy thông tin đăng nhập ở đâu? Với một sinh viên An toàn thông tin, việc nhìn thấy cả ba câu hỏi trong cùng một lần triển khai rất hữu ích.

### Cách học phù hợp với em

Em thích tự sửa một đoạn Terraform, xem `plan`, rồi mở AWS Console hoặc K9s để tìm đúng thay đổi đó. Có lần em chưa tạo route table mà Console đã hiện một bảng. Lần khác, cả ba node đều Ready nhưng cụm chỉ còn hai chỗ cho Pod. Những lúc kết quả khác với dự đoán là lúc em có câu hỏi cụ thể để tìm hiểu tiếp.

Điều em hài lòng nhất về phần thực hành là cuối cùng có thể tự mở cửa hàng, chọn sản phẩm và kiểm tra được mã đơn phía sau giao diện. Em cũng nhìn rõ phần còn thiếu trong kế hoạch ban đầu. Đến mốc này, dự án đã đi từ hạ tầng đến ứng dụng chạy trên EKS. Việc tự build image, kiểm thử và phát hành qua pipeline vẫn là phần em muốn học tiếp.

### Ba góp ý cho chương trình

1. **Để người học dự đoán trước khi bấm Apply.** Ví dụ, sau khi thêm ba subnet, mỗi bạn vẽ nhanh route table mà mình nghĩ sẽ thấy. Mentor có thể dùng ngay chỗ khác biệt với Console để giải thích.
2. **Có một buổi dành cho việc dựng lại môi trường.** Một nhóm ghi các đầu ra EKS và RDS, nhóm khác dùng tài liệu để kết nối lại. Khi kubeconfig hoặc ConfigMap còn địa chỉ cũ, hai bên sẽ biết tài liệu bàn giao thiếu gì. Nếu ngân sách hạn chế, có thể dùng log đã che thông tin.
3. **Đưa phần dọn tài nguyên vào buổi đầu.** Một bảng nhỏ ghi dịch vụ nào tiếp tục tính phí, ai kiểm tra, cần giữ dữ liệu gì và kiểm tra ở đâu sẽ giúp sinh viên chủ động hơn. Em muốn có hướng dẫn về ngân sách thực hành và cách liên hệ hỗ trợ khi gặp giới hạn quyền ngay từ lúc nhận tài khoản.

Nếu chỉ chọn một cải tiến, em ưu tiên buổi dựng lại môi trường. Mất kết nối K9s sau khi tạo lại cụm cùng tên là tình huống em nhớ nhất. Để hỗ trợ từ xa, em thấy một mẫu báo lỗi gồm mục tiêu, lệnh đã chạy, kết quả mong đợi và vài dòng lỗi đã ẩn thông tin sẽ giúp mentor và người học trao đổi dễ hơn.

### Em sẽ giới thiệu chương trình cho ai?

Em sẽ giới thiệu phần thực hành cho những bạn muốn biết một yêu cầu từ trình duyệt đi qua mạng, ứng dụng và dữ liệu ra sao. Lời khuyên của em là bắt đầu với một luồng mua hàng nhỏ, dành thời gian kiểm tra sau mỗi bước và đặt giới hạn chi phí trước khi tạo tài nguyên. Nếu có cơ hội tiếp tục, em muốn dùng chính cửa hàng này để tập triển khai một bản mới và quay lại bản cũ khi kiểm thử thất bại.

[Quay lại Workshop](../5-workshop/) · [Xem phần tự đánh giá](../6-self-evaluation/)
