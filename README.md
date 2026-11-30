# API de transações

API REST para registrar entradas e saídas financeiras e calcular o saldo da sessão. Projeto de estudo com Fastify, TypeScript, Knex, SQLite e Vitest.

| Rota | Operação |
| --- | --- |
| `POST /transactions` | Registra uma transação e estabelece a sessão quando necessário. |
| `GET /transactions` | Lista transações da sessão. |
| `GET /transactions/:id` | Consulta uma transação da sessão. |
| `GET /transactions/summary` | Calcula o saldo da sessão. |

Ao testar as consultas, preserve o cookie recebido na primeira criação. A configuração do banco está em [src/database.ts](src/database.ts), as rotas em [src/routes/](src/routes/) e os testes em [test/](test/).

## Executar localmente

Com Node.js 20+ e npm, copie o exemplo de ambiente e ajuste os valores do banco local:

```bash
npm ci
cp .env.example .env
npm run knex -- migrate:latest
npm run dev
```

Para rodar os testes, prepare `.env.test` a partir de `.env.test.example` e execute `npm test -- --run`.
