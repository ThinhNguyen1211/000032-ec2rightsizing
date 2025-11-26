+++
title = "Tạo một IAM Role để sử dụng với Amazon CloudWatch Agent"
date = 2025-11-18
weight = 2
chapter = false
pre = "<b>2. </b>"
+++


#### Tạo một IAM Role để sử dụng với Amazon CloudWatch Agent
Để truy cập vào các tài nguyên của AWS cần các quyền. Chúng ta sẽ tạo một IAM role và gán quyền mà agent cần để ghi các thông số vào CloudWatch.

1. Truy cập **AWS Management Console** và mở **IAM console**

![CloudWatchIntro](/images/2/0001.png?featherlight=false&width=90pc)


2. Tại thanh điều hướng, chọn **Roles**, sau đó chọn **Create role**.

![CloudWatchIntro](/images/2/0002.png?featherlight=false&width=90pc)

3. Tại mục **Choose the service that will use this role** chọn **Choose the service that will use this role** và chọn **Next: Permissions**

![CloudWatchIntro](/images/2/0003.png?featherlight=false&width=90pc)
![CloudWatchIntro](/images/2/0003.1.png?featherlight=false&width=90pc)

4. Đánh dấu chọn **CloudWatchAgentServerPolicy** và chọn **Next:Tags**

![CloudWatchIntro](/images/2/0004.png?featherlight=false&width=90pc)

5. Gắn thẻ và chọn **Next: Review**

![CloudWatchIntro](/images/2/0005.png?featherlight=false&width=90pc)

6. Điền tên Role và chọn **Create role** sau đó chọn **Create role**

![CloudWatchIntro](/images/2/0006.png?featherlight=false&width=90pc)