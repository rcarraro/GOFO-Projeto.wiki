| | | |
|-|-|-|
| Cenário 1 | Fluxo Principal |  |
| Cenário 2 | Fluxo Principal | Fluxo de Exceção |
| Cenário 3 | Fluxo Principal | Fluxo de Exceção |

| Decisão | Cenário 1 | Cenário 2 | Cenário 3 |
|-|-|-|
| Input errado | N | S | N |
| Dinheiro insuficiente | N | N | S |

| Ação | Cenário 1 | Cenário 2 | Cenário 3 |
|-|-|-|-|
| Notificar qual o input fornecido que está errado | N | S | N |
| Notificar que o dinheiro é insuficiente | N | N | S |

| | |
|-|-|
| Contador: | 001 |
| Criticidade: | Alta |
| Localização: | |
| Objetos de Teste: | Operações referentes a pagamento de um playground. |
| Casos de Teste: | Pagar o playground |
| Pré-Condição: | Ser registrado no aplicativo e ter um campo reservado |
| Procedimento: | 1. Fazer login > 2. Adicionar dinheiro para pagar o campo.|
| Resultado Esperado: | 1. O sistema aceita os dados e entra na tela do ewallet. > 2. Após adicionar o dinheiro, o sitema envia o dinheiro ao dono do campo. |

| | |
|-|-|
| Contador: | 002 |
| Criticidade: | Alta |
| Localização: | |
| Objetos de Teste: | Operações referentes a pagamento de um playground. |
| Casos de Teste: | Tentar entrar com id invalido |
| Pré-Condição: | |
| Procedimento: | 1. Escrever o Id invalido .|
| Resultado Esperado: | 1. O sistema enviará um aviso, mandando escrever id e senha novamente. |

| | |
|-|-|
| Contador: | 003 |
| Criticidade: | Alta |
| Localização: | |
| Objetos de Teste: | Operações referentes a pagamento de um playground. |
| Casos de Teste: | Tentar pagar sem dinheiro suficiente |
| Pré-Condição: | |
| Procedimento: | 1. Fazer login > 2. Adicionar dinheiro para pagar o campo.|
| Resultado Esperado: | 1. O sistema aceita os dados e entra na tela do ewallet. > 2. Após adicionar o dinheiro, o sistema recusa o dinheiro e pergunta se o usuário tem o dinheiro suficiente |