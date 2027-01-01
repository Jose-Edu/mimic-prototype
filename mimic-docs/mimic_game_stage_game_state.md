A tabela `mimic_game_stage_game_state` registra os dados relacionados a game stage game state.

## Estrutura

| Nome da Coluna | Tipo | Constraints                     | Descrição                                                    |
| -------------- | ---- | ------------------------------- | ------------------------------------------------------------ |
| id_game_stage  | uuid | PK, FK -> [[mimic_game_stages]] | Referência ao registro relacionado em [[mimic_game_stages]]. |
| id_game_state  | uuid | PK, FK -> [[mimic_game_states]] | Referência ao registro relacionado em [[mimic_game_states]]. |

## Relacionamentos

- `id_game_stage` referencia [[mimic_game_stages]].
- `id_game_state` referencia [[mimic_game_states]].
