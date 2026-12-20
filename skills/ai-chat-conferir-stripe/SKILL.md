---
name: ai-chat-conferir-stripe
description: Repositório javi-technology/ai-chat. Conferir a configuração do Stripe usada pelo ai-chat: endpoint do webhook, eventos assinados, preços dos planos e janela de cancelamento. Use após deploy que muda cobrança ou webhook, e quando o dono pede conferência.
---

# ai-chat: conferir Stripe

Repositório: `javi-technology/ai-chat`.

## O que conferir
1. **Endpoint do webhook**: deve apontar para a função `api` do projeto atual, no caminho `/api/webhooks/stripe`. O endpoint antigo `stripeWebhook` foi removido.
2. **Eventos**: a lista assinada deve bater com a que o código trata. Confira no código do webhook e no painel.
3. **Preços**: o anual do Plus e do Pro deve bater com `PLAN_DEFINITIONS`. Confira o anual do Pro, que é o que mais costuma ficar errado.
4. **Cancelamento**: a janela de cancelamento configurada no painel precisa bater com a regra de negócio em `docs/`.
5. **Chaves**: confira só se a chave do modo certo está configurada no ambiente, sem mostrar o valor.

## Passos
1. Leia o que o código espera: rotas do webhook e lista de eventos tratados.
2. Confira no painel do Stripe, ou peça ao dono para confirmar, se não houver acesso.
3. Registre cada item como conferido, divergente ou não verificado.
4. Não altere configuração no Stripe sem autorização explícita.

## Não fazer
- Não mostrar chave secreta nem segredo do webhook.
- Não criar endpoint novo sem autorização.

## Saída
Tabela de cinco linhas: item, esperado, encontrado, situação.
