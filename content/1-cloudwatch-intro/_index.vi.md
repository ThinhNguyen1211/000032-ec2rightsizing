+++
title = "Làm quen với Amazon CloudWatch"
date = 2025-11-18
weight = 1
chapter = false
pre = "<b>1. </b>"
+++

Lưu ý: Để thực hiện bài thực hành này, cần có ít nhất một EC2 instance đang chạy và đã bật AWS Cost Explorer và Amazon EC2 Resource Optimization.
#### Làm quen với Amazon CloudWatch


Bước đầu tiên để lựa chọn kích cỡ EC2 chính xác là theo dõi và phân tích việc sử dụng dịch vụ hiện tại để hiểu rõ về hiệu suất của các máy ảo và các kiểu mẫu đang được sử dụng. Để thu thập đủ dữ liệu, cần quan sát hiệu suất sử dụng trong khoảng thời gian ít nhất 2 tuần (lý tưởng nhất là 1 tháng) để nắm được khối lượng công việc và các giai đoạn chạm đỉnh. Các số liệu phổ biến nhất dùng để xác định hiệu suất máy ảo là mức sử dụng vPCU, bộ nhớ, mạng, ổ đĩa lưu trữ.

1. Đăng nhập vào bảng điều khiển và truy cập **Cost Explorer**
![CloudWatchIntro](/images/1/1.1.png?featherlight=false&width=90pc)

- Kiểm tra nếu như hình dưới, thì bạn đã bật **Cost Explorer** thành công
![CloudWatchIntro](/images/1/1.2.png?featherlight=false&width=90pc)

2. Đăng nhập vào bảng điều khiển và truy cập **Compute Optimizer**
![CloudWatchIntro](/images/1/1.3.png?featherlight=false&width=90pc)

- Nhấn **Get Started**
![CloudWatchIntro](/images/1/1.4.png?featherlight=false&width=90pc)

- Nhấp **Opt in**
![CloudWatchIntro](/images/1/1.5.png?featherlight=false&width=90pc)

- Vậy là bạn đã bật **Compute Optimizer** thành công
![CloudWatchIntro](/images/1/1.6.png?featherlight=false&width=90pc)

3. Đăng nhập vào bảng điều khiển và truy cập **EC2**
![CloudWatchIntro](/images/1/1.7.png?featherlight=false&width=90pc)
- Chọn tab **Instances** ở bên trái
- Nhấn **Launch instance**
![CloudWatchIntro](/images/1/1.8.png?featherlight=false&width=90pc)
4. Tạo **EC2 Instance**
- **Name and tags**: nhập `CloudWatch-EC2`
- **AMI**: chọn **Amazon Linux 2023 kernel-6.1 AMI**
![CloudWatchIntro](/images/1/1.9.png?featherlight=false&width=90pc)
- **Instance type**: Chọn **t3.micro**
- Nhấn **Create new key pair**
![CloudWatchIntro](/images/1/1.10.png?featherlight=false&width=90pc)
![CloudWatchIntro](/images/1/1.11.png?featherlight=false&width=90pc)
- **Key pair name**: nhập `CloudWatch-EC2-KP`
- **Key pair type**: chọn **RSA**
- **Private key file format**: chọn **.pem**
- Nhấn **Create key pair**
![CloudWatchIntro](/images/1/1.12.png?featherlight=false&width=90pc)
- Chọn **Key pair** vừa tạo
- Chọn **VPC default** (không khuyến nghị, nhưng ở bài lab này để làm nhanh nên ta sẽ sử dụng)
- Chọn **Select existing security group**
- Chọn **Security group default** (không khuyến nghị)
- Nhấn **Launch instance**
![CloudWatchIntro](/images/1/1.13.png?featherlight=false&width=90pc)
- Kiểm tra **Instance state** chuyển sang trạng thái **Running** 
![CloudWatchIntro](/images/1/1.14.png?featherlight=false&width=90pc)
5. Cấu hình **Security group**
- Chọn tab **Security Groups** ở bên trái
- Chọn **Security group default**
- Nhấn **Edit inbound rules**
![CloudWatchIntro](/images/1/1.15.png?featherlight=false&width=90pc)
- Nhấn **Add rule**
- Chọn **Type**: **SSH**
- Chọn **CIDR Block**: 0.0.0.0/0
- Nhấn **Save rules**
![CloudWatchIntro](/images/1/1.16.png?featherlight=false&width=90pc)

6. Đăng nhập vào bảng điều khiển và truy cập **Amazon CloudWatch**

![CloudWatchIntro](/images/1/0001.png?featherlight=false&width=90pc)

7.	Chọn **EC2**

![CloudWatchIntro](/images/1/0002.png?featherlight=false&width=90pc)

8.	Quan sát **Service Dashboard** có thể thấy các thông số khác nhau, tuy nhiên, tập trung vào các thông số  CPU Utilization,  Network In và Network Out

![CloudWatchIntro](/images/1/0003.png?featherlight=false&width=90pc)

9. Chọn một tài nguyên EC2 bằng cách click vào tên máy ảo đó

![CloudWatchIntro](/images/1/0004.png?featherlight=false&width=90pc)

![CloudWatchIntro](/images/1/0005.png?featherlight=false&width=90pc)

10. Có thể thay đổi khoảng thời gian hiển thị bằng cách chọn **Custom** và chọn khoảng thời gian muốn hiển thị

![CloudWatchIntro](/images/1/0006.png?featherlight=false&width=90pc)

