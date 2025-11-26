+++
title = "Attach CloudWatch IAM role with EC2 instance"
date = 2025-11-18
weight = 3
chapter = false
pre = "<b>3. </b>"
+++

#### Attach CloudWatch IAM role to EC2 instance

1. To attach the newly created **IAM Role** to EC2, it is necessary to create an EC2 virtual machine. Open **EC2 Dashboard**

![CloudWatchIntro](/images/3/0001.png?featherlight=false&width=90pc)

2. You see how to create [EC2](https://000004.awsstudygroup.com/4-launchlinuxinstance/4.1-createlinuxinstance/) .

![CloudWatchIntro](/images/3/0002.png?featherlight=false&width=90pc)

3. In the **EC2** interface, Select **Actions**

   - Select **Security**
   - Select **Modify IAM role**

![CloudWatchIntro](/images/3/0003.png?featherlight=false&width=90pc)

4. Select the created role. And **Update IAM role**

![CloudWatchIntro](/images/3/0004.png?featherlight=false&width=90pc)

5. Complete the role assignment.

![CloudWatchIntro](/images/3/0005.png?featherlight=false&width=90pc)