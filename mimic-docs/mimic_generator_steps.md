

A tabela `mimic_generator_steps` registra os passos dos [[mimic_generators]]. Passos de um gerador são usados para medir a geração da ficha quanto a progresso pós criação. Exemplo: Subir de nível, avançar numa perícia e etc.

## Estrutura

| Nome da Coluna         | Tipo    | Constraints                          | Descrição                                              |
| ---------------------- | ------- | ------------------------------------ | ------------------------------------------------------ |
| id                     | uuid    | PK, FK -> [[mimic_entities]]         | Identificador único do registro desta tabela.          |
| id_generator           | uuid    | FK -> [[mimic_generators]]           | Referência ao gerador pai.                             |
| id_generator_type_step | uuid    | FK -> [[mimic_generator_type_steps]] | Tipo de passo de gerador aplicado.                     |
| id_trigger_rule        | uuid    | Nullable, FK -> [[mimic_rules]]      | Referência ao registro relacionado em [[mimic_rules]]. |
| name                   | varchar | -                                    | Nome do generator step.                                |

## Relacionamentos

- `id` referencia [[mimic_entities]].
- `id_generator` referencia [[mimic_generators]].
- `id_generator_type_step` referencia [[mimic_generator_type_steps]].
- `id_trigger_rule` referencia [[mimic_rules]].
