

A tabela `mimic_globals` registram os atributos globais do sistema. Usado para registrar valores de controle geral que não se aplica a uma ficha em expecífico.

## Estrutura

| Nome da Coluna       | Tipo                                                   | Constraints                  | Descrição                                     |
| -------------------- | ------------------------------------------------------ | ---------------------------- | --------------------------------------------- |
| id                   | uuid                                                   | PK, FK -> [[mimic_entities]] | Identificador único do registro desta tabela. |
| id_attribute         | uuid                                                   | FK -> [[mimic_attributes]]   | Atributo da global.                           |
| category_application | enum("other", "any", "narrative", "mechanical")        | -                            | Categoria ou valor permitido para este campo. |
| category_fit         | enum("total", "partial")                               | -                            | Categoria ou valor permitido para este campo. |
| category             | enum("other", "counter", "timer", "constant", "event") | -                            | Categoria ou valor permitido para este campo. |
| name                 | varchar                                                | -                            | Nome da global.                               |

## Relacionamentos

- `id` referencia [[mimic_entities]].
- `id_attribute` referencia [[mimic_attributes]].
