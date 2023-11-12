|               | Caso de Uso   |
| ------------- | ------------- |
| ID do Caso de Uso | CSU08 |
| Nome do Caso de Uso | Criar Equipe |
| Atores       | Jogador |
| Descrição | **Como** jogador. **Eu gosto** de poder criar equipe. **Então** eu seleciono os membros da equipe e envio e-mails.|
| Pré-Condição | O jogador deve estar cadastrado no sistema e reservar o playground |
| Pós Condição | O aplicativo envia e-mails para o time do jogador e forma o time para jogar |
| Critério de Aceitação | **Dado** que o jogador pode criar uma equipe para jogar seu tempo reservado no playground **Quando** ele envia e-mails para sua equipe. **Em seguida**, o sistema cria uma equipe e reserva o playground que o jogador reserva. |

## Cenários

### Cenário Normal

| Ação do Ator | Resposta do Sistema |
| - | - |
| 1. Jogador visualizar perfil do jogador          |  |
| 2. Jogador adiciona seu jogador ao seu time      | 3. Sistema enviar e-mail para este membro.              | 
|                                                  | 6. Sistema envia o replay do jogador para o time líder. |

### Exceção Cenário 

| Ação do Ator | Resposta do Sistema |
| - | - |
| 1. Jogador visualizar perfil do jogador.     | 3. Sistema envia e-mail para este membro.  |
| 2. jogador adiciona seu jogador ao seu time. | 3. O sistema não responde ao replay disso jogador para não enviar replay para o time líder.  |

## Desing de Tela

### Tela: Jogador adiciona outro jogador à sua equipe e lista de e-mail de membros da equipe #10
![image](https://github.com/rcarraro/GOFO-Projeto/blob/master/Gofo%20UI%20design/Email%20inbox%20page.png)

## Dicionário dos Dados

| Label do Elemento | Tipo/Tamanho | Validação dos Dados / Regra de Negócio |
| - | - | - |
|  | |  |


