# 🐳 Week 6: N-Tier Architecture with Docker
## ENGSE207 Software Architecture

> Task Board Application — N-Tier Architecture deployed with Docker Compose

---

## 🏗️ Architecture Overview

```
                    ┌─────────────────────────────────────┐
                    │           Docker Network             │
                    │                                      │
  Browser ──HTTPS──▶│  [Nginx :443]                       │
                    │      │ reverse proxy                 │
                    │      ▼                               │
                    │  [API :3000]  ──────▶  [DB :5432]   │
                    │  Node.js              PostgreSQL      │
                    └─────────────────────────────────────┘
```

| Service | Image | Port | หน้าที่ |
|---------|-------|------|--------|
| `db` | postgres:16-alpine | 5432 (internal) | ฐานข้อมูล PostgreSQL |
| `api` | node:20-alpine | 3000 (internal) | Backend REST API |
| `nginx` | nginx:alpine | 80, 443 | Web server & Reverse proxy |

---

## 📁 โครงสร้างโปรเจกต์

```
week6-ntier-docker/
├── api/                        # Node.js Backend
│   ├── src/
│   │   ├── config/             # Database & Redis config
│   │   ├── controllers/        # Request handlers
│   │   ├── middleware/         # Error handler
│   │   ├── models/             # Data models
│   │   ├── repositories/       # Database queries
│   │   ├── routes/             # API routes
│   │   └── services/           # Business logic
│   ├── Dockerfile
│   ├── package.json
│   └── server.js
├── database/
│   └── init.sql                # Database schema
├── frontend/
│   ├── css/style.css
│   ├── js/app.js
│   ├── config.js
│   └── index.html
├── nginx/
│   ├── conf.d/default.conf     # Site configuration
│   ├── nginx.conf              # Main nginx config
│   └── ssl/                    # SSL certificates
├── scripts/
│   ├── generate-ssl.sh         # สร้าง self-signed cert
│   ├── start.sh
│   ├── stop.sh
│   ├── logs.sh
│   └── test-api.sh
├── docker-compose.yml
└── .env.example
```

---

## 🚀 วิธีการรัน

### Prerequisites
- [Docker Desktop](https://www.docker.com/products/docker-desktop/) (Windows/Mac) หรือ Docker Engine (Linux)

### 1. Clone repository

```bash
git clone https://github.com/YOUR_USERNAME/week6-ntier-docker.git
cd week6-ntier-docker
```

### 2. ตั้งค่า environment

```bash
cp .env.example .env
# แก้ไขค่าใน .env ตามต้องการ (หรือใช้ค่า default ได้เลย)
```

### 3. สร้าง SSL Certificate

```bash
./scripts/generate-ssl.sh
```

### 4. Start ทุก services

```bash
docker compose up -d --build
```

### 5. ตรวจสอบสถานะ

```bash
docker compose ps
```

ผลลัพธ์ที่คาดหวัง:

```
NAME              STATUS          PORTS
taskboard-db      healthy         5432/tcp
taskboard-api     healthy         3000/tcp
taskboard-nginx   running         0.0.0.0:80->80/tcp, 0.0.0.0:443->443/tcp
```

### 6. เปิด Browser

```
https://localhost
```

> ⚠️ Browser จะแจ้งเตือน SSL เพราะใช้ self-signed certificate — กด "Advanced" → "Proceed" ได้เลย

---

## 🔌 API Endpoints

Base URL: `https://localhost/api`

| Method | Endpoint | หน้าที่ |
|--------|----------|--------|
| GET | `/api/health` | Health check |
| GET | `/api/tasks` | ดึง tasks ทั้งหมด |
| GET | `/api/tasks/:id` | ดึง task เดียว |
| POST | `/api/tasks` | สร้าง task ใหม่ |
| PUT | `/api/tasks/:id` | แก้ไข task |
| DELETE | `/api/tasks/:id` | ลบ task |
| GET | `/api/tasks/stats` | สถิติ tasks |

### ทดสอบ API

```bash
# Health check
curl -k https://localhost/api/health

# ดึง tasks ทั้งหมด
curl -k https://localhost/api/tasks

# สร้าง task ใหม่
curl -k -X POST https://localhost/api/tasks \
  -H "Content-Type: application/json" \
  -d '{"title":"Test Task","priority":"HIGH"}'
```

---

## ⚙️ Environment Variables

| Variable | Default | หน้าที่ |
|----------|---------|--------|
| `NODE_ENV` | development | Environment |
| `PORT` | 3000 | API port |
| `POSTGRES_DB` | taskboard_db | ชื่อ database |
| `POSTGRES_USER` | taskboard | Database user |
| `POSTGRES_PASSWORD` | taskboard123 | Database password |

---

## 📝 การส่งงานและเกณฑ์การให้คะแนน

### วิธีการส่งงานบน Git

```bash
# ตรวจสอบว่าอยู่ใน project directory
cd ~/engse207-labs/week6-ntier-docker

# ตรวจสอบ status
git status

# Add ไฟล์ทั้งหมด (ยกเว้น .env และ ssl keys)
git add .

# Commit
git commit -m "Week 6: N-Tier Architecture with Docker (Version 2)"

# สร้าง repository บน GitHub แล้ว push
git remote add origin https://github.com/YOUR_USERNAME/week6-ntier-docker.git
git branch -M main
git push -u origin main
```

### สิ่งที่ต้องส่ง

| รายการ | คำอธิบาย |
|--------|----------|
| Source Code | ทุกไฟล์ใน repository |
| `docker-compose.yml` | ไฟล์ orchestration |
| `ANALYSIS.md` | การวิเคราะห์เปรียบเทียบ (⭐ต้องเขียนเอง) |
| Screenshots | หลักฐานว่าระบบทำงาน |
| `README.md` | วิธีการรันโปรเจกต์ |

### เกณฑ์การให้คะแนน (40 คะแนน)

| หัวข้อ | คะแนน | รายละเอียด |
|--------|-------|-----------|
| Docker Setup | 8 | Dockerfile, docker-compose.yml ถูกต้อง |
| Backend API | 8 | CRUD operations ทำงานได้ |
| Nginx + SSL | 6 | Reverse proxy และ HTTPS ทำงาน |
| Frontend | 4 | แสดงผลและใช้งานได้ |
| ANALYSIS.md ⭐ | 10 | การวิเคราะห์เปรียบเทียบ VM vs Docker |
| Code Quality | 2 | โค้ดอ่านง่าย, มี comments |
| Git | 2 | Commit history สมเหตุสมผล |
| **รวม** | **40** | |

---

## 🛠️ แก้ปัญหาเบื้องต้น

### Docker Compose Issues

**Containers ไม่ start:**
```bash
docker compose logs
docker compose down
docker compose up -d
```

**Port already in use:**
```bash
sudo lsof -i :80
sudo lsof -i :443
sudo systemctl stop nginx  # ถ้า nginx รันบน host
```

### Database Issues

**Cannot connect to database:**
```bash
docker compose ps db
docker compose logs db
docker exec -it taskboard-db psql -U taskboard -d taskboard_db
```

**Database ไม่มีข้อมูล:**
```bash
docker compose down -v
docker compose up -d
```

### API Issues

**API ไม่ respond:**
```bash
docker compose logs api
docker compose restart api
```

### Nginx Issues

**502 Bad Gateway:**
```bash
docker compose logs api
docker compose restart nginx
```

**SSL Certificate Error:**
```bash
./scripts/generate-ssl.sh
docker compose restart nginx
```

### Clean Restart

```bash
docker compose down -v
docker system prune -f
./scripts/generate-ssl.sh
docker compose up -d --build
```

---

## 👤 ผู้พัฒนา

สร้างโดย: นางสาว รัฐจิกาลณ์ กวงคำ  
ENGSE207 Software Architecture - Week 6