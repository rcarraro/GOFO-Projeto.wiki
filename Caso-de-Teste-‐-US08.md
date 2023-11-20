| | | |
|-|-|-|
| Cenário 1 | Fluxo Principal |  |
| Cenário 2 | Fluxo Principal | Fluxo de Exceção |

| Decisão | Cenário 1 | Cenário 2 |
|-|-|-|
| Sistema não responde o replay | N | S |

| Ação | Cenário 1 | Cenário 2 |
|-|-|-|
| Sistema não manda replay do email para o lider | N | S |

| | |
|-|-|
| Contador: | 001 |
| Criticidade: | Média |
| Localização: | |
| Objetos de Teste: | Operações referentes a criação de times. |
| Casos de Teste: | Adicionar um player ao time |
| Pré-Condição: | - |
| Procedimento: | 1. Entrar na tela "Manage Team" > 2. Adicionar um player ao time.|
| Resultado Esperado: | 1. O sistema envia email ao player. > 2. O sistema adiciona o player ao time. > 3. O sistema envia e-mail ao lider do time. |