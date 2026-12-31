---
name: prs-empilhados
description: Trabalhar em PRs empilhados (stacked PRs) quando issues têm dependência entre si. Use ao planejar ou acompanhar uma cadeia de PRs em que cada um usa a branch do anterior como base, sem force push. O merge de PR empilhado fica com o dono, direto na plataforma.
---

# PRs empilhados

## Quando usar

- Duas ou mais issues dependem uma da outra (o código de uma precisa existir para a seguinte funcionar).
- O dono pediu velocidade, mas a cadeia real é sequencial.

Se as issues são independentes, não empilhe: abra cada PR sobre a main.

## Passo 1: mapear a cadeia

- Leia cada issue (Contexto, DoR, DoD) e anote o que ela exige da anterior: rotas, modelos, claims, telas.
- Monte a ordem: `#A → #B → #C`. Uma issue só entra na cadeia depois que a anterior tem branch no remoto.
- Separe o que pode andar em paralelo (modelos, testes de contrato, telas sem dados) do que é sequencial.

## Passo 2: nomear as branches e as bases

- Branch de cada issue: `issue-<n>`, sem prefixo de usuário.
- Primeiro da cadeia: base `main`.
- Os seguintes: base é a branch do anterior (`issue-<anterior>`).
- Cada PR fecha a sua issue com `Closes #<n>`. Na base empilhada, o diff mostra só o que é novo.

## Passo 3: fixar contratos antes de paralelizar

- Defina na spec de cada worker quem é dono de cada contrato (nomes de rotas, campos, claims).
- Quem depende de código que ainda não existe usa stub com o mesmo nome, marcado como pendente, para trocar sem retrabalho.
- Escreva as pendências de DoR que dependem do dono do produto, com o padrão provisório, isolado em configuração.

## Passo 4: atualizar a cadeia sem reescrever histórico

- Atualize cada branch com `git fetch` e `git merge origin/<base>`. Nunca `rebase` nem `force push`.
- Só abra o PR depois que a base existe no remoto. Se a base mudar, atualize a seguinte com merge.
- Cada PR tem o head próprio. Confira o head no GitHub antes de cada pedido de revisão ou merge.

## Passo 5: revisão e merge

- Revisão e QA por PR, sempre no head exato. Uma mudança na base pede nova confirmação dos PRs que dependem dela.
- O merge de PR empilhado é feito pelo dono, direto na plataforma. Não peça autorização de merge, não mergeie e não pergunte ao dono se ele autoriza: a resposta é sempre que ele mesmo faz o merge. Ordem: o primeiro da cadeia primeiro.
- Depois de mergear a base, troque a base do PR seguinte para `main` e atualize com merge a branch de origem, sem rebase.
- Confirme o estado de cada PR depois do merge (`gh pr view <n> --json state,mergeCommit`).

## Erros a evitar

- Abrir o PR de baixo antes de a base existir no remoto.
- Reescrever a branch da base para "limpar" o histórico.
- Mergear um PR da cadeia sem que os de cima tenham a base correta.
- Pedir ao dono autorização de merge de PR empilhado: o dono não autoriza, ele mergeia direto na plataforma.
- Dar como pronta uma issue cuja DoD depende de material que ainda não chegou: registre como parcial.

## Registro

- Cada PR da cadeia tem uma linha no item da coordenação, com issue, branch, base e head.
- Antes de cada decisão de merge, o item mostra a ordem e o que depende de quê.
