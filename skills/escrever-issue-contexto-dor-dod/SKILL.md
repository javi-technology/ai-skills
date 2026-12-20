---
name: escrever-issue-contexto-dor-dod
description: Escrever uma issue com as três seções obrigatórias (Contexto, DoR e DoD) em bullets, antes de qualquer implementação. Use ao transformar um pedido, relato de bug ou ideia em issue de um repositório.
---

# Escrever issue com Contexto, DoR e DoD

## Regra
Toda implementação tem issue antes. Se o repositório não tiver projeto vinculado, a issue fica no próprio repositório.

## Modelo
Título: `[Feature]`, `[Bug]`, `[Chore]` ou `[Docs]` seguido de frase curta no imperativo.

Corpo, em bullets, com três seções:
- **Contexto**: o problema, quem sente, e por que importa. Sem solução ainda.
- **DoR** (Definition of Ready): o que precisa estar pronto antes de começar (decisões, acesso, dados, desenho aprovado).
- **DoD** (Definition of Done): o que precisa ser verdadeiro para fechar (comportamento, testes, documentação, deploy quando for o caso).

## Passos
1. Confirme o repositório com o pedido. Se houver ambiguidade, pergunte uma vez.
2. Leia issues abertas com termos parecidos para não duplicar: `gh issue list --search '<termos>' --state all`.
3. Escreva o corpo em arquivo e crie com `gh issue create --body-file <arquivo>`.
4. Se a DoR tiver decisão do dono, deixe-a marcada como pendente e pergunte, em vez de inventar.

## Não fazer
- Não escrever a solução técnica na issue.
- Não criar issue sem DoD.

## Saída
Número e link da issue, e as perguntas pendentes da DoR.
