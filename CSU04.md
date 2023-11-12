|               | Caso de Uso   |
| ------------- | ------------- |
| ID do Caso de Uso | CSU04 |
| Nome do Caso de Uso | Reserva |
| Atores       | Jogador |
| Descrição | **Como** jogador. **Gosto** de poder reservar o playground **Então** vou escolher o playground disponível e o horário livre que está gratuito no sistema e o status está disponível, e convidarei minha equipe por e-mail.|
| Pré-Condição | Após o jogador ter se registrado |
| Pós Condição | O sistema confirma a reserva e o jogador entregará ao dono do playground o dinheiro por ewallet |
| Critério de Aceitação | **Dado** que o jogador faz a reserva do playground. **Quando** o jogador escolhe o playground disponível que o encontrou no sistema e os horários livres e escolha quantas horas deseja, também enviou convite para seu time que jogará com ele. **Então** o aplicativo irá reservar o playground. |

## Cenários

### Cenário Normal

| Ação do Ator | Resposta do Sistema |
| - | - |
| 1. O jogador escolhe o playground disponível. | 2. O sistema verifica o playground se estiver disponível. |
| 3. O jogador escolhe o horário livre. | 4. O sistema verifica se o playground está disponível neste horário.   | 
| 4. O jogador convida seu time por e-mail. | 4. O sistema enviará e-mail para eles e detalhes sobre o playground e o horário.   |

### Exceção Cenário 

| Ação do Ator | Resposta do Sistema |
| - | - |
| 1. O jogador escolhe playground indisponível.  | 2. O sistema se recusa a reservar o playground e oferecer outro.  |
| 3. O jogador convidou seu time por e-mail errado.  | 4. O sistema recusou o convite porque o e-mail errado.  |

## Desing de Tela

### Tela: Reserva de Jogador e Confirmação de Reserva #5
![image](https://github.com/rcarraro/GOFO-Projeto/blob/master/Gofo%20UI%20design/View%20playground%20Page.png)

### Tela: Solicitação de Reserva Administrativa #6
![image](https://github.com/rcarraro/GOFO-Projeto/blob/master/Gofo%20UI%20design/Booking%20Request.png)

## Dicionário dos Dados

| Label do Elemento | Tipo/Tamanho | Validação dos Dados / Regra de Negócio |
| - | - | - |
| Nome                     | String/50   | Cheque arquivado tem String ou não.                             |
| Telefone do Proprietário | Integer/50  | O cheque arquivado contém números ou outro tipo.                | 
| Preço por Hora           | Integer/100 | Cheque arquivado tem valor ou não.                              |
| Slots Disponíveis        | Integer/100 | Verifique o tipo.                                               |
