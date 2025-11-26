+++
title = "Các phương pháp hay nhất về kích thước phù hợp cho Amazon EC2"
date = 2025-11-18
weight = 6
chapter = false
pre = "<b>6. </b>"
+++

#### Các phương pháp hay nhất về kích thước phù hợp cho Amazon EC2
1. **Start simple:** sử sụng tài nguyên nhàn rỗi, không quan trọng trong phát triển sản phẩm và QA. Các máy ảo sẽ yêu cầu thời gian kiểm tra ít hơn.
2. **Right Size before performing a migration:** Nếu bỏ qua kích thước phù hợp để tiết kiệm thời gian, tốc độ đường truyền có thể sẽ giảm xuống, có thể tăng tốc độ đường truyền nhưng sẽ tăng chi phí. Do đó, nên tận dụng chu kỳ test và QA trong quá trình truyền để kiểm tra một số máy ảo.
3. **The best right sizing starts on day 1:** Khi thực hiện phân tích định kích thước phù hợp và xác định kích thước phù hợp với tài nguyên, hãy đảm bảo mọi kiến ​​thức được chia sẻ trong tổ chức của bạn và ảnh hưởng đến việc thiết kế khối lượng công việc mới.
4. **Measure Twice, Cut Once: Test, then test some more:** Kiểm tra để xác định tài nguyên mong muốn hoạt động chính xác hay chưa.
5. **Test once and perform multiple right sizing:** Tổng hợp các trường hợp cho mỗi nhóm tự động xác định kích cỡ và các thẻ để mở rộng các hoạt động xác định kích thước phù hợp
6. **Combine Reserved Instance or Savings Plans strategy with Right Sizing to maximize savings** 
7. **Evaluate burstable instance families (T types) carefully**: Các họ instance T (T3, T4g) phù hợp cho workloads có CPU utilization thấp hoặc biến động (web servers, microservices, dev/test). Sử dụng "Unlimited mode" để tránh throttling khi vượt baseline CPU credits. Tuy nhiên, cần tránh T instances cho sustained high-CPU workloads, databases lớn, hoặc HPC applications. AWS Compute Optimizer hiện nay đã hỗ trợ recommendations cho T instances, có thể tiết kiệm 15% chi phí so với M-family cho các use cases phù hợp. Lưu ý monitor CloudWatch metric "CPUSurplusCreditBalance" để tránh chi phí phát sinh khi chạy Unlimited mode.

8. **Migrate to Graviton instances for cost optimization**: Graviton (ARM-based instances) cung cấp 40% better price-performance so với x86 equivalents. Ưu tiên migrate các RDS/Aurora databases, containerized applications, Lambda functions, và managed services trước vì có độ rủi ro thấp. Graviton 4 (2025) mang lại 29% better cost efficiency và đặc biệt hiệu quả cho .NET Core, Java, Python, và Node.js workloads. Organizations không sử dụng Graviton đang trả premium 29-40% cho cùng performance level.

9. **Implement comprehensive monitoring beyond CPU metrics**: Cài đặt CloudWatch agent để thu thập memory utilization metrics, vì AWS Compute Optimizer không thể đưa ra recommendations chính xác nếu chỉ dựa trên CPU alone. Monitor các key metrics: CPU (target 40-70% average), memory utilization, network throughput, disk I/O, và EBS volume performance. Sử dụng enhanced infrastructure metrics (90-day lookback) trong Compute Optimizer để có recommendations chính xác hơn dựa trên historical data dài hạn.

10. **Automate continuous rightsizing processes**: Thiết lập automated rightsizing thông qua AWS Systems Manager Automation, Cost Optimization Hub, và tag-based policies để scale operations across instance fleets. Lên lịch quarterly reviews (tối thiểu) và sử dụng CloudWatch alarms cho utilization thresholds. Tích hợp rightsizing checks vào CI/CD pipelines với Infrastructure-as-Code templates có pre-approved, right-sized configurations. Leverage AWS Lambda để automatically implement low-risk rightsizing changes dựa trên Compute Optimizer recommendations với high confidence levels.

11. **Optimize instance selection with diversity and flexibility**: Sử dụng multiple instance types trong Auto Scaling Groups với capacity-optimized allocation strategy. Mix Spot Instances (tiết kiệm đến 90%) cho non-critical workloads, Reserved capacity cho baseline, và On-Demand cho flexibility. Ưu tiên modern instance generations (6th, 7th gen) vì cung cấp 15% better price-performance so với older generations. Sử dụng EC2 Fleet để optimize across instance types, Availability Zones, và purchase options nhằm maximize cost savings và availability.