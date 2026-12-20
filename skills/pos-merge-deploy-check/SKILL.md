---
name: pos-merge-deploy-check
description: Conferir o deploy da branch principal depois de um merge de PR, até o resultado final (sucesso, falha ou cancelamento). Use quando um PR acabou de ser mergeado e precisa confirmar se a produção foi atualizada.
---

# Checagem pós-merge e deploy

## Quando usar
- Logo após um merge na branch principal (main ou default).
- Quando alguém pergunta se a correção já está no ar.

## Passos
1. Confirme o commit do merge: `gh pr view <n> --json state,mergeCommit`.
2. Liste as runs da branch principal: `gh run list --branch <branch-principal> --limit 3`.
3. Localize a run que tem o título do commit do merge. Se ainda não apareceu, espere 20 segundos e repita; não crie outra run.
4. Quando estiver `completed`, veja os jobs: `gh run view <id> --json jobs --jq '.jobs[] | "\(.name): \(.conclusion)"'`.
5. Se o job de deploy falhou, copie o trecho do erro (sem valores de segredos) e pare. Não rode deploy manual.
6. Se o deploy passou, confirme no ambiente real, quando houver forma segura de ler (por exemplo, um endpoint de versão). Se não houver, diga que a confirmação é só do pipeline.

## Não fazer
- Não fazer merge nem deploy sem autorização explícita do dono para aquele commit.
- Não reexecutar um deploy para "tentar de novo" sem entender a falha.

## Saída
Uma linha por etapa: merge (commit), run (id e estado), deploy (conclusão), e o que falta confirmar.
