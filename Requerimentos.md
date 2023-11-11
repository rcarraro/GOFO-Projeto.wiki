## Requerimentos Funcionais:

1. Cadastro dos usuários: adicione nome, id, senha, e-mail, telefone e localização padrão.

2. Inscrições no parque infantil: nome, localização, dimensão, horários disponíveis, preço por hora, período de cancelamento.

3. Administrador verificando os dados inseridos para aprovação no playground para que os jogadores comecem reservando.

4. Suspender o parque infantil, caso o proprietário pratique alguma atividade fraudulenta como reserva dupla ou se o playground recebe muitas reclamações dos jogadores.

5. O administrador pode reativar o playground novamente ou excluí-lo completamente.

6. Informar o playground caso os jogadores tenham enfrentado algum problema no mesmo.

7. eWallet: permite que os jogadores paguem pelas reservas, permite que os proprietários dos terrenos recebam seu dinheiro, permite jogadores adicionem dinheiro à sua carteira eletrônica e os proprietários do terreno retirem o dinheiro dela. Qualquer usuário pode verifique o dinheiro em sua carteira eletrônica ou transfira parte dele para outra carteira eletrônica.

8. Configuração do proprietário do parque infantil e alteração dos horários disponíveis para reserva do parque infantil.

9. Jogador configurando o processo de reserva: Verificando os terrenos e horários disponíveis, Selecionando o gratuito intervalos de tempo)

10. Calculando o preço total, pagando o valor de sua carteira eletrônica para a carteira eletrônica do proprietário

11. O jogador pode pesquisar os playgrounds usando locais específicos em datas específicas e filtrá-los pelas horas e data que ele seleciona.

12. Administrador Atualizando o status dos slots reservados para que ninguém mais possa reservar

13. O jogador envia convite aos membros de sua equipe por e-mail

14. O jogador cria uma equipe: insira nomes individuais (outros jogadores) e e-mails

15. O jogador cancela uma reserva (dentro do período de cancelamento).


## Requerimentos Não Funcionais:

|                | Detalhes|
| ------------- | ------------- |
| Performance    | O processo de registro deve levar de 3 a 4ms criando o processo do time e escolhendo o time deve levar de 2.5ms a 3.2ms. |
| Segurança      | Usaremos o Aman como um serviço externo para conectar as carteiras eletrônicas dos jogadores e dos proprietários dos playgrounds. |
| Acessibilidade | Qualquer pessoa poderia acessar o aplicativo e se cadastrar como jogador ou proprietário de playground se atingisse os dados especificados do cadastro. |
| Usabilidade    | O sistema não abrange um nível específico de comunidade ou grau específico de educação, mas qualquer pessoa pode usá-lo. |
| Escalabilidade | O sistema deverá ser capaz de suportar até 500 jogadores simultâneos e proprietários de playgrounds. |
| Confiabilidade | O sistema enviará um e-mail de verificação para verificar a validade das informações. |
| Portabilidade  | O Design será responsivo para que a portabilidade seja fácil a partir de qualquer dispositivo. |
