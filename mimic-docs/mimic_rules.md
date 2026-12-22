
A tabela `mimic_rules` armazena as [[Rules/Rules|Rules]] usadas no sistema, sendo as estruturas lógicas do sistema.

## Estrutura

| Nome da Coluna        | Tipo                                                            | Constraints                     | Descrição                                                                                                    |
| --------------------- | --------------------------------------------------------------- | ------------------------------- | ------------------------------------------------------------------------------------------------------------ |
| id                    | uuid                                                            | PK, FK -> [[mimic_entities]]    | Identificador único do registro desta tabela.                                                                |
| name                  | varchar                                                         | -                               | Nome da rule.                                                                                                |
| type                  | enum("math", "validation", "action", "relationship", "trigger") | -                               | Tipo da rule.                                                                                                |
| id_trigger_rule       | uuid                                                            | nullable, FK -> [[mimic_rules]] | Regra de trigger que chamará essa regra, se null, a regra só será chamada manualmente.                       |
| rule                  | jsonb                                                           | Nullable                        | AST em json com a lógica estruturada. Pode ser omitida dependendo do tipo de rule.                           |
| relationship_strategy | enum("manual", "by_name", "by_name_map")                        | Nullable                        | Forma de mapeamento de relação para as rules do tipo "relationship". Não se aplica em rules de outros tipos. |
| trigger_strategy      | enum("before", "after", "overwrite")                            | Nullable                        | Momento de ativação para rules do tipo "trigger". Não se aplica em rules de outros tipos.                    |

