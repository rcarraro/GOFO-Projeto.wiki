|               | Caso de Uso   |
| ------------- | ------------- |
| ID do Caso de Uso | CSU05 |
| Nome do Caso de Uso | Ewallet |
| Atores       | Jogador, Dono do Playground |
| Descrição | **Como** jogador, dono de playground. **Gosto** de poder dar ao proprietário do playground o dinheiro da reserva. **Então** vou pagar o dinheiro por ewallet.|
| Pré-Condição | O Jogador se cadastrou no aplicativo e reservou o playground |
| Pós Condição | Pague o dinheiro ao dono do playground |
| Critério de Aceitação | **Dado** que o jogador dá o dinheiro ao dono do playground por ewallet. **Quando** o jogador escreve seu id ou número de conta e escreve a senha. **Então** o jogador paga o dinheiro ao dono do playground. |

## Cenários

### Cenário Normal

| Ação do Ator | Resposta do Sistema |
| - | - |
| 1. O jogador escreve o id e a senha.       | 2. O sistema verifica o id e a senha.  |
| 3. O jogador envia o dinheiro da reserva.  | 4. O sistema verifica a quantidade de dinheiro e enviou para a conta do proprietário do playground.  | 


### Exceção Cenário 

| Ação do Ator | Resposta do Sistema |
| - | - |
| 1. O jogador escreve senha ou id errado. | 2. O sistema pede para inserir seu id e seu senha novamente.  |
| 3. O jogador envia o dinheiro, mas não o suficiente. | 4. O sistema recusa a reserva e pede-lhe que você deveria ter dinheiro suficiente para reservando o playground.  |

## Desing de Tela

### Tela: Carteira eletrônica do jogador e Carteira eletrônica do proprietário do playground #7 
![image](https://github.com/rcarraro/GOFO-Projeto/blob/master/Gofo%20UI%20design/ewallet%20page.png)

## Dicionário dos Dados

| Label do Elemento | Tipo/Tamanho | Validação dos Dados / Regra de Negócio |
| - | - | - |
| Balance| Integer/50 | O cheque arquivado contém números ou outro tipo. |

