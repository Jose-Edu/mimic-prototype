A tabela `mimic_game_stages` registra os dados relacionados a game stages.

## Estrutura

| Nome da Coluna | Tipo                                    | Constraints                  | Descrição                                     |
| -------------- | --------------------------------------- | ---------------------------- | --------------------------------------------- |
| id             | uuid                                    | PK, FK -> [[mimic_entities]] | Identificador único do registro desta tabela. |
| name           | varchar                                 | -                            | Nome do registro.                             |
| type           | enum("pre_game", "in_game", "pos_game") | -                            | Categoria ou valor permitido para este campo. |
| order          | integer                                 | -                            | Valor inteiro registrado no campo.            |

## Relacionamentos

- `id` referencia [[mimic_entities]].
