---
name: secretaria-monorepo-triagem-lint
description: Repositório secretaria-monorepo. Fazer a triagem dos erros de lint do frontend, agrupar por causa e separar o que é correção simples do que exige decisão. Use quando o lint falha na branch principal ou em um PR.
---

# secretaria-monorepo: triagem de lint do frontend

Repositório: `secretaria-monorepo` (confirme o dono da organização antes de usar).

## Passos
1. Rode o lint do frontend no estado atual da branch principal, em pasta temporária fora do diretório pessoal (`mktemp -d`).
2. Conte os erros por regra e por arquivo. Anote a lista em formato tabular.
3. Agrupe por causa: regra ignorada em massa, tipo faltando, import sobrando, uso de API deprecada.
4. Marque cada grupo como correção mecânica (pode ir em um PR só, com teste que continua passando) ou decisão (precisa de regra do time).
5. Não desligue regra de lint para passar a checagem sem autorização.
6. Registre a triagem no item ou issue, com a contagem antes e depois.

## Não fazer
- Não silenciar erro com comentário em massa.
- Não alterar configuração de lint sem decisão do time.

## Saída
Contagem por regra, grupos mecânicos e grupos que pedem decisão.
