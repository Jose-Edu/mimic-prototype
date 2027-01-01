

A tabela `mimic_user_project` organiza quais usuários estão interagindo (jogando) quais projetos. Lembrando que cada campanha tem seu próprio projeto, conforme o conceito de [[Mimic Deltas]].

## Estrutura

| Nome da Coluna | Tipo | Constraints                  | Descrição                                          |
| -------------- | ---- | ---------------------------- | -------------------------------------------------- |
| id_user        | uuid | PK, FK -> [[mimic_users]]    | Referência ao usuário relacionado.                 |
| id_project     | uuid | PK, FK -> [[mimic_projects]] | Referência ao projeto ao qual o registro pertence. |

## Relacionamentos

- `id_user` referencia [[mimic_users]].
- `id_project` referencia [[mimic_projects]].
