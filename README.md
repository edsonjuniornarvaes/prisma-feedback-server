# Feedback Server (`prisma-feedback-server`)

API do widget de feedback (NLW Return, Rocketseat): recebe feedbacks
(tipo, comentário e screenshot opcional), grava no PostgreSQL via Prisma e
envia um e-mail de notificação via Nodemailer/Mailtrap.
É o backend do projeto irmão `reactjs-feedback-web`.

## Stack

- Node.js + TypeScript 5.9 + Express 5 + cors
- Prisma 7 (`prisma-client` gerado em `src/generated/prisma`, ignorado no git)
  com driver adapter `@prisma/adapter-pg` + `pg` (PostgreSQL)
- Nodemailer 10 (Mailtrap), dotenv
- Jest 30 + @swc/jest (testes), tsx (dev)

## Como rodar

Pré-requisitos: Node.js atual (validado com Node 24) e um PostgreSQL acessível.

```bash
npm install
# .env (não versionado):
# DATABASE_URL=postgresql://usuario:senha@localhost:5432/feedback
# MAILTRAP_USER=...   (credenciais do Mailtrap; nunca no código)
# MAILTRAP_PASS=...
# PORT=3333           (opcional)
npm run prisma:migrate   # cria/atualiza as tabelas (migration create_feedbacks)
npm run dev              # tsx watch src/server.ts
```

Endpoint: `POST /feedbacks` com JSON `{ "type": "BUG|IDEA|OTHER",
"comment": "...", "screenshot": "data:image/png;base64,..." (opcional) }`
→ `201` em caso de sucesso, `500` em erro.

## Scripts

| Script | O que faz |
| --- | --- |
| `npm run dev` | Servidor em desenvolvimento (tsx watch) |
| `npm run build` | `prisma generate && tsc` (saída em `dist/`) |
| `npm start` | `node dist/server.js` |
| `npm test` | Jest (use-case de envio de feedback) |
| `npm run typecheck` | `tsc --noEmit` (requer client gerado) |
| `npm run prisma:generate` / `prisma:migrate` | Prisma CLI |

## Estrutura

```
prisma/
  schema.prisma          # model Feedback (tabela feedbacks)
  migrations/            # create_feedbacks
prisma.config.ts         # config do Prisma 7 (schema, migrations, datasource)
src/
  server.ts              # Express + cors + rotas (PORT ou 3333)
  routes.ts              # POST /feedbacks
  use-cases/             # SubmitFeedbackUseCase (validações)
  repositories/          # interface + implementação Prisma
  adapters/              # MailAdapter + implementação Nodemailer
  prisma.ts              # PrismaClient com adapter-pg
  submit-feedback-use-case.spec.ts
```

## Status

Projeto de estudo, atualizado em 2026-12-21: Prisma 3 → 7 (config nova,
driver adapter, client gerado), Express 4 → 5, Jest 28 → 30,
TypeScript 4.6 → 5.9, `ts-node-dev` → tsx. Credenciais do Mailtrap que
estavam hardcoded no código foram movidas para variáveis de ambiente
(`MAILTRAP_USER`/`MAILTRAP_PASS`) — como já estiveram versionadas,
devem ser rotacionadas/revogadas no Mailtrap.
Validado com `npm test` (4/4), `npm run typecheck` e `npm run build`
(prisma generate + tsc) verdes.
