

A tabela `mimic_entities` organiza todos os elementos internos do sitema, pratimamente todas as tabelas são possuem relacionamento 1:1 com essa tabela através de uma FK na própria PK. Servem para adicionar metadados padrão e permitir abstrações de acesso pela [[Mimic SDK]].

## Estrutura

| Nome da Coluna                 | Tipo                                 | Constraints                        | Descrição                                                                                                                    |
| ------------------------------ | ------------------------------------ | ---------------------------------- | ---------------------------------------------------------------------------------------------------------------------------- |
| id                             | uuid                                 | PK                                 | Identificador único do registro desta tabela.                                                                                |
| created_at                     | timestamp                            | -                                  | Registro de data e hora de criação da entidade.                                                                              |
| updated_at                     | timestamp                            | -                                  | Registro de data e hora de atualização da entidade.                                                                          |
| id_project                     | uuid                                 | FK -> [[mimic_projects]]           | Referência ao projeto ao qual a entidade pertence.                                                                            |
| id_creator_user                | uuid                                 | Nullable, FK -> [[mimic_users]]    | Referência ao usuário que criou a entidade, usado para mapear posse nos [[Eventos Mimic]].                                   |
| emphasis_level                 | enum("hidden", "common", "featured") | -                                  | Metadado que indica como apps devem destacar essa entidade.                                                                  |
| id_overrides_entity            | uuid                                 | Nullable, FK -> [[mimic_entities]] | Referência à entidade no qual essa sobrescreve. Usado para atualizações nos [[Mimic Deltas]]                                 |
| table_name                     | varchar                              | -                                  | Campo com o nome da tabela que possui o 1:1 com essa pela PK.                                                                |
| is_active                      | boolean                              | Nullable, Default: true            | Flag booleana que indica se a entidade não foi deletada. Usada para remoções nos [[Mimic Deltas]]                            |
| is_type                        | boolean                              | -                                  | Registra se a tabela referenciada é uma das tabela estruturais do sistema do tipo "type". Usado para otimizar consultas.     |
| expected_creations_by_campaign | integer                              | Nullable                           | Registra a quantidade esperada de instâncias desse tipo a serem criadas durante uma campanha. Usado para análise de dados.   |
| expected_updates_by_campaign   | integer                              | Nullable                           | Registra a quantidade esperada de atualizações nesse registro durante uma campanha. Usado para análise de dados.             |
| expected_uses_by_campaign      | integer                              | Nullable                           | Registra a quantidade esperada de usos desse registro durante uma campanha. Usado para análise de dados.                     |
| expected_deletes_by_campaign   | integer                              | Nullable                           | Valor inteiro registrado no campo.                                                                                           |
| expected_overwrite_by_campaign | integer                              | Nullable                           | Registra a quantidade esperada de eventos de overwrite para esse registro durante uma campanha. Usado para análise de dados. |

## Relacionamentos

- `id_project` referencia [[mimic_projects]].
- `id_creator_user` referencia [[mimic_users]].
- `id_overrides_entity` referencia [[mimic_entities]].
