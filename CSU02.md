|               | Caso de Uso   |
| ------------- | ------------- |
| ID do Caso de Uso | CSU02 |
| Nome do Caso de Uso | Inscrição para o Playground |
| Atores       | Dono do Playground |
| Descrição | Descrição Como proprietário de um parque infantil. Gosto de poder inserir as informações do meu playground para adicioná-lo no aplicativo. Então adicionarei informações do meu playground como nome, localização, tamanho, horários disponíveis, preço por hora e período de cancelamento.|
| Pré-Condição | Informação do usuário para registar no sistema |
| Pós Condição | Página Perfil do Usuário |
| Critério de Aceitação | **Dado** que estou na página de inscrição. **Quando** preencho o “Nome de usuário” e “Senha” e “e-mail” e outros campos com minhas credenciais de autenticação e clico no botão Inscrever-se. **Então** o sistema criará um perfil para mim |

## Cenários

### Cenário Normal

| Ação do Ator | Resposta do Sistema |
| - | - |
| 1. Usuário entra com o nome                | 2. Sistema salva os dados até a verificação.  |
| 3. Usuário entra com e-mail                | 4. Sistema salva os dados até a verificação.  | 
| 5. Usuário entra com a senha               | 6. Sistema salva os dados até a verificação.  |
| 7. Usuário entrar com o telefone           | 8. Sistema salva os dados até a verificação.  |
| 9. Usuário entrar com a localização padrão | 10. Sistema salva os dados até a verificação. |
| 11. Usuário clica em enviar                | 11. Sistema salva os dados.                   |

### Exceção Cenário 

| Ação do Ator | Resposta do Sistema |
| - | - |
| 1. Usuário digita números no nome ou coloca em domínio de e-mail errado | 2. O sistema se recusa a salvar os dados errados.  |

## Desing de Tela

### Tela: Cadastro e Login #1 
![image](https://github.com/rcarraro/GOFO-Projeto/assets/91508134/83d81273-cd1e-49e7-8540-ed2fbe960693)

### Tela: Perfil do jogador e dono do playground #2
![image](https://github.com/rcarraro/GOFO-Projeto/assets/91508134/8002053e-9b06-4420-ada8-1b044a529a6d)

## Dicionário dos Dados

| Label do Elemento | Tipo/Tamanho | Validação dos Dados / Regra de Negócio |
| - | - | - |
| Username | String/15| Verificar tipo Username |
| Senha  | String/20 | Verificar regras senha (Deve ter @, #,...). |
| E-mail | String/20 | Verificar se o e-mail tem (@example.com). |
| Telefone | Integer/12 | Verificar se o campo tem números ou não. |
