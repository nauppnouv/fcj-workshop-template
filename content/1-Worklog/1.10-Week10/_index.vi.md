---
title: "Worklog Tuần 10"
date: 2024-01-01
weight: 10
chapter: false
pre: " <b> 1.10. </b> "
---

Trong Tuần 10 (16–20/11/2026), tôi cùng nhóm rà điều kiện tích hợp luồng xử lý bất đồng bộ của FCAJ Hackathon System, xuất bản nhật ký PoC Backend 2 (Tuần 6–9) và hoàn thiện bài sự kiện First Cloud AI Journey Meetup. Cuối tuần, tôi đối chiếu thiết kế định tuyến trên Application Load Balancer và rà lại dự toán cùng trình tự cleanup cho Workshop.

### Mục tiêu tuần 10

- Làm rõ quy ước bản tin SQS, đường dẫn S3 và biến môi trường cho luồng kết nối Python AI worker.
- Xuất bản song ngữ nhật ký kỹ thuật Backend 2 giai đoạn PoC (Tuần 6–9) và bài thu hoạch Event 3.
- Tìm hiểu định tuyến theo đường dẫn trên ALB và rà giả định chi phí, phạm vi credit cùng hướng dẫn cleanup.

### Các công việc đã hoàn thành trong tuần

| Thứ | Công việc đã hoàn thành | Ngày bắt đầu | Ngày hoàn thành | Nguồn tài liệu |
| --- | --- | --- | --- | --- |
| 2 | Rà quy ước bản tin Amazon SQS (kèm DLQ), đường dẫn S3 và biến môi trường cần thống nhất cho Python AI worker. Tổng hợp ghi chú vận hành, kết quả CI, Issue/PR Tuần 6–9 và lược định danh nội bộ. | 16/11/2026 | 16/11/2026 | [Issue #17][issue17], [PR #24][pr24], [PR #28][pr28], [Hàng đợi lỗi SQS][dlq] |
| 3 | Biên tập và xuất bản song ngữ Worklog Tuần 6–9 cho giai đoạn PoC Backend 2. Rà bộ ảnh slide và bản ghi First Cloud AI Journey Meetup (24/10) để lập dàn ý Event 3. | 17/11/2026 | 17/11/2026 | [Worklog Tuần 6][c-w6], [Worklog Tuần 7][c-w7], [Worklog Tuần 8][c-w8], [Worklog Tuần 9][c-w9], [Bản ghi Meetup 24/10][meetup] |
| 4 | Đối chiếu nội dung năm phiên chia sẻ tại meetup với tài liệu AWS (AWS RAM, VPC Sharing, Security Agent, Bedrock AgentCore) rồi xuất bản song ngữ trang Event 3. | 18/11/2026 | 18/11/2026 | [Cập nhật Event 3][c-ev3], [AWS RAM][ram], [Chia sẻ subnet trong VPC][vpc-share], [AWS Security Agent][sec-agent], [AgentCore Runtime][agentcore-rt], [AgentCore Memory][agentcore-mem] |
| 5 | Cùng nhóm tìm hiểu định tuyến theo đường dẫn (path-based routing) và metric theo target group trên ALB qua bài Blog 3 của Nhật Nguyễn; đối chiếu với cấu hình ALB một target của PoC. | 19/11/2026 | 19/11/2026 | [Bài đăng Blog 3][fb-blog3], [ALB listener rules][alb-rules], [Điều kiện đường dẫn ALB][alb-path], [CloudWatch metrics cho ALB][alb-cw] |
| 6 | Rà lại dự toán chi phí PoC tại Singapore trong gói 200 USD AWS Credit (tách giờ chạy EC2 160/730 giờ với tài nguyên nền RDS, ALB, EBS) và phác thảo trình tự cleanup cho Workshop. | 20/11/2026 | 20/11/2026 | [AWS Pricing Calculator][calculator], [AWS Budgets][budgets], [Xóa stack CloudFormation][cfn-delete] |

### Kết quả đạt được tuần 10

- Thống nhất các điều kiện về bản tin SQS, đường dẫn S3 và biến môi trường phục vụ tích hợp bất đồng bộ với AI worker.
- Hoàn thành xuất bản song ngữ bốn tuần nhật ký PoC (Tuần 6–9) và bài thu hoạch sự kiện Event 3.
- Đối chiếu mô hình ALB path-based routing với hạ tầng PoC hiện tại, đồng thời cập nhật giả định chi phí và khung cleanup cho Workshop.

### Bài học rút ra sau khi học

- Đối chiếu tài liệu cho Event 3 giúp tôi nắm rõ cách AWS RAM kết hợp IAM policy và Service Control Policies (SCP) để giới hạn quyền hiệu lực khi chia sẻ subnet, cũng như sự khác nhau giữa trạng thái phiên ngắn hạn trong microVM của AgentCore Runtime và bộ nhớ trích xuất bất đồng bộ qua nhiều phiên. [AWS RAM][ram], [AgentCore Runtime][agentcore-rt], [AgentCore Memory][agentcore-mem]
- Tôi rút ra `priority` của listener rule trên ALB chỉ xác định thứ tự kiểm tra điều kiện đường dẫn chứ không ưu tiên tốc độ xử lý. Việc tách target group chỉ cô lập tải khi compute và ứng dụng phía sau tách rời, đồng thời vẫn phải xét cổ chai chung ở cơ sở dữ liệu. [ALB listener rules][alb-rules], [Điều kiện đường dẫn ALB][alb-path]
- Khi chuẩn bị tích hợp qua SQS/S3, chốt sớm quy ước bản tin và dữ liệu đầu vào giúp giảm nhiều vòng kiểm tra lại. Về chi phí, gói 200 USD AWS Credit đủ cho PoC, nhưng vẫn cần tách tài nguyên tính theo giờ bật máy với thành phần chạy nền để lập hướng dẫn cleanup chính xác. [Hàng đợi lỗi SQS][dlq], [AWS Budgets][budgets], [Xóa stack CloudFormation][cfn-delete]

### Bước tiếp theo

- Phối hợp cùng nhóm chốt và hoàn thành dự án trong Tuần 11, đóng gói tư liệu kỹ thuật mảng Backend 2 cho Proposal và Workshop, đồng thời hoàn thiện các bài blog kỹ thuật còn lại cùng phần đánh giá cuối kỳ.

[issue17]: https://github.com/nhatnhm1405/fcaj-hackathon-system/issues/17
[pr24]: https://github.com/nhatnhm1405/fcaj-hackathon-system/pull/24
[pr28]: https://github.com/nhatnhm1405/fcaj-hackathon-system/pull/28
[dlq]: https://docs.aws.amazon.com/AWSSimpleQueueService/latest/SQSDeveloperGuide/sqs-dead-letter-queues.html
[c-w6]: https://github.com/nauppnouv/fcj-workshop-template/commit/63f06b51fd502c6cb5e2159905e2555231367447
[c-w7]: https://github.com/nauppnouv/fcj-workshop-template/commit/dc81f5631743f39c728da699a180c975ac2d550a
[c-w8]: https://github.com/nauppnouv/fcj-workshop-template/commit/36e70ae61f5764c256aa4d7c9993226f1391bc58
[c-w9]: https://github.com/nauppnouv/fcj-workshop-template/commit/b5dca8d6ac4bf6e7f009964525164b409664ae57
[meetup]: https://www.youtube.com/watch?v=dJiP5890kTg
[c-ev3]: https://github.com/nauppnouv/fcj-workshop-template/commit/702a2213b08470ae4e5e78873435fd439601d6fa
[ram]: https://docs.aws.amazon.com/ram/latest/userguide/what-is.html
[vpc-share]: https://docs.aws.amazon.com/vpc/latest/userguide/vpc-sharing.html
[sec-agent]: https://docs.aws.amazon.com/securityagent/latest/userguide/what-is.html
[agentcore-rt]: https://docs.aws.amazon.com/bedrock-agentcore/latest/devguide/runtime-how-it-works.html
[agentcore-mem]: https://docs.aws.amazon.com/bedrock-agentcore/latest/devguide/memory-types.html
[fb-blog3]: https://www.facebook.com/share/p/1J4pG2kSVh/
[alb-rules]: https://docs.aws.amazon.com/elasticloadbalancing/latest/application/listener-rules.html
[alb-path]: https://docs.aws.amazon.com/elasticloadbalancing/latest/application/rule-condition-types.html#path-conditions
[alb-cw]: https://docs.aws.amazon.com/elasticloadbalancing/latest/application/load-balancer-cloudwatch-metrics.html
[calculator]: https://calculator.aws/
[budgets]: https://docs.aws.amazon.com/cost-management/latest/userguide/budgets-managing-costs.html
[cfn-delete]: https://docs.aws.amazon.com/AWSCloudFormation/latest/UserGuide/cfn-console-delete-stack.html
