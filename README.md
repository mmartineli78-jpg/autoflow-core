# autoflow-core
Plataforma de automação baseada em eventos com workflows configuráveis, WebSockets em tempo real, BullMQ, Redis, PostgreSQL e integrações multi-canais.
# AutoFlow — Sistema de Mensageria e Automação Multi-Canais

> Backend de automação profissional: JWT, workflows, filas, Discord, webhooks, e-mail, logs em tempo real.

---

## Stack

| Camada | Tecnologia |
|--------|-----------|
| Runtime | Node.js 20+ (ESM) |
| Framework | Express |
| Banco | PostgreSQL + Prisma ORM |
| Fila | Redis + BullMQ |
| Auth | JWT (access 15min + refresh 7d) |
| Discord | discord.js v14 |
| E-mail | Nodemailer (SMTP) |
| Logs | Winston |
| Tempo real | WebSocket (ws) |
| Validação | Zod |

---

## Estrutura do Projeto

```
autoflow/
├── prisma/
│   └── schema.prisma          # Modelos: User, Workflow, Trigger, Action, Execution, Log, Event
├── scripts/
│   └── seed.js                # Popula banco com dados de exemplo
├── src/
│   ├── config/
│   │   ├── index.js           # Variáveis de ambiente centralizadas
│   │   ├── database.js        # Prisma client singleton
│   │   ├── redis.js           # Redis connection para BullMQ
│   │   └── logger.js          # Winston logger (dev colorido / prod JSON)
│   ├── middleware/
│   │   ├── auth.js            # JWT authenticate + authorize(roles)
│   │   └── validate.js        # Zod validate + errorHandler global
│   ├── controllers/           # Recebem req/res, delegam para services
│   │   ├── auth.controller.js
│   │   ├── workflow.controller.js
│   │   ├── webhook.controller.js
│   │   └── log.controller.js
│   ├── services/
│   │   ├── auth.service.js    # Register, login, refresh token (rotate), logout
│   │   ├── workflow.service.js# CRUD + toggle + trigger manual
│   │   └── websocket.service.js# Broadcast para frontend em tempo real
│   ├── automation/            # ← O CORAÇÃO DO SISTEMA
│   │   ├── executor/
│   │   │   └── flow.executor.js   # Carrega workflow, executa actions em sequência
│   │   ├── actions/
│   │   │   ├── action.runner.js   # Despacha para o handler correto
│   │   │   └── handlers/
│   │   │       ├── save-to-db.action.js
│   │   │       ├── send-email.action.js
│   │   │       ├── send-webhook.action.js
│   │   │       ├── send-discord.action.js
│   │   │       └── write-log.action.js
│   │   └── triggers/
│   │       ├── discord.trigger.js # Ouve mensagens do Discord bot
│   │       └── cron.trigger.js    # Agenda BullMQ Repeat Jobs
│   ├── workers/
│   │   └── queue.worker.js    # BullMQ Queue + Worker (concurrency, retry, backoff)
│   ├── routes/
│   │   └── index.js           # Todas as rotas da API
│   └── server.js              # Bootstrap: DB → WS → Worker → Triggers → HTTP
└── .env.example
```

---

## Setup em 5 Passos

### 1. Pré-requisitos
```bash
# PostgreSQL rodando localmente
# Redis rodando localmente
# Node.js 20+
```

### 2. Instalar dependências
```bash
npm install
```

### 3. Configurar variáveis
```bash
cp .env.example .env
# Edite o .env com suas credenciais
```

### 4. Banco de dados
```bash
npx prisma migrate dev --name init   # Cria as tabelas
npm run db:seed                       # Dados de exemplo
```

### 5. Rodar
```bash
# Terminal 1 — Servidor principal (API + WS + Worker + Triggers)
npm run dev

# Pronto! Tudo roda no mesmo processo.
# Em produção, separe o worker:
#   Terminal 1: npm start
#   Terminal 2: npm run worker
```

---

## API — Exemplos de Uso

### Autenticação
```bash
# Registro
curl -X POST http://localhost:3000/api/auth/register \
  -H "Content-Type: application/json" \
  -d '{"name":"Dev","email":"dev@test.com","password":"senha123"}'

# Login → retorna accessToken + refreshToken
curl -X POST http://localhost:3000/api/auth/login \
  -H "Content-Type: application/json" \
  -d '{"email":"admin@autoflow.dev","password":"senha123"}'

# Usar token nas próximas requisições:
# -H "Authorization: Bearer SEU_ACCESS_TOKEN"
```

### Criar Workflow
```bash
curl -X POST http://localhost:3000/api/workflows \
  -H "Authorization: Bearer TOKEN" \
  -H "Content-Type: application/json" \
  -d '{
    "name": "Discord → E-mail",
    "trigger": {
      "type": "DISCORD_MESSAGE",
      "config": { "keyword": "!cmd" }
    },
    "actions": [
      {
        "type": "SAVE_TO_DB",
        "config": { "source": "discord", "eventType": "command" }
      },
      {
        "type": "SEND_EMAIL",
        "config": {
          "to": "admin@empresa.com",
          "subject": "Comando recebido: {{payload.content}}",
          "body": "De: {{payload.author}}\n\n{{payload.content}}"
        }
      }
    ]
  }'
```

### Disparar Workflow manualmente
```bash
curl -X POST http://localhost:3000/api/workflows/SEU_ID/trigger \
  -H "Authorization: Bearer TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"dado": "qualquer payload aqui"}'
```

### Receber Webhook externo
```bash
# URL pública — sem autenticação JWT
curl -X POST http://localhost:3000/api/webhooks/demo-secret-12345 \
  -H "Content-Type: application/json" \
  -d '{"evento": "pagamento_aprovado", "valor": 199.90}'
```

### Logs em tempo real (WebSocket)
```javascript
const ws = new WebSocket('ws://localhost:3000')
ws.onmessage = (e) => console.log(JSON.parse(e.data))
// Recebe: { type: 'log:new', data: {...}, timestamp: '...' }
// Recebe: { type: 'execution:completed', data: {...} }
```

---

## Como Adicionar uma Nova Action

1. Crie o handler em `src/automation/actions/handlers/minha-action.action.js`:
```javascript
export async function minhaAction(config, context) {
  // config = o que foi configurado no banco para essa action
  // context = { workflowId, executionId, payload, results }
  return { sucesso: true }
}
```

2. Registre em `src/automation/actions/action.runner.js`:
```javascript
import { minhaAction } from './handlers/minha-action.action.js'

const ACTION_HANDLERS = {
  // ...existentes...
  MINHA_ACTION: minhaAction,
}
```

3. Adicione o enum no `prisma/schema.prisma` e rode `npx prisma migrate dev`.

---

## Conceitos Aprendidos Aqui

- **Arquitetura em camadas**: Controller → Service → Repository (Prisma)
- **Autenticação stateless**: JWT access + refresh token rotation
- **Sistema de eventos**: Triggers detectam → fila desacopla → executor age
- **Filas e workers**: BullMQ garante retry automático, concorrência, backoff
- **Design de API RESTful**: verbos corretos, status codes, autorização por role
- **Logs estruturados**: Winston + níveis + persistência no banco
- **WebSocket**: push de eventos para o frontend sem polling
- **Graceful shutdown**: fecha conexões corretamente ao parar o servidor
