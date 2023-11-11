|               | Caso de Uso   |
| ------------- | ------------- |
| ID do Caso de Uso | CSU02 |
| Nome do Caso de Uso | Inscrição para o Playground |
| Atores       | Dono do Playground |
| Descrição | **Como** proprietário de um playground. **Gosto** de poder inserir as informações do meu playground para adicioná-lo no aplicativo. **Então** adicionarei informações do meu playground como nome, localização, tamanho, horários disponíveis, preço por hora e período de cancelamento.|
| Pré-Condição | Informação do usuário para registar no sistema |
| Pós Condição | Página de informações do Playground |
| Critério de Aceitação | **Dado** o proprietário do playground na página de criação do playground. **Quando** ele preenche o “local” e “horários disponíveis” e “preço por hora” e outros campos e clica no botão Enviar solicitação ao administrador. **Em seguida**, o sistema enviará uma solicitação ao administrador e criará um playground |

## Cenários

### Cenário Normal

| Ação do Ator | Resposta do Sistema |
| - | - |
| 1. Digite o local.                                 | 2. O sistema salva os dados até a verificação. |
| 3. Digite o tamanho.                               | 4. Sistema salve os dados até a verificação.   | 
| 5. Insira os horários disponíveis.                 | 6- Sistema salve os dados até a verificação.   |
| 7. Insira o preço por hora.                        | 8. Sistema salva os dados até a verificação.   |
| 9. Insira o período de cancelamento.               | 10. Sistema salve os dados até a verificação.  |
| 11. Clique em enviar solicitação ao administrador. | 11.Sistema salva os dados e cria playground.   |

### Exceção Cenário 

| Ação do Ator | Resposta do Sistema |
| - | - |
| 1. O usuário não insere um campo nos campos de entrada.  | 2. O sistema envia mensagem, por favor insira este campo.  |

## Desing de Tela

### Tela: Adicionar playground #1 
![image](https://github.com/rcarraro/GOFO-Projeto/blob/master/Gofo%20UI%20design/Add%20Playground%20Page.png)

## Dicionário dos Dados

| Label do Elemento | Tipo/Tamanho | Validação dos Dados / Regra de Negócio |
| - | - | - |
| Nome Playground   | String/50   | Cheque arquivado tem String ou não.                             |
| Telefone          | Integer/50  | O cheque arquivado contém números ou outro tipo.                | 
| Localização       | String/100  | Cheque arquivado tem valor ou não.                              |
| Tamanho           | Integer/10  | Verifique o tipo de tamanho.                                    |
| Horas Disponíveis | Integer/200 | Verifique se o horário disponível deve ser (dd/mm/aa) formatar. |
| Preço por Hora    | Integer/12  | Cheque arquivado contém números ou não.                         |

