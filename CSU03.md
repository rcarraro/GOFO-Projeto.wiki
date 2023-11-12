|               | Caso de Uso   |
| ------------- | ------------- |
| ID do Caso de Uso | CSU03 |
| Nome do Caso de Uso | Cancelar Reserva |
| Atores       | Jogador |
| Descrição | **Como** jogador. **Gosto** de poder cancelar a reserva do playground. **Então** vou pedir para cancelar a reserva do playground, mas devo estar dentro do prazo do período de cancelamento.|
| Pré-Condição | O playground de reserva de jogadores no sistema |
| Pós Condição | O aplicativo deve cancelar a reserva e atualizar este slot para ser livre no sistema |
| Critério de Aceitação | **Dado** que o jogador pode cancelar a página de reserva e destruí-la ou cancelar sua favorito do time. **Quando** ele pressiona o botão de cancelar a reserva. **Então** o sistema removerá a reserva e fará com que esse slot seja disponível novamente |

## Cenários

### Cenário Normal

| Ação do Ator | Resposta do Sistema |
| - | - |
| 1. O jogador pede para cancelar sua reserva. | 2. O sistema permite que o jogador ou proprietário do playground para editar seu perfil. |
| 3. O jogador ou proprietário do playground, edite sua informações. | 4. O sistema altera o perfil deles com novos
dados.   | 
| 4. após o jogador ter mudado de perfil e aprovação do sistema. | 4. O sistema altera o status do playground
para disponível.   |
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

