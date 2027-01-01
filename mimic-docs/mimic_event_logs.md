

A tabela `mimic_event_logs` é usada para registrar os [[Eventos Mimic]] executados, tando na execução em si como para consulta de histórico.

## Estrutura

| Nome da Coluna  | Tipo                                                           | Constraints                              | Descrição                                                                                      |
| --------------- | -------------------------------------------------------------- | ---------------------------------------- | ---------------------------------------------------------------------------------------------- |
| id              | uuid                                                           | PK                                       | Referência à entidade que representa este registro.                                            |
| created_at      | timestamp                                                      | -                                        | Registro de data e hora de criação do evento.                                                  |
| updated_at      | timestamp                                                      | -                                        | Registro de data e hora da última atualização do evento.                                       |
| id_entity       | uuid                                                           | FK -> [[mimic_entities]]                 | Entidade do evento.                                                                            |
| event_type      | enum("free", "narrative", "mimic")                             | -                                        | Define o tipo de evento. Apenas eventos Mimic tem impacto, os demais são apenas para registro. |
| mimic_event     | enum("read", "use", "update", "create", "delete", "overwrite") | Nullable                                 | Tipo de evento Mimic. Preenchido se o evento for Mimic.                                        |
| narrative_event | enum("other", "dialog", "action", "narration")                 | Nullable                                 | Tipo de evento narrativo. Preenchido se o evento for narrativo.                                |
| content         | jsonb                                                          | -                                        | Payload do evento.                                                                             |
| multi_part_id   | uuid                                                           | Nullable                                 | Id gerado para eventos multipart.                                                              |
| resolved        | boolean                                                        | -                                        | Flag que diz se o evento foi executado.                                                        |
| id_game_state   | uuid                                                           | FK -> [[mimic_game_states]]              | Registro do estado de jogo no momento do evento.                                               |
| id_event_branch | uuid                                                           | FK -> [[mimic_event_branches]], Nullable | Ramificação cujo o evento pertence, se houver.                                                 |
| data_state      | jsonb                                                          | Nullable                                 | Valores dos atributos e demais variáveis no momento do evento. Usado para registro e rollbacks |


