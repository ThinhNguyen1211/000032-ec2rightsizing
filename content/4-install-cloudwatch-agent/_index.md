+++
title = "Install CloudWatch Agent Bucket"
date = 2025-11-18
weight = 4
chapter = false
pre = "<b>4. </b>"
+++

#### Install CloudWatch Agent

1. Open **EC2 Dashboard**
![CloudWatchIntro](/images/4/0001.1.png?featherlight=false&width=90pc)
![CloudWatchIntro](/images/4/0001.png?featherlight=false&width=90pc)

2. In the left navigation bar, select Instances then select the EC2 virtual machine created in the previous step.

![CloudWatchIntro](/images/4/0002.png?featherlight=false&width=90pc)

3. Use **browser-based SSH connection tool** to connect to EC2 virtual machine

![CloudWatchIntro](/images/4/0003.png?featherlight=false&width=90pc)

4. Download package **Amazon CloudWatch Agent**
```bash
wget https://s3.amazonaws.com/amazoncloudwatch-agent/linux/amd64/latest/AmazonCloudWatchAgent.zip
```

![CloudWatchIntro](/images/4/0004.png?featherlight=false&width=90pc)

5. Unzip and install the downloaded Amazon CloudWatch package
```bash
unzip AmazonCloudWatchAgent.zip
sudo ./install.sh
```

![CloudWatchIntro](/images/4/0005.png?featherlight=false&width=90pc)

6. Configure **AmazonCloudWatchAgent**
```bash
sudo /opt/aws/amazon-cloudwatch-agent/bin/amazon-cloudwatch-agent-config-wizard
```

![CloudWatchIntro](/images/4/0006.png?featherlight=false&width=90pc)

Configure with options as shown below:

![InstallCloudWatchAgent](../../../images/4/9.png?width=90pc)

7. Start **CloudWatch Agent**
```bash
sudo /opt/aws/amazon-cloudwatch-agent/bin/amazon-cloudwatch-agent-ctl -a fetch-config -m ec2 -c file:/opt/aws/amazon-cloudwatch-agent/bin/config.json - S
```

![CloudWatchIntro](/images/4/0007.png?featherlight=false&width=90pc)

8. Wait about 5 minutes for the stats to become available. Then go back to the **Amazon CloudWatch** console, select Metrics and select **CWAgent**

![CloudWatchIntro](/images/4/0008.png?featherlight=false&width=90pc)

9. Select **ImageID, InstanceID, Instance Type**

![CloudWatchIntro](/images/4/0009.png?featherlight=false&width=90pc)

10. Select EC2 virtual machine
Now that the CloudWatch agent has been successfully installed, Amazon **CloudWatch** can monitor the memory usage of the map instance on **Amazon CloudWatch**

![CloudWatchIntro](/images/4/00010.png?featherlight=false&width=90pc)