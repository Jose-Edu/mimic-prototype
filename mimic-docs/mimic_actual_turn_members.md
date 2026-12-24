
A tabela `mimic_actual_turn_members` registra quais sheets estão no turno atual do sistema.

## Estrutura

| Nome da Coluna | Tipo | Constraints                 | Descrição                |
| -------------- | ---- | --------------------------- | ------------------------ |
| id_system      | uuid | PK, FK -> [[mimic_systems]] | Sistema.                 |
| id_sheet       | uuid | PK, FK -> [[mimic_sheets]]  | Ficha que está no turno. |

