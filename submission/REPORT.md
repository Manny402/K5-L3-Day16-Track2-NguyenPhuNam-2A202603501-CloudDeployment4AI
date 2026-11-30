# Báo cáo Day 16 · Triển khai chatbot trên cloud

## Lượt chạy

| Trường | Giá trị |
| --- | --- |
| Cloud và cách triển khai | AWS · CLI (CloudFormation qua `./aws/lab.sh`) |
| Tên lab và Region | `day16-nam01` · `ap-southeast-2` |
| Release, provider và model | `v1` · `openai` · `gpt-5.4-mini` |
| Image digest | `sha256:961cb034c14157b5491b776f98bd73df4e359955bbd88de3146f3c3d38b7b030` |

## Deploy và kiểm chứng API

**Kết quả deploy (CP1 — `./aws/lab.sh deploy v1`):**

```text
Deployed v1 (sha256:961cb034c14157b5491b776f98bd73df4e359955bbd88de3146f3c3d38b7b030). Run aws/lab.sh endpoint to get the task URL.
```

- Dịch vụ ECS Fargate chạy trên cluster `day16-nam01`, service `chatbot`, task definition `day16-nam01:1` (tại Region `ap-southeast-2`), health check `/healthz` trả về `200 OK` (`{"status":"ok"}`) và `/version` trả về `{"version":"v1","provider":"openai","model":"gpt-5.4-mini"}`.

**Kết quả kiểm chứng API (CP2 — `app/smoke.py` gọi trực tiếp endpoint ECS Fargate):**

```json
DAY16_SMOKE {"status": "ok", "version": "v1", "model": "gpt-5.4-mini", "provider": "openai", "request_id": "c9e00790bc6f4c17bd886192a19f77f7", "reply": "Theo ghi chú Day 16, triển khai chatbot trên cloud thường gồm các bước chính:\n\n**GCP**\n1. Đóng gói chatbot thành **container image**  \n2. Đẩy image lên **Artifact Registry**\n3. Triển khai image lên **Cloud Run**\n4. Kiểm tra log trên **Cloud Logging**\n\n**AWS**\n1. Đóng gói chatbot thành **container image**\n2. Đẩy image lên **ECR**\n3. Tạo service bằng **ECS**\n4. Chạy compute bằng **Fargate**\n5. Xem log trên **CloudWatch**\n\nNếu bạn muốn, mình có thể tóm tắt thành **quy trình 3 bước ngắn gọn** hoặc **so sánh AWS vs GCP**."}
```

## Đối chiếu log

**Log từ CloudWatch Logs (`/ecs/day16-nam01`, Region `ap-southeast-2`):**

```text
2026-11-30T10:23:51.069000+00:00 ecs/chatbot/d51db93924bc4ba9ae0fc3ee55fc6d45 INFO:     agent_ready version=v1 provider=openai model=gpt-5.4-mini
2026-11-30T10:35:28.850000+00:00 ecs/chatbot/d51db93924bc4ba9ae0fc3ee55fc6d45 INFO:     chat_ok request_id=c9e00790bc6f4c17bd886192a19f77f7 version=v1 latency_ms=4930 tool_calls=2
```

- **Khớp `request_id`:** `c9e00790bc6f4c17bd886192a19f77f7` (trùng khớp giữa response `DAY16_SMOKE` và dòng `chat_ok` trên CloudWatch).
- **Release (`version`):** `v1`
- **Số `tool_calls`:** `2`
- **Độ trễ (`latency_ms`):** `4930` ms

## Danh tính, đường request và secret

- **Danh tính deploy (Deployer):** Phiên đăng nhập của học viên qua `aws login --profile day16-login` (assumed role `AccountFullAccessRole` trên tài khoản AWS ở home region `ap-southeast-2`). Danh tính này thực hiện triển khai CloudFormation stack, build & push Docker image lên ECR và ghi API key vào SSM Parameter Store.
- **Danh tính runtime (Workload):** **ECS Task Execution Role** do CloudFormation tạo riêng cho stack `day16-nam01` theo nguyên tắc quyền tối thiểu (least privilege): chỉ được phép kéo image từ đúng ECR repository của stack (kèm `ecr:GetAuthorizationToken`), ghi log vào đúng CloudWatch log group `/ecs/day16-nam01`, và đọc đúng ARN của SSM Parameter chứa `LLM_API_KEY`. Ứng dụng chatbot chỉ gọi OpenAI API qua HTTPS nên không cần gắn ECS Task Role.
- **Đường đi của request:** Từ máy học viên gửi HTTP request tới cổng TCP `8080` trên Public IPv4 của Fargate task → đi qua Internet Gateway vào VPC của lab → đi qua **Security Group** chỉ cho phép inbound TCP `8080` từ đúng IPv4 `/32` của học viên (`StudentCidr`) và cho phép HTTPS outbound → vào container Uvicorn lắng nghe `0.0.0.0:8080` → container gọi HTTPS outbound tới OpenAI API (`gpt-5.4-mini`) và đẩy log stdout/stderr về CloudWatch qua driver `awslogs`.
- **Nơi lưu và cách runtime nhận secret:** `LLM_API_KEY` được giữ cục bộ trong `.env` (không đưa vào Docker image hay Git). Script `aws/lab.sh` lưu key vào **AWS SSM Parameter Store** dưới dạng `SecureString` tại prefix `/day16/day16-nam01/...`. Khi khởi động container, ECS sử dụng Task Execution Role đọc giá trị từ SSM và inject trực tiếp vào biến môi trường `LLM_API_KEY` thông qua trường `Secrets` trong ECS Task Definition.

## Dọn tài nguyên

- **Lệnh đã dùng:** `./aws/lab.sh destroy`
- **Tên lab và Region:** `day16-nam01` · `ap-southeast-2`
- **Bằng chứng hoàn tất:**

```text
cleanup_ok lab=day16-nam01
```

Xác minh độc lập qua AWS CLI sau khi dọn:
- CloudFormation stack `day16-nam01`: `DELETE_COMPLETE` (`2026-11-30T10:36:53.978000+00:00`) — `describe-stacks` báo `Stack with id day16-nam01 does not exist`.
- ECS clusters (`ap-southeast-2`): `[]` (trống).
- ECR repositories (`ap-southeast-2`): `[]` (trống).
- SSM Parameter Store dưới `/day16/day16-nam01/`: trống (đã thu hồi).

## Phần tự chọn hoặc lỗi còn gặp

- **Ghi chú xử lý môi trường Windows / AWS Organization:**
  1. Tài khoản AWS có home region `ap-southeast-2` (SCP chặn các Region khác), nên toàn bộ lượt chạy được cấu hình `AWS_REGION=ap-southeast-2` và xác thực bằng `aws login --profile day16-login`.
  2. Trên Windows Git Bash/UCRT64, đã cấu hình wrapper cục bộ trong `$HOME/bin` (ngoài repo) để xử lý đường dẫn `file://`, ký tự CRLF từ `aws.exe` và giới hạn 2560 byte của Windows Credential Manager khi `docker login` vào ECR.
