---
name: revisao-pr-por-rodadas
description: Revisar um PR em rodadas, classificando achados por severidade e confirmando só o delta quando o head muda. Use ao revisar código de um PR que já teve rodadas anteriores ou que recebeu commits novos.
---

# Revisão de PR por rodadas

## Quando usar
- Um PR novo, para a primeira rodada.
- Um PR com head novo depois de correção, para a rodada seguinte.

## Passos
1. Leia o estado: `gh pr view <n> --json headRefOid,title,body,files`. Anote o head revisado.
2. Leia o diff completo: `gh pr diff <n>`. Em rodadas seguintes, compare com o head aprovado antes e revise só o delta quando o histórico de commits mostrar que a base não mudou.
3. Para cada achado, registre: arquivo e linha, severidade, o que quebra e como reproduzir.
4. Severidades:
   - **Bloqueante**: bug, vazamento de dado, falha de segurança, regra de negócio quebrada.
   - **Importante**: risco real sem bug confirmado, teste ausente para o caminho novo.
   - **Sugestão**: melhoria que não muda o comportamento.
5. Se não houver bloqueante ou importante, aprove. Se houver, peça mudanças com a lista.
6. Registre o veredito com o head exato na issue ou no item, para a próxima rodada saber de onde partir.

## Não fazer
- Não aprovar um head diferente do revisado.
- Não corrigir o código no lugar do autor. A correção volta para quem implementou.
- Não fazer merge, a não ser que o dono peça.

## Saída
Veredito (aprovado ou mudanças pedidas), head revisado e a lista de achados por severidade.
