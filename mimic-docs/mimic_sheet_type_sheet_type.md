

A tabela `mimic_sheet_type_sheet_type` define a [[Rules/Rules|regra de relacionamento]] de sheet_type. Serve para aplicar regra que será usada em [[mimic_sheet_sheet]].

## Estrutura

| Nome da Coluna         | Tipo                                                                     | Constraints                     | Descrição                                      |
| ---------------------- | ------------------------------------------------------------------------ | ------------------------------- | ---------------------------------------------- |
| id_sheet_type_main     | uuid                                                                     | PK, FK -> [[mimic_sheet_types]] | Tipo de ficha dona da rule.                    |
| id_sheet_type_children | uuid                                                                     | PK, FK -> [[mimic_sheet_types]] | Ficha usada como parâmetro de entrada na rule. |
| id_relationship_rule   | uuid                                                                     | FK -> [[mimic_rules]]           | Referência à regra associada.                  |
| category               | enum("other", "ownership", "joint_action", "relationship", "dependency") | -                               | Categoria ou valor permitido para este campo.  |

## Relacionamentos

- `id_sheet_type_main` referencia [[mimic_sheet_types]].
- `id_sheet_type_children` referencia [[mimic_sheet_types]].
- `id_relationship_rule` referencia [[mimic_rules]].
