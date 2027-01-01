

A tabela `mimic_access` organiza os acessos dos [[mimic_roles]] aos [[Eventos Mimic]], servindo para mapear quais [[mimic_entities]] um usuário poderá invocar em eventos.

## Estrutura

| Nome da Coluna      | Tipo                          | Constraints                           | Descrição                                                                                                                                   |
| ------------------- | ----------------------------- | ------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------- |
| id                  | uuid                          | PK, FK -> [[mimic_entities]]          | Identificador único do registro desta tabela.                                                                                               |
| id_entity_to_access | uuid                          | Nullable, FK -> [[mimic_entities]]    | Filtra a configuração de acesso apenas para essa entidade. Ao manter null, serve como configuração padrão para qualquer entidade.           |
| id_game_state       | uuid                          | Nullable, FK -> [[mimic_game_states]] | Filtra a configuração de acesso apenas para esse game_state ativo. Ao manter null, serve como configuração padrão para qualquer game_state. |
| scope               | enum("self", "same", "other") | -                                     |                                                                                                                                             |
| can_read            | boolean                       | -                                     | Define se tem permissão para o evento 'read'                                                                                                |
| can_read_events     | boolean                       | -                                     | Indicador booleano do campo.                                                                                                                |
| can_use             | boolean                       | -                                     | Define se tem permissão para o evento 'use'                                                                                                 |
| can_update          | boolean                       | -                                     | Define se tem permissão para o evento 'update'                                                                                              |
| can_create          | boolean                       | -                                     | Define se tem permissão para o evento 'create'                                                                                              |
| can_delete          | boolean                       | -                                     | Define se tem permissão para o evento 'delete'                                                                                              |
| can_overwrite       | boolean                       | -                                     | Define se tem permissão para o evento 'overwrite'                                                                                           |

## Relacionamentos

- `id` referencia [[mimic_entities]].
- `id_entity_to_access` referencia [[mimic_entities]].
- `id_game_state` referencia [[mimic_game_states]].
