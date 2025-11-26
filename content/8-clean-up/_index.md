+++
title = "Clean up"
date = 2025-11-18
weight = 8
chapter = false
pre = "<b>8. </b>"
+++

1. Delete **EC2 Instance**
- Log in to the AWS Management Console and go to **EC2**
- Select **Instances** on the left
- Select the instance you created
- Click **Instance state**
- Click **Terminate instance**

![Terminate Instance](/images/8/1.png?featherlight=false&width=90pc)

- Confirm by clicking **Terminate**

![Confirm Termination](/images/8/2.png?featherlight=false&width=90pc)

2. Delete **Inbound rule**
- Select **Security groups** on the left
- Choose the **default security group** (or the one you modified)
- Click **Edit inbound rules**

![Edit Inbound Rules](/images/8/3.png?featherlight=false&width=90pc)

- Click **Delete** next to the SSH rule you added earlier
- Click **Save rules**

![Delete SSH Rule](/images/8/4.png?featherlight=false&width=90pc)