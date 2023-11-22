## Tabela de Cenário
| | | | |
|-|-|-|-|
| Cenário 1 | Fluxo Principal |  |  |
| Cenário 2 | Fluxo Principal | Fluxo de Exceção |  |
| Cenário 3 | Fluxo Principal | Fluxo de Exceção | Fluxo de Exceção |

## Tabela de Decisão
| ID | 1 | 2 | 3 |
| - | - | - | - |
| Playground Status | disponível | não disponível | disponível |
| Time Slot | disponível | não disponível | disponível |
| Emails | válido | válido | inválido |
| Tecla | Book | Book | Book |
| Pós Condição | Mensagem de sucesso | Error: Playground não disponível | ERROR: e-mails inválidos |

## Tabela de Ação
| Ação | Cenário 1 | Cenário 2 | Cenário 3 |
|-|-|-|-|
| Impedimento de reserva e recomendação de outro | N | S | N |
| Não envio dos emails | N | N | S |

## Fluxo de Teste
| | |
|-|-|
| Contador: | 001 |
| Criticidade: | Alta |
| Localização: | Aplicação|
| Objetos de Teste: | Operações referentes à reserva do playground |
| Casos de Teste: | Testar o funcionamento para reservar um playground disponível. |
| Pré-Condição: | Ter uma conta criada com a permissão de "Player", estar logado e estar na tela de "View Playground". |
| Procedimento: | 1. Entrar na tela "View Playground" de um playground disponível > 2. Escolher o tempo livre desejado. > 3. Convidar seu time por e-mail.|
| Resultado Esperado: | 1. O sistema vai verificar se o playground ainda está disponível no tempo escolhido. > 2. O sistema vai enviar um e-mail para eles com os detalhes do playground e do tempo escolhido.  |

| | |
|-|-|
| Contador: | 002 |
| Criticidade: | Alta |
| Localização: | Aplicação |
| Objetos de Teste: | Operações referentes à reserva do playground |
| Casos de Teste: | Testar o funcionamento para reservar um playground indisponível. |
| Pré-Condição: | Ter uma conta criada com a permissão de "Player", estar logado e estar na tela de "View Playground". |
| Procedimento: | 1. Entrar na tela "View Playground" de um playground indisponível |
| Resultado Esperado: | 1. O sistema irá se recusar a reservar o playground e irá oferecer outro. |

| | |
|-|-|
| Contador: | 003 |
| Criticidade: | Alta |
| Localização: | Aplicação |
| Objetos de Teste: | Operações referentes à reserva do playground |
| Casos de Teste: | Testar o funcionamento para reservar um playground disponível, porém com e-mails errados.. |
| Pré-Condição: | Ter uma conta criada com a permissão de "Player", estar logado e estar na tela de "View Playground". |
| Procedimento: | 1. Entrar na tela "View Playground" de um playground disponível > 2. Escolher o tempo livre desejado. > 3. Convidar seu time pelos e-mail errados.|
| Resultado Esperado: | 1. O sistema vai verificar se o playground ainda está disponível no tempo escolhido. > 2. O sistema se recusa a enviar o e-mail por eles estarem errados. |
