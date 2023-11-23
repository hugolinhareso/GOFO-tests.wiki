| Nome do Teste                                           | Descrição                                                            | Métodos/Funções Testadas               |
|---------------------------------------------------------|----------------------------------------------------------------------|----------------------------------------|
| `DeveRetornarOkQuandoSetarSaldo`                        | Testa a definição do saldo do proprietário do playground.            | `setBalance`, `getMyBalance`           |
| `DeveRetornarOkQuandoAdicionarPlayground`               | Verifica a funcionalidade de adicionar um playground.                | `addPlayground`                        |
| `DeveRetornarOkQuandoPlaygroundExistente`               | Testa a verificação da existência de um playground.                  | `existPlayground`                      |
| `DeveRetornarOkQuandoAlterarNomePlaygroundExistente`    | Verifica a alteração do nome de um playground existente.             | `updatePlaygroundName`                 |
| `DeveRetornarOkQuandoAlterarLocalPlaygroundExistente`   | Testa a modificação da localização de um playground existente.       | `updatePlaygroundName`, `setLocation`  |
| `DeveRetornarOkQuandoAlterarPrecoHoraPlaygroundExistente` | Verifica a alteração do preço por hora de um playground existente. | `updatePlaygroundName`, `setPrice`     |
| `DeveRetornarOkQuandoAlterarStatusPlaygroundExistente`  | Testa a mudança do status de um playground existente.                | `updatePlaygroundName`, `setStatus`    |
| `DeveRetornarErroQuandoPlaygroundExistente`             | Verifica a inexistência de um playground.                            | `existPlayground`                      |


***

**Link para a classe de Teste:** [PlaygroundOwnerTest.java](https://github.com/hugolinhareso/GOFO-tests/blob/develop/GOFO%20Implementation/src/test/java/System/PlaygroundOwnerTest.java)