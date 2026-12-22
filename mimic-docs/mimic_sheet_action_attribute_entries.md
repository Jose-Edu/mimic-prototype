
A tabela `mimic_sheet_action_attribute_entries` registra as entradas de valores de atributos de habilidades para cada ficha.

## Estrutura

| Nome da Coluna     | Tipo | Constraints                           | Descrição                      |
| ------------------ | ---- | ------------------------------------- | ------------------------------ |
| id_sheet_action    | uuid | PK, FK -> [[mimic_sheet_action]]      | Referência à ficha e à action. |
| id_attribute_entry | uuid | PK. FK -> [[mimic_attribute_entries]] | Referência à entrada do valor. |


