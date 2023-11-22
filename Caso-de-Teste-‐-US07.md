## Tabela de Cenário
| | | |
|-|-|-|
| Cenário 1 | Fluxo Principal |  |
| Cenário 2 | Fluxo Principal | Fluxo de Exceção |

## Tabela de Decisão
| ID | 1 | 2 |
| - | - | - |
| User ID | válido | inválido |
| Report | válido | inválido |
| Admin solve | Yes | inválido |
| Tecla | Send | Send |
| Pós Condição | Mensagem de Sucesso | Problema não solucionado |

## Tabela de Ação
| Ação | Cenário 1 | Cenário 2 |
|-|-|-|
| Notificar que o problema não foi resolvido e possibilidade para deletar o playground | N | S |

## Fluxo de Teste
| | |
|-|-|
| Contador: | 001 |
| Criticidade: | Baixa |
| Localização: | Aplicação |
| Objetos de Teste: | Operações referentes a reportar problemas. |
| Casos de Teste: | Reportar um problema que seja resolvível |
| Pré-Condição: | Existir um erro notado e estar na tela "Playground Reporting". |
| Procedimento: | 1. Entrar na tela "Playground Reporting" > 2. Clique no "Enter Your Problem Here". > 3. Digite o problema. > 4. Clicar em "Send".|
| Resultado Esperado: | 1. O sistema vê o problema. > 2. O sistema envia o problema para o admin. > 3. O admin resolve o problema > 4. O admin re-ativa o playground e avisa o usuário. |

| | |
|-|-|
| Contador: | 002 |
| Criticidade: | Baixa |
| Localização: | Aplicação |
| Objetos de Teste: | Operações referentes a reportar problemas.  |
| Casos de Teste: | Reportar um problema que não seja resolvível |
| Pré-Condição: | Existir um erro notado e estar na tela "Playground Reporting". |
| Procedimento: | 1. Entrar na tela "Playground Reporting" > 2. Clique no "Enter Your Problem Here". > 3. Digite o problema. > 4. Envie o problema.|
| Resultado Esperado: | 1. O sistema vê o problema. > 2. O sistema envia o problema para o admin. > 3. O admin resolve o problema > 4. O sistema deleta o playground e avisa o usuário. |