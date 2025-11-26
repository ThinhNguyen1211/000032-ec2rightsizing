+++
title = "Cập nhật Amazon EC2 Resource Optimization"
date = 2025-11-18
weight = 5
chapter = false
pre = "<b>5. </b>"
+++

#### Cập nhật Amazon EC2 Resource Optimization
Tối ưu hóa tài nguyên Amazon EC2 đưa ra các đề xuất định cỡ phù hợp trong Trình khám phá chi phí AWS mà không phải trả thêm bất kỳ chi phí nào. Các đề xuất này xác định các phiên bản có thể không hoạt động và không được sử dụng đầy đủ trên các tài khoản, khu vực và thẻ của bạn. Để tạo các đề xuất này, AWS phân tích mức sử dụng tài nguyên EC2 trong quá khứ của bạn (14 ngày qua sử dụng Amazon CloudWatch) và dấu vết đặt trước hiện có của bạn để xác định các cơ hội tiết kiệm chi phí. 
Có hai loại hành động được khuyến nghị: 
- Chấm dứt nếu phiên bản được coi là không hoạt động ( mức sử dụng CPU tối đa là bằng hoặc dưới 1% ) 
- Downsize nếu phiên bản đó được sử dụng không đầy đủ (mức sử dụng CPU tối đa là từ 1% đến 40% ).
1. Đăng nhập vào bảng điều khiển và truy cập **Cost Optimization Hub**

![CloudWatchIntro](/images/5/0001.png?featherlight=false&width=90pc)

2. Nhấn **View opportunities**

![CloudWatchIntro](/images/5/0002.png?featherlight=false&width=90pc)

3. Chọn **Resource type** hoặc các mục khác để sắp xếp các đề xuất

![CloudWatchIntro](/images/5/0003.png?featherlight=false&width=90pc)

- Estimated savings (%): Các tiết kiệm khả dụng so với chi phí Amazon EC2 trực tiếp (On-demand) được liên kết với các trường hợp trong danh sách đề xuất.

4. Chọn **tài nguyên** mà bạn muốn **tối ưu chi phí**
- Nhấn **Recommended actions** để xem các tùy chọn **Tối ưu chi phí** khác
![CloudWatchIntro](/images/5/0004.png?featherlight=false&width=90pc)

5. Đăng nhập vào bảng điều khiển và truy cập **Billing and Cost Management**

![CloudWatchIntro](/images/5/0005.png?featherlight=false&width=90pc)
![CloudWatchIntro](/images/5/0006.png?featherlight=false&width=90pc)

- Tìm trong tab **Saving Plans**, chọn **Recommendations**

![CloudWatchIntro](/images/5/0007.png?featherlight=false&width=90pc)

6. Các ví dụ khác
![CloudWatchIntro](/images/5/0008.png?featherlight=false&width=90pc)
![CloudWatchIntro](/images/5/0009.png?featherlight=false&width=90pc)