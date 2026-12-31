
A tabela `mimic_tests` organiza os testes do sistema, testes, a nível de Mimic, são formulas que relacionam valores aleatórios à atributos e outros valores, sendo um critério muito comum em diversos sistemas.
A montagem de sua regra, por padrão, só soma todos os valores, podendo ser sobreescrista por uma regra arbitrária de composição. Também é possível determinar regras para sucesso e falha e sucessos e falhas críticas.

## Estrutura

| Nome da Coluna                      | Tipo    | Constraints                     | Descrição                                               |
| ----------------------------------- | ------- | ------------------------------- | ------------------------------------------------------- |
| id                                  | uuid    | PK, FK -> [[mimic_entities]]    | Identificador único do registro desta tabela.           |
| name                                | varchar | -                               | Nome do teste.                                          |
| id_test_type                        | uuid    | FK -> [[mimic_test_types]]      | Referência ao tipo desse teste.                         |
| id_final_value_rule                 | uuid    | FK -> [[mimic_rules]], nullable | Referência à regra de montagem personalizada. Opcional. |
| id_success_validation_rule          | uuid    | FK -> [[mimic_rules]], nullable | Referência à regra de sucesso. Opcional.                |
| id_fail_validation_rule             | uuid    | FK -> [[mimic_rules]], nullable | Referência à regra de falha. Opcional.                  |
| id_critical_success_validation_rule | uuid    | FK -> [[mimic_rules]], nullable | Referência à regra de sucesso crítico. Opcional.        |
| id_critical_fail_validation_rule    | uuid    | FK -> [[mimic_rules]], nullable | Referência à regra de falha crítica. Opcional.          |


