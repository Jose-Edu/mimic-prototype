

A tabela `mimic_attribute_entries` registra valores de entrada em instâncias de atributos  ([[mimic_attributes]]).

## Estrutura

| Nome da Coluna    | Tipo    | Constraints                        | Descrição                                     |
| ----------------- | ------- | ---------------------------------- | --------------------------------------------- |
| id                | uuid    | PK                                 | Identificador único do registro desta tabela. |
| attribute_number  | number  | Nullable                           | Valor do atributo, se for number.             |
| attribute_string  | varchar | Nullable                           | Valor do atributo, se for string.             |
| attribute_boolean | boolean | Nullable                           | Valor do atributo, se for boolean.            |
| attribute_entity  | uuid    | Nullable, FK -> [[mimic_entities]] | Valor do atributo, se for entity.             |
| order             | integer | Default: 1                         | Ordem de entrada do valor.                    |

