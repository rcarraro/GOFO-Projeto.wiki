|               | Caso de Uso   |
| ------------- | ------------- |
| ID do Caso de Uso | CSU07 |
| Nome do Caso de Uso | Comunicando |
| Atores       | Jogador |
| Descrição | **Como** jogador. **Gosto** de poder explicar os problemas que enfrentei. **Então eu uso a página de relatórios para fazer relatórios para o playground.**|
| Pré-Condição | O jogador deve estar cadastrado no sistema para fazer denúncia |
| Pós Condição | O aplicativo permite que o jogador descreva seu problema ao reservar playground ou ele reservou playground e enfrentou problemas com
proprietário do playground |
| Critério de Aceitação | **Dado** que o jogador pode fazer um relatório descrever os problemas que ele enfrentou. **Quando** ele reservou o playground ou reservou o playground e enfrentou problemas com o proprietário do playground. **Em seguida**, ele faz um relatório e envia-o ao administrador do aplicativo para resolva esses problemas e administrador, se ele não tiver nenhuma solução, ele pode excluir este playground ou ele resolve o problema, o administrador pode reativar isso playground. |

## Cenários

### Cenário Normal

| Ação do Ator | Resposta do Sistema |
| - | - |
| 1. Jogador insira seu problema                |  |
|  | 3. Administrador resolve problema para envio do sistema mensagem para o problema do jogador foi resolvida e o administrador pode reativar este playground.  | 
|  |  |

### Exceção Cenário 

| Ação do Ator | Resposta do Sistema |
| - | - |
| 1. Jogador insere seu problema.  | 2. Sistema envia seu relatório para o administrador.  |
|  | 3. O administrador não consegue resolver o problema, então o sistema envia mensagem para o problema do jogador não foi resolvida e o administrador pode excluir este playground.  |

## Desing de Tela

### Tela: O jogador faz um relatório para o playground e descreve o problema #9 
![image](https://github.com/rcarraro/GOFO-Projeto/blob/master/Gofo%20UI%20design/playground%20reporting%20page.png)

## Dicionário dos Dados

| Label do Elemento | Tipo/Tamanho | Validação dos Dados / Regra de Negócio |
| - | - | - |
| Descrição do Problema| String/500 | Cheque arquivado tem String |


