+++
title = "Optimal Configuration for Instances Using Recommendations from AWS Compute Optimizer"
date = 2025-11-18
weight = 7
chapter = false
pre = "<b>7. </b>"
+++

### THEORY SECTION

#### What is AWS Compute Optimizer

**AWS Compute Optimizer** is a free service that requires sufficient **permissions + metrics** to **analyze** and provide **recommendations** — helping avoid **over-provisioning** or **under-provisioning** for the following 5 services:

- **EC2 instances**
- **Auto Scaling groups**
- **EBS volumes**
- **Lambda functions**
- Container services: **ECS with Fargate**

**Conclusion**: Within the scope of this lab, to optimize compute costs (EC2, Lambda, Fargate), follow this order:

1. Optimize **instance type and configuration**
2. Once the **instance type and configuration** are confirmed to handle the workload properly, purchase **Compute Savings Plans** [](https://000032.awsstudygroup.com/vi/5-ec2-updated-rec/) to receive up to **66% discount** compared to **On-Demand** pricing

**Note**: If step 2 is done before step 1, optimization becomes meaningless — like committing to a 1- or 3-year contract for an instance without knowing whether it is **too powerful (wasteful)** or **too weak (cannot handle the workload)**.

#### What does AWS Compute Optimizer use for analysis and recommendations

**AWS Compute Optimizer** relies on **metrics** collected by **CloudWatch** over the past **14 days** to analyze and generate recommendations. Key metrics include:

- CPUUtilization
- Memory utilization: mem_used_percent (**Linux**) or Available MBytes (**Windows**)
- VolumeReadBytes
- VolumeWriteBytes

Additionally, other metrics [](https://docs.aws.amazon.com/compute-optimizer/latest/ug/metrics.html) and **custom metrics** must be placed under the namespace: **CWAgent**

**Note**: You can use a different namespace for easier tracking in CloudWatch, but to receive full recommendations from **AWS Compute Optimizer**, the namespace **CWAgent** is mandatory.

Moreover, **Memory utilization** is a **custom metric** and is not collected by default. Missing this metric leads to inaccurate EC2 instance recommendations when only **CPU utilization** is available! Therefore, the **CloudWatch Agent** must be installed on EC2 instances to collect memory metrics.

**Note**: Refer back to **step 1** to understand **CloudWatch Agent** [](https://000032.awsstudygroup.com/vi/1-cloudwatch-intro/)

- Log in to the console and navigate to **Compute Optimizer**

![Compute Optimizer Dashboard](/images/7/0001.1.png?featherlight=false&width=90pc)

- Select the **EC2 instances** tab on the left
- Choose the **Instance** you want to optimize
- Click **View details**

![Select Instance](/images/7/0001.2.png?featherlight=false&width=90pc)

**Example 1**: Screenshot showing AWS Compute Optimizer recommendations for EC2 with only **CPU utilization** metric

- Current: Instance type is **m5.xlarge** (4 vCPU & 16 GiB Memory)
- Option: 3 recommendations, with **option 1** being **r7g.large** (2 vCPU & 16 GiB Memory)
- **Scroll down** to view chart-based recommendations
- CPU utilization: Recommendations based on EC2 CPU usage
- Memory utilization: No data available → recommendations are not fully optimized

![Example 1 - CPU only](/images/7/0001.png?featherlight=false&width=90pc)
![Example 1 - Charts](/images/7/0001.3.png?featherlight=false&width=90pc)

**Note**: Monthly savings shown: **$79.6810**

**Example 2**: Screenshot showing recommendations with both **CPU utilization** & **Memory utilization**

- Current: Instance type **t2.micro** (1 vCPU & 1 GiB Memory)
- Option: 3 recommendations, with **option 1** being **t4g.micro** (2 vCPU & 1 GiB Memory)
- **Scroll down** for charts
- Both CPU and Memory metrics available → more accurate recommendations

![Example 2 - Full metrics](/images/7/0002.png?featherlight=false&width=90pc)
![Example 2 - Charts](/images/7/0002.1.png?featherlight=false&width=90pc)

**Note**: Monthly savings: **$2.9200** — higher than Example 1 → Full metrics lead to more accurate and higher savings

#### Which instance types does AWS Compute Optimizer support

**AWS Compute Optimizer** supports most instance types including common ones: C5, M5, R5, T2, T3, etc. [](https://docs.aws.amazon.com/compute-optimizer/latest/ug/requirements.html#requirements-ec2-instances)

It does **not** support: G2, G3, G4ad, G4dn, G5, G5g, Mac1, etc. [](https://docs.aws.amazon.com/compute-optimizer/latest/ug/requirements.html#requirements-ec2-instances)

**Note**: No recommendations for **Spot Instances**

#### Conditions for AWS Compute Optimizer to recommend Auto Scaling groups

- Only runs a single instance type
- Desired, minimum, and maximum capacity values are identical (fixed-size ASG)
- No scaling policies attached
- No launch configuration or launch template overrides

**Example 3**: Recommendations for an **Auto Scaling group (ASG)** created by **AWS Elastic Beanstalk**

- Select **EC2 Auto Scaling groups** tab
- Choose the ASG
- Click **View details**

![ASG Selection](/images/7/0003.1.png?featherlight=false&width=90pc)

1. Compute Optimizer recommendation

- Current: **t2.micro** (1 vCPU & 1 GiB Memory)
- Option 1: **t4g.micro** (2 vCPU & 1 GiB Memory) → **$2.87/mo** savings, **27.39%** opportunity
- Scroll down for charts

![ASG Recommendation](/images/7/0003.png?featherlight=false&width=90pc)
![ASG Charts](/images/7/0003'.png?featherlight=false&width=90pc)

2. Recommendations appear in EC2 console too

- 3 instances in ASG show **Under-provisioned**

![EC2 Under-provisioned](/images/7/0005.png?featherlight=false&width=90pc)

**Note**: Dynamic ASGs (e.g., desired=2, min=1, max=4) will not receive recommendations [](https://000006.awsstudygroup.com/vi/6-launchautoscalinggroup/)

#### Conditions for EBS volume recommendations

- Supports **gp2, gp3, io1, io2** volumes attached to EC2
- Volume must be attached for at least **30 consecutive hours**

- Select **EBS volumes** tab → Choose Volume ID → View details

![EBS Selection](/images/7/0004.png?featherlight=false&width=90pc)

**Example 4**: EBS recommendation

- Current: **gp2**
- Option 1: **gp3** with 3000 IOPS → cheaper, saves **$48.00/month per volume**
- Real-world savings can reach hundreds of USD/month with many large volumes

![EBS gp3 Recommendation](/images/7/0006.png?featherlight=false&width=90pc)

#### Conditions for Lambda recommendations

- Lambda memory ≤ **1792 MB** (1.75 GB)
- Function invoked at least **50 times** in the last 14 days

**Example 5**: Lambda under-provisioned memory

1. Memory under-provisioned warning

![Lambda Under-provisioned](/images/7/0007.png?featherlight=false&width=90pc)

2. Recommendation: Increase from **128 MB** → **160 MB**

![Lambda Memory Recommendation](/images/7/0008.png?featherlight=false&width=90pc)

#### Conditions for Fargate recommendations

- ECS on Fargate has at least **24 hours** of activity recorded in CloudWatch
- ECS utilization metrics from the past **14 days**
- No step scaling policies
- No target tracking policies based on CPU/RAM
- Service status: **SteadyState** or **MoreWork**

**Note**: If target tracking is on CPU, recommendations are only for memory (and vice versa)

- Select **ECS services on Fargate** → Choose service → View details

![Fargate Selection](/images/7/0009.1.png?featherlight=false&width=90pc)

**Example 6**: Fargate recommendation

- Current CPU/Memory settings
- Recommended optimized CPU/Memory → lower cost at scale

![Fargate Recommendation](/images/7/0009.png?featherlight=false&width=90pc)

### PRACTICAL SECTION

- In this section, we will **opt in** to **AWS Compute Optimizer**! No special permissions are needed if using an Admin IAM user. However, in a real production deployment, customers typically grant minimal permissions. As an implementer, you must request these two policies:

    - **ComputeOptimizerReadOnlyAccess** (AWS-managed)
    - **Specific service-linked role for Compute Optimizer** (customer-managed)

1. Create service-linked role policy

- Go to **IAM**

![IAM Dashboard](/images/7/00011.1.png?featherlight=false&width=90pc)

- Select **Policies** → **Create policy**

![Create Policy](/images/7/00011.png?featherlight=false&width=90pc)

- Choose **JSON** and paste:

```json
{
    "Version": "2012-10-17",
    "Statement": [
        {
            "Effect": "Allow",
            "Action": "iam:CreateServiceLinkedRole",
            "Resource": "arn:aws:iam::*:role/aws-service-role/compute-optimizer.amazonaws.com/AWSServiceRoleForComputeOptimizer*",
            "Condition": {
                "StringLike": {
                    "iam:AWSServiceName": "compute-optimizer.amazonaws.com"
                }
            }
        },
        {
            "Effect": "Allow",
            "Action": "iam:PutRolePolicy",
            "Resource": "arn:aws:iam::*:role/aws-service-role/compute-optimizer.amazonaws.com/AWSServiceRoleForComputeOptimizer"
        },
        {
            "Effect": "Allow",
            "Action": "compute-optimizer:UpdateEnrollmentStatus",
            "Resource": "*"
        }
    ]
}
```
![JSON Policy](/images/7/00014.png?featherlight=false&width=90pc)

- On the **Review and create** page:
    - Name: `specific_service_linked_role_for_Compute_Optimizer`
    - Click **Create policy**

![Policy Name](/images/7/00015.png?featherlight=false&width=90pc)

2. Attach permissions to the User

- Assume you have a User without the required permissions
- Click **Add permissions**

![Add Permissions](/images/7/00016.png?featherlight=false&width=90pc)

- Choose **Attach policies directly**
- In the search box, type `compute`
- Select **ComputeOptimizerReadOnlyAccess**
- Select **specific_service_linked_role_for_Compute_Optimizer** (the policy just created)
- Click **Next**

![Attach Policies](/images/7/00017.png?featherlight=false&width=90pc)

- Click **Add permissions**

![Confirm Attach](/images/7/00018.png?featherlight=false&width=90pc)

3. Opt in to **AWS Compute Optimizer**

- In the **AWS Compute Optimizer** console, click **Get started**

**Note**: AWS displays a default notice that **AWS Compute Optimizer** is free. You only pay when you actually change compute/volume configurations and for CloudWatch monitoring.

![Get Started](/images/7/00018'.png?featherlight=false&width=90pc)

- Select **Only this account**
- Click **Opt in**

![Opt In](/images/7/00019.png?featherlight=false&width=90pc)

**Note**: For this lab, we choose **Only this account**. In real enterprise environments where Dev/Test and Production are separated into different AWS accounts managed by **AWS Organizations** [](https://000012.awsstudygroup.com/vi/), you would select **All member accounts of this organization** (left option) to get recommendations across all accounts in the organization.

- If the User lacks sufficient permissions, the opt-in will fail with the error shown below:

![Permission Error](/images/7/00019'.png?featherlight=false&width=90pc)

- Congratulations! You have successfully opted in. You won’t see any recommendations yet (like in the theory examples) because it can take up to **12 hours** for **AWS Compute Optimizer** to generate them.

![Opt In Success](/images/7/00020.png?featherlight=false&width=90pc)

- After 12 hours, for resources that meet the conditions described in the theory section, you can view recommendations under:
    - **Dashboard**: Overview
    - **EC2 instances, Auto Scaling groups, EBS volumes, Lambda functions, ECS services on Fargate**: Detailed resource optimization recommendations

![Recommendations Available](/images/7/00021.png?featherlight=false&width=90pc)

**Reminder**:

- To get full **EC2** recommendations that include **Memory + RAM** metrics, review the theory section above and follow steps 1–4 to install **CloudWatch Agent** using the namespace **CWAgent** [](https://000032.awsstudygroup.com/vi/1-cloudwatch-intro/)