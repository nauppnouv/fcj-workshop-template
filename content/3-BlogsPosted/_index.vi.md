---
title: "Các bài blog đã đăng"
date: 2026-11-19
weight: 3
chapter: false
pre: " <b> 3. </b> "
---

Phần này tổng hợp ba bài viết kỹ thuật của nhóm **NightFuryV** chia sẻ trên cộng đồng [AWS Study Group](https://www.facebook.com/groups/awsstudygroupfcj), gồm hai bài do tôi viết và một bài của thành viên cùng nhóm. Mỗi bài kèm nội dung chi tiết, liên kết bài đăng gốc và tài liệu tham khảo chính thức từ AWS.

### [Blog 1 - Một message SQS, vì sao có thể gửi email nhiều lần?](3.1-blog1/)

**Ngày đăng:** 22/10/2026 · **Tác giả:** Trần Vương Quân · [Bài đăng gốc trên Facebook](https://www.facebook.com/share/p/1CJMAYWQBf/)

Bài viết giải thích cách visibility timeout của Amazon SQS có thể khiến message được xử lý lại khi worker vẫn đang chạy. Tình huống timeout 30 giây và tác vụ 45 giây minh họa nguy cơ gửi email trùng, từ đó trình bày các lưu ý về gia hạn timeout, idempotency và dead-letter queue.

### [Blog 2 - Lambda còn dư concurrency, vì sao vẫn bị throttle?](3.2-blog2/)

**Ngày đăng:** 30/10/2026 · **Tác giả:** Trần Vương Quân · [Bài đăng gốc trên Facebook](https://www.facebook.com/share/p/1FuMTc6Dtk/)

Bài viết phân tích tình huống nhu cầu concurrency tính toán (600) vẫn thấp hơn quota tài khoản (1.000) nhưng lời gọi đồng bộ vào AWS Lambda vẫn bị throttle do chạm giới hạn request mỗi giây bằng 10 lần quota concurrency, kèm các điểm cần kiểm tra về reserved concurrency, tốc độ tăng tải và metric trên CloudWatch.

### [Blog 3 - Người xem sản phẩm và người đặt hàng vào giờ cao điểm như săn sale có nên dùng chung một nhóm backend?](3.3-blog3/)

**Ngày đăng:** 19/11/2026 · **Tác giả:** Nhật Nguyễn (nhóm NightFuryV) · [Bài đăng gốc trên Facebook](https://www.facebook.com/share/p/1J4pG2kSVh/)

Bài viết xét mô hình dùng path-based routing trên Application Load Balancer để tách luồng xem sản phẩm (`/products/*`) và luồng đặt hàng (`/orders/*`) sang hai target group EC2 riêng, đồng thời làm rõ giới hạn về tầng ứng dụng, nút thắt cơ sở dữ liệu dùng chung và cách kiểm chứng qua CloudWatch metrics.
