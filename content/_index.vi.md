---
title: "Báo cáo thực tập"
date: 2026-10-01
weight: 1
chapter: false
---

# Báo cáo thực tập

## Triển khai ứng dụng theo kiến trúc microservices trên Amazon EKS

Dự án sử dụng ứng dụng mẫu Retail Store của AWS để minh họa cách triển khai năm dịch vụ trên Amazon EKS. Terraform quản lý hạ tầng AWS. Kubernetes quản lý phiên bản và cấu hình của từng dịch vụ. Báo cáo trình bày cách các dịch vụ kết nối với nhau, truy cập dữ liệu và xử lý một đơn hàng thử.

[Kiến trúc và chi phí](2-proposal/) · [Làm theo Workshop](5-workshop/) · [Đọc kết quả kiểm thử](5-workshop/5.7-verify/)

### Thông tin sinh viên

<div style="display:flex;gap:1.6rem;flex-wrap:wrap;align-items:flex-start;margin:1.2rem 0 1.6rem">
<div style="width:168px;max-width:100%;border-radius:6px;overflow:hidden">

![Võ Đàm Thành Luân](../static/images/avatar.jpg)

</div>
<dl style="flex:1 1 320px;margin:0;overflow-wrap:anywhere">
<dt style="font-size:.88em;font-weight:600;color:#465b70">Họ và tên</dt><dd style="margin:0 0 .46rem 0">Võ Đàm Thành Luân</dd>
<dt style="font-size:.88em;font-weight:600;color:#465b70">Trường</dt><dd style="margin:0 0 .46rem 0">Đại học Công nghệ Kỹ thuật TP.HCM</dd>
<dt style="font-size:.88em;font-weight:600;color:#465b70">Ngành</dt><dd style="margin:0 0 .46rem 0">An toàn thông tin</dd>
<dt style="font-size:.88em;font-weight:600;color:#465b70">Lớp</dt><dd style="margin:0 0 .46rem 0">22162A</dd>
<dt style="font-size:.88em;font-weight:600;color:#465b70">Công ty thực tập</dt><dd style="margin:0 0 .46rem 0">Công ty TNHH Amazon Web Services Viet Nam</dd>
<dt style="font-size:.88em;font-weight:600;color:#465b70">Vị trí thực tập</dt><dd style="margin:0 0 .46rem 0">Workforce Bootcamp - First Cloud AI Journey</dd>
<dt style="font-size:.88em;font-weight:600;color:#465b70">Thời gian thực tập</dt><dd style="margin:0 0 .46rem 0">Từ ngày 01/10/2026 đến ngày 31/12/2026</dd>
<dt style="font-size:.88em;font-weight:600;color:#465b70">Email</dt><dd style="margin:0 0 .46rem 0">thanhluanvodam7@gmail.com</dd>
<dt style="font-size:.88em;font-weight:600;color:#465b70">Số điện thoại</dt><dd style="margin:0 0 .46rem 0">0866473785</dd>
</dl>
</div>

### Nội dung báo cáo

1. [Nhật ký công việc](1-worklog/) ghi lại 12 tuần từ 01/10 đến 19/12.
2. [Đề xuất dự án](2-proposal/) trình bày bài toán, thiết kế, chi phí và rủi ro.
3. [Blog kỹ thuật](3-blogsposted/) phân tích cách chuyển dữ liệu từ ElastiCache for Redis sang DynamoDB qua AWS Lambda.
4. [Sự kiện đã tham gia](4-eventparticipated/).
5. [Workshop](5-workshop/) gồm tám phần, từ chuẩn bị đến dọn tài nguyên.
6. [Tự đánh giá](6-self-evaluation/) dựa trên các tình huống thực hành.
7. [Chia sẻ và góp ý](7-feedback/) về cách học và những điều muốn cải thiện.

**Phạm vi đến ngày 20/12/2026.** Terraform quản lý hạ tầng bài 01–04. Bài 05 triển khai năm dịch vụ bằng Kubernetes từ image `1.3.0` có sẵn trên Amazon ECR Public. Tự xây dựng image và tự động hóa phát hành là hướng phát triển tiếp theo.
