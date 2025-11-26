+++
title = "Update Amazon EC2 Resource Optimization"
date = 2025-11-18
weight = 5
chapter = false
pre = "<b>5. </b>"
+++

#### Update Amazon EC2 Resource Optimization

Amazon EC2 Resource Optimization provides right-sizing recommendations in the AWS Cost Explorer at no additional cost. These recommendations identify instances that may be idle or underutilized across your accounts, regions, and tags. To generate these recommendations, AWS analyzes your past EC2 resource utilization (last 14 days using Amazon CloudWatch) and your current reservation footprint to identify cost-saving opportunities.

There are two types of recommended actions:
- **Terminate** if the instance is considered idle (maximum CPU utilization ≤ 1%)
- **Downsize** if the instance is underutilized (maximum CPU utilization between 1% and 40%)

1. Log in to the AWS Management Console and navigate to **Cost Optimization Hub**

   ![Cost Optimization Hub](/images/5/0001.png?featherlight=false&width=90pc)

2. Click **View opportunities**

   ![View opportunities](/images/5/0002.png?featherlight=false&width=90pc)

3. Select **Resource type** or other filters to sort the recommendations

   ![Filter recommendations](/images/5/0003.png?featherlight=false&width=90pc)

   - **Estimated savings (%)**: Potential savings compared to direct On-Demand EC2 costs associated with the instances in the recommendation list.

4. Select the **resource** you want to optimize
   - Click **Recommended actions** to view other cost optimization options

   ![Recommended actions](/images/5/0004.png?featherlight=false&width=90pc)

5. Log in to the AWS Management Console and go to **Billing and Cost Management**

   ![Billing dashboard](/images/5/0005.png?featherlight=false&width=90pc)
   ![Billing navigation](/images/5/0006.png?featherlight=false&width=90pc)

   - In the **Savings Plans** tab, select **Recommendations**

   ![Savings Plans Recommendations](/images/5/0007.png?featherlight=false&width=90pc)

6. Additional examples

   ![Example 1](/images/5/0008.png?featherlight=false&width=90pc)
   ![Example 2](/images/5/0009.png?featherlight=false&width=90pc)