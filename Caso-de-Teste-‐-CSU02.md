Caso de Teste - CSU01


| | | |
|-|-|-|
| Cenário 1 | Fluxo Principal |  |
| Cenário 2 | Fluxo Principal | Fluxo de Exceção |

| Decisão | Cenário 1 | Cenário 2 |
|-|-|-|
| Input errado | N | S |

| Ação | Cenário 1 | Cenário 2 |
|-|-|-|
| Notificar qual o input fornecido que está errado | N | S |

| | |
|-|-|
| Contador: | 001 |
| Criticidade: | |
| Localização: | |
| Objetos de Teste: | |
| Casos de Teste: | |
| Pré-Condição: | - |
| Procedimento: | 1. Entrar na tela "Add Playground" > 2. Digite um valor para o "Place" > 3. Digite um valor para "Size" > 4. Insira valores para "Available Slots" > 5. Digite um valor para "Price per hour" > 6. Insira um valor para o "Cancellation period".  > 7. Clique em "Submit request to admin". |
| Resultado Esperado: | 1. O sistema irá salvar os dados digitados até a verificação final. > 2. Após ser enviado os dados, o sistema salvar os dados e enviar a solicitação para o administrador. |

| | |
|-|-|
| Contador: | 002 |
| Criticidade: | |
| Localização: | |
| Objetos de Teste: | |
| Casos de Teste: | Testes a criação de um usuário com dados inválidos. |
| Pré-Condição: | - |
| Procedimento: | 1. Entrar na tela "Add Playground" > 2. Deixe todos os campos sem preencher. > 3. Clique em "Submit request to admin" |
| Resultado Esperado: | 1. O sistema irá enviar uma mensagem requisitando que o campo seja preenchido - "Please enter this field". |
