+++
title = "Chọn kích cỡ EC2 chính xác"
date = 2025-11-18
weight = 1
chapter = false
+++

# Chọn kích cỡ EC2 chính xác

Bài viết này hướng dẫn cách sử dụng các agent của CloudWatch để thu thập mức sử dụng bộ nhớ (%GB tiêu thụ) và phân tích các điểm dữ liệu, giúp ích cho việc định cỡ đúng cho EC2 với công cụ AWS Resource Optimization tool
## Các bước thực hiện
Bài thực hành này sẽ bao gồm các bước chính
- [Bước 1: Làm quen với Amazon CloudWatch](1-cloudwatch-intro)
- [Bước 2: Tạo một IAM Role để sử dụng với Amazon CloudWatch Agent](2-create-iam-role)
- [Bước 3: Gắn CloudWatch IAM role với EC2 instance](3-attach-iam-role)
- [Bước 4: Cài đặt CloudWatch Agent](4-install-cloudwatch-agent)
- [Bước 5: Cập nhật Amazon EC2 Resource Optimization](5-ec2-updated-rec)
- [Bước 6: Các phương pháp hay nhất về kích thước phù hợp cho Amazon EC2](6-ec2-rs-best-practices) 
- [Bước 7: Cấu hình tối ưu cho máy ảo với đề xuất từ AWS Compute Optimizer](7-ec2-aws-compute-optimizer) 