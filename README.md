# Rastracking MVP

Plataforma full-stack focada em ROI (Meta Ads x Vendas WhatsApp).
Sincroniza pagamentos via webhook do n8n com custos da API Insights da Meta.

## Tecnologias
- Next.js 14+ (App Router)
- React, TypeScript, Tailwind CSS, shadcn/ui
- Prisma ORM + Banco SQLite (para dev, mas aceita Postgres via ENV)
- Recharts para Gráficos
- Date-fns para cálculos de datas com Timezone de São Paulo.

## Como Rodar

1. **Instale as dependências:**
   ```bash
   npm install
   ```
2. **Configure as Variáveis de Ambiente:**
   Certifique-se de que o arquivo `.env` na raiz contenha:
   ```env
   DATABASE_URL="file:./dev.db"
   WEBHOOK_SECRET="SECRET_AQUI"
   ADMIN_PASSWORD="sua-senha-admin"
   META_ACCESS_TOKEN=""
   META_AD_ACCOUNT_ID=""
   ```

3. **Inicie o Banco de Dados:**
   ```bash
   npx prisma db push
   ```

4. **Rode o Servidor:**
   ```bash
   npm run dev
   ```

## Webhook de Conversões

O endpoint do webhook é `POST /api/webhooks/conversion`.
Autenticação: `X-Webhook-Secret` usando a variável `WEBHOOK_SECRET`.

### Exemplo cURL de Teste
```bash
curl -X POST "http://localhost:3000/api/webhooks/conversion" \
  -H "Content-Type: application/json" \
  -H "X-Webhook-Secret: SECRET_AQUI" \
  -d '{
    "action": "insert_conversion",
    "data": {
      "conversion_source": "Mid Ticket",
      "telefone": "5511999999999",
      "source_id": "12345678",
      "criativo": "url_criativo",
      "ctwa_clid": "clid_exemplo",
      "event_time": 1771808142,
      "adset_id": "adset_123",
      "campaign_id": "camp_123",
      "nome_criativo": "Criativo Teste",
      "origem_trafego": "api",
      "valor_venda": 49.90,
      "estado": "pago"
    }
  }'
```

## Como Sincronizar (Meta API) e Ver Dashboard

1. Acesse `http://localhost:3000/settings` e faça login usando **admin** como nome de usuário e a sua **senha** (`ADMIN_PASSWORD`).
2. Configure o seu _Access Token_ da API de Marketing da Meta e o _Ad Account ID_. Salve.
3. Clique em "Sync Now" para baixar os insights dos últimos 7 dias. (Isso salvará informações de gasto no banco).
4. Acesse o **Dashboard** via `http://localhost:3000/dashboard` para visualizar as estatísticas de "Receita", "Gasto", ROI e ROAS com o Gráfico por Período.
