---
name: gestao-segredos-gcp
description: Criar, atualizar e conferir segredos no Google Secret Manager e as permissões IAM deles, sem nunca mostrar o valor no chat. Use quando um deploy falha por segredo ausente, vazio ou sem permissão.
---

# Gestão de segredos no GCP

## Regras inegociáveis
- Nunca imprimir, colar ou registrar o valor de um segredo em chat, log, item ou issue.
- Nunca pedir token ou chave ao dono no chat. O dono digita o valor no terminal, com leitura oculta.
- Nunca ler arquivos de chave de conta de serviço para exibir conteúdo.

## Criar ou atualizar uma versão
1. Confirme o nome do segredo e o projeto: `gcloud secrets list --project <projeto>`.
2. Peça ao dono que execute no terminal dele: `read -rs VALOR && printf '%s' "$VALOR" | gcloud secrets versions add <nome> --data-file=- --project <projeto>`.
3. Confirme que a versão nova existe e não está vazia, sem mostrar o valor:
   `gcloud secrets versions list <nome> --project <projeto> --limit 2`.

## Conferir permissões
1. Veja quem pode ler o segredo: `gcloud secrets get-iam-policy <nome> --project <projeto>`.
2. A conta que executa o deploy e a conta do runtime precisam de `roles/secretmanager.secretAccessor` ou um papel maior, no próprio segredo. Permissão no projeto inteiro não basta para todos os casos.
3. Se faltar, peça ao dono a concessão no segredo, com o nome exato da conta, e não conceda você mesmo sem autorização.

## Quando o deploy falha
- `403` em `setIamPolicy` ou em acesso ao segredo: quase sempre falta papel no segredo para a conta de deploy.
- Segredo vazio: a versão foi criada sem valor. Recrie com o passo de criação.

## Saída
Nome do segredo, versão nova, papéis conferidos e o que depende do dono.
