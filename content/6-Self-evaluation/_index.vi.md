---
title: "Tự đánh giá"
date: 2026-12-20T00:00:00+07:00
weight: 6
chapter: false
pre: " <b> 6. </b> "
---

## Điều em có thể tự kiểm tra sau năm bài thực hành

Lúc bắt đầu, thấy dòng `Apply complete!` là em nghĩ đã xong một bài. Đến lúc triển khai Retail Store, em mới thấy khó nhất là biết mình cần kiểm tra thêm điều gì. Có lần Terraform tạo IAM Role thành công nhưng em vẫn chưa biết ServiceAccount của ứng dụng nằm ở đâu. Có lúc K9s hiện đủ ba node Ready mà cụm chỉ còn hai chỗ cho bốn Pod.

Đến ngày 20/12/2026, em đã theo được đường đi của một giao dịch từ UI qua các dịch vụ phía sau. Em đối chiếu số lượng trong giỏ, phiên Checkout và mã đơn đọc lại qua Orders. Em cũng hiểu vì sao chỉ nhìn số tin trên SQS thì chưa thể kết luận đơn đã được xử lý ở phía nhận.

### Đối chiếu với công việc đã làm

Các mức dưới đây là tự đánh giá sơ bộ dựa trên bài thực hành 01–05. Những tiêu chí cần ý kiến của người làm việc cùng hoặc nhật ký tham dự được tách riêng.

| Tiêu chí | Mức | Căn cứ |
| --- | --- | --- |
| Kiến thức và kỹ năng chuyên môn | Khá | Em giải thích được cách bốn state Terraform liên kết với nhau và cách một yêu cầu đi từ ALB đến Pod. Em cần luyện thêm cách ước lượng tài nguyên trước khi triển khai. |
| Khả năng học hỏi | Tốt | Từ thắc mắc về bảng định tuyến AWS tạo sẵn, em đã phân biệt được tuyến local, tuyến qua NAT và tuyến đến DynamoDB. |
| Chủ động | Khá | Em đề xuất gom cấu hình tài nguyên phát sinh phí và dùng `lab.tfvars`. Em còn cần đối chiếu dự toán với số liệu sau khi kết thúc mỗi buổi. |
| Tinh thần trách nhiệm với sản phẩm | Khá | Em kiểm tra tới mã đơn và giỏ sau giao dịch. Phần xử lý sự kiện sau SQS vẫn ngoài phạm vi kiểm thử. |
| Tính cầu tiến | Khá | Em đã thay đổi cách tổ chức route của public và private subnet, rồi kiểm tra lại plan khi tuyến cũ cần import. |
| Giao tiếp kỹ thuật | Khá | Em có thể dùng ví dụ Catalog và MySQL để giải thích quyền truy cập. Em cần tập trình bày ngắn hơn khi chuyển từ sơ đồ sang mã. |
| Tư duy giải quyết vấn đề | Khá | Em biết tách lỗi kubeconfig, DNS và timeout khi truy cập EKS. Khi gặp tình huống mới, em vẫn cần tham khảo tài liệu và hướng dẫn. |
| Đóng góp vào dự án | Khá | Em đã cấu hình hạ tầng, áp dụng manifest và đối chiếu kết quả trên AWS cùng K9s. Ứng dụng dùng image mẫu của AWS. Em có sử dụng trợ lý AI để hỗ trợ viết mã, xử lý lỗi và kiểm thử. |

### Kỷ luật, hợp tác và tác phong

Về **kỷ luật**, em cần duy trì việc ghi lại giờ bắt đầu, thời điểm dọn tài nguyên và kết quả kiểm tra sau buổi lab. Về **hợp tác**, một việc em có thể chuẩn bị tốt hơn là ghi rõ các đầu ra người tiếp theo phải dùng khi EKS hoặc RDS được tạo lại. Về **ứng xử chuyên nghiệp**, em cần rà kỹ ảnh chụp và log trước khi chia sẻ, nhất là thông tin quản trị và địa chỉ nội bộ. Các nhận xét này chỉ phản ánh cách em thực hiện dự án. Việc đánh giá chuyên cần và phối hợp nhóm cần dựa trên trải nghiệm trực tiếp.

### Nhìn lại và chọn việc cần cải thiện

Em tự đánh giá phần kỹ thuật ở mức **Khá**. Phần em tự tin nhất là lần theo một giao dịch và chỉ ra bằng chứng ở từng bước. Phần em còn phụ thuộc vào hướng dẫn là lên kế hoạch sức chứa và xử lý tình huống khi cụm hết chỗ.

Trong lần thực hành tới, em muốn tự làm ba việc có kết quả kiểm tra rõ ràng.

1. Trước khi chọn loại máy, lập bảng số chỗ Pod cho hệ thống, ứng dụng và một lần cập nhật. So bảng dự kiến với `allocatable.pods` trên từng node.
2. Dựng lại cụm từ cấu hình đã lưu, ghi thời gian đến khi `verify.sh` chạy thành công và liệt kê những chỗ phải đổi endpoint thủ công.
3. Tách tài khoản DB dùng cho Catalog và Orders. Thử trong môi trường riêng để xác minh từng ứng dụng chỉ đọc được thông tin mà nó cần.

[Nhật ký thực tập](../1-worklog/) · [Kết quả giao dịch](../5-workshop/5.7-verify/) · [Chia sẻ và góp ý](../7-feedback/)
