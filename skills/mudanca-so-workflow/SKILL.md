---
name: mudanca-so-workflow
description: Decidir se uma mudança só de workflow de CI (sem código da aplicação) dispensa a revisão de QA, e como tratá-la. Use ao mexer em arquivos de pipeline, como ajustes de gatilho, concorrência ou permissões.
---

# Mudança só de workflow

## Critério
Dispensa o veredito de QA quando a mudança toca apenas arquivos de pipeline (por exemplo, `.github/workflows/`) e nenhum código de aplicação, teste ou configuração que muda o comportamento do produto.

Não dispensa quando:
- Muda script de build ou deploy que é usado pela aplicação.
- Altera variáveis ou segredos que a aplicação lê.
- Muda o que vai para produção (artefatos, ambiente, etapa de deploy).

## Passos
1. Liste os arquivos do PR: `gh pr view <n> --json files`.
2. Aplique o critério. Se houver dúvida, trate como mudança de código.
3. Se dispensar QA, registre o motivo no PR ou item, com a lista de arquivos.
4. A revisão de código continua. Quem revisa pode pedir o que achar necessário.
5. Antes de testar gatilho novo, valide a sintaxe do workflow e confira no GitHub se ele aparece na lista de workflows.

## Não fazer
- Não tratar qualquer mudança de CI como dispensada sem olhar os arquivos.
- Não fazer merge sem a autorização do dono para o head.

## Saída
Decisão (com ou sem QA), arquivos avaliados e o motivo.
