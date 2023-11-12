|               | Caso de Uso   |
| ------------- | ------------- |
| ID do Caso de Uso | CSU04 |
| Nome do Caso de Uso | Reserva |
| Atores       | Jogador |
| Descrição | **Como** jogador. **Gosto** de poder reservar o playground **Então** vou escolher o playground disponível e o horário livre que está gratuito no sistema e o status está disponível, e convidarei minha equipe por e-mail.|
| Pré-Condição | Após o jogador ter se registrado. |
| Pós Condição | O aplicativo deve cancelar a reserva e atualizar este slot para ser livre no sistema |
| Critério de Aceitação | **Dado** que o jogador pode cancelar a página de reserva e destruí-la ou cancelar sua favorito do time. **Quando** ele pressiona o botão de cancelar a reserva. **Então** o sistema removerá a reserva e fará com que esse slot seja disponível novamente |

## Cenários

### Cenário Normal

| Ação do Ator | Resposta do Sistema |
| - | - |
| 1. O jogador pede para cancelar sua reserva. | 2. O sistema permite que o jogador ou proprietário do playground para editar seu perfil. |
| 3. O jogador ou proprietário do playground, edite sua informações. | 4. O sistema altera o perfil deles com novos dados.   | 
| 4. Após o jogador ter mudado de perfil e aprovação do sistema. | 4. O sistema altera o status do playground para disponível.   |

### Exceção Cenário 

| Ação do Ator | Resposta do Sistema |
| - | - |
| 1. Player pede para cancelar sua reserva.  | 2. O sistema busca se o período terminou o sistema não pode cancelar ou atualizar.  |

## Desing de Tela

### Tela: Cancelar reserva #4
![image](https://github.com/rcarraro/GOFO-Projeto/blob/master/Gofo%20UI%20design/Cancel%20Booking%20page.png)

## Dicionário dos Dados

| Label do Elemento | Tipo/Tamanho | Validação dos Dados / Regra de Negócio |
| - | - | - |
| Nome Playground        | String/50   | Cheque arquivado tem String ou não.                             |
| Preço                  | Integer/50  | O cheque arquivado contém números ou outro tipo.                | 
| Período de Cancelamento| Boolean/100 | Cheque arquivado tem valor ou não.                              |
| Dia da Reserva         | Integer/10  | Verifique o tipo de tamanho.                                    |
