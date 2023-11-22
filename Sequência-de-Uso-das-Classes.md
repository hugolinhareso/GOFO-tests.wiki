| Diagrama de Sequência | Classes Utilizadas                                                       | Todos os Métodos Utilizados                             |
|-----------------------|--------------------------------------------------------------------------|---------------------------------------------------------|
| Register a new user | Class SystemUI, Class UserAccount                                    | signUp(), checkUsername(), checkEmail(), checkStrongPassword(), User(), viewInfo() |
| Add a Playground   | Class SystemUI, Class PlaygroundOwner, Class Playground, Class Administrator | addPlayground(), Playground(), addPlayground(playground), playground(), notifyAdmin() |
| Book a Playground    | Class SystemUI, Class Player, Class Playground, Class eWallet          | bookPlayground(), bookPlayground(playground timeslot), transfer(amount owner) |
| Create a Team             | Class SystemUI, Class Player                                           | createTeam(), createTeam(usernames)                     |
