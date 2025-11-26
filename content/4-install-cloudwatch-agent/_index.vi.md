+++
title = "Cài đặt CloudWatch Agent Bucket"
date = 2025-11-18
weight = 4
chapter = false
pre = "<b>4. </b>"
+++

#### Cài đặt CloudWatch Agent

1. Mở **EC2 Dash board**
![CloudWatchIntro](/images/4/0001.1.png?featherlight=false&width=90pc)
![CloudWatchIntro](/images/4/0001.png?featherlight=false&width=90pc)

2. Tại thanh điều hướng trái, chọn Instances sau đó chọn máy ảo EC2 đã được tạo ở bước trước.

![CloudWatchIntro](/images/4/0002.png?featherlight=false&width=90pc)

3. Sử dụng **browser-based SSH connection tool** để kết nối tới máy ảo EC2

![CloudWatchIntro](/images/4/0003.png?featherlight=false&width=90pc)

4. Tải gói **Amazon CloudWatch Agent**
```
wget https://s3.amazonaws.com/amazoncloudwatch-agent/linux/amd64/latest/AmazonCloudWatchAgent.zip
```

![CloudWatchIntro](/images/4/0004.png?featherlight=false&width=90pc)

5. Giải nén và cài đặt gói Amazon CloudWatch đã tải
```
unzip AmazonCloudWatchAgent.zip
sudo ./install.sh
```

![CloudWatchIntro](/images/4/0005.png?featherlight=false&width=90pc)

6. Cấu hình **AmazonCloudWatchAgent**
```
sudo /opt/aws/amazon-cloudwatch-agent/bin/amazon-cloudwatch-agent-config-wizard
```

![CloudWatchIntro](/images/4/0006.png?featherlight=false&width=90pc)

Cấu hình với các lựa chọn như hình dưới đây:

![InstallCloudWatchAgent](../../../images/4/9.png?width=90pc)

7. Khởi động **CloudWatch Agent**
```
sudo /opt/aws/amazon-cloudwatch-agent/bin/amazon-cloudwatch-agent-ctl -a fetch-config -m ec2 -c file:/opt/aws/amazon-cloudwatch-agent/bin/config.json -s
```

![CloudWatchIntro](/images/4/0007.png?featherlight=false&width=90pc)

8. Chờ khoảng 5 phút để các chỉ số khả dụng. Sau đó quay lại bản điều khiển **Amazon CloudWatch**, chọn Metrics và chọn **CWAgent**

![CloudWatchIntro](/images/4/0008.png?featherlight=false&width=90pc)

9.  Chọn **ImageID, InstanceID, Instance Type**

![CloudWatchIntro](/images/4/0009.png?featherlight=false&width=90pc)

10.  Chọn máy ảo EC2
Bây giờ, CloudWatch agent đã được cài đặt thành công, Amazon **CloudWatch** có thể theo dõi việc sử dụng bộ nhớ của phiên bản đồ trên **Amazon CloudWatch**

![CloudWatchIntro](/images/4/00010.png?featherlight=false&width=90pc)