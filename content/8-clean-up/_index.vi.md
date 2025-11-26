+++
title = "Clean up"
date = 2025-11-18
weight = 8
chapter = false
pre = "<b>8. </b>"
+++

1. Xóa **EC2 Instance**
- Đăng nhập vào bảng điều khiển và truy cập **EC2**
- Chọn tab **Instances** bên trái
- Chọn Instance đã tạo
- Nhấn **Instance state**
- Nhấn **Terminate (delete) instance**

![CloudWatchIntro](/images/8/1.png?featherlight=false&width=90pc)

- Nhấn **Terminate (delete)**

![CloudWatchIntro](/images/8/2.png?featherlight=false&width=90pc)

2. Xóa **Inbound rule**
- Chọn tab **Security groups** bên trái
- Chọn **Security group default**
- Nhấn **Edit inbound rules**

![CloudWatchIntro](/images/8/3.png?featherlight=false&width=90pc)

- Nhấn **Delete** SSH rule mà vừa nãy ta đã tạo
- Nhấn **Save rules**

![CloudWatchIntro](/images/8/4.png?featherlight=false&width=90pc)