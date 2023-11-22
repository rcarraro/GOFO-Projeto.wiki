## Tabela de Cenário
| | | |
|-|-|-|
| Cenário 1 | Fluxo Principal |  |
| Cenário 2 | Fluxo Principal | Fluxo de Exceção |

## Tabela de Decisão
| ID | 1 | 2 |
| - | - | - |
| Place | válido | inválido |
| Size | válido | inválido |
| Available Slots | válido | inválido |
| Price per Hour | válido | inválido |
| Cancellation period | válido | inválido |
| Tecla | Submit request to admin | Submit request to admin |
| Pós Condição | Página de informação do playground | ERROR: dados inválidos |

## Tabela de Ação
| Ação | Cenário 1 | Cenário 2 |
|-|-|-|
| Notificar qual campo não foi preenchido | N | S |

## Fluxo de Teste
| | |
|-|-|
| Contador: | 001 |
| Criticidade: | Alta |
| Localização: | Aplicação |
| Objetos de Teste: | Operações referentes a adição de um playground. |
| Casos de Teste: | Testar a criação de um playground |
| Pré-Condição: | Ter uma conta criada com a permissão de "Playground owner" e estar logado. |
| Procedimento: | 1. Entrar na tela "Add Playground" > 2. Digite um valor para o "Place" > 3. Digite um valor para "Size" > 4. Insira valores para "Available Slots" > 5. Digite um valor para "Price per hour" > 6. Insira um valor para o "Cancellation period".  > 7. Clique em "Submit request to admin". |
| Resultado Esperado: | 1. O sistema irá salvar os dados digitados até a verificação final. > 2. Após ser enviado os dados, o sistema salvar os dados e enviar a solicitação para o administrador. |

| | |
|-|-|
| Contador: | 002 |
| Criticidade: | Média |
| Localização: | Aplicação |
| Objetos de Teste: | Operações referentes a adição de um playground. |
| Casos de Teste: | Testes a criação de um playgrpund com campos vazios. |
| Pré-Condição: | Ter uma conta criada com a permissão de "Playground owner" e estar logado.|
| Procedimento: | 1. Entrar na tela "Add Playground" > 2. Deixe todos os campos sem preencher. > 3. Clique em "Submit request to admin" |
| Resultado Esperado: | 1. O sistema irá enviar uma mensagem requisitando que o campo seja preenchido - "Please enter this field". |
