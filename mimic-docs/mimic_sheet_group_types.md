
A tabela `mimic_sheet_group_types` registra os tipos de [[mimic_sheet_groups]], usados para categorização e como template.

## Estrutura

| Nome da Coluna     | Tipo    | Constraints                           | Descrição                                       |
| ------------------ | ------- | ------------------------------------- | ----------------------------------------------- |
| id                 | uuid    | PK, FK -> [[mimic_entities]]          | Identificador único do registro desta tabela.   |
| name               | varchar | -                                     | Nome do tipo de grupo.                          |
| min_members        | integer | Default 0                             | Validação de número mínimo de membros no grupo. |
| max_members        | integer | Nullable                              | Validação de número máximo de membros no grupo. |
| id_sheet_type      | uuid    | FK -> [[mimic_sheet_types]], Nullable | Validação do tipo de ficha permitida no grupo.  |
| id_validation_rule | uuid    | FK -> [[mimic_rules]], Nullable       | Regra de validação customizada.                 |

