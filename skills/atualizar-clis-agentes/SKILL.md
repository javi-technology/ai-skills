---
name: atualizar-clis-agentes
description: Atualizar os CLIs de agentes instalados na máquina (Claude Code, Codex, Antigravity CLI), registrando a versão antes e depois, e checando a versão mais recente publicada. Use em atualização manual ou em tarefa agendada.
---

# Atualizar CLIs de agentes

## Passos
1. Registre a versão atual de cada CLI com a flag de versão do próprio comando.
2. Confira a última versão publicada no repositório oficial de cada um, com `gh release list` ou `gh api repos/<dono>/<repo>/releases/latest`. Não use buscas na web como fonte de versão.
3. Rode a atualização manual de cada um: `claude update`, `codex update` e `agy update`.
4. Registre a versão depois e confira que bate com a última publicada.
5. Se um CLI estiver em uso por outro agente naquele momento, avise antes de atualizar.
6. Não altere configurações de atualização automática sem pedido do dono.

## Não fazer
- Não instalar pacote novo para "forçar" atualização.
- Não apagar binários antigos sem confirmação.

## Saída
Uma linha por CLI: versão antes, versão depois, versão publicada e resultado.
