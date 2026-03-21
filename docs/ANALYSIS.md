# 📊 การวิเคราะห์เปรียบเทียบ: VM vs Docker Deployment
## ENGSE207 - Week 6 N-Tier Architecture
**ชื่อ-นามสกุล:** [นางสาว รัฐจิกาลณ์ กวงคำ]  
**รหัสนักศึกษา:** [67543210063-3]  
**วันที่:** 21 มีนาคม 2026

---

## 1. ตารางเปรียบเทียบ Setup Process

| ขั้นตอน | Version 1 (VM) | Version 2 (Docker) |
|---------|----------------|-------------------|
| ติดตั้ง PostgreSQL | รัน `sudo apt install postgresql` แล้วตั้งค่า user และ database ด้วย psql ด้วยตนเอง | ระบุ `image: postgres:16-alpine` ใน docker-compose.yml ไม่ต้องติดตั้งอะไรเพิ่ม |
| ติดตั้ง Node.js | รัน `sudo apt install nodejs npm` หรือใช้ nvm ติดตั้งเวอร์ชันที่ต้องการ | ระบุ `FROM node:20-alpine` ใน Dockerfile เท่านั้น |
| ติดตั้ง Nginx | รัน `sudo apt install nginx` แล้วแก้ไข config file ใน `/etc/nginx/` ด้วยตนเอง | ระบุ `image: nginx:alpine` ใน docker-compose.yml และ mount config file เข้าไป |
| Configure Database | แก้ไข `pg_hba.conf` และสร้าง role/database ด้วย psql | กำหนด environment variables (`POSTGRES_DB`, `POSTGRES_USER`, `POSTGRES_PASSWORD`) ใน docker-compose.yml |
| Configure SSL | สร้าง self-signed cert ด้วย openssl ด้วยตนเอง แล้วแก้ nginx config ให้ชี้ไปที่ cert | รัน `generate-ssl.sh` แล้ว Docker mount cert เข้า container อัตโนมัติ |
| Start Services | รัน `sudo systemctl start postgresql nginx` และ `node server.js` แยกกัน | รัน `docker compose up -d` คำสั่งเดียวเริ่มทุก service พร้อมกัน |
| **เวลาทั้งหมด** | **ประมาณ 45-60 นาที** | **ประมาณ 10-15 นาที** |

---

## 2. ตารางเปรียบเทียบ Resource Usage

| Resource | Version 1 (VM) | Version 2 (Docker) |
|----------|----------------|-------------------|
| Memory Usage | ~512MB-1GB (OS + services รวมกัน) | ~256-400MB (แยกต่อ container ดูด้วย `docker stats`) |
| Disk Usage | ~3-5GB (OS + packages + data) | ~500MB-1GB (images + volumes ดูด้วย `docker system df`) |
| CPU Usage | ~5-15% ขณะ idle (มี background process ของ OS) | ~1-5% ขณะ idle (isolated containers) |
| Startup Time | ~60-120 วินาที (boot OS + start services) | ~10-20 วินาที (`docker compose up`) |

---

## 3. ข้อดีของ Docker Deployment (เขียน 5 ข้อ)

1. **Portability (ความพกพา):** Docker image รัน environment เดิมได้ทุกเครื่อง ไม่ว่าจะเป็น Mac, Windows หรือ Linux ไม่มีปัญหา "works on my machine" อีกต่อไป
2. **Isolation (การแยกส่วน):** แต่ละ service อยู่ใน container ของตัวเอง ไม่กระทบกัน สามารถ upgrade Node.js เฉพาะ container api ได้โดยไม่ต้องกังวล dependency ของ service อื่น
3. **Reproducibility (ทำซ้ำได้):** `docker-compose.yml` เป็น infrastructure-as-code ทุกคนในทีม setup environment เหมือนกัน 100% ลด bug จาก environment ที่ต่างกัน
4. **Scalability (ขยายได้ง่าย):** สามารถ scale service เฉพาะส่วนได้ด้วย `docker compose up --scale api=3` โดยไม่ต้องแตะ database หรือ nginx
5. **Fast Deployment (deploy เร็ว):** `docker compose up -d` คำสั่งเดียวเริ่มทุก service พร้อมกัน รวมถึงจัดการ dependency order และ healthcheck ให้อัตโนมัติ

---

## 4. ข้อเสียของ Docker Deployment (เขียน 3 ข้อ)

1. **Learning Curve สูง:** ต้องเรียนรู้ Dockerfile, docker-compose, networking และ volumes เพิ่มเติม สำหรับมือใหม่อาจใช้เวลาทำความเข้าใจนานกว่าการ setup แบบ VM ตรงๆ
2. **Debugging ยากขึ้น:** การ debug ปัญหาภายใน container ต้องใช้ `docker exec` และ `docker logs` ซึ่งซับซ้อนกว่าการ debug บน VM โดยตรง เช่น ปัญหา BusyBox wget ที่ไม่รองรับ option เดียวกับ GNU wget
3. **Overhead ด้าน Storage:** การเก็บ Docker images หลาย version ใช้พื้นที่มากถ้าไม่ prune สม่ำเสมอ และบน Windows/Mac ต้องรัน Docker Desktop ซึ่งใช้ RAM เพิ่มอีกส่วนหนึ่ง

---

## 5. เมื่อไหร่ควรใช้ VM vs Docker?

### ควรใช้ VM เมื่อ:
- ต้องการ OS ที่แตกต่างกันจริงๆ เช่น รัน Windows application บน Linux host
- Application ต้องการ hardware access โดยตรง เช่น GPU passthrough หรือ USB device เฉพาะ
- ต้องการ security isolation ระดับสูงสุด เช่น workload ที่ไม่น่าเชื่อถือซึ่งต้องการ full OS boundary

### ควรใช้ Docker เมื่อ:
- พัฒนา web application หรือ microservices ที่ต้องการ deploy ซ้ำๆ บน environment ต่างกัน
- ต้องการ CI/CD pipeline ที่ reproducible และรวดเร็ว เช่น build และ test ทุก commit
- ต้องการ scale service เฉพาะส่วนอย่างรวดเร็ว หรือวางแผนใช้ orchestration อย่าง Kubernetes

---

## 6. สิ่งที่ได้เรียนรู้จาก Lab นี้

จาก Lab นี้ได้เรียนรู้ว่า Docker ช่วยลดความซับซ้อนของการ setup environment ได้อย่างมาก โดยการนิยาม infrastructure ทั้งหมดไว้ใน `docker-compose.yml` ทำให้ทีมทุกคน setup ได้เหมือนกัน นอกจากนี้ยังเข้าใจความสำคัญของ `healthcheck` และ `depends_on` ที่ช่วยให้ service start ตามลำดับที่ถูกต้อง การ debug ปัญหา BusyBox wget ที่ไม่รองรับ `--no-verbose` และ `--tries=1` ทำให้เข้าใจว่า Alpine Linux container มี toolset ที่แตกต่างจาก Ubuntu และต้องระวังเรื่อง compatibility เสมอ สุดท้าย การใช้ Nginx เป็น reverse proxy แยก frontend ออกจาก API เป็น pattern ที่เหมาะสมสำหรับ production deployment จริง

---

## 7. คำสั่ง Docker ที่ใช้บ่อย (Quick Reference)

```bash
# Start / Stop
docker compose up -d                    # Start services ทั้งหมด (background)
docker compose up --build -d            # Rebuild images แล้ว start
docker compose down                     # Stop และ remove containers
docker compose down -v                  # Stop และลบ volumes ด้วย
docker compose restart api              # Restart เฉพาะ service

# Monitor และ Debug
docker compose logs -f                  # ดู logs realtime ทุก service
docker compose logs -f api              # ดู logs เฉพาะ api service
docker stats                            # ดู resource usage realtime
docker compose ps                       # ดูสถานะ containers ทั้งหมด
docker exec -it taskboard-api sh        # เข้า shell ใน container

# Cleanup
docker system df                        # ดู disk usage ของ Docker
docker system prune                     # ลบ unused resources
docker compose build --no-cache         # Build ใหม่โดยไม่ใช้ cache

# Network และ Inspect
docker inspect taskboard-api            # ดูรายละเอียด container
docker network ls                       # แสดง networks ทั้งหมด
docker compose exec db psql -U taskboard # เข้า PostgreSQL shell
```
