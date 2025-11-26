+++
title = "Gắn CloudWatch IAM role với EC2 instance"
date = 2025-11-18
weight = 3
chapter = false
pre = "<b>3. </b>"
+++

#### Gắn CloudWatch IAM role với EC2 instance

1. Để gắn **IAM Role** vừa tạo cho EC2, cần tạo một máy ảo EC2. Mở **EC2 Dashboard**

![CloudWatchIntro](/images/3/0001.png?featherlight=false&width=90pc)

2. Bạn xem cách tạo [EC2](https://000004.awsstudygroup.com/4-launchlinuxinstance/4.1-createlinuxinstance/) .

![CloudWatchIntro](/images/3/0002.png?featherlight=false&width=90pc)

3. Trong giao diện **EC2**, Chọn **Actions**

   - Chọn **Security**
   - Chọn **Modify IAM role**

![CloudWatchIntro](/images/3/0003.png?featherlight=false&width=90pc)

4. Chọn role đã tạo. Và **Update IAM role**

![CloudWatchIntro](/images/3/0004.png?featherlight=false&width=90pc)

5. Hoàn thành gán role.

![CloudWatchIntro](/images/3/0005.png?featherlight=false&width=90pc)
