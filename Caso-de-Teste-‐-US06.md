| | | |
|-|-|-|
| Cenário 1 | Fluxo Principal |  |
| Cenário 2 | Fluxo Principal | Fluxo de Exceção |

| Decisão | Cenário 1 | Cenário 2 |
|-|-|-|
| Sem playgrounds perto | N | S |

| Ação | Cenário 1 | Cenário 2 |
|-|-|-|
| Notificar todos playgrounds do banco de dados | N | S |

| | |
|-|-|
| Contador: | 001 |
| Criticidade: | Média |
| Localização: | |
| Objetos de Teste: | Operações referentes a busca de playground. |
| Casos de Teste: | Buscar playgrounds próximos |
| Pré-Condição: | - |
| Procedimento: | 1. Entrar na tela "View Playground"  >  2. Digitar o playground na busca.|
| Resultado Esperado: | 1. O sistema mostra os playground próximos referente a busca.  |

| | |
|-|-|
| Contador: | 002 |
| Criticidade: | Média |
| Localização: | |
| Objetos de Teste: | Operações referentes a busca de playground. |
| Casos de Teste: | Buscar playgrounds caso não haja playground próximos |
| Pré-Condição: | - |
| Procedimento: | 1. Entrar na tela "View Playground"  >  2. Digitar o playground na busca.|
| Resultado Esperado: | 1. O sistema percebe que não tem playgrounds próximos referente  a busca > 3.O sistema envia todos os playgrounds para o usuário. |  |

