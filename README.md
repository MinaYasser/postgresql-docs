<div align="center">

# 🐘 Shared PostgreSQL 17 & Adminer — Docker Setup

**Documentation & Architecture Guide for a Shared PostgreSQL 17 Database Stack with Adminer Web UI**

[![PostgreSQL](https://img.shields.io/badge/PostgreSQL-17--alpine-336791?style=flat-square&logo=postgresql&logoColor=white)](https://www.postgresql.org/)
[![Docker](https://img.shields.io/badge/Docker-Compose-2496ED?style=flat-square&logo=docker&logoColor=white)](https://www.docker.com/)
[![Adminer](https://img.shields.io/badge/UI-Adminer-34567C?style=flat-square)](https://www.adminer.org/)

> Public documentation and setup guide (docs only).  
> التوثيق العام ودليل الإعداد والربط لقاعدة بيانات **PostgreSQL 17** المشتركة عبر Docker.

</div>

---

## 🏗️ المعمارية (Architecture)

```mermaid
flowchart LR
  Local["تطبيقات الجهاز المحلي\n(localhost:5432)"] --> PG["postgres-db\n(PostgreSQL 17)"]
  Apps["مشاريع Docker أخرى\n(postgres-db:5432)"] -->|"postgres-net"| PG
  Browser["المتصفح\n(localhost:5050)"] --> Adminer["postgres-adminer\n(Adminer UI)"]
  Adminer -->|"postgres-net"| PG
  PG --> Vol[("postgres_data\n(Docker Volume)")]
```

---

## ✨ المميزات (Highlights)

- **PostgreSQL 17 Alpine**: صورة رسمية خفيفة ومستقرة مع `healthcheck` وحفظ دائم للبيانات عبر `postgres_data` Volume.
- **Adminer Web UI**: واجهة إدارة خفيفة وسريعة على المنفذ `5050` مبنية من `Alpine + PHP 8.3`.
- **شبكة Docker مشتركة (`postgres-net`)**: جاهزة لربط عدة تطبيقات ومواقع داخل حاويات Docker أخرى باستخدام الاسم `postgres-db`.
- **تنظيم وإعدادات آمنة**: فصل بيانات الاعتماد في `.env` مع اشتراط تحديد `POSTGRES_PASSWORD` في `.env` وحدود للـ Logs (`json-file`).

---

## 📌 بيانات الاتصال (Connection Overview)

| الإعداد | القيمة |
| :--- | :--- |
| **المضيف من جهازك (Local Host)** | `localhost` أو `127.0.0.1` |
| **المضيف من داخل Docker** | `postgres-db` |
| **المنفذ (Port)** | `5432` *(قابل للتغيير من `.env`)* |
| **اسم المستخدم (User)** | `postgres` *(أو قيمة `POSTGRES_USER`)* |
| **كلمة المرور (Password)** | القيمة الموجودة في ملف `.env` (`<YOUR_PASSWORD>`) |
| **قاعدة البيانات الافتراضية** | `postgres` *(أو قيمة `POSTGRES_DB`)* |
| **واجهة إدارة الويب (Adminer)** | `http://localhost:5050` |

---

## 🚀 التشغيل السريع (Quick Start)

1. أنشئ ملف `.env` من القالب `.env.example` وعيّن كلمة مرور قوية:
   ```env
   POSTGRES_USER=postgres
   POSTGRES_PASSWORD=<YOUR_STRONG_PASSWORD>
   POSTGRES_DB=postgres
   POSTGRES_PORT=5432
   ADMINER_PORT=5050
   ```

2. شغّل الحاويات:
   ```powershell
   docker compose up -d --build
   ```

3. تحقّق من حالة الخدمات:
   ```powershell
   docker compose ps
   ```

---

## 🔗 ربط البرامج والمواقع (Integration Examples)

### أ) التطبيقات على الجهاز المحلي (Host Machine)

- **Connection URI:**
  ```text
  postgresql://postgres:<YOUR_PASSWORD>@localhost:5432/postgres
  ```

- **Node.js / Prisma / TypeORM (`.env`):**
  ```env
  DATABASE_URL="postgresql://postgres:<YOUR_PASSWORD>@localhost:5432/postgres?schema=public"
  ```

- **Python (SQLAlchemy / Django):**
  ```python
  # SQLAlchemy
  DATABASE_URL = "postgresql+psycopg2://postgres:<YOUR_PASSWORD>@localhost:5432/postgres"

  # Django DATABASES
  DATABASES = {
      "default": {
          "ENGINE": "django.db.backends.postgresql",
          "NAME": "postgres",
          "USER": "postgres",
          "PASSWORD": "<YOUR_PASSWORD>",
          "HOST": "localhost",
          "PORT": "5432",
      }
  }
  ```

- **ASP.NET Core (`appsettings.json`):**
  ```json
  "ConnectionStrings": {
    "DefaultConnection": "Host=localhost;Port=5432;Database=postgres;Username=postgres;Password=<YOUR_PASSWORD>"
  }
  ```

- **PHP / Laravel (`.env`):**
  ```env
  DB_CONNECTION=pgsql
  DB_HOST=127.0.0.1
  DB_PORT=5432
  DB_DATABASE=postgres
  DB_USERNAME=postgres
  DB_PASSWORD=<YOUR_PASSWORD>
  ```

### ب) المشاريع داخل Docker (Other Containers)

```yaml
services:
  my_app:
    image: my_app:latest
    environment:
      DATABASE_URL: "postgresql://postgres:<YOUR_PASSWORD>@postgres-db:5432/postgres"
    networks:
      - postgres-net

networks:
  postgres-net:
    external: true
```

---

## 💡 عزل المشاريع (Database & User per App)

```sql
CREATE USER my_app_user WITH PASSWORD '<APP_PASSWORD>';
CREATE DATABASE my_app_db OWNER my_app_user;
```

---

## 💾 النسخ الاحتياطي والاستعادة (Backup & Restore)

```powershell
# Backup single database
docker exec -t postgres-db pg_dump -U postgres -d my_app_db > backup_my_app_db.sql

# Backup all databases
docker exec -t postgres-db pg_dumpall -U postgres > backup_all.sql

# Restore database
Get-Content backup_my_app_db.sql | docker exec -i postgres-db psql -U postgres -d my_app_db
```

---

## 🔒 ملاحظات أمنية (Security Best Practices)

- لا ترفع ملف `.env` أو ملفات النسخ الاحتياطي (`*.sql`, `*.dump`, `*.bak`) إلى Git.
- على السيرفرات العامة يُنصح بتقييد المنافذ على `127.0.0.1`:
  ```yaml
  ports:
    - "127.0.0.1:${POSTGRES_PORT:-5432}:5432"
  ```
- استخدم كلمة مرور قوية في `.env` ومستخدم مستقل لكل تطبيق.
