---
name: qa-pr-suites
description: Validar um PR rodando as suítes de teste que o projeto declara, registrar contagens e sondas exploratórias, e dar veredito com o head exato. Use ao fazer QA de um PR antes do merge.
---

# QA de PR com suítes

## Passos
1. Confirme o head e o estado: `gh pr view <n> --json headRefOid,mergeStateStatus`.
2. Use uma pasta temporária fora do diretório pessoal (`mktemp -d`) para o checkout do head. Apague a pasta ao final.
3. Instale as dependências declaradas pelo projeto, sem alterar lockfile.
4. Rode, nesta ordem, as suítes que o projeto declara: lint, formatação, tipos, build, testes unitários, testes de integração e testes de layout ou ponta a ponta, quando existirem.
5. Registre a contagem de cada suíte (passou, falhou, pulou). Se uma falha for instável, rode de novo e diga se repetiu.
6. Faça sondas exploratórias nos caminhos que o PR muda, incluindo o caminho de erro e o de troca de estado. Registre cada sonda com passo, resultado esperado e resultado obtido.
7. Não use serviços reais de cobrança, e-mail ou banco de produção. Use emuladores ou dados de teste.
8. Dê o veredito com o head: aprovado, reprovado (com os passos para reproduzir) ou bloqueado (com o que faltou).

## Não fazer
- Não corrigir o código. Reprovação volta para quem implementou.
- Não aprovar com suíte falhando sem explicação.

## Saída
Veredito, head testado, contagem por suíte, sondas com resultado e bloqueios.
