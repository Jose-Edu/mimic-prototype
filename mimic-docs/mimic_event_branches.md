

A tabela `mimic_event_branches` registra as ramificações de eventos que são usadas como parte do sistema de rollback.

## Estrutura

| Nome da Coluna | Tipo | Constraints                          | Descrição                                                          |
| -------------- | ---- | ------------------------------------ | ------------------------------------------------------------------ |
| id             | uuid | PK                                   | Identificador único da tabela.                                     |
| id_event_start | uuid | FK -> [[mimic_event_logs]]           | Evento de início da ramificação.                                   |
| id_event_end   | uuid | FK -> [[mimic_event_logs]], Nullable | Evento final da ramificação, preenchido ao encerrar a ramificação. |


