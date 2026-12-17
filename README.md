# EduCast – Smart Educational Content Broadcasting Platform

EduCast is a school-focused educational content broadcasting platform designed to simplify the management, approval, and distribution of digital learning materials. It connects Principals, Teachers, and Students through a centralized platform where educational content can be uploaded, reviewed, scheduled, and displayed.

## 🚀 Features

- **Multi-School Management:** Supports multiple schools with unique School IDs.
- **Role-Based Authentication:** Separate access and permissions for Principals, Teachers, and Students.
- **Class & Section Management:** Organize students into classes and sections.
- **Teacher Management:** Assign teachers to specific classes, sections, and subjects.
- **Content Management:** Upload images, PDFs, videos, and documents.
- **Content Approval System:** Principals can approve or reject content submitted by teachers.
- **Live Content Broadcasting:** Display approved educational content through a scheduled rotation system.
- **Dashboard Analytics:** Provides role-specific dashboards and school statistics.
- **Secure Authentication:** JWT-based authentication with refresh-token rotation.
- **Caching & Cloud Storage:** Redis caching and Cloudflare R2 storage support.

## 🛠️ Technology Stack

### Frontend
- React 19
- TypeScript
- Vite
- Tailwind CSS
- React Router
- TanStack Query
- Zustand
- Axios
- React Hook Form
- Zod
- Radix UI
- Lucide Icons

### Backend
- Node.js
- Express.js
- TypeScript
- PostgreSQL
- Prisma ORM
- JWT Authentication
- Redis
- Multer
- Cloudflare R2
- Zod
- Winston Logger

### Development & Deployment
- Git & GitHub
- Docker
- Docker Compose
- pnpm

## 👥 User Roles

| Role | Responsibilities |
|---|---|
| Principal | Manage school details, classes, teachers, students, and approve or reject educational content. |
| Teacher | Upload educational materials, manage submitted content, and view approval status. |
| Student | Access educational content assigned to their class and view the live content feed. |

## 🔄 How EduCast Works

1. A Principal registers and creates a school.
2. The school receives a unique School ID.
3. The Principal manages classes, sections, teachers, and students.
4. Teachers log in and upload educational content.
5. Uploaded content is submitted for Principal approval.
6. The Principal reviews and approves or rejects the content.
7. Approved content becomes eligible for scheduled broadcasting.
8. Students can access relevant educational content through their dashboard and live feed.

## 📂 Project Structure

```text
EduCast/
├── backend/
│   ├── prisma/
│   ├── src/
│   │   ├── config/
│   │   ├── middlewares/
│   │   ├── modules/
│   │   │   ├── analytics/
│   │   │   ├── approval/
│   │   │   ├── auth/
│   │   │   ├── classes/
│   │   │   ├── content/
│   │   │   ├── scheduling/
│   │   │   ├── schools/
│   │   │   └── users/
│   │   ├── repositories/
│   │   ├── utils/
│   │   └── index.ts
│   ├── Dockerfile
│   └── docker-compose.yml
│
└── frontend/
    ├── public/
    └── src/
        ├── app/
        ├── components/
        ├── constants/
        ├── hooks/
        ├── lib/
        ├── pages/
        ├── services/
        ├── store/
        ├── types/
        └── main.tsx
```

## ⚙️ Installation & Setup

### Prerequisites

Make sure you have installed:

- Node.js 18+
- pnpm 8+
- PostgreSQL
- Git

Redis is optional for caching.

### 1. Clone the Repository

```bash
git clone <YOUR_REPOSITORY_URL>
cd educast
```

### 2. Backend Setup

```bash
cd backend
pnpm install
```

Create a `.env` file inside the backend directory and configure the required environment variables:

```env
NODE_ENV=development
PORT=3000

DATABASE_URL="your_postgresql_connection_string"

JWT_SECRET="your_jwt_secret"
JWT_REFRESH_SECRET="your_refresh_secret"

JWT_EXPIRES_IN=15m
JWT_REFRESH_EXPIRES_IN=7d

REDIS_URL=""

STORAGE_TYPE=local
UPLOAD_DIR=uploads

CORS_ORIGIN=http://localhost:5173
```

For Cloudflare R2 storage, configure the required R2 credentials in your environment file.

Generate Prisma Client and run database migrations:

```bash
pnpm run prisma:generate
pnpm run prisma:migrate:dev
```

Start the backend:

```bash
pnpm run dev
```

Backend URL: `http://localhost:3000`

Health Check: `http://localhost:3000/health`

### 3. Frontend Setup

Open another terminal:

```bash
cd frontend
pnpm install
```

Configure the frontend API URL if required:

```env
VITE_API_URL=http://localhost:3000/api
```

Start the frontend:

```bash
pnpm run dev
```

Frontend URL: `http://localhost:5173`

## 🔌 API Overview

The backend provides REST APIs for:

| Module | Description |
|---|---|
| Authentication | Registration, login, refresh tokens, and logout |
| Users | User profiles and user management |
| Schools | School creation and management |
| Classes | Class, section, and subject assignments |
| Content | Educational content uploads and management |
| Approval | Content approval and rejection |
| Analytics | Dashboard statistics and insights |

## 🐳 Docker Support

EduCast includes Docker and Docker Compose configurations for containerized development and deployment.

Start services:

```bash
cd backend
docker compose up -d --build
```

## 🔐 Security

- JWT-based authentication.
- Role-based access control.
- School-scoped data access.
- Secure password handling.
- Environment-based secret management.
- Protected API endpoints.

**Important:** Never commit `.env` files, database credentials, JWT secrets, or storage access keys to GitHub.

## 🎯 Project Objective

The primary objective of EduCast is to create a centralized digital educational ecosystem that enables schools to manage and distribute learning materials efficiently while maintaining proper content moderation and access control.

## 📄 License

See the `backend/LICENSE` file for license information.
