A tabela `mimic_turns` registra os dados relacionados a turns.

## Estrutura

| Nome da Coluna | Tipo    | Constraints                  | Descrição                                                     |
| -------------- | ------- | ---------------------------- | ------------------------------------------------------------- |
| id             | uuid    | PK, FK -> [[mimic_entities]] | Identificador único do registro desta tabela.                 |
| id_turn_type   | uuid    | FK -> [[mimic_turn_types]]   | Referência ao registro relacionado em [[mimic_turn_types]].   |
| id_sheet_group | uuid    | FK -> [[mimic_sheet_groups]] | Referência ao registro relacionado em [[mimic_sheet_groups]]. |
| is_active      | boolean | Nullable, Default: true      | Indicador booleano do campo.                                  |

## Relacionamentos

- `id` referencia [[mimic_entities]].
- `id_turn_type` referencia [[mimic_turn_types]].
- `id_sheet_group` referencia [[mimic_sheet_groups]].
