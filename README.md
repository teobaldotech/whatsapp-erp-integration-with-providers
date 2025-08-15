WhatsApp ERP Integration — Boilerplate (AdonisJS + Angular Material)
Este pacote contém um esqueleto funcional para integrar seu ERP (Front Angular + Back AdonisJS) à WhatsApp Cloud API (Meta) para envio de orçamentos, pedidos, NF-e, boletos e mensagens informativas.

Visão rápida
Back-end (AdonisJS): rotas REST, controller, fila (BullMQ/Redis), worker e service para WhatsApp Cloud API.
Front-end (Angular Material): módulo simples "Central de Mensagens" para disparar testes e ver status.
Migrations: SQL simples para tabelas contacts, message_templates, messages, events, webhook_logs.
Observação: Este é um boilerplate. Copie os arquivos para dentro do seu projeto Adonis/Angular existente e ajuste import paths e tsconfigs conforme sua base. Os exemplos já seguem o padrão de pastas do AdonisJS.

Passo a passo (Back-end)
Crie e configure variáveis no .env do AdonisJS:
WHATSAPP_PROVIDER=meta
WA_PHONE_NUMBER_ID=SEU_PHONE_NUMBER_ID
WA_ACCESS_TOKEN=SEU_TOKEN_LONGO
WA_WEBHOOK_SECRET=SUA_CHAVE_WEBHOOK
REDIS_HOST=127.0.0.1
REDIS_PORT=6379
FILES_BASE_URL=https://cdn.seusistema.com
Instale dependências no seu projeto AdonisJS:
npm i bullmq ioredis axios
Adicione as rotas do arquivo backend/start/routes.ts ao seu start/routes.ts. Copie também app/Controllers/Http/*, app/Services/*, app/Queues/*, app/Workers/* para as pastas equivalentes.

Inicie o worker (ex.: via PM2 ou node):

node build/app/Workers/SendWorker.js
(em dev com ts-node/ts-node-dev, rode o arquivo TS correspondente).

Exponha o webhook /webhooks/whatsapp (HTTPS) e configure na Meta Cloud API. Valide a assinatura X-Hub-Signature-256.

Crie as tabelas (veja backend/migrations/001_create_tables.sql).

Passo a passo (Front-end)
Copie a pasta frontend/src/app/messages para o seu projeto Angular.
Adicione o módulo às rotas e importe Angular Material necessário (MatTable, MatFormField, MatInput, MatButton, MatIcon).
Ajuste a URL do back-end em messages.service.ts (/api/messages/send, etc.).
Teste rápido
Envie um POST para /api/messages/send:
{
  "phone": "+5599999999999",
  "template": "boleto_disponivel",
  "variables": ["Maria","987654","2025-08-25","3419...0000","https://cdn/987654.pdf","000201..."]
}
Acompanhe os logs do worker e verifique os status chegando pelo webhook.
Segurança e LGPD
Guarde consentimento (opt-in), honre opt-out (SAIR/STOP).
Criptografe dados sensíveis, use HTTPS e políticas de retenção.
Assine e valide webhooks, registre auditoria.
Boa integração! 🚀
