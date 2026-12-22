# cinbora-impactar-transparencia

Cinbora Transparecer, a transparency portal for NGOs in Recife, built by a team as a partnership between CIn-UFPE and the Recife City Hall within the Bora Impactar project.

[Português](README.md)

## Problem

Give anyone a clear place to see which NGOs operate in Recife, what they do and how they spend.

Portal address: [cinboraimpactar.cin.ufpe.br/cinboratransparecer](https://cinboraimpactar.cin.ufpe.br/cinboratransparecer) (did not respond at the last check, in December 2026).

## Running

Node.js 18, MongoDB and an S3 bucket.

Backend (port 3333). Create `backend/.env` with `DATABASE_URL`, `SECRET_KEY`, `API_LINK`, `FRONTEND_URL`, `AWS_ACCESS_KEY_ID`, `AWS_SECRET_ACCESS_KEY`, `AWS_REGION` and `AWS_S3_BUCKET_NAME`.

```bash
cd backend
npm install
npm run prisma:generate
npm run dev
npm test
```

Frontend. Set `NEXT_PUBLIC_API_BASE_URL` in `frontend/.env.local`.

```bash
cd frontend
npm install
npm run dev
```

## Technical decisions

- Backend organised in modules with domain, application and infrastructure layers, using dependency injection.
- NGO and project files stored in AWS S3.
- In-memory cache for reads only. Redis was tried and left out of the final version.
- Controller tests with Jest, run by GitHub Actions.

## Stack

Node.js, TypeScript, Fastify, Zod, Prisma, MongoDB, AWS S3, Jest, Next.js 14, React 18, Tailwind CSS, Docker.

## Authorship

Team project (2024 and 2025), with several people in the history. Juan Henrique Aguiar Paes worked on the backend, including cache, S3 files, dependency injection and Docker.
