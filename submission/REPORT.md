# Báo cáo Day 16 · Triển khai chatbot trên cloud

## Lượt chạy

| Trường | Giá trị |
| --- | --- |
| Họ tên và MSSV | Nguyễn Minh Phúc · 2A202603894 |
| Cloud và cách triển khai | AWS · CLI (`./aws/lab.sh`) |
| Tên lab và Region | `day16-phuc-2a202603894` · `ap-southeast-2` |
| Release, provider và model | `v1` · `gemini` · `gemini-3.1-flash-lite` |
| Image digest | `sha256:bf9690b37ecde06fff8eb0b875c8c57db35002f671cf272c7e4d0c0c631d2d73` |

## Deploy và kiểm chứng API

- Xác nhận deploy (`submission/evidence/01-deploy.txt`):
  `Deployed v1 (sha256:bf9690b37ecde06fff8eb0b875c8c57db35002f671cf272c7e4d0c0c631d2d73). Run aws/lab.sh endpoint to get the task URL.`
- Endpoint: `http://16.178.203.73:8080`
- Trạng thái dịch vụ trên ECS (`submission/evidence/01-ecs-status.txt`): service `chatbot` (`ACTIVE`, `launchType: FARGATE`, `desiredCount: 1`, `runningCount: 1`), task `fb1f133fb4b94b16b5d9bd478009011a` (`lastStatus: RUNNING`, `healthStatus: HEALTHY`).
- Kết quả `./aws/lab.sh verify` (`submission/evidence/02-verify.txt`):

```text
DAY16_SMOKE {"status": "ok", "version": "v1", "model": "gemini-3.1-flash-lite", "provider": "gemini", "request_id": "f0cccb4044764770ba0a3bfd3e57e0ee", "reply": "Theo ghi chú Day 16, các bước triển khai chatbot trên cloud (AWS hoặc Google Cloud) cơ bản như sau:\n\n1.  **Lưu trữ hình ảnh (Image Storage):** Đẩy container image của chatbot lên **AWS ECR** hoặc **Google Artifact Registry**.\n2.  **Triển khai dịch vụ (Service Deployment):**\n    *   Trên **AWS**: Sử dụng **ECS với Fargate** để chạy container.\n    *   Trên **Google Cloud**: Sử dụng **Cloud Run** để phục vụ container.\n3.  **Quản lý Secrets:** Cung cấp thông tin đăng nhập (credentials) khi container khởi động. **Lưu ý:** Tuyệt đối không để giá trị secret trong code/image hoặc log của ứng dụng.\n4.  **Giám sát (Monitoring):** Sử dụng **CloudWatch** (AWS) hoặc **Cloud Logging** (GCP) để theo dõi nhật ký hoạt động của chatbot."}
```

- Kiểm chứng gọi tay (`submission/evidence/02-manual-calls.txt`):
  - `GET /healthz` → `200 OK` (`{"status":"ok"}`)
  - `GET /version` → `200 OK` (`{"version":"v1","provider":"gemini","model":"gemini-3.1-flash-lite"}`)
  - `POST /chat` (`{"message":"Fargate là gì và vì sao dùng nó trong lab này?"}`) → `200 OK`, trả lời tiếng Việt đúng nội dung Fargate & lab Day 16.
- Hai `request_id` (32 ký tự hex):
  - Verify (`./aws/lab.sh verify`): `f0cccb4044764770ba0a3bfd3e57e0ee`
  - Gọi tay (`POST /chat`): `d98cce9dcfbb4df58db73ecfaba6d7ef`

## Đối chiếu log

Log CloudWatch (`/ecs/day16-phuc-2a202603894`, stream `ecs/chatbot/fb1f133fb4b94b16b5d9bd478009011a`, lưu tại `submission/evidence/03-logs.txt`):

- **Verify (`./aws/lab.sh verify` / `DAY16_SMOKE`)** — `request_id=f0cccb4044764770ba0a3bfd3e57e0ee` · release `v1` · `latency_ms=2972` · `tool_calls=3`:

```text
2026-12-01T07:41:56.405000+00:00 ecs/chatbot/fb1f133fb4b94b16b5d9bd478009011a INFO:     chat_ok request_id=f0cccb4044764770ba0a3bfd3e57e0ee version=v1 latency_ms=2972 tool_calls=3
```

- **Gọi tay (`POST /chat`)** — `request_id=d98cce9dcfbb4df58db73ecfaba6d7ef` · release `v1` · `latency_ms=4280` · `tool_calls=1`:

```text
2026-12-01T07:41:02.283000+00:00 ecs/chatbot/fb1f133fb4b94b16b5d9bd478009011a INFO:     chat_ok request_id=d98cce9dcfbb4df58db73ecfaba6d7ef version=v1 latency_ms=4280 tool_calls=1
```

Cả 2 dòng `chat_ok` đều khớp chính xác `request_id` từ CP2 và xác nhận container đang phục vụ release `version=v1` với tool nội bộ `lookup_lab_topic` được gọi (`tool_calls=3` cho smoke test hỏi đủ 3 chủ đề `aws`/`gcp`/`secret`, và `tool_calls=1` cho câu hỏi Fargate).

## Danh tính, đường request và secret

Dựa theo cấu hình thực tế trong `aws/infra.yaml` và quy trình triển khai bằng `aws/lab.sh`:

- **Deploy identity**: Phiên `aws login --profile day16` với assumed role `AccountFullAccessRole` (account `XXXXXXXX1262`, region `ap-southeast-2`) chạy `./aws/lab.sh` để tạo secret trên Secrets Manager, build/push Docker image lên ECR, và triển khai CloudFormation stack `day16-phuc-2a202603894`.
- **Runtime identity**: ECS task dùng `TaskExecutionRole` (IAM Role của stack, trust `ecs-tasks.amazonaws.com` kèm điều kiện `aws:SourceAccount`). Role này chỉ được cấp quyền tối thiểu: `ecr:GetAuthorizationToken` và `ecr:BatchCheckLayerAvailability`/`BatchGetImage`/`GetDownloadUrlForLayer` trên đúng repo ECR của stack, `logs:CreateLogStream`/`PutLogEvents` trên log group `/ecs/day16-phuc-2a202603894`, và `secretsmanager:GetSecretValue` trên đúng ARN secret (`KeyArn`). Stack không gắn `TaskRoleArn` vì ứng dụng trong container chỉ gọi Gemini API qua HTTPS bằng API key, không gọi bất kỳ AWS API nào ở runtime.
- **Đường request**: Máy học viên (chỉ cho phép IPv4 public `/32` của học viên qua `ChatbotSecurityGroup` ingress TCP `8080`) → `http://16.178.203.73:8080` (public IP của ECS Fargate task chạy trong public subnet qua `InternetGateway`) → container `chatbot` (FastAPI + LangChain agent) → gọi tool nội bộ `lookup_lab_topic` → egress TCP `443` (`0.0.0.0/0` trên `ChatbotSecurityGroup`) qua HTTPS tới Gemini API → trả JSON response kèm `request_id` và ghi log `chat_ok` qua driver `awslogs` lên CloudWatch `/ecs/day16-phuc-2a202603894`.
- **Secret**: `LLM_API_KEY` nằm trong `.env` local (đã được gitignore) → `./aws/lab.sh create-secret` đẩy lên AWS Secrets Manager (`day16/day16-phuc-2a202603894/llm-api-key/gemini`) → khi task khởi động, ECS dùng `TaskExecutionRole` đọc secret từ `KeyArn` (khai báo ở `Secrets` trong `TaskDefinition`) và inject vào biến môi trường `LLM_API_KEY` của container; giá trị key không nằm trong Docker image, CloudFormation parameter hay CloudWatch log.

## Dọn tài nguyên

- Lệnh thu hồi stack: `./aws/lab.sh destroy`
- Tên lab: `day16-phuc-2a202603894`
- Bằng chứng hoàn tất (`submission/evidence/04-destroy.txt`):

```text
cleanup_ok lab=day16-phuc-2a202603894
```

- Lệnh xóa secret: `aws secretsmanager delete-secret --region "$AWS_REGION" --secret-id "$AWS_LLM_SECRET_ARN" --recovery-window-in-days 7`
- Kết quả xóa secret (`submission/evidence/04-delete-secret.txt`, đã che account ID):

```json
{
    "ARN": "arn:aws:secretsmanager:ap-southeast-2:XXXXXXXX1262:secret:day16/day16-phuc-2a202603894/llm-api-key/gemini-2vHbBk",
    "Name": "day16/day16-phuc-2a202603894/llm-api-key/gemini",
    "DeletionDate": "2026-12-08T14:47:43.419000+07:00"
}
```

- Xác minh sạch tài nguyên (`submission/evidence/04-verify-clean.txt`):
  - CloudFormation stack `day16-phuc-2a202603894`: `Stack with id day16-phuc-2a202603894 does not exist`
  - ECS cluster `day16-phuc-2a202603894`: `status: "INACTIVE"`, `runningTasksCount: 0`, `activeServicesCount: 0`
  - ECR repository `day16-phuc-2a202603894`: `RepositoryNotFoundException`
  - CloudWatch log group `/ecs/day16-phuc-2a202603894`: `{"logGroups": []}`
  - Secrets Manager secret: `DeletedDate: "2026-12-01T14:47:43.423000+07:00"` (chờ xóa vĩnh viễn vào `DeletionDate: "2026-12-08T14:47:43.419000+07:00"`)

## Phần tự chọn hoặc lỗi còn gặp

Không thực hiện phần tự chọn L4 (`v1 → v2 → v1`); toàn bộ các mốc CP0–CP4 đều hoàn tất, không có bước nào bị chặn.
