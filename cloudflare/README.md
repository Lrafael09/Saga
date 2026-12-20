# Sexta-Feira AI — backend

A API da Sexta-Feira roda em Cloudflare Workers, sem depender do computador do usuário.

## Componentes

- **Workers AI:** modelo `@cf/zai-org/glm-4.7-flash`.
- **D1:** histórico persistente de mensagens por sessão.
- **Endpoint:** `https://saga-sexta-ai.saga-system.workers.dev/api/chat`.
- **Health check:** `https://saga-sexta-ai.saga-system.workers.dev/health`.

## Banco de dados

O D1 usa as tabelas `chat_messages` e `request_log`. O histórico enviado ao modelo inclui as últimas 14 mensagens da sessão.

## Desenvolvimento / deploy

Este diretório contém o código de origem do Worker e a configuração Wrangler. Para publicar uma alteração, use Wrangler autenticado na conta Cloudflare que possui o Worker:

```powershell
cd cloudflare
npx wrangler deploy
```

O Worker tem limite de 18 mensagens por minuto por endereço IP e aceita CORS do domínio `saga-fit.pages.dev` e seus subdomínios de preview.
