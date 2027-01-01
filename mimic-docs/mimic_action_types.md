

A tabela `mimic_action_types` registra os tipos de [[mimic_actions]] que existem no sistema. Servindo como categorias como: Pericias, Golpes, Passivas e etc.

## Estrutura

| Nome da Coluna               | Tipo                                                                           | Constraints                     | Descrição                                              |
| ---------------------------- | ------------------------------------------------------------------------------ | ------------------------------- | ------------------------------------------------------ |
| id                           | uuid                                                                           | PK, FK -> [[mimic_entities]]    | Identificador único do registro desta tabela.          |
| name                         | varchar                                                                        | -                               | Nome do tipo de action.                                |
| default_category_origin      | enum("other", "any", "physical", "mystical", "mental", "by_chance")            | -                               | Categoria ou valor permitido para este campo.          |
| default_category_application | enum("other", "any", "narrative", "mechanical")                                | -                               | Categoria ou valor permitido para este campo.          |
| default_category             | enum("other", "movement", "combat", "item_management", "sensitivity", "usage") | -                               | Categoria ou valor permitido para este campo.          |
| id_default_validation_rule   | uuid                                                                           | Nullable, FK -> [[mimic_rules]] | Referência ao registro relacionado em [[mimic_rules]]. |

## Relacionamentos

- `id` referencia [[mimic_entities]].
- `id_default_validation_rule` referencia [[mimic_rules]].
