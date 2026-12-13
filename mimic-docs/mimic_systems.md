

A tabela `mimic_systems` registra os sistemas existentes na base de dados.

## Estrutura

| Nome da Coluna          | Tipo                                                                                                                                | Constraints                       | Descrição                                                           |
| ----------------------- | ----------------------------------------------------------------------------------------------------------------------------------- | --------------------------------- | ------------------------------------------------------------------- |
| id                      | uuid                                                                                                                                | PK                                | Identificador único do registro desta tabela.                       |
| mimic_version           | varchar                                                                                                                             | -                                 | Versão do Mimic no padrão 1.0.0.                                    |
| name                    | varchar                                                                                                                             | -                                 | Nome do sistema.                                                    |
| system_version          | varchar                                                                                                                             | -                                 | Versão do sistema, no padrão 1.0.0.                                 |
| author                  | varchar                                                                                                                             | -                                 | Autor do sistema.                                                   |
| system_hash             | varchar                                                                                                                             | -                                 | Hash da geração do sistema.                                         |
| created_at              | timestamp                                                                                                                           | -                                 | Horário de criação do sistema.                                      |
| updated_at              | timestamp                                                                                                                           | -                                 | Horário da última atualização no sistema.                           |
| type                    | enum("root", "delta")                                                                                                               | -                                 | Tipo de sistema, se é um sistema ou um [[Mimic Deltas\|Delta]].     |
| id_delta_origin         | uuid                                                                                                                                | nullable, FK -> [[mimic_systems]] | Sistema base do delta, caso seja um.                                |
| category                | enum("other", "draft", "full_system", "adventure", "engine", "scenario", "expansion", "variant", "extra_rule_set", "campaign_data") | -                                 | Categoria que descreve que o tipo de conteúdo que o sistema possuí. |
| play_minutes_expected   | integer                                                                                                                             | nullable                          | Tempo esperado de sessão em minutos.                                |
| session_number_expected | integer                                                                                                                             | nullable                          | Número de sessões esperadas.                                        |
| players_count_expected  | integer                                                                                                                             | nullable                          | Número esperado de jogadores.                                       |
| actual_game_state       | uuid                                                                                                                                | FK -> [[mimic_game_states]]       | Estado de jogo atual.                                               |

