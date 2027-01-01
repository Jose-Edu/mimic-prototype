

A tabela `mimic_description_variant_types` define os tipos de variantes de descrições usadas no projeto, ex: idioma, tamanho de descrição etc.

## Estrutura

| Nome da Coluna | Tipo                                               | Constraints              | Descrição                                          |
| -------------- | -------------------------------------------------- | ------------------------ | -------------------------------------------------- |
| id             | uuid                                               | PK                       | Identificador único do registro desta tabela.      |
| id_project     | uuid                                               | FK -> [[mimic_projects]] | Referência ao projeto ao qual o registro pertence. |
| category       | enum("other", "idiom", "style", "size", "context") | -                        | Categoria ou valor permitido para este campo.      |
| name           | varchar                                            | -                        | Nome do tipo.                                      |

## Relacionamentos

- `id_project` referencia [[mimic_projects]].
