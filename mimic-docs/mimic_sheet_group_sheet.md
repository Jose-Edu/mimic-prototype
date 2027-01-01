

A tabela `mimic_sheet_group_sheet` registra o relacionamento N:N entre sheets e sheet_groups. Representa quais fichas estão em quais grupos.

## Estrutura

| Nome da Coluna | Tipo    | Constraints                      | Descrição                          |
| -------------- | ------- | -------------------------------- | ---------------------------------- |
| id_sheet_group | uuid    | PK, FK -> [[mimic_sheet_groups]] | Referencia ao grupo associado.     |
| id_sheet       | uuid    | PK, FK -> [[mimic_sheets]]       | Referência à ficha associada.      |
| order          | integer | Nullable, Default: 1             | Valor inteiro registrado no campo. |

## Relacionamentos

- `id_sheet_group` referencia [[mimic_sheet_groups]].
- `id_sheet` referencia [[mimic_sheets]].
