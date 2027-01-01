A tabela `mimic_map_types` registra os dados relacionados a map types.

## Estrutura

| Nome da Coluna         | Tipo                                                                                    | Constraints                           | Descrição                                                    |
| ---------------------- | --------------------------------------------------------------------------------------- | ------------------------------------- | ------------------------------------------------------------ |
| id                     | uuid                                                                                    | PK, FK -> [[mimic_entities]]          | Identificador único do registro desta tabela.                |
| name                   | uuid                                                                                    | -                                     | Nome do registro.                                            |
| category               | enum("other", "world_map", "regional_map", "dungeon_map", "gimmick_map", "feature_map") | Nullable                              | Categoria ou valor permitido para este campo.                |
| default_size_a         | integer                                                                                 | Nullable                              | Valor inteiro registrado no campo.                           |
| default_size_b         | integer                                                                                 | Nullable                              | Valor inteiro registrado no campo.                           |
| default_size_c         | integer                                                                                 | Nullable                              | Valor inteiro registrado no campo.                           |
| default_map_project    | enum("xyz", "qrs")                                                                      | Nullable                              | Categoria ou valor permitido para este campo.                |
| default_multi_map      | boolean                                                                                 | Nullable                              | Indicador booleano do campo.                                 |
| id_expected_game_state | uuid                                                                                    | Nullable, FK -> [[mimic_game_states]] | Referência ao registro relacionado em [[mimic_game_states]]. |
| id_expected_game_stage | uuid                                                                                    | Nullable, FK -> [[mimic_game_stages]] | Referência ao registro relacionado em [[mimic_game_stages]]. |

## Relacionamentos

- `id` referencia [[mimic_entities]].
- `id_expected_game_state` referencia [[mimic_game_states]].
- `id_expected_game_stage` referencia [[mimic_game_stages]].
