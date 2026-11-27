---
title: "Blog 2 - AWS Lambda Concurrency"
date: 2026-10-30
weight: 2
chapter: false
pre: " <b> 3.2. </b> "
---

# Lambda còn dư concurrency, vì sao vẫn bị throttle?

- **Ngày đăng:** 30/10/2026.
- **Bài đăng gốc:** [Xem bài viết trên Facebook](https://www.facebook.com/share/p/1FuMTc6Dtk/).
- **Ngôn ngữ bài đăng gốc:** Tiếng Việt.

Khi tìm hiểu AWS Lambda, mình thấy một tình huống khá thú vị trong tài liệu AWS: nhu cầu concurrency vẫn thấp hơn quota, nhưng request vẫn có thể bị throttle.

Nguyên nhân là Lambda có giới hạn cả số lượt thực thi đồng thời và số request mỗi giây.

Concurrency là số lượt thực thi đang diễn ra cùng lúc. Có thể ước tính bằng công thức:

> **Concurrency ≈ số request mỗi giây × thời gian xử lý trung bình tính bằng giây**

![Sơ đồ vòng đời thực thi và số lượng request đồng thời theo thời gian trên AWS Lambda.](/images/blogs/lambda-concurrency-timeline.jpg)

Nguồn ảnh: [AWS Documentation](https://docs.aws.amazon.com/lambda/latest/dg/lambda-concurrency.html).

Giả sử một function được gọi đồng bộ, nhận 30.000 request mỗi giây và cần trung bình 20 ms để xử lý mỗi request.

Concurrency cần thiết để phục vụ toàn bộ tải là:

> **30.000 × 0,02 = 600 lượt thực thi đồng thời.**

Nếu quota concurrency của tài khoản trong Region đang xét là 1.000, con số 600 có vẻ vẫn nằm trong khả năng phục vụ. Vậy tại sao request vẫn bị từ chối?

**Còn một giới hạn khác: request mỗi giây.**

Đối với lời gọi đồng bộ, Lambda áp dụng giới hạn request mỗi giây ở cấp tài khoản bằng **10 lần quota concurrency**, trong cùng một AWS Region.

Với quota concurrency bằng 1.000, giới hạn tương ứng là 10.000 request mỗi giây. Nhu cầu 30.000 request mỗi giây đã vượt giới hạn này, dù concurrency tính toán chỉ là 600.

Lưu ý: 600 là nhu cầu ước tính nếu toàn bộ request được phục vụ. Khi một phần request đã bị throttle, concurrency thực tế quan sát được có thể thấp hơn.

### Vậy tăng quota là giải quyết xong?

Trong ví dụ này, tăng quota concurrency lên ít nhất 3.000 sẽ nâng giới hạn request ở cấp tài khoản lên 30.000 request mỗi giây.

Tuy nhiên, vẫn cần kiểm tra thêm:

- Function có được cấu hình **reserved concurrency** — mức concurrency dành riêng đồng thời giới hạn function — hay không.
- Tải có tăng đột ngột vượt tốc độ scale của function hay không.
- Các function khác trong cùng Region đang sử dụng hoặc được cấp bao nhiêu concurrency.

Vì vậy, tăng quota cần đi cùng việc xác định đúng nguyên nhân gây throttle.

### Trên CloudWatch nên xem gì?

Có thể bắt đầu với các metric:

- `ConcurrentExecutions`: số lượt thực thi đồng thời.
- `Throttles`: số request bị Lambda throttle.
- `Duration`: thời gian xử lý của function.
- `Invocations`: số lần code của function thực sự được gọi.

Một điểm dễ bỏ sót: request bị throttle không được tính vào `Invocations` hoặc `Errors`. Vì vậy, chỉ nhìn `Errors` thấp chưa đủ để kết luận Lambda đang tiếp nhận tốt toàn bộ tải.

Điều mình rút ra: **khi đánh giá khả năng chịu tải của Lambda, cần nhìn đồng thời concurrency, request mỗi giây và tốc độ tăng tải.**

Nguồn tham khảo:

- [AWS Lambda — Understanding concurrency](https://docs.aws.amazon.com/lambda/latest/dg/lambda-concurrency.html)
- [AWS Lambda — CloudWatch metrics](https://docs.aws.amazon.com/lambda/latest/dg/monitoring-metrics-types.html)

#AWS #AWSStudyGroup #FCAJ #AWSLambda #Serverless #CloudWatch
