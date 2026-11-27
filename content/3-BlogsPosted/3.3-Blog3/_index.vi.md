---
title: "Blog 3 - Application Load Balancer"
date: 2026-11-19
weight: 3
chapter: false
pre: " <b> 3.3. </b> "
---

# Người xem sản phẩm và người đặt hàng vào giờ cao điểm như săn sale có nên dùng chung một nhóm backend?

- **Ngày đăng:** 19/11/2026.
- **Tác giả:** Nhật Nguyễn (thành viên cùng nhóm NightFuryV).
- **Bài đăng gốc:** [Xem bài viết trên Facebook](https://www.facebook.com/share/p/1J4pG2kSVh/).
- **Ngôn ngữ bài đăng gốc:** Tiếng Việt.

Ở bài trước, mình có bàn về chuyện website đã có Load Balancer và thêm EC2 nhưng vẫn chậm vì nghẽn ở database. Lần này, thử nhìn từ một góc khác: khi nhiều người cùng săn sale, có người chỉ xem sản phẩm, có người đang đặt hàng, liệu hai loại request này có nên được xử lý chung trên một nhóm backend?

**Bài toán:** Một website bán hàng mở chương trình giảm giá, người dùng cùng vào xem sản phẩm, tải lại trang, rồi bấm đặt hàng. Lượng truy cập tăng nhưng không phải request nào cũng làm cùng một việc: có người chỉ xem giá, có người đang tạo đơn. Nếu cả hai đều được xử lý trên cùng một nhóm backend đang bận, người đã chọn được món hàng cũng có thể phải chờ lâu ở bước đặt mua. Vậy ngoài việc thêm máy, liệu có thể tách hai luồng này ra để cấp tài nguyên theo từng nhu cầu không?

Thử xét một mô hình giả định: phía trước vẫn là một Application Load Balancer (ALB), nhưng phía sau có hai nhóm EC2 riêng. Nhóm Danh mục (`Catalog`) xử lý việc xem sản phẩm, nhóm Đơn hàng (`Orders`) xử lý việc tạo và xem đơn. Mỗi nhóm trong hình có hai EC2 để minh họa, chưa phải số máy được tính toán từ tải thực tế.

![Sơ đồ Application Load Balancer định tuyến theo đường dẫn URL tới hai target group Catalog và Orders riêng biệt.](/images/blogs/alb-path-based-routing.jpg)

### Nhưng một ALB thì làm sao biết request cần vào nhóm nào?

ALB có thể định tuyến dựa trên đường dẫn URL, gọi là **path-based routing**. Chẳng hạn request `/products/123` được chuyển đến nhóm Danh mục, còn `/orders/create` được chuyển đến nhóm Đơn hàng. Cùng một website, người dùng vẫn truy cập qua một ALB, nhưng request được đưa đến nhóm backend xử lý chức năng tương ứng.

Trên AWS Console, ta cấu hình bằng **listener rules**. Listener HTTPS ở cổng `443` nhận request, rule có điều kiện `/products/*` thì forward tới target group Danh mục; rule `/orders/*` thì forward tới target group Đơn hàng. Target group hiểu đơn giản là nhóm các backend nhận request. ALB chọn nhóm theo rule, rồi phân phối request tới target trong nhóm đó.

Có một chi tiết dễ nhầm: **priority** của rule là thứ tự kiểm tra điều kiện, số nhỏ được xét trước. Nó không có nghĩa request đặt hàng sẽ được xử lý nhanh hơn request xem sản phẩm. Với ví dụ này, nếu không khớp rule nào thì có thể cấu hình default action trả `404`; ứng dụng thật cần chọn cách xử lý mặc định phù hợp với các đường dẫn còn lại.

### Vậy tách ra thì được gì?

Giả sử nhóm Danh mục bận vì nhiều người liên tục xem sản phẩm, ta có thể bổ sung EC2 cho riêng nhóm đó, thay vì tăng cả các máy xử lý đơn hàng. Nếu sau này cấu hình Auto Scaling, mỗi nhóm chức năng có thể dùng Auto Scaling group và chính sách riêng. Đây là phần cần thiết kế thêm, không phải cứ tạo hai target group là ALB tự tăng số máy.

Tuy nhiên, việc tách phải có ở cả phía ứng dụng. Nếu cùng đăng ký các EC2 đang chạy toàn bộ backend vào hai target group, tài nguyên xử lý vẫn là những máy đó. Trong mô hình đang xét, hai nhóm có EC2 riêng và ứng dụng trên từng nhóm phải xử lý được các đường dẫn tương ứng. Chỉ đổi rule không tự chia một backend thành hai phần độc lập.

Tách nhóm cũng chưa bảo đảm lúc săn sale ai đặt hàng cũng thành công. Nếu hai nhóm vẫn phụ thuộc vào cùng một database hoặc một dịch vụ đang quá tải, chúng vẫn có thể ảnh hưởng lẫn nhau. Những việc như kiểm tra tồn kho, tránh tạo đơn trùng khi người dùng bấm lại cũng cần được xử lý ở phía ứng dụng và dữ liệu.

Ngoài ra, nhiều nhóm backend hơn đồng nghĩa phải quản lý thêm deployment, cấu hình và tài nguyên. Với website nhỏ, chưa có vấn đề tải rõ ràng, việc tách sớm có thể khiến vận hành phức tạp hơn mà chưa mang lại lợi ích tương xứng.

### Kiểm chứng mô hình như thế nào?

Nếu muốn kiểm chứng hướng này, mình sẽ thử hai kịch bản: chỉ tăng request xem sản phẩm, rồi giữ luồng đó và gửi thêm request tạo đơn. Quan sát `TargetResponseTime`, `HTTPCode_Target_5XX_Count` theo từng target group, kết hợp log ứng dụng và số request tạo đơn thành công. Đây mới là cách kiểm tra xem việc tách nhóm có giúp luồng đặt hàng hoạt động ổn hơn hay không; hiện bài chỉ phân tích mô hình, chưa có kết quả load test.

Điều mình thấy đáng tìm hiểu ở đây là ALB còn cho phép đưa từng loại request đến nhóm backend phù hợp. Nhưng quyết định tách lúc nào, tách đến đâu vẫn phải dựa trên cách ứng dụng hoạt động và vấn đề đang gặp. Nếu website bắt đầu chậm trong giờ cao điểm, bạn sẽ ưu tiên thêm máy cho cả backend hay tìm xem chức năng nào đang tạo ra phần lớn tải trước?

Nguồn tham khảo:

- [Listener rules for your Application Load Balancer](https://docs.aws.amazon.com/elasticloadbalancing/latest/application/listener-rules.html)
- [Condition types for listener rules: Path conditions](https://docs.aws.amazon.com/elasticloadbalancing/latest/application/rule-condition-types.html#path-conditions)
- [CloudWatch metrics for your Application Load Balancer](https://docs.aws.amazon.com/elasticloadbalancing/latest/application/load-balancer-cloudwatch-metrics.html)
- [Use Elastic Load Balancing with EC2 Auto Scaling](https://docs.aws.amazon.com/autoscaling/ec2/userguide/autoscaling-load-balancer.html)

#AWS #LoadBalancing #ApplicationLoadBalancer #EC2 #AutoScaling #CloudWatch #AWSStudyGroupVN
