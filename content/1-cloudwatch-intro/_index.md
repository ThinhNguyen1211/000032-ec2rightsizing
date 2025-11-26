+++
title = "Getting acquainted with Amazon CloudWatch"
date = 2025-11-18
weight = 1
chapter = false
pre = "<b>1. </b>"
+++

Note: To perform this exercise, you need at least one EC2 instance running and with AWS Cost Explorer and Amazon EC2 Resource Optimization enabled.
#### Getting to know Amazon CloudWatch


The first step to choosing the correct EC2 size is to monitor and analyze current service users to gain insight into the performance of virtual machines and the patterns in use. To collect enough data, it is necessary to observe usage over a period of at least 2 weeks (ideally 1 month) to understand workload and peak periods. The most common metrics used to determine virtual machine performance are vPCU, memory, network, and disk usage.

1. Sign in to the dashboard and go to **Amazon CloudWatch**


![CloudWatchIntro](/images/1/0001.png?featherlight=false&width=90pc)

2. Select **EC2**

![CloudWatchIntro](/images/1/0002.png?featherlight=false&width=90pc)

3. Observing **Service Dashboard** can see different parameters, however, focus on CPU Utilization, Network In and Network Out parameters

![CloudWatchIntro](/images/1/0003.png?featherlight=false&width=90pc)

4. Select an EC2 resource by clicking on the virtual machine name

![CloudWatchIntro](/images/1/0004.png?featherlight=false&width=90pc)

![CloudWatchIntro](/images/1/0005.png?featherlight=false&width=90pc)

5. You can change the display time interval by selecting **Custom** and choosing the period you want to display

![CloudWatchIntro](/images/1/0006.png?featherlight=false&width=90pc)