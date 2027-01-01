

A tabela `mimic_maps` representa os mapas usados pelo Mimic. O sistema de cordenadas ABC é uma forma genérica de se refirir aos 2 possíveis formatos de mapeamento:
- XYZ: Segue um plano carteziano comum. A = X, B = Y, C = Z
- QRS: Mapeamento de coordenadas hexagonais. A = Q, B = R, C = S

## Estrutura

| Nome da Coluna | Tipo               | Constraints                  | Descrição                                                            |
| -------------- | ------------------ | ---------------------------- | -------------------------------------------------------------------- |
| id             | uuid               | PK, FK -> [[mimic_entities]] | Identificador único do registro desta tabela.                        |
| id_map_type    | uuid               | FK -> [[mimic_map_types]]    | Referência ao registro relacionado em [[mimic_map_types]].           |
| name           | varchar            | Nullable                     | Nome do mapa.                                                        |
| size_a         | integer            | Nullable                     | Tamanho do mapa no eixo A.                                           |
| size_b         | integer            | Nullable                     | Tamanho do mapa no eixo B.                                           |
| size_c         | integer            | Nullable                     | Tamanho do mapa no eixo C.                                           |
| map_project    | enum("xyz", "qrs") | Nullable                     | Categoria ou valor permitido para este campo.                        |
| multi_map      | boolean            | Nullable                     | Define se usa as conexões multi mapas definidas em [[mimic_map_map]] |

## Relacionamentos

- `id` referencia [[mimic_entities]].
- `id_map_type` referencia [[mimic_map_types]].
