

A tabela `mimic_projects` registra os projetos existentes na base de dados.

## Estrutura

| Nome da Coluna          | Tipo                                                                                                                                 | Constraints                        | Descrição                                                           |
| ----------------------- | ------------------------------------------------------------------------------------------------------------------------------------ | ---------------------------------- | ------------------------------------------------------------------- |
| id                      | uuid                                                                                                                                 | PK                                 | Identificador único do registro desta tabela.                       |
| mimic_version           | varchar                                                                                                                              | -                                  | Versão do Mimic no padrão 1.0.0.                                    |
| name                    | varchar                                                                                                                              | -                                  | Nome do projeto.                                                    |
| project_version         | varchar                                                                                                                              | -                                  | Versão atual do projeto.                                            |
| author                  | varchar                                                                                                                              | Nullable                           | Autor do projeto.                                                   |
| publisher               | varchar                                                                                                                              | Nullable                           | Valor textual registrado no campo.                                  |
| project_hash            | varchar                                                                                                                              | Nullable                           | Valor textual registrado no campo.                                  |
| created_at              | timestamp                                                                                                                            | -                                  | Horário de criação do projeto.                                      |
| updated_at              | timestamp                                                                                                                            | -                                  | Horário da última atualização do projeto.                           |
| type                    | enum("root", "delta")                                                                                                                | -                                  | Indica se o projeto é raiz ou um delta.                             |
| category                | enum("other", "draft", "full_project", "adventure", "engine", "scenario", "expansion", "variant", "extra_rule_set", "campaign_data") | -                                  | Categoria que descreve o tipo de conteúdo do projeto.               |
| play_minutes_expected   | integer                                                                                                                              | Nullable                           | Tempo esperado de sessão em minutos.                                |
| session_number_expected | integer                                                                                                                              | Nullable                           | Número de sessões esperadas.                                        |
| players_count_expected  | integer                                                                                                                              | Nullable                           | Número esperado de jogadores.                                       |
| id_delta_origin         | uuid                                                                                                                                 | Nullable, FK -> [[mimic_projects]] | Projeto base do delta, caso seja um.                                |
| initial_game_state      | uuid                                                                                                                                 | FK -> [[mimic_game_states]]        | Estado inicial de jogo do projeto.                                  |

## Relacionamentos

- `id_delta_origin` referencia [[mimic_projects]].
- `initial_game_state` referencia [[mimic_game_states]].
