---
name: titulo-commit-conventional
description: Escrever títulos de PR, mensagens de commit e títulos de squash merge em Conventional Commits, com o número da issue no escopo. Use ao abrir um PR, ao criar commits ou ao ajustar um título reprovado pela checagem de título.
---

# Título de PR e commit em Conventional Commits

## Formato
`tipo(#<numero>): descrição`

- Tipos: `feat`, `fix`, `docs`, `chore`, `test`, `refactor`, `perf`, `ci`, `build`.
- O escopo é sempre o número da issue, por exemplo `feat(#71): adiciona seletor de modelo acessível`.
- A descrição fica no imperativo, em minúsculas, sem ponto final.
- Mudança que quebra compatibilidade leva `!` depois do escopo, por exemplo `feat(#91)!:`.

## Passos
1. Descubra o número da issue. Se não houver, pare e peça a issue antes de abrir o PR.
2. Escreva o título do PR com o mesmo formato. O squash merge usa o título do PR quando a configuração do repositório manda.
3. Nos commits, use o mesmo tipo e escopo. Corpo opcional, em bullets.
4. Se a checagem de título reprovar, ajuste com `gh pr edit <n> --title '<novo título>'`. Não crie PR novo por causa de título.
5. Feche o PR com `Closes #<numero>` no corpo.

## Não fazer
- Não usar prefixos de usuário na branch. A branch segue `issue-<numero>`.
- Não usar aspas duplas no título passado pelo shell (use aspas simples).

## Saída
Título final, e a confirmação de que a checagem de título passou.
