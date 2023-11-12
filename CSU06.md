|               | Caso de Uso   |
| ------------- | ------------- |
| ID do Caso de Uso | CSU06 |
| Nome do Caso de Uso | Pesquisar o Playground |
| Atores       | Jogador |
| Descrição | **Como** jogador. **Gosto** de poder procurar playground para reservá-lo ou saber informações são sobre isso. **Então eu uso o ícone de pesquisa para fazer pesquisas.**|
| Pré-Condição | O jogador deve estar cadastrado no sistema para buscar o playground |
| Pós Condição | O aplicativo deve permitir que o jogador visualize os playgrounds disponíveis e seus horários próximos a ele ou em uma área específica ou em todos |
| Critério de Aceitação | **Dado** que o jogador pode procurar os playgrounds mais próximos para reservá-lo. **Quando** o jogador clica no ícone de pesquisa. **Depois** ele pode encontrar os playgrounds e filtrá-los por horas e data ele seleciona. |

## Cenários

### Cenário Normal

| Ação do Ator | Resposta do Sistema |
| - | - |
| 1. O jogador pede ao sistema para procurar playground   | 2. O aplicativo deve permitir que o jogador visualize playgrounds disponíveis e seus horários próximos ele ou em área específica ou todos..  |

### Exceção Cenário 

| Ação do Ator | Resposta do Sistema |
| - | - |
| 1. O jogador pede ao sistema para procurar playground. | 2. O sistema não reproduz nenhum playground mais próximo de você.  |
|  | 3. Sistema Mostrar todos os playgrounds que base de dados.  |

## Desing de Tela

### Tela: Pesquisa de jogadores para qualquer playground e pesquisa de jogadores para o mais próximo playgrounds e filtrá-lo usando datas #8 
![image](https://github.com/rcarraro/GOFO-Projeto/blob/master/Gofo%20UI%20design/Search%20for%20playground%20page.png)


## Dicionário dos Dados

| Label do Elemento | Tipo/Tamanho | Validação dos Dados / Regra de Negócio |
| - | - | - |
| Campo de Pesquisa| String/100| Cheque arquivado tem String |

