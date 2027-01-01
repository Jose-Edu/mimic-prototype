

A tabela `mimic_attribute_entries` registra valores de entrada em instâncias de atributos  ([[mimic_attributes]]).

## Estrutura

| Nome da Coluna    | Tipo    | Constraints                        | Descrição                                                   |
| ----------------- | ------- | ---------------------------------- | ----------------------------------------------------------- |
| id                | uuid    | PK                                 | Identificador único do registro desta tabela.               |
| id_attribute      | uuid    | FK -> [[mimic_attributes]]         | Referência ao registro relacionado em [[mimic_attributes]]. |
| origin_table      | varchar | -                                  | Valor textual registrado no campo.                          |
| attribute_number  | number  | Nullable                           | Valor do atributo, se for number.                           |
| attribute_string  | varchar | Nullable                           | Valor do atributo, se for string.                           |
| attribute_boolean | boolean | Nullable                           | Valor do atributo, se for boolean.                          |
| attribute_entity  | uuid    | Nullable, FK -> [[mimic_entities]] | Valor do atributo, se for entity.                           |
| order             | integer | Nullable, Default: 1               | Ordem de entrada do valor.                                  |

## Relacionamentos

- `id_attribute` referencia [[mimic_attributes]].
- `attribute_entity` referencia [[mimic_entities]].
