---
title: "Worklog Tuần 2"
date: 2024-01-01
weight: 2
chapter: false
pre: " <b> 1.2. </b> "
---

Trong tuần thứ hai (21/09/2026–25/09/2026), tôi học các chủ đề AWS networking và thực hành với VPC, EC2 cùng Route 53 Resolver. Tôi ghi lại nội dung theo từng ngày, từ nền tảng mạng đến kiểm tra Hybrid DNS và dọn dẹp tài nguyên.

### Mục tiêu tuần 2

- Hiểu cách tổ chức VPC, CIDR, subnet và route table; xác định đường đi của lưu lượng mạng.
- Phân biệt Security Group và Network ACL, đồng thời xem xét cả lưu lượng đi và chiều phản hồi khi kiểm tra kết nối.
- Xây dựng môi trường public/private subnet, kết nối EC2 và tìm hiểu cách quản trị máy private qua EC2 Instance Connect Endpoint.
- So sánh VPC Peering, Transit Gateway, Site-to-Site VPN, Direct Connect và các loại load balancer ở mức lựa chọn kiến trúc.
- Cấu hình các thành phần Hybrid DNS với Route 53 Resolver và kiểm tra phân giải tên miền.
- Xác định phạm vi quản lý của CloudFormation và dọn dẹp các tài nguyên theo quan hệ phụ thuộc.

### Các công việc đã hoàn thành trong tuần

| Thứ | Công việc đã hoàn thành | Ngày bắt đầu | Ngày hoàn thành | Nguồn tài liệu |
| --- | --- | --- | --- | --- |
| 2 | Đã học nền tảng VPC, CIDR, subnet, route table, IGW và NAT; phân biệt SG với NACL; tìm hiểu tổng quan VPC Peering, Transit Gateway, Site-to-Site VPN, Direct Connect và load balancer. | 21/09/2026 | 21/09/2026 | [Module 02-01](https://www.youtube.com/watch?v=O9Ac_vGHquM), [02-02](https://www.youtube.com/watch?v=BPuD1l2hEQ4), [02-03](https://www.youtube.com/watch?v=CXU8D3kyxIc); [VPC CIDR](https://docs.aws.amazon.com/vpc/latest/userguide/vpc-cidr-blocks.html), [Security Groups](https://docs.aws.amazon.com/vpc/latest/userguide/vpc-security-groups.html), [Network ACLs](https://docs.aws.amazon.com/vpc/latest/userguide/vpc-network-acls.html) |
| 3 | Đã tìm hiểu cách subnet gắn với route table, vai trò của IGW và NAT Gateway, quy tắc SG/NACL và cách dùng VPC Resource Map để quan sát các thành phần mạng. | 22/09/2026 | 22/09/2026 | [Playlist Module 02, video 4–11](https://www.youtube.com/playlist?list=PLahN4TLWtox2a3vElknwzU_urND8hLn1i); [FCJ Lab03](https://000003.awsstudygroup.com/); [Subnet sizing](https://docs.aws.amazon.com/vpc/latest/userguide/subnet-sizing.html) |
| 4 | Đã cấu hình VPC mẫu `10.10.0.0/16` với hai public và hai private subnet trên hai AZ, IGW, route table, security groups và EC2; kiểm tra kết nối, NAT Gateway và truy cập private EC2 qua EICE. | 23/09/2026 | 23/09/2026 | [Playlist Module 02, video 12–20](https://www.youtube.com/playlist?list=PLahN4TLWtox2a3vElknwzU_urND8hLn1i); [FCJ Lab03](https://000003.awsstudygroup.com/); [EC2 Instance Connect Endpoint](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/connect-with-ec2-instance-connect-endpoint.html) |
| 5 | Đã chuẩn bị môi trường Hybrid DNS bằng CloudFormation cho network và RDGW, cấu hình security group và truy cập RDGW; triển khai Managed Microsoft AD riêng theo hướng dẫn FCJ để mô phỏng DNS on-premises. | 24/09/2026 | 24/09/2026 | [Playlist Module 02, video 21–25](https://www.youtube.com/playlist?list=PLahN4TLWtox2a3vElknwzU_urND8hLn1i); [FCJ CloudFormation](https://000010.awsstudygroup.com/2-prerequiste/2.2-launchcloudformation/), [FCJ Managed AD](https://000010.awsstudygroup.com/4-setupad/) |
| 6 | Đã cấu hình Route 53 outbound endpoint, forwarding rule cho `onprem.example.com` và inbound endpoint; kiểm tra truy vấn DNS trong lab, sau đó dọn endpoint, rule/association, directory và stack theo phạm vi quản lý. | 25/09/2026 | 25/09/2026 | [Playlist Module 02, video 26–31](https://www.youtube.com/playlist?list=PLahN4TLWtox2a3vElknwzU_urND8hLn1i); [FCJ kiểm tra kết quả](https://000010.awsstudygroup.com/5-setuphyriddns/5.4-results/), [FCJ cleanup](https://000010.awsstudygroup.com/6-cleanup/); [Outbound queries](https://docs.aws.amazon.com/Route53/latest/DeveloperGuide/resolver-forwarding-outbound-queries.html), [Inbound queries](https://docs.aws.amazon.com/Route53/latest/DeveloperGuide/resolver-forwarding-inbound-queries.html) |

### Kết quả đạt được tuần 2

- Hoàn thành 31 video Module 02, Lab03 và Lab10; tổng hợp kiến thức theo năm ngày học và liên hệ nội dung lý thuyết với các môi trường lab.
- Phân biệt được VPC, subnet, route table, IGW, NAT Gateway, Security Group và Network ACL; hiểu cách các thành phần phối hợp để chuyển tiếp hoặc kiểm soát lưu lượng.
- Cấu hình môi trường VPC mẫu với public/private subnet, EC2, các tuyến mạng cần thiết và kiểm tra những luồng kết nối chính trong lab.
- Tìm hiểu cách dùng EC2 Instance Connect Endpoint để truy cập EC2 private qua private IP; nhận biết IAM, security group và routing vẫn ảnh hưởng đến khả năng kết nối.
- Cấu hình các thành phần Route 53 Resolver cho bài Hybrid DNS và kiểm tra phân giải domain mô phỏng `onprem.example.com`.
- Thực hiện cleanup theo phạm vi tài nguyên: xử lý các thành phần tạo riêng và các tài nguyên thuộc CloudFormation stack.

### Bài học rút ra sau khi học

- Khi kiểm tra lỗi kết nối mạng, cần rà trọn đường đi của gói tin qua subnet, route table, gateway, Security Group, NACL và dịch vụ đích vì cấu hình route đúng vẫn có thể bị chặn ở tầng tường lửa.
- Security Group có trạng thái (stateful) còn Network ACL không lưu trạng thái (stateless), nên khi dùng NACL phải mở cả chiều đi lẫn chiều phản hồi và chú ý thứ tự số rule.
- Public hay private là đặc tính định tuyến của subnet, tách biệt với việc EC2 có public IP hay không. Quy hoạch dải CIDR không chồng lấn từ đầu giúp tránh vướng khi nối nhiều mạng sau này, dù AWS vẫn hỗ trợ gắn thêm secondary CIDR.
- EC2 Instance Connect Endpoint (EICE) cho phép quản trị máy private qua private IP mà không cần gán public IP, miễn là quyền IAM, security group và tuyến mạng khớp nhau.
- Inbound và outbound endpoint của Route 53 Resolver phục vụ hai chiều truy vấn ngược nhau, nên cần kiểm tra riêng từng chiều DNS cũng như kết nối thực tế tới ứng dụng.
- Dọn dẹp tài nguyên là bước bắt buộc sau mỗi lab: tách rõ tài nguyên thuộc CloudFormation stack với tài nguyên tạo tay giúp xóa đúng thứ tự phụ thuộc và tránh sót phí.

### Bước tiếp theo

Ở Tuần 3, tôi chuyển sang Multi-VPC, VPC Peering và Transit Gateway, đồng thời tìm hiểu cách triển khai và kết nối EC2 trong kiến trúc có nhiều mạng.
