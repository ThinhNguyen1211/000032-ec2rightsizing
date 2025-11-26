+++
title = "Create an IAM Role for Amazon CloudWatch Agent"
date = 2025-11-18
weight = 2
chapter = false
pre = "<b>2. </b>"
+++

#### Create an IAM Role for Amazon CloudWatch Agent

To allow the CloudWatch Agent to access AWS resources, appropriate permissions are required. We will create an IAM role and attach the necessary policy so the agent can write metrics and logs to CloudWatch.

1. Access the **AWS Management Console** and open the **IAM console**

![CloudWatchIntro](/images/2/0001.png?featherlight=false&width=90pc)

2. In the left navigation pane, select **Roles**, then click **Create role**.

![CloudWatchIntro](/images/2/0002.png?featherlight=false&width=90pc)

3. Under **Select trusted entity**, choose **AWS service** → **EC2** as the service that will use this role, then click **Next**.

![CloudWatchIntro](/images/2/0003.png?featherlight=false&width=90pc)
![CloudWatchIntro](/images/2/0003.1.png?featherlight=false&width=90pc)

4. Check the box next to **CloudWatchAgentServerPolicy**, then click **Next**.

![CloudWatchIntro](/images/2/0004.png?featherlight=false&width=90pc)

5. (Optional) Add tags, then click **Next**.

![CloudWatchIntro](/images/2/0005.png?featherlight=false&width=90pc)

6. Enter a **Role name** (e.g., `CloudWatchAgentRole`), add an optional description, review the settings, and click **Create role**.

![CloudWatchIntro](/images/2/0006.png?featherlight=false&width=90pc)