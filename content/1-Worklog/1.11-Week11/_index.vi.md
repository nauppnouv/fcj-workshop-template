---
title: "Worklog Tuần 11"
date: 2024-01-01
weight: 11
chapter: false
pre: " <b> 1.11. </b> "
---

Trong Tuần 11 (23–27/11/2026), tôi cùng nhóm NightFuryV chốt phạm vi cuối, hoàn thành dự án FCAJ Hackathon System và bàn giao tư liệu triển khai, xác minh, cleanup mảng Backend 2 cho Proposal và Workshop. Song song đó, tôi cập nhật Event 3, xuất bản song ngữ Blog 2 và Blog 3, chuẩn hóa điều hướng Worklog và hoàn thành Tự đánh giá, Góp ý.

### Mục tiêu tuần 11

- Cùng nhóm NightFuryV hoàn thành dự án FCAJ Hackathon System và thống nhất cấu trúc Proposal, Workshop theo hạn nộp cuối kỳ.
- Bàn giao tư liệu triển khai, xác minh và thứ tự dọn dẹp tài nguyên mảng Backend 2.
- Cập nhật trang Event 3, xuất bản song ngữ Blog 2, Blog 3 và hoàn thành phần Tự đánh giá, Góp ý.

### Các công việc đã hoàn thành trong tuần

| Thứ | Công việc đã hoàn thành | Ngày bắt đầu | Ngày hoàn thành | Nguồn tài liệu |
| --- | --- | --- | --- | --- |
| 2 | Tiếp nhận quy cách và hạn nộp báo cáo cuối kỳ (`30/11/2026`). Cùng nhóm NightFuryV chốt phạm vi hoàn thiện dự án và phân công đóng gói Proposal, Workshop theo khung AWS Well-Architected. | 23/11/2026 | 23/11/2026 | [Repo dự án][repo], [AWS Well-Architected Framework][wa] |
| 3 | Rà lần cuối hạ tầng Backend 2 và hoàn tất tư liệu bàn giao cho Proposal, Workshop: luồng GitHub Actions → ECR digest → SSM/EC2, ALB/ACM HTTPS, SQS/DLQ và lưu ý `lower_case_table_names` trên RDS MySQL 8.4. | 24/11/2026 | 24/11/2026 | [PR #24][pr24], [PR #28][pr28], [Kéo image ECR theo digest][ecr], [SSM Run Command][ssm], [Xác minh ACM qua DNS][acm], [RDS for MySQL][mysql] |
| 4 | Cùng nhóm nghiệm thu các thành phần để chốt hoàn thành dự án và thống nhất thứ tự cleanup (ALB, EC2, RDS, S3 versioning, ECR, CloudFormation). Sắp xếp lại mở đầu và thêm ảnh tham dự cho Event 3 song ngữ. | 25/11/2026 | 25/11/2026 | [Cập nhật Event 3][c-ev3-fix], [Làm trống S3 bucket][s3-empty], [Xóa stack CloudFormation][cfn-delete] |
| 5 | Đối chiếu tài liệu AWS cho Blog 2 (Lambda concurrency, giới hạn RPS và CloudWatch metrics) cùng Blog 3 (ALB path conditions, target-group metrics); rà chéo bộ tài liệu dự án đã chốt. | 26/11/2026 | 26/11/2026 | [Bài đăng Blog 2][fb-blog2], [Lambda concurrency][lambda-conc], [CloudWatch metrics cho Lambda][lambda-cw], [Bài đăng Blog 3][fb-blog3], [CloudWatch metrics cho ALB][alb-cw] |
| 6 | Cập nhật thông tin nhóm `NightFuryV` và thời gian thực tập (`14/09/2026 – 14/12/2026`) ở trang chủ. Xuất bản song ngữ Blog 2, Blog 3, chuẩn hóa `weight` Worklog và hoàn thành Tự đánh giá, Góp ý. | 27/11/2026 | 27/11/2026 | [Cập nhật trang chủ][c-home], [Hoàn thiện Blog 2–3 và đánh giá][c-batch], [Auto Scaling với ELB][asg-elb] |

**Ghi chú cuối tuần (28/11):** Đồng bộ lại nhãn hiển thị thông tin nhóm trên trang chủ tiếng Anh và tiếng Việt ([commit `293e5a0`][c-group1], [commit `5862b74`][c-group2]).

### Kết quả đạt được tuần 11

- Chốt phạm vi cuối và hoàn thành dự án FCAJ Hackathon System cùng nhóm NightFuryV, bàn giao đủ tư liệu Backend 2 cho Proposal và Workshop.
- Cập nhật bố cục, ảnh tham dự cho Event 3 và xuất bản song ngữ Blog 2, Blog 3 kèm sơ đồ minh họa.
- Chuẩn hóa thông tin trang chủ, thứ tự 12 tuần Worklog và hoàn thành song ngữ hai mục Tự đánh giá, Góp ý.

### Bài học rút ra sau khi học

- Đối chiếu lại Blog 2 giúp tôi nắm chắc điểm dễ nhầm: dù concurrency ước tính thấp hơn quota vùng, lời gọi đồng bộ vẫn bị throttle nếu tốc độ gửi request vượt ngưỡng cấp tài khoản (`10 × concurrency quota`). Vì request bị throttle không tính vào `Invocations` hay `Errors`, cần xem trực tiếp `Throttles` và `ConcurrentExecutions` trên CloudWatch. [Lambda concurrency][lambda-conc], [CloudWatch metrics cho Lambda][lambda-cw]
- Tôi rút ra rằng khác với vận hành PoC nội bộ, hướng dẫn Workshop phải ghi rõ điều kiện đầu vào, tham số thay thế và thứ tự xóa tài nguyên phụ thuộc — như làm trống object/version trên S3 hoặc xóa image ECR trước khi xóa stack — để tránh sót chi phí. [Làm trống S3 bucket][s3-empty], [Xóa stack CloudFormation][cfn-delete]
- Tổng kết dự án cùng nhóm giúp tôi xác định ba hướng cải thiện: mở rộng kiến thức kiến trúc ngoài các dịch vụ trực tiếp dựng, dự phòng thời gian cho phụ thuộc môi trường khi test luồng AI worker bất đồng bộ và chốt sớm hợp đồng API/queue. [AWS Well-Architected Framework][wa], [Auto Scaling với ELB][asg-elb]

### Bước tiếp theo

- Rà soát lần cuối toàn bộ liên kết, hình ảnh và định dạng song ngữ trên báo cáo trước hạn nộp `30/11/2026`; thực hiện dọn dẹp tài nguyên AWS theo kế hoạch của nhóm và cập nhật nhật ký Tuần 12 sau.

[repo]: https://github.com/nhatnhm1405/fcaj-hackathon-system
[wa]: https://docs.aws.amazon.com/wellarchitected/latest/framework/welcome.html
[pr24]: https://github.com/nhatnhm1405/fcaj-hackathon-system/pull/24
[pr28]: https://github.com/nhatnhm1405/fcaj-hackathon-system/pull/28
[ecr]: https://docs.aws.amazon.com/AmazonECR/latest/userguide/docker-pull-ecr-image.html
[ssm]: https://docs.aws.amazon.com/systems-manager/latest/userguide/run-command.html
[acm]: https://docs.aws.amazon.com/acm/latest/userguide/dns-validation.html
[mysql]: https://docs.aws.amazon.com/AmazonRDS/latest/UserGuide/MySQL.KnownIssuesAndLimitations.html
[c-ev3-fix]: https://github.com/nauppnouv/fcj-workshop-template/commit/78e4aec224a0a4abcc5581f6150f242fa7abd6d6
[s3-empty]: https://docs.aws.amazon.com/AmazonS3/latest/userguide/empty-bucket.html
[cfn-delete]: https://docs.aws.amazon.com/AWSCloudFormation/latest/UserGuide/cfn-console-delete-stack.html
[fb-blog2]: https://www.facebook.com/share/p/1FuMTc6Dtk/
[lambda-conc]: https://docs.aws.amazon.com/lambda/latest/dg/lambda-concurrency.html
[lambda-cw]: https://docs.aws.amazon.com/lambda/latest/dg/monitoring-metrics-types.html
[fb-blog3]: https://www.facebook.com/share/p/1J4pG2kSVh/
[alb-cw]: https://docs.aws.amazon.com/elasticloadbalancing/latest/application/load-balancer-cloudwatch-metrics.html
[c-home]: https://github.com/nauppnouv/fcj-workshop-template/commit/83bf1b850a3c968460444a6bc564b144489ddec0
[c-batch]: https://github.com/nauppnouv/fcj-workshop-template/commit/07fbb8071e8f32554205f36a4ffd4e158b48b557
[asg-elb]: https://docs.aws.amazon.com/autoscaling/ec2/userguide/autoscaling-load-balancer.html
[c-group1]: https://github.com/nauppnouv/fcj-workshop-template/commit/293e5a02e70d23536fd1d8233d2740809e85001c
[c-group2]: https://github.com/nauppnouv/fcj-workshop-template/commit/5862b74de303baa2b7aec76bc2d5d046564f2624
