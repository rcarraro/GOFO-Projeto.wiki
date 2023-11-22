## Tabela de Cenário
| | | |
|-|-|-|
| Cenário 1 | Fluxo Principal |  |
| Cenário 2 | Fluxo Principal | Fluxo de Exceção |

## Tabela de Decisão
| ID | 1 | 2 |
| - | - | - |
| User ID | válido | inválido |
| User Book ID | válido | válido |
| System respond selected player reply | Yes | No |
| Tecla | Add to Team | Add to Team |
| Pós Condição | Mensagem de sucesso | Erro: Envio da resposta |

## Tabela de Ação
| Ação | Cenário 1 | Cenário 2 |
|-|-|-|
| Sistema não manda a resposta do jogador no email para o lider | N | S |

## Fluxo de Teste
| | |
|-|-|
| Contador: | 001 |
| Criticidade: | Média |
| Localização: | |
| Objetos de Teste: | Operações referentes a criação de times. |
| Casos de Teste: | Adicionar um player ao time e sucesso no envio do replay|
| Pré-Condição: | Existir um time e estar na tela "Manage Team". |
| Procedimento: | 1. Entrar na tela "Manage Team" > 2. Adicionar um player ao time. > 3. Clicar "Add to Team"|
| Resultado Esperado: | 1. O sistema envia email ao player. > 2. O sistema adiciona o player ao time. > 3. O sistema envia a resposta do jogador no e-mail do lider do time. |

| | |
|-|-|
| Contador: | 002 |
| Criticidade: | Baixa |
| Localização: | Aplicação |
| Objetos de Teste: | Operações referentes a criação de times. |
| Casos de Teste: | Adicionar um player ao time e falha no envio de replay |
| Pré-Condição: | Existir um time e estar na tela "Manage Team". |
| Procedimento: | 1. Entrar na tela "Manage Team" > 2. Adicionar um player ao time. > 3. Clicar "Add to Team"|
| Resultado Esperado: | 1. O sistema envia email ao player. > 2. O sistema adiciona o player ao time. > 3. O sistema não envia a resposta do jogador no e-mail do lider do time. |