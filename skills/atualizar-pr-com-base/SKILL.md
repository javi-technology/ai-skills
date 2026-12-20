---
name: atualizar-pr-com-base
description: Atualizar a branch de um PR com a branch base (main) sem force push, resolver conflitos e fazer as checagens obrigatórias passarem. Use quando o merge está bloqueado por checagem nova, por branch desatualizada ou por conflito.
---

# Atualizar PR com a branch base

## Quando usar
- O PR está `BLOCKED` ou `BEHIND`.
- Uma checagem obrigatória nova não roda na branch porque a branch é mais antiga que o workflow dela.

## Passos
1. Leia o estado: `gh pr view <n> --json headRefName,mergeStateStatus,headRefOid`.
2. Use uma pasta temporária fora do diretório pessoal: `mktemp -d`. Faça o clone raso da branch do PR.
3. Traga a base com merge, nunca com rebase:
   `git fetch origin <base> && git merge --no-edit origin/<base>`
4. Se houver conflito, resolva só o necessário e explique cada arquivo tocado. Se a resolução exigir decisão de negócio, pare e pergunte.
5. Rode as checagens locais que o projeto declara (lint, build, testes). Sem resultado verde local, não envie.
6. Envie sem force push: `git push origin HEAD`.
7. Confirme o novo head e as checagens: `gh pr view <n> --json headRefOid,mergeStateStatus` e `gh pr checks <n>`.
8. Apague a pasta temporária.

## Não fazer
- Nunca `git push --force` nem `rebase` de branch já publicada.
- Nunca enviar direto para a branch base.
- Nunca mergear para "destravar".

## Saída
Novo head, estado de merge e lista de checagens com resultado.
