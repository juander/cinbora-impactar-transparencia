# cinbora-impactar-transparencia

Cinbora Transparecer, um portal de transparência de ONGs do Recife, feito em equipe em parceria entre o CIn-UFPE e a Prefeitura do Recife no projeto Bora Impactar.

[English](README.en.md)

## Problema

Dar a qualquer pessoa um lugar claro para ver quais são as ONGs do Recife, que ações realizam e como gastam.

Endereço do portal: [cinboraimpactar.cin.ufpe.br/cinboratransparecer](https://cinboraimpactar.cin.ufpe.br/cinboratransparecer) (não respondeu na última verificação, em dezembro de 2026).

## Como rodar

Node.js 18, MongoDB e um bucket S3.

Backend (porta 3333). Crie `backend/.env` com `DATABASE_URL`, `SECRET_KEY`, `API_LINK`, `FRONTEND_URL`, `AWS_ACCESS_KEY_ID`, `AWS_SECRET_ACCESS_KEY`, `AWS_REGION` e `AWS_S3_BUCKET_NAME`.

```bash
cd backend
npm install
npm run prisma:generate
npm run dev
npm test
```

Frontend. Defina `NEXT_PUBLIC_API_BASE_URL` em `frontend/.env.local`.

```bash
cd frontend
npm install
npm run dev
```

## Decisões técnicas

- Backend em módulos com camadas de domínio, aplicação e infraestrutura, e injeção de dependência.
- Arquivos das ONGs e das ações armazenados no AWS S3.
- Cache em memória apenas para leitura. O Redis foi testado e saiu da versão final.
- Testes dos controladores com Jest, executados pelo GitHub Actions.

## Stack

Node.js, TypeScript, Fastify, Zod, Prisma, MongoDB, AWS S3, Jest, Next.js 14, React 18, Tailwind CSS, Docker.

## Autoria

Projeto em equipe (2024 e 2025), com várias pessoas no histórico. Juan Henrique Aguiar Paes trabalhou no backend, incluindo cache, arquivos no S3, injeção de dependência e Docker.
