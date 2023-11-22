## Tabela de Cenário
| | | | |
|-|-|-|-|
| Cenário 1 | Fluxo Principal |  |  |
| Cenário 2 | Fluxo Principal | Fluxo de Exceção |  |
| Cenário 3 | Fluxo Principal | Fluxo de Exceção | Fluxo de Exceção |

## Tabela de Decisão
| ID | 1 | 2 | 3 |
| - | - | - | - |
| User Id | válido | inválido | válido |
| Password | válido | inválido | válido |
| Money | suficiente | suficiente | insuficiente |
| Tecla | Transfer Money | Transfer Money | Transfer Money |
| Pós Condição | Mensagem de sucesso | Error: "ID" inválido e "Password" inválida | ERROR: Dinheiro não é suficiente |

## Tabela de Ação
| Ação | Cenário 1 | Cenário 2 | Cenário 3 |
|-|-|-|-|
| Notificar qual o input fornecido que está errado | N | S | N |
| Notificar que o dinheiro é insuficiente | N | N | S |

## Fluxo de Teste
| | |
|-|-|
| Contador: | 001 |
| Criticidade: | Alta |
| Localização: | Aplicação |
| Objetos de Teste: | Operações referentes a pagamento de um playground. |
| Casos de Teste: | Pagar o playground |
| Pré-Condição: | Ser registrado como "Player", ter um agendamento, possuir um caldo maior ou igual ao valor do agendamento e estar na página "Ewallet" |
| Procedimento: | 1. Preencher o ID válido > 2. Preencher a senha válida > 3. Clicar no botão "Transfer Money" para realizar a transferência. |
| Resultado Esperado: | 1. O sistema aceita os dados e entra na tela do ewallet. > 2. Após adicionar o dinheiro, o sistema envia o dinheiro ao dono do campo. |

| | |
|-|-|
| Contador: | 002 |
| Criticidade: | Alta |
| Localização: | Aplicação |
| Objetos de Teste: | Operações referentes a pagamento de um playground. |
| Casos de Teste: | Tentar entrar com id invalido |
| Pré-Condição: | Ser registrado como "Player", ter um agendamento e estar na página "Ewallet" |
| Procedimento: | 1. Escrever o ID e/ou Password inválido .|
| Resultado Esperado: | 1. O sistema enviará um aviso, mandando escrever id e senha novamente. |

| | |
|-|-|
| Contador: | 003 |
| Criticidade: | Alta |
| Localização: | Aplicação |
| Objetos de Teste: | Operações referentes a pagamento de um playground. |
| Casos de Teste: | Tentar pagar sem dinheiro suficiente |
| Pré-Condição: | Ser registrado como "Player", ter um agendamento, possuir um caldo menor ao valor do agendamento e estar na página "Ewallet" |
| Procedimento: | 1. Preencher o ID válido > 2. Preencher a senha válida > 3. Clicar no botão "Transfer Money" para realizar a transferência. |
| Resultado Esperado: | 1. O sistema aceita os dados e entra na tela do ewallet. > 2. Após adicionar o dinheiro, o sistema recusa o dinheiro e avisa o usuário que ele precisa ter dinheiro suficiente para reservar o playground. |