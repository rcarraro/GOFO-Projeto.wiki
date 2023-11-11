![image](https://github.com/rcarraro/GOFO-Projeto/assets/91508134/bc8bcdaa-4687-4cb7-930f-13f0e9b434a3)


### Descrição das Classes

| Id Classe   | Nome Classe        | Descrição e Responsabilidade |
| ----------- | ------------------ | ---------------------------- |
| 1           | UserAccount        | Uma classe abstrata (generalização) que contém as propriedades comuns entre um Jogador e um Proprietário do Playground |
| 2           | Player             | Uma classe que herda UserAccount, permite ao jogador reservar playgrounds e realizar funcionalidades do jogador. |
| 3           | PlaygroundOwner    | Uma classe que herda UserAccount, permite ao proprietário adicionar (possuir) playgrounds e controlá-los e fazer mais funcionalidades. |
| 4           | Playground         | Uma classe que contém os atributos e operações que são feitas em um Playground e é propriedade de um PlaygroundOwner. |
| 5           | PlayGroundSchedule | Cada aula deve ter a classe PlayGroundSchedule, ela salva todo o tempo de reserva do playground todos os dias e exibirá todos os horários e usará para outras funcionalidades como setschedule e displayFreeSlots e permitirá ao proprietário atualize os slots do playground se ele quiser. |
| 6           | eWallet            | Classe que tem a responsabilidade de controlar as operações financeiras do sistema, podendo ser conectada a um método externo como o Fawry, sendo que qualquer usuário deve possuir uma eWallet. |
| 7           | Administrator      | Uma classe que pode realizar operações especiais relativas a playgrounds, como excluir ou suspender um playground e visualizar todas as reclamações e realizar outras funcionalidades. 
| 8           | SystemUI           | Uma classe de limite para permitir que os usuários se inscrevam e façam login no sistema, |
| 9           | PlayerUI           | Uma classe de limite para permitir que os jogadores interajam com o sistema, reservem playgrounds, etc. |
| 10          | PlaygroundOwnerUI  | Uma classe de limite para permitir que os proprietários interajam com o sistema, adicionem playgrounds, revisem suas reservas atuais, etc. |
| 11          | AdminUI            | Uma classe de limite para permitir que administradores controlem playgrounds, como ativar, suspender ou excluir um playground |