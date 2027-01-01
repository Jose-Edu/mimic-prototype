

A tabela `mimic_migrations` registra mudanças estruturais de dados de um projeto de RPG. Não confundir com mudança do schema do banco em si, o Mimic não muda o schema automaticamente. Serve para registrar mudanças de dados do projeto, como alterar um bônus de atributo em uma classe.

## Estrutura

| Nome da Coluna      | Tipo      | Constraints              | Descrição                                                                     |
| ------------------- | --------- | ------------------------ | ----------------------------------------------------------------------------- |
| id                  | uuid      | PK                       | Identificador único do registro desta tabela.                                 |
| id_project          | uuid      | FK -> [[mimic_projects]] | Projeto que está sendo atualizado.                                            |
| mimic_version       | varchar   | -                        | Versão do mimic usada. Ex: '1.0.0'.                                           |
| created_at          | timestamp | -                        | Momento de criação da migration.                                              |
| updated_at          | timestamp | -                        | Momento de atualização da migration.                                          |
| migration_name      | varchar   | -                        | nome da migration, igual ao nome do arquivo sem a extensão.                   |
| resolved            | boolean   | Nullable, Default: false | Flag booleana que indica se a migration já rodou.                             |
| new_project_version | varchar   | Nullable                 | Atualização para o campo version do [[mimic_projects]], se null, não atualiza. |

## Relacionamentos

- `id_project` referencia [[mimic_projects]].
