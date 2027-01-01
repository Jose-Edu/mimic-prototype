

A tabela `mimic_sheet_types` registra os tipos de [[mimic_sheets]] usadas no sistema.

## Estrutura

| Nome da Coluna     | Tipo                                                       | Constraints                            | Descrição                                                                |
| ------------------ | ---------------------------------------------------------- | -------------------------------------- | ------------------------------------------------------------------------ |
| id                 | uuid                                                       | PK, FK -> [[mimic_entities]]           | Identificador único do registro desta tabela.                            |
| name               | varchar                                                    | -                                      | Nome do tipo de ficha.                                                   |
| category           | enum("other", "player", "npc", "item", "object", "effect") | -                                      | Categoria no qual esse tipo de ficha se enquadra.                        |
| id_validation_rule | uuid                                                       | FK -> [[mimic_rules]]                  | Regra de validação estrutural.                                           |
| id_compose_rule    | uuid                                                       | FK -> [[mimic_rules]]                  | Regra de composição das fichas.                                          |
| id_base_generator  | uuid                                                       | Nullable, FK -> [[mimic_generators]]   | Gerador base aplicado por padrão a todas as fichas desse tipo. Opcional. |
| id_default_group   | uuid                                                       | Nullable, FK -> [[mimic_sheet_groups]] | Grupo aplicado por padrão para as fichas desse tipo. Opcional.           |

## Relacionamentos

- `id` referencia [[mimic_entities]].
- `id_validation_rule` referencia [[mimic_rules]].
- `id_compose_rule` referencia [[mimic_rules]].
- `id_base_generator` referencia [[mimic_generators]].
- `id_default_group` referencia [[mimic_sheet_groups]].
