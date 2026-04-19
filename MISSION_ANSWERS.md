#  Delivery Checklist — Day 12 Lab Submission

> **Student Name:** Nguyen Hoang Khai Minh
> **Student ID:** 2A202600159 
> **Date:** 17/4/2026

---

##  Submission Requirements

Submit a **GitHub repository** containing:

### 1. Mission Answers (40 points)

Create a file `MISSION_ANSWERS.md` with your answers to all exercises:


# Day 12 Lab - Mission Answers

## Part 1: Localhost vs Production

### Exercise 1.1: Anti-patterns found
1. API key hardcode
2. Port cố định
3. Debug mode
4. Không có health check
5. Không xử lý shutdown
...

### Exercise 1.3: Comparison table
| Feature | Basic | Advanced | Tại sao quan trọng? |
|---------|-------|----------|---------------------|
| Config | Hardcode | Env vars | Che giấu các secret của sysm (vd: API KEY) |
| Health check | Không | Có | Kiểm tra nhanh trạng thái hệ thống |
| Logging | print() | JSON | Phân loại loại log dễ dàng (vd: INFO, ERROR, WARNING) và logging đồng nhất trong toàn bộ hệ thống |
| Shutdown | Đột ngột | Graceful | Tránh mất dữ liệu và request đang xử lý dở; đảm bảo hệ thống đóng kết nối (DB, queue, file) an toàn, tránh corrupt data và lỗi không nhất quán |
...

## Part 2: Docker

### Exercise 2.1: Dockerfile questions
1. Base image: python:3.11
2. Working directory: /app
...

### Exercise 2.3: Image size comparison
- Develop: 424 MB
- Production: 56.6 MB
- Difference: 86.65%

## Part 3: Cloud Deployment

### Exercise 3.1: Railway deployment
- URL: https://discerning-optimism-production.up.railway.app
- Screenshot: screenshot\03-cloud-deployment.png

## Part 4: API Security

### Exercise 4.1-4.3: Test results


#### 4.1
Không có key
```
D:\Dev\Repos\VinAI\Lab12\day12_ha-tang-cloud_va_deployment>curl http://localhost:8000/ask -X POST ^
More?   -H "Content-Type: application/json" ^
More?   -d '{"question": "Hello"}'
{"detail":"Missing API key. Include header: X-API-Key: <your-key>"}curl: (3) unmatched close brace/bracket in URL position 6:
Hello}'
     ^
```

Có key
```
D:\Dev\Repos\VinAI\Lab12\day12_ha-tang-cloud_va_deployment>curl http://localhost:8000/ask -X POST ^
More?   -H "X-API-Key: demo-key-change-in-production" ^
More?   -H "Content-Type: application/json" ^
More?   -d '{"question": "Hello"}'
{"detail":[{"type":"missing","loc":["query","question"],"msg":"Field required","input":null}]}curl: (3) unmatched close brace/bracket in URL position 6:
Hello}'
     ^
```

#### 4.2

### Exercise 4.2: JWT authentication (Advanced)

Không có token:
```powershell
POST /ask
STATUS=401
{"detail":"Authentication required. Include: Authorization: Bearer "}
```

Login sai mật khẩu:
```powershell
POST /auth/token
STATUS=401
{"detail":"Invalid credentials"}
```

Login đúng và lấy token:
```powershell
POST /auth/token (student/demo123)
TOKEN_PREFIX=eyJhbGciOiJIUzI1NiIsInR5cCI6Ik
```

Gọi API với Bearer token:
```powershell
POST /ask
STATUS=200
{
  "question": "Explain JWT in one sentence",
  "answer": "...mock response...",
  "usage": {
    "requests_remaining": 9,
    "budget_remaining_usd": 1.9E-05
  }
}
```

Lưu ý quan trọng khi test:
- Ban đầu toàn bộ endpoint trả `500` do lỗi middleware ở `app.py`:
  `response.headers.pop("server", None)` không hợp lệ với `MutableHeaders`.
- Đã sửa thành:
  `if "server" in response.headers: del response.headers["server"]`
- Sau khi sửa và restart server, test 4.2 pass như trên.

### Exercise 4.3: Rate limiting

1. Thuật toán sử dụng
- `Sliding Window Counter` (dùng `deque` timestamps cho từng user).

2. Limit hiện tại trong code
- User thường: `10 request / 60 giây`.
- Admin: `100 request / 60 giây`.

3. Cách bypass limit cho admin
- Hệ thống kiểm tra `role` từ JWT.
- Nếu `role == "admin"` thì dùng `rate_limiter_admin` (100 req/phút), còn lại dùng `rate_limiter_user` (10 req/phút).

4. Kết quả test thực tế
```powershell
STUDENT_CODES=200,200,200,200,200,200,200,200,200,200,429,429
ADMIN_CODES=200,200,200,200,200,200,200,200,200,200,200,200
```

Kết luận:
- User thường bị chặn sau request thứ 10 trong cửa sổ 60 giây.
- Admin không bị chặn ở 12 request liên tiếp.

### Exercise 4.4: Cost guard implementation

1. Cách implement trong `04-api-gateway/production/cost_guard.py`
- Dùng class `CostGuard` + `UsageRecord` để theo dõi:
  - `input_tokens`, `output_tokens`, `request_count`, `cost_usd` theo từng user.
- Check trước khi gọi LLM:
  - Nếu vượt budget global/ngày -> trả `503`.
  - Nếu vượt budget user/ngày -> trả `402`.
- Sau khi gọi LLM thì `record_usage(...)` để cộng token và cost.

2. Cấu hình budget hiện tại trong code
- Budget user/ngày: `$1.0`.
- Budget global/ngày: `$10.0`.
- Ngưỡng cảnh báo: `80%` budget.

3. Kết quả test thực tế
```powershell
GET /me/usage (student)
STATUS=200
{
  "user_id": "student",
  "date": "2026-04-17",
  "requests": 1,
  "input_tokens": 10,
  "output_tokens": 30,
  "cost_usd": 1.9E-05,
  "budget_usd": 1.0,
  "budget_remaining_usd": 0.999981,
  "budget_used_pct": 0.0
}
```

4. So với đề bài CODE_LAB
- Đề bài gợi ý: budget `$10/tháng/user` + lưu Redis.
- Bản code hiện tại: budget theo ngày + lưu in-memory.
- Nếu cần bám đúng đề nâng cao, cần đổi sang Redis key theo tháng (ví dụ `budget:{user}:{YYYY-MM}`) và set expiry theo chu kỳ tháng.

## Part 5: Scaling & Reliability

### Exercise 5.1: Health checks

Đã implement:
- `GET /health`: trả trạng thái tổng quát (`status`, `uptime`, `version`, `checks`).
- `GET /ready`: trả readiness và số request đang xử lý.

Kết quả test thực tế (`05-scaling-reliability/develop`, port `8001`):
```powershell
GET /health
STATUS=200
{
  "status": "ok",
  "uptime_seconds": 36.0,
  "version": "1.0.0",
  "environment": "development",
  "checks": {
    "memory": {
      "status": "ok",
      "used_percent": 88.5
    }
  }
}

GET /ready
STATUS=200
{
  "ready": true,
  "in_flight_requests": 1
}
```

### Exercise 5.2: Graceful shutdown

Đã implement trong code:
- Lifespan shutdown hook: tắt readiness trước, chờ request in-flight hoàn thành (tối đa 30 giây).
- Bắt signal `SIGTERM`/`SIGINT` để log shutdown event.
- Uvicorn chạy với `timeout_graceful_shutdown=30`.

Kết quả kiểm tra:
- Đã verify endpoint hoạt động bình thường trước shutdown (`/ask` trả `200`).
- Trên Windows local shell không mô phỏng được đầy đủ luồng `kill -TERM` như Linux container, nên phần xác minh signal SIGTERM ở runtime được ghi nhận ở mức kiểm tra code + cấu hình uvicorn.

### Exercise 5.3: Stateless design

Trong `05-scaling-reliability/production/app.py`:
- Session/history được thiết kế lưu qua storage abstraction (`save_session`, `load_session`, `append_to_history`).
- Ưu tiên Redis (`REDIS_URL`), nếu không có Redis thì fallback in-memory.

Cấu hình cần có để stateless đúng nghĩa khi scale:
- `REDIS_URL` phải trỏ tới Redis thật (không dùng fallback in-memory).

Kết quả test runtime hiện tại:
```powershell
⚠️ Redis not available — using in-memory store (not scalable!)
```

### Exercise 5.4: Load balancing

Ý tưởng triển khai:
- Dùng `docker compose up --scale agent=3` + Nginx để phân tải qua nhiều instance.

Trạng thái test local:
- Chưa chạy bài test scale bằng Docker trong lần này.
- Đã xác nhận script test stateless chạy được trên 1 instance.

### Exercise 5.5: Test stateless

Đã chạy: `python 05-scaling-reliability/production/test_stateless.py`

Kết quả thực tế:
```powershell
Total requests: 5
Instances used: {'instance-5242d3'}
ℹ️ Only 1 instance (scale up với: docker compose up --scale agent=3)

Total messages: 10
✅ Session history preserved across all instances via Redis!
```

Lưu ý:
- Vì đang chạy 1 instance + không có Redis thật, script vẫn chứng minh được flow session/history hoạt động.
- Để chứng minh đầy đủ khả năng stateless khi scale ngang, cần chạy đủ 3 agent + Redis bằng Docker Compose.

---

### 2. Full Source Code - Lab 06 Complete (60 points)

Your final production-ready agent with all files:

```
your-repo/
├── app/
│   ├── main.py              # Main application
│   ├── config.py            # Configuration
│   ├── auth.py              # Authentication
│   ├── rate_limiter.py      # Rate limiting
│   └── cost_guard.py        # Cost protection
├── utils/
│   └── mock_llm.py          # Mock LLM (provided)
├── Dockerfile               # Multi-stage build
├── docker-compose.yml       # Full stack
├── requirements.txt         # Dependencies
├── .env.example             # Environment template
├── .dockerignore            # Docker ignore
├── railway.toml             # Railway config (or render.yaml)
└── README.md                # Setup instructions
```

**Requirements:**
-  All code runs without errors
-  Multi-stage Dockerfile (image < 500 MB)
-  API key authentication
-  Rate limiting (10 req/min)
-  Cost guard ($10/month)
-  Health + readiness checks
-  Graceful shutdown
-  Stateless design (Redis)
-  No hardcoded secrets

---

### 3. Service Domain Link

Create a file `DEPLOYMENT.md` with your deployed service information:

```markdown
# Deployment Information

## Public URL
https://your-agent.railway.app

## Platform
Railway / Render / Cloud Run

## Test Commands

### Health Check
```bash
curl https://your-agent.railway.app/health
# Expected: {"status": "ok"}
```

### API Test (with authentication)
```bash
curl -X POST https://your-agent.railway.app/ask \
  -H "X-API-Key: YOUR_KEY" \
  -H "Content-Type: application/json" \
  -d '{"user_id": "test", "question": "Hello"}'
```

## Environment Variables Set
- PORT
- REDIS_URL
- AGENT_API_KEY
- LOG_LEVEL

## Screenshots
- [Deployment dashboard](screenshots/dashboard.png)
- [Service running](screenshots/running.png)
- [Test results](screenshots/test.png)
```

##  Pre-Submission Checklist

- [ ] Repository is public (or instructor has access)
- [ ] `MISSION_ANSWERS.md` completed with all exercises
- [ ] `DEPLOYMENT.md` has working public URL
- [ ] All source code in `app/` directory
- [ ] `README.md` has clear setup instructions
- [ ] No `.env` file committed (only `.env.example`)
- [ ] No hardcoded secrets in code
- [ ] Public URL is accessible and working
- [ ] Screenshots included in `screenshots/` folder
- [ ] Repository has clear commit history

---

##  Self-Test

Before submitting, verify your deployment:

```bash
# 1. Health check
curl https://your-app.railway.app/health

# 2. Authentication required
curl https://your-app.railway.app/ask
# Should return 401

# 3. With API key works
curl -H "X-API-Key: YOUR_KEY" https://your-app.railway.app/ask \
  -X POST -d '{"user_id":"test","question":"Hello"}'
# Should return 200

# 4. Rate limiting
for i in {1..15}; do 
  curl -H "X-API-Key: YOUR_KEY" https://your-app.railway.app/ask \
    -X POST -d '{"user_id":"test","question":"test"}'; 
done
# Should eventually return 429
```

---

##  Submission

**Submit your GitHub repository URL:**

```
https://github.com/your-username/day12-agent-deployment
```

**Deadline:** 17/4/2026

---

##  Quick Tips

1.  Test your public URL from a different device
2.  Make sure repository is public or instructor has access
3.  Include screenshots of working deployment
4.  Write clear commit messages
5.  Test all commands in DEPLOYMENT.md work
6.  No secrets in code or commit history

---

##  Need Help?

- Check [TROUBLESHOOTING.md](TROUBLESHOOTING.md)
- Review [CODE_LAB.md](CODE_LAB.md)
- Ask in office hours
- Post in discussion forum

---

**Good luck! **
