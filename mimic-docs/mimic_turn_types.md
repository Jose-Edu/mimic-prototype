A tabela `mimic_turn_types` registra os dados relacionados a turn types.

## Estrutura

| Nome da Coluna      | Tipo | Constraints                                 | Descrição                                                          |
| ------------------- | ---- | ------------------------------------------- | ------------------------------------------------------------------ |
| id                  | uuid | PK, FK -> [[mimic_entities]]                | Identificador único do registro desta tabela.                      |
| id_game_state       | uuid | Nullable, FK -> [[mimic_game_states]]       | Referência ao registro relacionado em [[mimic_game_states]].       |
| id_game_stage       | uuid | Nullable, FK -> [[mimic_game_stages]]       | Referência ao registro relacionado em [[mimic_game_stages]].       |
| id_sheet_group_type | uuid | Nullable, FK -> [[mimic_sheet_group_types]] | Referência ao registro relacionado em [[mimic_sheet_group_types]]. |

## Relacionamentos

- `id` referencia [[mimic_entities]].
- `id_game_state` referencia [[mimic_game_states]].
- `id_game_stage` referencia [[mimic_game_stages]].
- `id_sheet_group_type` referencia [[mimic_sheet_group_types]].
