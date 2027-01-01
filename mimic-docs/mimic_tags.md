

A tabela `mimic_tags` registra as tags do projeto. Tags são marcações que servem para categorizar entidades a nível de metadados ou como dados de controle em [[Rules/Rules|Rules]].

## Estrutura

| Nome da Coluna | Tipo    | Constraints              | Descrição                                     |
| -------------- | ------- | ------------------------ | --------------------------------------------- |
| id             | uuid    | PK                       | Identificador único do registro desta tabela. |
| id_project     | uuid    | FK -> [[mimic_projects]] | Projeto no qual a tag está.                   |
| name           | varchar | -                        | Nome da tag.                                  |

## Relacionamentos

- `id_project` referencia [[mimic_projects]].
