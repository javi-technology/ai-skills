---
name: investigar-bug-producao
description: Investigar um bug relatado em produção, reproduzi-lo, achar a causa, abrir a issue e corrigir com TDD. Use quando o dono relata um comportamento errado com print ou passos e não há causa conhecida.
---

# Investigar bug em produção

## Passos
1. Registre o relato como ele chegou: passos, print, horário e conta de teste usada. Não copie dados pessoais para issue.
2. Procure issue ou PR parecido: `gh issue list --search '<termos>' --state all` e `gh pr list --search '<termos>' --state all`.
3. Reproduza em ambiente local ou de teste. Se não for possível reproduzir, diga o que foi tentado e o que falta (dado, conta, versão).
4. Ache a causa e liste as hipóteses descartadas com o motivo.
5. Abra a issue com o modelo de Contexto, DoR e DoD. O bug entra como `[Bug]`, com passos de reprodução no DoR.
6. A correção segue TDD: primeiro um teste que falha reproduzindo o bug, depois a correção, depois a refatoração. A correção vai para branch `issue-<numero>` e PR com `Closes #<numero>`.
7. Se o bug for de dado, não altere dados de produção sem autorização do dono.

## Não fazer
- Não corrigir direto na branch principal.
- Não tratar sintoma sem achar a causa.
- Não expor dados de usuário real no relatório.

## Saída
Causa provada, hipóteses descartadas, issue e PR (se houver), e o que falta para confirmar.
