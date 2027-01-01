

A tabela `mimic_game_states` armazena os possíveis estados do jogo do sistema. Ex: Roleplay, Combate, Exploração e etc. os estados de jogo são usados como forma de categorizar as diferentes formas que as regras do sistema são aplicadas, sendo um critério muito útil para se usar como controle de fluxo nas [[Rules]]. As regras de definição dos turnos dos [[Eventos Mimic]] são definidas e variam pelo game state.

## Estrutura

| Nome da Coluna | Tipo                                                                                                                               | Constraints                  | Descrição                                     |
| -------------- | ---------------------------------------------------------------------------------------------------------------------------------- | ---------------------------- | --------------------------------------------- |
| id             | uuid                                                                                                                               | PK, FK -> [[mimic_entities]] | Identificador único do registro desta tabela. |
| name           | varchar                                                                                                                            | -                            | Nome do estado de jogo.                       |
| category_fit   | enum("total", "partial")                                                                                                           | -                            | Categoria ou valor permitido para este campo. |
| category       | enum("other", "default", "open_roleplay", "tatical_combat", "narrative_combat", "negotiation", "puzzle", "gimmick", "exploration") | -                            | Categoria ou valor permitido para este campo. |

## Relacionamentos

- `id` referencia [[mimic_entities]].
