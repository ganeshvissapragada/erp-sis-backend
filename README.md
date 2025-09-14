# ERP SIS Backend

Initial scaffold: dual database (PostgreSQL + MongoDB Atlas), authentication, logging, Docker, testing.

## Stack
- Node.js + TypeScript + Express
- PostgreSQL (primary, via Prisma)
- MongoDB Atlas (activity logs & unstructured)
- Mongoose (Mongo layer)
- JWT (access + refresh rotation)
- Pino logging
- Jest + Supertest

## Why Dual DB
Relational integrity (enrollments, attendance, fees) suits Postgres. High-volume append-only or flexible documents (activity logs, chatbot sessions) better fit Mongo.

## Getting Started
1. Copy env:
   cp .env.example .env
2. Edit DATABASE_URL and MONGODB_URI (Atlas).
3. Install deps:
   npm install
4. Run migrations:
   npx prisma migrate dev --name init
5. Start dev:
   npm run dev
6. Open: http://localhost:3000/health

### Docker (local Postgres + optional Mongo)
docker-compose up -d
(If you rely on Atlas only, comment out the mongo service.)

## Scripts
- dev: ts-node-dev with restart
- build: tsc
- start: node dist/server.js
- migrate: prisma migrate deploy
- lint / format
- test

## Auth
- POST /api/v1/auth/register { email, password }
- POST /api/v1/auth/login { email, password } → tokens
- POST /api/v1/auth/refresh { refreshToken }
- POST /api/v1/auth/logout { refreshToken }
- GET /api/v1/users/me (Bearer access token)

Access token ~15m; refresh token ~7d (rotation; old token invalidated).

## Roadmap (next phases)
1. Core Academic Entities (Classes, Subjects, Courses, Enrollment, AcademicYear)
2. Attendance
3. Fees & Invoicing
4. Assignments & Submissions
5. Notifications / Chatbot integration

## Project Structure
src/
  config/
  lib/
  middleware/
  common/
  modules/
  modules/auth
  modules/user
  modules/log (future)
prisma/
  schema.prisma

## Testing
npm test

## Production Build
npm run build
npm start

## License
(Choose later)