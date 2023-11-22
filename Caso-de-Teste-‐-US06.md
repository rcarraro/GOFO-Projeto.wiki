## Tabela de Cenário
| | | |
|-|-|-|
| Cenário 1 | Fluxo Principal |  |
| Cenário 2 | Fluxo Principal | Fluxo de Exceção |

## Tabela de Decisão
| ID | 1 | 2 |
| - | - | - |
| Search | válido | válido |
| Near info. | Perto | Longe |
| Cancellation period | válido | válido |
| Tecla | Search | Search |
| Pós Condição | Mostrar playgrounds perto | ERROR: Nenhum playground perto encontrado. |

## Tabela de Ação
| Ação | Cenário 1 | Cenário 2 |
|-|-|-|
| Notificar todos playgrounds do banco de dados | N | S |

## Fluxo de Teste
| | |
|-|-|
| Contador: | 001 |
| Criticidade: | Média |
| Localização: | Aplicação |
| Objetos de Teste: | Operações referentes a busca de playground. |
| Casos de Teste: | Buscar playgrounds próximos |
| Pré-Condição: | Ter uma conta criada com a permissão de "Player", estar logado e existirem playgrounds perto cadastrados e disponíveis. |
| Procedimento: | 1. Entrar na tela "View Playground"  >  2. Digitar o playground na busca. > 3. Clicar em "Search". |
| Resultado Esperado: | 1. O sistema mostra os playgrounds próximos referente a busca.  |

| | |
|-|-|
| Contador: | 002 |
| Criticidade: | Média |
| Localização: | Aplicação |
| Objetos de Teste: | Operações referentes a busca de playground. |
| Casos de Teste: | Buscar playgrounds caso não haja playground próximos |
| Pré-Condição: | Ter uma conta criada com a permissão de "Player", estar logado e existirem playgrounds cadastrados e disponíveis. |
| Procedimento: | 1. Entrar na tela "View Playground"  >  2. Digitar o playground na busca. > 3. Clicar em "Search". |
| Resultado Esperado: | 1. O sistema não encontra playgrounds próximos referente a busca > 3. O sistema envia todos os playgrounds disponíveis para o usuário. |  

