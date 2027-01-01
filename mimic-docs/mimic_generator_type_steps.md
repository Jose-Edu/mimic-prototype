
A tabela `mimic_generator_type_steps` registra o tipo de passo de um tipo de gerador. Passos de um gerador são usados para medir a geração da ficha quanto a progresso pós criação. Exemplo: Subir de nível, avançar numa perícia e etc. Servem como categorização dos passos.

## Estrutura

| Nome da Coluna          | Tipo                                                                   | Constraints                     | Descrição                                              |
| ----------------------- | ---------------------------------------------------------------------- | ------------------------------- | ------------------------------------------------------ |
| id                      | uuid                                                                   | PK, FK -> [[mimic_entities]]    | Identificador único do registro desta tabela.          |
| id_generator_type       | uuid                                                                   | FK -> [[mimic_generator_types]] | Tipo de gerador pai.                                   |
| category                | enum("other", "level", "creation_step", "evolution", "specialization") | Nullable                        | Categoria ou valor permitido para este campo.          |
| id_default_trigger_rule | uuid                                                                   | Nullable, FK -> [[mimic_rules]] | Referência ao registro relacionado em [[mimic_rules]]. |
| name                    | varchar                                                                | -                               | Nome do tipo de gerador.                               |

## Relacionamentos

- `id` referencia [[mimic_entities]].
- `id_generator_type` referencia [[mimic_generator_types]].
- `id_default_trigger_rule` referencia [[mimic_rules]].
