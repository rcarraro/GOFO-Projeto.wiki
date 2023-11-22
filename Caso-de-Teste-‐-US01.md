## Tabela de Cenário
| | | |
|-|-|-|
| Cenário 1 | Fluxo Principal |  |
| Cenário 2 | Fluxo Principal | Fluxo de Exceção |

## Tabela de Decisão
| ID | 1 | 2 |
| - | - | - |
| Name | válido | inválido |
| Email | válido | inválido |
| Password | válido | válido |
| Phone Number | válido | válido  |
| Location | válido | válido |
| Tecla | Submit | Submit |
| Pós Condição | Página perfil do usuário | ERROR: dados inválidos |

## Tabela de Ação
| Ação | Cenário 1 | Cenário 2 |
|-|-|-|
| Notificar qual o input fornecido que está errado | N | S |

## Fluxo de Teste

| | |
|-|-|
| Contador: | 001 |
| Criticidade: | Alta |
| Localização: | Aplicação |
| Objetos de Teste: | Operações referentes a criação de usuário. |
| Casos de Teste: | Testar a criação de um usuário.|
| Pré-Condição: | - |
| Procedimento: | 1. Entrar na tela "Signup" > 2. Digite um valor válido para campo "Username" > 3. Digite um valor válido para campo "E-mail" > 4. Digite um valor válido para campo "Password" > 5. Digite um valor válido para o campo "Phone Number" > 6. Digite um valor válido para sua localização. > 7. Clique em "Submit" |
| Resultado Esperado: | 1. O sistema irá salvar os dados digitados até a verificação final. > 2. Após ser enviado os dados, o sistema salvar os dados e cadastrar o usuário. |

| | |
|-|-|
| Contador: | 002 |
| Criticidade: | Alta |
| Localização: | Aplicação |
| Objetos de Teste: | Operações referentes a criação de usuário. |
| Casos de Teste: | Testar a criação de um usuário com dados inválidos. |
| Pré-Condição: | - |
| Procedimento: | 1. Entrar na tela "Signup" > 2. Digite um valor inválido para campo "Username" > 3. Digite um valor inválido para campo "E-mail" > 4. Digite um valor inválido para campo "Password" > 5. Digite um valor inválido para o campo "Phone Number" > 6. Digite um valor inválido para sua localização. > 7. Clique em "Submit" |
| Resultado Esperado: | 1. O sistema irá salvar os dados digitados até a verificação final. > 2. Após ser enviado os dados, o sistema irá se recusar salvar os dados inválidos. |

