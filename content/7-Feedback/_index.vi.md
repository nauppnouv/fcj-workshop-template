---
title: "Chia sẻ, đóng góp ý kiến"
date: 2026-11-27
weight: 7
chapter: false
pre: " <b> 7. </b> "
---

Dưới đây là những chia sẻ và góp ý cá nhân của tôi sau thời gian tham gia chương trình **First Cloud AI Journey (FCAJ)** cùng nhóm **NightFuryV**.

### Đánh giá chung

#### 1. Môi trường làm việc và học tập

Cách tổ chức các buổi sự kiện, meetup và hoạt động chung của FCAJ rất chỉn chu, chuyên nghiệp. Trong quá trình làm dự án, nhóm tôi kết hợp họp trực tuyến qua Discord, hẹn ngồi làm chung ở quán cà phê và một số buổi lên không gian trên văn phòng để học tập. Có một bất tiện nhỏ trong sinh hoạt là học viên không được sử dụng lò vi sóng ở khu pantry, tuy nhiên tôi hoàn toàn hiểu và không thể trách được vì chương trình cũng mượn phòng sự kiện của tòa nhà để tạo chỗ ngồi học cho sinh viên.

#### 2. Sự hỗ trợ của mentor / team admin

Khi nhóm gặp thắc mắc cần xác nhận, thường có hai bạn trong nhóm đứng ra hỏi trực tiếp các anh chị admin trên văn phòng và đều nhận được phản hồi nhiệt tình. Bên cạnh đó, nhóm cũng chủ động hỏi thêm một người anh quen biết bên ngoài có kinh nghiệm thực tế để rà soát lại hướng thiết kế. Tuy vậy, ở giai đoạn đầu chương trình chưa có người kèm sát lộ trình học cho từng vị trí nên cả nhóm phải tự mò mẫm khá nhiều.

#### 3. Sự phù hợp giữa công việc và chuyên ngành học

Công việc trong kỳ thực tập bổ sung đúng phần thực tế còn thiếu đối với sinh viên ngành Kỹ thuật phần mềm như tôi. Thay vì chỉ viết code chạy cục bộ ở trường, tôi phải tính đến việc đóng gói Docker, phân quyền IAM, cấu hình mạng VPC, dựng ALB/HTTPS, nối hàng đợi SQS và theo dõi chi phí trên môi trường AWS thật.

#### 4. Cơ hội học hỏi & phát triển kỹ năng

Việc bắt tay vào dựng hạ tầng PoC cho nhóm và tự đọc tài liệu gốc của AWS để viết các bài blog kỹ thuật (về SQS visibility timeout và giới hạn RPS/concurrency của Lambda) giúp tôi hiểu bản chất vận hành dịch vụ rõ hơn nhiều so với chỉ xem video bài giảng.

#### 5. Văn hóa & tinh thần đồng đội

Tinh thần làm việc trong nhóm NightFuryV và không khí tại các buổi gặp mặt của cộng đồng khá cởi mở, nghiêm túc. Dù lần đầu cả nhóm dùng nhiều dịch vụ AWS cùng lúc và mất nhiều công sức ở khâu chốt kiến trúc, mọi người vẫn kiên nhẫn ngồi lại rà từng luồng và hỗ trợ nhau kiểm tra chéo.

#### 6. Chính sách / hỗ trợ cho thực tập sinh

Chương trình hỗ trợ gói **200 USD AWS Credit** ngay từ đầu khóa. Đây là hỗ trợ rất thiết thực để nhóm tôi dám dựng các dịch vụ thực tế (EC2, RDS, ALB, ECR, S3, SQS) phục vụ kiểm thử mà không quá lo lắng về chi phí cá nhân, đồng thời lịch làm việc cũng linh hoạt để cân đối với việc học ở trường.

---

### Một số câu hỏi khác

- **Điều tôi hài lòng nhất trong thời gian thực tập:** Sự chuyên nghiệp trong cách tổ chức và vận hành chương trình của đội ngũ FCAJ, cùng khoản hỗ trợ 200 USD AWS Credit giúp nhóm có điều kiện dựng và kiểm chứng hệ thống trên môi trường đám mây thật.
- **Điều tôi nghĩ chương trình cần cải thiện cho các khóa sau:** Hai điểm tôi thấy rõ nhất là định hướng học tập ban đầu và việc thông báo mốc nộp bài. Danh sách **293 video** đầu khóa khá dư thừa so với thời lượng thực tập và thiếu hướng dẫn chọn lọc rõ ràng nên lúc đầu tôi phải tự mò mẫm khá vất vả. Ngoài ra, thông báo chi tiết về quy cách và hạn chót nộp bài cuối kỳ không được phổ biến ngay từ đầu khóa mà chỉ được báo trước khoảng một tuần, khiến việc sắp xếp thời gian hoàn thiện báo cáo khá gấp.
- **Nếu giới thiệu cho bạn bè, tôi có khuyên họ tham gia không? Vì sao?** Có. Nếu bạn bè muốn tự tay đưa một hệ thống phần mềm lên AWS và va chạm với các vấn đề thực tế về kiến trúc, quyền truy cập, mạng và CI/CD thay vì chỉ làm bài tập trên lớp, thì đây là môi trường trải nghiệm rất đáng giá.

---

### Đề xuất & mong muốn

- **Đề xuất cải thiện trải nghiệm kỳ thực tập:** Chương trình nên rút gọn danh sách video bắt buộc thành một lộ trình nền tảng ngắn gọn, sau đó chia nhánh gợi ý theo từng vai trò trong nhóm (Backend/Hạ tầng, Frontend, AI/Data) để người mới không bị ngợp. Đồng thời, lịch trình các mốc kiểm tra, tiêu chí chấm và hạn nộp báo cáo cuối kỳ nên được công bố rõ ngay từ tuần đầu tiên.
- **Mong muốn đồng hành trong tương lai:** Sau kỳ thực tập, tôi sẽ tiếp tục theo dõi các bài viết và kiến thức chia sẻ trên cộng đồng AWS Study Group; còn việc tham gia sinh hoạt trực tiếp thường xuyên thì tôi chưa chắc chắn vì còn tùy thuộc vào lịch học và công việc trong thời gian tới.
- **Góp ý khác:** Cảm ơn các anh chị trong ban tổ chức First Cloud AI Journey đã tạo điều kiện về không gian sự kiện, tài nguyên AWS và môi trường học tập nghiêm túc cho sinh viên trong suốt kỳ vừa qua.
