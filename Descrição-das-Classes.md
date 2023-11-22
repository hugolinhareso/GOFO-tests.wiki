### Descrições das Classes

| ID da Classe | Nome da Classe     | Descrição e Responsabilidade                                                        |
|--------------|--------------------|-------------------------------------------------------------------------------------|
| 1            | UserAccount        | Uma classe abstrata que mantém as propriedades comuns entre um Jogador e um Proprietário de Playground         |
| 2            | Player             | Uma classe que herda UserAccount. Permite que o jogador reserve playgrounds e realize funcionalidades de jogador. |
| 3            | PlaygroundOwner    | Uma classe que herda UserAccount. Permite que um proprietário adicione e controle playgrounds e realize mais funcionalidades. |
| 4            | Playground         | Uma classe que mantém os atributos e operações que são realizados em um Playground e é proprietária de um PlaygroundOwner. |
| 5            | PlayGroundSchedule | Uma classe que salva todos os tempos de reserva de playground em cada dia e exibe todos os horários disponíveis, além de utilizar para outras funcionalidades como definir horários e exibir horários livres, e permite que o proprietário atualize os horários do playground se desejar. |
| 6            | eWallet            | Uma classe que tem a responsabilidade de controlar as operações financeiras no sistema e pode ser conectada a um método externo como Fawry. Todo usuário deve ter uma eWallet. |
| 7            | Administrator      | Uma classe que pode realizar operações especiais relacionadas a playgrounds, como deletar ou suspender um playground e visualizar todas as reclamações e realizar outras funcionalidades. |
| 8            | SystemUI           | Uma classe de fronteira que permite aos usuários se inscreverem e entrarem no sistema. |
| 9            | PlayerUI           | Uma classe de fronteira que permite aos jogadores interagirem com o sistema e reservarem playgrounds, entre outros. |
| 10           | PlaygroundOwnerUI  | Uma classe de fronteira que permite aos proprietários interagirem com o sistema, adicionarem playgrounds e revisarem suas reservas atuais, entre outros. |
| 11           | AdminUI            | Uma classe de fronteira que permite aos administradores controlarem playgrounds, como ativar, suspender ou deletar um playground. |
