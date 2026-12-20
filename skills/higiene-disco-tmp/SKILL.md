---
name: higiene-disco-tmp
description: Conferir o espaço livre da pasta temporária do sistema e remover só entradas antigas e sem uso. Use quando uma operação falha por falta de espaço (cota ou disco cheio), ou em limpeza agendada.
---

# Higiene de disco em /tmp

## Passos
1. Veja o uso: `df -h /tmp` e os maiores itens: `du -sh /tmp/* 2>/dev/null | sort -h | tail -20`.
2. Antes de apagar, rode a simulação do script de limpeza do time, se existir, com `--dry-run`.
3. Só remova entradas sem arquivo modificado há pelo menos 2 dias. Pule sockets, pastas de sessão ativa e qualquer coisa que um processo use (`lsof` ou `fuser`, quando disponíveis).
4. Nunca apague a pasta de sessão de outro agente ou de um processo em execução.
5. Confira o espaço livre depois e registre o ganho.

## Não fazer
- Não usar `rm -rf` em caminho com curinga sem ver a lista antes.
- Não limpar a pasta pessoal nem qualquer caminho fora de `/tmp`.

## Saída
Espaço livre antes e depois, itens removidos e itens pulados com o motivo.
