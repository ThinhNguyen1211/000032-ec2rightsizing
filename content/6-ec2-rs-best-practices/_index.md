+++
title = "Best Practices for Right-Sizing Amazon EC2"
date = 2025-11-18
weight = 6
chapter = false
pre = "<b>6. </b>"
+++

#### Best Practices for Right-Sizing Amazon EC2
1. **Start simple:** Use idle or low-importance resources in product development and QA environments. These instances will require less testing time.

2. **Right-size before performing a migration:** Skipping right-sizing to save time may result in reduced network throughput or increased costs if over-provisioned. Take advantage of test and QA cycles during migration to validate the sizing of selected instances.

3. **The best right-sizing starts on day 1:** When performing right-sizing analysis and determining appropriate resource sizes, ensure all knowledge is shared across your organization and influences the design of new workloads.

4. **Measure twice, cut once: Test, then test some more:** Thoroughly test to confirm that the desired resources perform correctly under expected conditions.

5. **Test once and perform multiple right-sizing:** Aggregate use cases by team, auto-scaling groups, and tags to scale right-sizing operations efficiently.

6. **Combine Reserved Instances or Savings Plans strategy with right-sizing to maximize savings.**

7. **Evaluate burstable instance families (T types) carefully:** T-series instances (T3, T4g) are ideal for workloads with low or spiky CPU utilization (web servers, microservices, dev/test). Use Unlimited mode to avoid throttling when exceeding baseline CPU credits. However, avoid T instances for sustained high-CPU workloads, large databases, or HPC applications. AWS Compute Optimizer now supports recommendations for T instances and can save up to 15% compared to M-family instances for suitable use cases. Monitor the CloudWatch metric "CPUSurplusCreditBalance" to avoid unexpected charges in Unlimited mode.

8. **Migrate to Graviton instances for cost optimization:** Graviton (ARM-based) instances deliver up to 40% better price-performance than comparable x86 instances. Prioritize migrating RDS/Aurora databases, containerized applications, Lambda functions, and managed services first due to low migration risk. Graviton 4 (2025) offers 29% better cost efficiency and is especially effective for .NET Core, Java, Python, and Node.js workloads. Organizations not using Graviton are effectively paying a 29–40% premium for the same performance level.

9. **Implement comprehensive monitoring beyond CPU metrics:** Install the CloudWatch Agent to collect memory utilization metrics, as AWS Compute Optimizer cannot provide accurate recommendations based solely on CPU. Monitor key metrics: CPU (target 40–70% average), memory utilization, network throughput, disk I/O, and EBS volume performance. Use enhanced infrastructure metrics (90-day lookback) in Compute Optimizer for more accurate recommendations based on long-term historical data.

10. **Automate continuous right-sizing processes:** Set up automated right-sizing using AWS Systems Manager Automation, Cost Optimization Hub, and tag-based policies to scale across instance fleets. Schedule at least quarterly reviews and use CloudWatch alarms for utilization thresholds. Integrate right-sizing checks into CI/CD pipelines with Infrastructure-as-Code templates containing pre-approved, right-sized configurations. Leverage AWS Lambda to automatically apply low-risk right-sizing changes based on high-confidence Compute Optimizer recommendations.

11. **Optimize instance selection with diversity and flexibility:** Use multiple instance types in Auto Scaling Groups with capacity-optimized allocation strategy. Combine Spot Instances (up to 90% savings) for non-critical workloads, Reserved Capacity for baseline load, and On-Demand for flexibility. Prefer current-generation instances (6th/7th gen) as they provide ~15% better price-performance than previous generations. Use EC2 Fleet to optimize across instance types, Availability Zones, and purchase options to maximize both cost savings and availability.