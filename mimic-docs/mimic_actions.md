
A tabela `mimic_actions` registra as habilidades que as fichas poderão ter.
actions são quaisquer ações a nível de [[Rules/Rules|Rules]], como golpes, pericias para testes e etc.

## Estrutura

| Nome da Coluna       | Tipo                                                                           | Constraints                  | Descrição                                              |
| -------------------- | ------------------------------------------------------------------------------ | ---------------------------- | ------------------------------------------------------ |
| id                   | uuid                                                                           | PK, FK -> [[mimic_entities]] | Identificador único do registro desta tabela.          |
| id_action_type       | uuid                                                                           | FK -> [[mimic_action_types]] | Tipo de habilidade                                     |
| name                 | varchar                                                                        | -                            | Nome da habilidade                                     |
| category_origin      | enum("other", "any", "physical", "mystical", "mental", "by_chance")            | Nullable                     | Categoria ou valor permitido para este campo.          |
| category_application | enum("other", "any", "narrative", "mechanical")                                | Nullable                     | Categoria ou valor permitido para este campo.          |
| category             | enum("other", "movement", "combat", "item_management", "sensitivity", "usage") | Nullable                     | Categoria ou valor permitido para este campo.          |
| id_validation_rule   | uuid                                                                           | FK -> [[mimic_rules]]        | Referência ao registro relacionado em [[mimic_rules]]. |
| id_action_rule       | uuid                                                                           | FK -> [[mimic_rules]]        | Regra de ação da action.                               |

## Relacionamentos

- `id` referencia [[mimic_entities]].
- `id_action_type` referencia [[mimic_action_types]].
- `id_validation_rule` referencia [[mimic_rules]].
- `id_action_rule` referencia [[mimic_rules]].
