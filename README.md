# AJP Store - Full Stack Starter (MVP)

Instruksi singkat untuk menjalankan lokal:

1. Backend:
   - cd backend
   - copy .env.example -> .env, sesuaikan DATABASE_URL
   - npm install
   - npx prisma generate
   - npx prisma migrate dev --name init
   - npm run dev

2. Frontend:
   - cd frontend
   - npm install
   - npm run dev

3. (Opsional) Docker:
   - cd infra
   - docker-compose up --build

API base: http://localhost:4000
Frontend: http://localhost:5173
