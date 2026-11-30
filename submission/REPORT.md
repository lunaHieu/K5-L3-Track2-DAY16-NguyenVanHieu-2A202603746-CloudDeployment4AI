# Báo cáo Day 16 · Triển khai chatbot trên cloud

## Lượt chạy

| Trường | Giá trị |
| --- | --- |
| Cloud và cách triển khai | AWS · CLI (CloudFormation + ECS Fargate) |
| Tên lab và Region | `day16-hieu` · `us-east-1` |
| Release, provider và model | `v1` · `gemini` · `gemini-3.1-flash-lite` |
| Image digest | `sha256:93bedc60af79f283ea448f7697043f76e5968a0820f8c25204b8750e30079835` |

## Deploy và kiểm chứng API

* **Xác nhận deploy (`./aws/lab.sh deploy v1`):**
  ```text
  Successfully created/updated stack - day16-hieu
  Deployed v1 (sha256:93bedc60af79f283ea448f7697043f76e5968a0820f8c25204b8750e30079835). Run aws/lab.sh endpoint to get the task URL.
  ```
* **Endpoint (`./aws/lab.sh endpoint`):** `http://3.86.36.119:8080`
* **Kiểm chứng API (`./aws/lab.sh verify`):**
  ```text
  DAY16_SMOKE {"status": "ok", "version": "v1", "model": "gemini-3.1-flash-lite", "provider": "gemini", "request_id": "08719c8e252a417eb8e941512110df41", "reply": "Theo ghi chú Day 16, các bước triển khai chatbot trên AWS bao gồm:\n\n1.  **ECR (Elastic Container Registry):** Lưu trữ Docker image của chatbot.\n2.  **ECS (Elastic Container Service):** Điều phối và quản lý việc chạy dịch vụ chatbot.\n3.  **Fargate:** Cung cấp hạ tầng tính toán (serverless) để chạy container mà không cần quản lý máy chủ.\n4.  **CloudWatch:** Thu thập và giám sát logs của hệ thống."}
  ```

## Đối chiếu log

* **Dòng log trên CloudWatch (`./aws/lab.sh logs`):**
  ```text
  2026-11-30T15:11:18.820000+00:00 ecs/chatbot/31ce86d6cda74ff9abb23eccf82cd5f1 INFO:     chat_ok request_id=08719c8e252a417eb8e941512110df41 version=v1 latency_ms=2685 tool_calls=1
  ```
* **Đối chiếu:**
  * `request_id`: `08719c8e252a417eb8e941512110df41` (khớp với kết quả `DAY16_SMOKE`).
  * `version` (release): `v1`
  * `latency_ms`: `2685`
  * `tool_calls`: `1` (agent đã gọi tool `lookup_lab_topic`).

## Danh tính, đường request và secret

* **Danh tính deploy vs. danh tính runtime:**
  * **Danh tính deploy:** IAM User (`day16-lab`) chạy `./aws/lab.sh deploy v1` từ máy cá nhân, có quyền tạo/cập nhật CloudFormation stack, push image lên ECR và ghi key vào SSM Parameter Store.
  * **Danh tính runtime:** ECS `TaskExecutionRole` (do dịch vụ `ecs-tasks.amazonaws.com` assume) chỉ có quyền tối thiểu để pull image từ ECR repo của stack, ghi log lên CloudWatch Log Group `/ecs/day16-hieu` và đọc đúng ARN chứa `LLM_API_KEY` trong SSM Parameter Store. Container chatbot không gắn ECS Task Role vì chỉ gọi HTTPS ra ngoài tới Gemini API.
* **Đường đi của request tới container:**
  * Máy người gọi (`14.231.170.236`, nằm trong `StudentCidr` `/32`) gửi HTTP request tới public IPv4 của Fargate task (`http://3.86.36.119:8080`) qua **Internet Gateway** và **Public Subnet** trong VPC (`10.16.0.0/16`).
  * **Security Group** (`ChatbotSecurityGroup`) chỉ cho phép inbound TCP cổng `8080` từ `StudentCidr` đi vào container đang lắng nghe ở `0.0.0.0:8080`, và cho phép outbound HTTPS (`443`) để container gọi Gemini API.
* **Cách runtime nhận key:**
  * Khi deploy, `aws/lab.sh` đọc `LLM_API_KEY` từ `.env` và lưu vào **AWS Systems Manager Parameter Store** dạng `SecureString`.
  * Khi Fargate khởi tạo task, ECS dùng `TaskExecutionRole` (`ssm:GetParameters` trên đúng ARN) để inject giá trị secret vào biến môi trường `LLM_API_KEY` của container qua mục `Secrets` trong Task Definition; giá trị key không nằm trong Docker image hay application logs.

## Dọn tài nguyên

* **Lệnh đã chạy:** `./aws/lab.sh destroy`
* **Tên lab:** `day16-hieu`
* **Bằng chứng hoàn tất:**
  ```text
  cleanup_ok lab=day16-hieu
  ```

## Phần tự chọn hoặc lỗi còn gặp

* Không chạy phần tự chọn L4 (`v1 → v2 → v1`).
* Toàn bộ luồng core (CP0–CP4) đã hoàn thành và thu hồi tài nguyên sạch sẽ.
