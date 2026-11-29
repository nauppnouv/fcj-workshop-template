---
title: "Tự đánh giá"
date: 2026-11-27
weight: 6
chapter: false
pre: " <b> 6. </b> "
---

Trong kỳ thực tập tại **Công ty TNHH Amazon Web Services Việt Nam** (chương trình **Workforce Bootcamp - First Cloud AI Journey**) từ ngày **14/09/2026** đến ngày **14/12/2026**, tôi làm việc cùng nhóm **NightFuryV** và phụ trách mảng **Backend 2** cho dự án **FCAJ Hackathon System** (**SEAL Hackathon Management System**).

Giai đoạn đầu thực sự khá vất vả với tôi và cả nhóm: số lượng dịch vụ AWS nhiều, lại là lần đầu tiên cả nhóm phối hợp dùng nhiều dịch vụ đám mây cùng lúc trong một hệ thống nên mất khá nhiều thời gian chỉ để hiểu đúng từng dịch vụ làm gì, đặt ở đâu và kết nối với nhau ra sao. Khâu khiến cả nhóm đau đầu nhất là thảo luận và thống nhất được kiến trúc tổng thể trước khi bắt tay vào dựng môi trường.

Khi đã nắm rõ hơn vai trò của từng thành phần, tôi bắt đầu áp dụng vào việc thiết lập và kiểm tra hạ tầng thực tế cho dự án:

- **Thiết lập dịch vụ cho môi trường PoC:** Cấu hình và kiểm kê các thành phần tại Region Singapore gồm phân phối frontend qua CloudFront kết hợp S3 private (OAC), tạo các hàng đợi công việc/kết quả trên Amazon SQS kèm hàng đợi lỗi (DLQ), vùng lưu trữ tệp trên Amazon S3, và thiết lập Application Load Balancer (ALB) đi kèm chứng chỉ HTTPS trên AWS Certificate Manager (ACM) xác minh qua DNS.
- **Xây dựng luồng CI/CD và phát hành:** Thiết lập workflow trên GitHub Actions đóng gói Docker image, đẩy lên Amazon ECR và gửi lệnh triển khai xuống Amazon EC2 qua AWS Systems Manager (SSM) ghim theo image digest để luôn đối chiếu được chính xác phiên bản đang chạy.
- **Rà soát cơ sở dữ liệu và quyền truy cập trước khi deploy:** Đối chiếu bản dump MySQL 8.0 với mapping ứng dụng để phát hiện sớm rủi ro phân biệt chữ hoa/thường (`lower_case_table_names`) trước khi kết nối tới Amazon RDS for MySQL 8.4 ở subnet private; phân tách quyền IAM theo nhiệm vụ cho bốn thành viên trong nhóm, quyền runtime trên EC2 và cấu hình OIDC cho GitHub Actions.

Nhìn lại toàn bộ quá trình học và làm dự án, tôi tự đánh giá bản thân theo các tiêu chí dưới đây:

| STT | Tiêu chí | Mô tả | Tốt | Khá | Trung bình |
| --- | --- | --- | --- | --- | --- |
| 1 | **Kiến thức và kỹ năng chuyên môn** | Hiểu biết về ngành, áp dụng kiến thức vào thực tế, kỹ năng sử dụng công cụ, chất lượng công việc | ☐ | ✅ | ☐ |
| 2 | **Khả năng học hỏi** | Tiếp thu kiến thức mới, học hỏi nhanh | ✅ | ☐ | ☐ |
| 3 | **Chủ động** | Tự tìm hiểu, nhận nhiệm vụ mà không chờ chỉ dẫn | ✅ | ☐ | ☐ |
| 4 | **Tinh thần trách nhiệm** | Hoàn thành công việc đúng hạn, đảm bảo chất lượng | ✅ | ☐ | ☐ |
| 5 | **Kỷ luật** | Tuân thủ giờ giấc, nội quy, quy trình làm việc | ✅ | ☐ | ☐ |
| 6 | **Tính cầu tiến** | Sẵn sàng nhận feedback và cải thiện bản thân | ✅ | ☐ | ☐ |
| 7 | **Giao tiếp** | Trình bày ý tưởng, báo cáo công việc rõ ràng | ☐ | ✅ | ☐ |
| 8 | **Hợp tác nhóm** | Làm việc hiệu quả với đồng nghiệp, tham gia nhóm | ✅ | ☐ | ☐ |
| 9 | **Ứng xử chuyên nghiệp** | Tôn trọng đồng nghiệp, đối tác, môi trường làm việc | ✅ | ☐ | ☐ |
| 10 | **Tư duy giải quyết vấn đề** | Nhận diện vấn đề, đề xuất giải pháp, sáng tạo | ☐ | ✅ | ☐ |
| 11 | **Đóng góp vào dự án/tổ chức** | Hiệu quả công việc, sáng kiến cải tiến, ghi nhận từ team | ✅ | ☐ | ☐ |
| 12 | **Tổng thể** | Đánh giá chung về toàn bộ quá trình thực tập | ✅ | ☐ | ☐ |

### Cần cải thiện

- **Củng cố nền tảng kiến trúc Cloud rộng hơn:** Tôi nắm được những dịch vụ mình trực tiếp cấu hình nhưng chưa thực sự hiểu sâu hết các lựa chọn khác trên AWS, dẫn đến lúc đầu tham gia thiết kế kiến trúc tổng thể cùng nhóm còn lúng túng.
- **Ước lượng thời gian kiểm thử tích hợp:** Khi làm việc với luồng bất đồng bộ qua SQS/S3 nối tới AI worker, tôi ước lượng thời gian kiểm thử đầu cuối chưa sát vì phát sinh nhiều điều kiện phụ thuộc về môi trường và dữ liệu đầu vào.
- **Giao tiếp khi chốt hợp đồng kỹ thuật trong nhóm:** Cần làm rõ sớm và chi tiết hơn các quy ước về API, cấu trúc bản tin hàng đợi và điều kiện bàn giao giữa các thành viên ngay từ đầu để giảm việc phải hỏi lại nhiều vòng.
