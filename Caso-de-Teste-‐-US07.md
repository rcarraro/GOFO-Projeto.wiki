| | | |
|-|-|-|
| Cenário 1 | Fluxo Principal |  |
| Cenário 2 | Fluxo Principal | Fluxo de Exceção |

| Decisão | Cenário 1 | Cenário 2 |
|-|-|-|
| Admin não consegue resolver o problema | N | S |

| Ação | Cenário 1 | Cenário 2 |
|-|-|-|
| Notificar que o problema não foi resolvido e deletar o playground | N | S |

| | |
|-|-|
| Contador: | 001 |
| Criticidade: | Baixa |
| Localização: | |
| Objetos de Teste: | Operações referentes a reportar problemas. |
| Casos de Teste: | Reportar um problema que seja resolvível |
| Pré-Condição: | - |
| Procedimento: | 1. Entrar na tela "Playground Reporting" > 2. Clique no "Enter Your Problem Here". > 3. Digite o problema. > 4.Envie o problema.|
| Resultado Esperado: | 1. O sistema vê o problema. > 2. O sistema envia o problema para o admin. > 3. O admin resolve o problema > 4. O sistema re-ativa o playground e avisa o usuário. |

| | |
|-|-|
| Contador: | 002 |
| Criticidade: | Baixa |
| Localização: | |
| Objetos de Teste: | Operações referentes a reportar problemas.  |
| Casos de Teste: | Reportar um problema que não seja resolvível |
| Pré-Condição: | - |
| Procedimento: | 1. Entrar na tela "Playground Reporting" > 2. Clique no "Enter Your Problem Here". > 3. Digite o problema. > 4.Envie o problema.|
| Resultado Esperado: | 1. O sistema vê o problema. > 2. O sistema envia o problema para o admin. > 3. O admin resolve o problema > 4. O sistema deleta o playground e avisa o usuário. |