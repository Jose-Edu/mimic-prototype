

A tabela `mimic_entity_attribute_entries` registra o valor atual de um atributo de uma entidade. Cada relacionamento pode ter mais de uma entrada, dependendo da estrutura.

## Estrutura

| Nome da Coluna      | Tipo | Constraints                           | Descrição                                                    |
| ------------------- | ---- | ------------------------------------- | ------------------------------------------------------------ |
| id_entity_attribute | uuid | PK, FK -> [[mimic_entity_attribute]]  | Refêrencia ao relacionamento no qual essa entrada se aplica. |
| id_attribute_entry  | uuid | PK, FK -> [[mimic_attribute_entries]] | Referência ao valor atribuído.                               |

