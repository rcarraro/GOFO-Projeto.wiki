## Tabela de Cenário
| | | |
|-|-|-|
| Cenário 1 | Fluxo Principal |  |
| Cenário 2 | Fluxo Principal | Fluxo de Exceção |

## Tabela de Decisão
| ID | 1 | 2 |
| - | - | - |
| Playground Name | válido | válido |
| Cancellation Period | válido | inválido |
| Booking Day | válido | válido |
| Tecla | Cancel Booking | Cancel Booking |
| Pós Condição | Cancela a reserva e atualiza o playground para "available" | ERROR: "The cancellation period has been expired" |

## Tabela de Ação
| Ação | Cenário 1 | Cenário 2 |
|-|-|-|
| Não permitir o cancelamento quando fora do período | N | S |

## Fluxo de Teste
| | |
|-|-|
| Contador: | 001 |
| Criticidade: | Alta |
| Localização: | Aplicação |
| Objetos de Teste: | Operações referentes ao cancelamento de uma reserva. |
| Casos de Teste: | Testar o cancelamento de uma reserva dentro do prazo de cancelamento. |
| Pré-Condição: | Possuir uma reserva dentro do prazo de cancelamento válido. |
| Procedimento: | 1. Entrar na tela "Cancel Booking" da reserva desejada > 2. Clique em "Cancel Booking". > 3. Edite as informações desejadas.|
| Resultado Esperado: | 1. O sistema permite a edição das informações caso esteja dentro do período de cancelamento. > 2. O sistema altera as informações com os novos dados. > 3. O sistema muda o status do playground para "available". |

| | |
|-|-|
| Contador: | 002 |
| Criticidade: | Alta |
| Localização: | Aplicação |
| Objetos de Teste: | Operações referentes ao cancelamento de uma reserva. |
| Casos de Teste: | Testar o cancelamento de uma reserva fora do prazo de cancelamento. |
| Pré-Condição: | Possuir uma reserva fora do prazo de cancelamento válido. |
| Procedimento: | 1. Entrar na tela "Cancel Booking" da reserva desejada > 2. Clique em "Cancel Booking". |
| Resultado Esperado: | 1. O sistema irá validar se o período de cancelamento ainda é válido. > 2. O sistema não consegue cancelar nem atualizar. |
