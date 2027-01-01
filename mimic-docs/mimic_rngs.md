

A tabela `mimic_rngs` organiza os geradores de aletoriedade do sistema, mais comumente usada para registrar os dados que o sistema usa.

Os valores usados pelo Mimic ficam no final_values, mas a tabela também registra o método por trás da escolha dos valores possíveis. Os valores são gerados a partir de um sequência que pode ter valores filtrados ou pulados. Também é possível deixar os campos null e definir os final_values arbitrariamente, tendo mais liberdade, mas perdendo informação do sistema.

## Estrutura

| Nome da Coluna                 | Tipo                                     | Constraints                          | Descrição                                                                        |
| ------------------------------ | ---------------------------------------- | ------------------------------------ | -------------------------------------------------------------------------------- |
| id                             | uuid                                     | PK, FK -> [[mimic_entities]]         | Identificador único do registro desta tabela.                                    |
| name                           | varchar                                  | -                                    | Nome do gerador.                                                                 |
| id_filter_rule                 | uuid                                     | Nullable, FK -> [[mimic_rules]]      | Regra booleana que filtra quais valores da sequência entrarão nos valores final. |
| expected_value                 | integer                                  | Nullable                             | Valor médio esperado, usado para analise de dados.                               |
| num_start                      | integer                                  | Nullable                             | Valor inicial da sequência.                                                      |
| num_end                        | integer                                  | Nullable                             | Valor final da sequência.                                                        |
| num_step                       | integer                                  | Nullable                             | Passo usado pela sequência.                                                      |
| final_values                   | integer                                  | -                                    | Valores possíveis de serem retornados.                                           |
| type                           | enum("other", "dice", "deck", "spinner") | -                                    | Qual a origem de aletoriedade é usada na vida real.                              |
| id_list_mapping_attribute      | uuid                                     | Nullable, FK -> [[mimic_attributes]] | Referência ao registro relacionado em [[mimic_attributes]].                      |
| attribute_entries_origin_table | varchar                                  | Nullable                             | Valor textual registrado no campo.                                               |

## Relacionamentos

- `id` referencia [[mimic_entities]].
- `id_filter_rule` referencia [[mimic_rules]].
- `id_list_mapping_attribute` referencia [[mimic_attributes]].
