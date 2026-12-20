---
name: ai-chat-atualizar-precos-planos
description: Repositório javi-technology/ai-chat. Atualizar os preços mensal e anual dos planos gravados no Firestore pelo script de preços, sempre com simulação antes da gravação. Use quando um preço de plano muda no código ou no Stripe.
---

# ai-chat: atualizar preços dos planos

Repositório: `javi-technology/ai-chat`.

## Fonte da verdade
- Os valores ficam em `functions/src/ops/plan-prices.ts`, em `PLAN_DEFINITIONS`.
- A tela lê o preço dos documentos `plans/plus` e `plans/pro` no Firestore. Mudar só o código não muda a tela.
- O anual é em centavos. Regra do produto: anual = 10 meses, 2 grátis.

## Passos
1. Confirme os valores novos com o dono e com a Stripe (preço mensal e anual do Pro e do Plus).
2. Use uma pasta temporária fora do diretório pessoal (`mktemp -d`) e clone o repositório raso.
3. Em `functions/`, instale as dependências declaradas.
4. Rode a simulação: `npx tsx scripts/update-plan-prices.ts --project <projeto>`. Ela não grava nada e mostra os campos que mudariam.
5. Mostre a simulação ao dono e só rode a gravação com autorização explícita: `npx tsx scripts/update-plan-prices.ts --apply --project <projeto>`.
6. Confira na tela de planos que o preço aparece certo, em modo anual e mensal.
7. Apague a pasta temporária.

## Não fazer
- Não rodar `--apply` sem a simulação mostrada e autorizada.
- Não alterar valores na Stripe sem autorização.
- Não gravar em projeto que não seja o de produção indicado pelo dono.

## Saída
Valores antigos e novos, resultado da simulação, confirmação de gravação e o que falta conferir na Stripe.
