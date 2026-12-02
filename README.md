# Smart Travel & Business Trip Management

Dự án web quản lý xin đi công tác, phê duyệt, lịch trình, chi phí và báo cáo trong doanh nghiệp. Ứng dụng mô phỏng quy trình từ khi nhân viên tạo trip request đến khi finance đóng hồ sơ và xuất báo cáo.

Nhóm 08 — MIS3032_1

## Tóm tắt chức năng

- Employee tạo Trip Request, cập nhật itinerary và nộp expense claim.
- Manager phê duyệt/từ chối ở cấp 1; Travel Admin xử lý cấp 2 nếu cần.
- Hệ thống kiểm tra policy, cảnh báo vi phạm và định tuyến theo quyền.
- AI sinh nháp itinerary theo điểm đến, ngày đi, ngân sách và ràng buộc.
- Dashboard theo vai trò, thông báo nội bộ và export PDF.

## Kiến trúc

- Frontend: React + Vite + TypeScript
- Backend: Express + TypeScript + Prisma
- Database: PostgreSQL
- Auth: JWT access/refresh token
- AI: Groq SDK, model `openai/gpt-oss-20b`

## Cấu trúc repo chính

```text
Smart-Travel-Business-Trip-Management/
├─ .env.example                        # template biến môi trường root
├─ .env.e2e.example                    # template credentials cho Playwright E2E
├─ package.json                        # npm workspaces + scripts test:unit/api/integration/e2e
├─ playwright.config.ts                # cấu hình E2E (đọc .env.e2e.local, baseURL)
├─ README.md
├─ .github/
│  └─ workflows/ci.yml                 # CI: type-check, unit, integration, build
├─ docs/
│  ├─ 00-project-index.md
│  ├─ team-roles.md
│  ├─ TRACEABILITY.md                  # trace REQ → Story → API → Task
│  ├─ 01-discovery/                    # project-charter, user-research, persona-jtbd
│  ├─ 02-vault/                        # requirements, business-rules, glossary, workflows, decisions
│  ├─ 03-product/                      # PRD, user-stories, user-flow, taiga-backlog
│  ├─ 04-design/                       # design-system, prototype-link, usability-test
│  ├─ 05-technical/                    # architecture, data-model, ERD, API, openapi, story-specs/, ai/
│  ├─ 06-testing/                      # testcase, qa-verification, e2e-scenarios, e2e-readiness,
│  │                                   #   e2e-report, e2e-runbook, integration-test-runbook
│  ├─ 07-release/                      # RUNBOOK.md, RELEASE.md, CHANGELOG.md
│  ├─ 08-quality/                      # test-strategy, QA-report, bug-log, code-review, security-nfr
│  └─ logs/                            # AI_USAGE_LOG.md, scope-freeze.md
├─ scripts/
│  └─ demo-e2e-01.mjs                  # helper script chạy demo E2E-01
├─ src/
│  ├─ backend/
│  │  ├─ package.json                  # scripts: dev, build, db:*, test:unit/integration/api
│  │  ├─ tsconfig.json
│  │  ├─ vitest.config.mts
│  │  └─ src/
│  │     ├─ app.ts                     # Express factory, middleware chain
│  │     ├─ server.ts                  # entry point, graceful shutdown
│  │     ├─ controllers/               # ai, auth, dashboard, expense, itinerary,
│  │     │                             #   notification, pdf, trip
│  │     ├─ services/                  # ai, approval, audit, auth, expense, itinerary,
│  │     │                             #   mutation, notification, policy, trip
│  │     ├─ routes/                    # ai, auth, dashboard, expense, itinerary,
│  │     │                             #   notification, pdf, trips
│  │     ├─ middlewares/               # auth.guard, role.guard, immutable.guard,
│  │     │                             #   error-handler, logger, not-found-handler
│  │     ├─ lib/                       # ai.client, pdf-generator, sse-emitter
│  │     ├─ utils/                     # validators/ (trip, ai), date.utils, response.utils, types
│  │     ├─ prisma/
│  │     │  ├─ schema.prisma           # 10 models PostgreSQL
│  │     │  ├─ seed.ts                 # seed demo (10 users, 10 trips, expenses, notifications)
│  │     │  ├─ seed.e2e.ts             # seed E2E idempotent (upsert fixtures E2E-03..11)
│  │     │  ├─ migrations/             # Prisma migration history
│  │     │  └─ client.ts
│  │     └─ __tests__/setup.ts         # global test setup (env vars, TEST_USERS, VALID_TRIP_PAYLOAD)
│  └─ frontend/
│     ├─ package.json
│     ├─ vite.config.ts
│     ├─ vitest.config.ts
│     ├─ tailwind.config.ts
│     ├─ index.html
│     └─ src/
│        ├─ App.tsx                    # monolith UI: routing, all role views
│        ├─ main.tsx
│        ├─ index.css
│        ├─ components/               # LoginForm, TripRequestForm, PolicyBanner,
│        │                            #   ApprovalReasonsBanner
│        ├─ services/                  # api, trips, itinerary, expenses, notifications,
│        │                             #   dashboard, ai
│        └─ __tests__/setup.ts
└─ tests/                              # test files tách riêng khỏi src
   ├─ unit/                            # auth.guard, role.guard, trip.validator,
   │  ├─ frontend/                     #   ai.client, ai.service
   │  │  └─ LoginForm, PolicyBanner, TripRequestForm tests
   │  └─ *.test.ts
   ├─ api/
   │  └─ trips.api.test.ts             # Supertest integration với Prisma mock
   ├─ integration/                     # cần PostgreSQL thật
   │  ├─ itinerary.apply.test.ts
   │  └─ concurrency.test.ts
   └─ e2e/                             # Playwright (cần .env.e2e.local + app đang chạy)
      └─ e2e-01-employee-skip-ai-submit.spec.ts
```

## Cách cài đặt

Repo khai báo `workspaces` ở `package.json` gốc, nên chỉ cần chạy một lần ở thư mục gốc:

```bash
npm install
```

Lệnh này cài dependency cho root, `src/backend` và `src/frontend`. Không cần `npm install` riêng ở từng package; chỉ dùng `npm --prefix ...` khi muốn gọi script của package đó.

## Bắt đầu nhanh

### 1) Yêu cầu

- Node.js 20+
- npm 9+
- PostgreSQL 16 hoặc Docker Desktop
- Git

### 2) Clone repo

```bash
git clone <repo-url>
cd Smart-Travel-Business-Trip-Management
npm install
```

### 3) Tạo file môi trường backend

Tạo file `src/backend/.env` với nội dung bên dưới. Không có file `.env.example` riêng trong `src/backend/` — tạo thủ công:

```bash
# macOS / Linux / Git Bash
touch src/backend/.env

# Windows PowerShell
New-Item src/backend/.env
```

Nội dung mẫu:

```env
PORT=5000
HOST=localhost
NODE_ENV=development
DATABASE_URL="postgresql://postgres:<password>@localhost:5432/smart_travel?schema=public"
JWT_ACCESS_SECRET=replace_with_a_long_random_string
JWT_REFRESH_SECRET=replace_with_a_different_long_random_string
CORS_ORIGIN=http://localhost:5173
GROQ_API_KEY=your_groq_key_here
BCRYPT_ROUNDS=12
RATE_LIMIT_MAX=200
AUTH_RATE_LIMIT_MAX=20
```

Thay `<password>` bằng password đã đặt khi cài PostgreSQL.

> **Quan trọng:** nếu thiếu `.env`, backend dùng giá trị mặc định trong code và chạy ở cổng `3001` thay vì `5000`. Vite proxy trỏ tới `http://localhost:5000`, nên bắt buộc phải có `src/backend/.env` với `PORT=5000`.

### 4) Chuẩn bị PostgreSQL local

**Cài PostgreSQL (nếu chưa có):**

Tải installer tại **https://www.postgresql.org/download/windows/** → chọn PostgreSQL 16 hoặc 19 → chạy với thiết lập mặc định, đặt password cho user `postgres`.

Sau khi cài, thêm thư mục `bin` vào PATH (thường là `C:\Program Files\PostgreSQL\<version>\bin`) hoặc dùng đường dẫn đầy đủ.

**Tạo database:**

```powershell
# Nếu psql đã có trong PATH
psql -U postgres -c "CREATE DATABASE smart_travel;"

# Nếu chưa có trong PATH (thay <version> bằng version thực tế, ví dụ 19)
& "C:\Program Files\PostgreSQL\<version>\bin\psql.exe" -U postgres -c "CREATE DATABASE smart_travel;"
```

Nhập password khi được hỏi.

**Kiểm tra kết nối:**

```powershell
psql -U postgres -d smart_travel -c "SELECT version();"
```

### 5) Khởi tạo schema và seed dữ liệu demo

> **Windows (PowerShell):** script `db:setup` và `db:reset` dùng dấu `;` theo cú pháp bash nên không chạy được trên Windows. Dùng hai lệnh riêng như bên dưới.

**macOS / Linux / Git Bash:**

```bash
cd src/backend
npm run db:migrate
npm run db:seed
```

**Windows PowerShell:**

```powershell
npm.cmd --prefix src/backend run db:migrate
npm.cmd --prefix src/backend run db:seed
```

Nếu cần reset lại dữ liệu:

**macOS / Linux / Git Bash:**

```bash
cd src/backend
npm run db:migrate
npm run db:seed
# hoặc: npm run db:reset  (xóa toàn bộ DB rồi migrate + seed lại)
```

**Windows PowerShell:**

```powershell
npm.cmd --prefix src/backend run db:migrate:prod
npm.cmd --prefix src/backend run db:seed
```

### 6) Chạy backend

Mở **cửa sổ PowerShell 1**, đứng tại thư mục gốc repo:

```powershell
# Từ thư mục gốc
npm.cmd run dev:be

# Hoặc cd vào backend rồi chạy
cd src/backend
npm.cmd run dev
```

Backend chạy ở:
- API: `http://localhost:5000/api/v1`
- Health check: `http://localhost:5000/health`

> Nếu backend khởi động ở cổng `3001` thay vì `5000`, kiểm tra lại file `src/backend/.env` đã có `PORT=5000`.

### 7) Chạy frontend

Mở **cửa sổ PowerShell 2**, đứng tại thư mục gốc repo:

```powershell
# Từ thư mục gốc
npm.cmd run dev:fe

# Hoặc cd vào frontend rồi chạy
cd src/frontend
npm.cmd run dev
```

Frontend dev server chạy ở `http://localhost:5173`. Vite proxy `/api` sang `http://localhost:5000`.

### 8) Truy cập ứng dụng

Mở trình duyệt tại http://localhost:5173

### 9) Tài khoản demo

Mật khẩu mặc định cho tất cả tài khoản demo: `12345678`

| Email | Vai trò |
|---|---|
| `nhanvien@smarttravel.vn` | Employee |
| `truongphong@smarttravel.vn` | Manager |
| `admin@smarttravel.vn` | Travel Admin |
| `ketoan@smarttravel.vn` | Finance |

## AI integration

AI itinerary dùng `groq-sdk` với model `openai/gpt-oss-20b` (cấu hình trong `src/backend/src/lib/ai.client.ts`).

- Cần `GROQ_API_KEY` để sinh lịch trình bằng AI. Nếu thiếu key, tính năng AI không hoạt động.
- Các chức năng còn lại vẫn chạy bình thường khi không có key.

## Chạy theo mode production-like

Chạy từ **thư mục gốc**:

```bash
# macOS / Linux / Git Bash
npm run build        # build backend + frontend cùng lúc
npm start            # khởi động server từ dist/server.js

# Windows PowerShell
npm.cmd run build
npm.cmd start
```

`npm run build` của backend đã bao gồm bước build frontend. Khi backend chạy ở production mode, frontend build được phục vụ từ `src/frontend/dist`.

## Kiểm tra nhanh

Chạy từ thư mục gốc:

```bash
# Backend tests
npm --prefix src/backend run test:run

# Frontend tests
npm --prefix src/frontend run test:run
```

Các script riêng ở `package.json` gốc: `npm run test:unit`, `npm run test:api`, `npm run test:integration` (cần PostgreSQL), `npm run test:e2e` (Playwright, cần cấu hình theo `.env.e2e.example`).

## Tài liệu liên quan

- [docs/00-project-index.md](docs/00-project-index.md)
- [docs/TRACEABILITY.md](docs/TRACEABILITY.md)
- [docs/07-release/RUNBOOK.md](docs/07-release/RUNBOOK.md)
- [docs/02-vault/02-requirements/requirements.md](docs/02-vault/02-requirements/requirements.md)

## Lưu ý cho sinh viên

- Cài đặt chuẩn là ở thư mục gốc theo `workspaces`; không cần `npm install` ở từng package.
- Nếu thiếu `src/backend/.env`, backend chạy ở cổng `3001` và không khớp với Vite proxy 5000.
- Nếu sai `DATABASE_URL`, backend không khởi động được.
- Khi đổi code frontend, reload Vite dev server để thấy thay đổi.
- Nếu gặp lỗi CORS, kiểm tra `CORS_ORIGIN=http://localhost:5173` và `PORT=5000` trong `src/backend/.env`.

## Website thực tế

Ứng dụng đang chạy trên Railway:

**[https://smart-travel-business-trip-management-production.up.railway.app/](https://smart-travel-business-trip-management-production.up.railway.app/)**

Dùng tài khoản demo ở mục [Tài khoản demo](#9-tài-khoản-demo) để đăng nhập.

#Hiện tại thì đã hết Free plan nên website không khả dụng