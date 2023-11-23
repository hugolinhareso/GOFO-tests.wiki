| Nome do Teste                                         | Descrição                                                       | Métodos/Funções Testadas    |
|-------------------------------------------------------|-----------------------------------------------------------------|-----------------------------|
| `DeveRetornarOkQuandoSetarSaldo`                      | Testa a definição do saldo do jogador.                          | `setBalance`, `getBalance`  |
| `DeveRetornarOkQuandoCancelarAgendamento`             | Verifica a funcionalidade de cancelamento de agendamento.       | `CancelBooking`             |
| `DeveRetornarOkQuandoProcurarSlotsDisponiveis`        | Testa a busca de slots disponíveis.                             | `bookingSlots`              |
| `DeveRetornarOkQuandoCriarTime`                       | Verifica a criação de um time pelo jogador.                     | `createTeam`                |
| `DeveRetornarOkQuandoEditarInformacaoPlayerPrimeiroNome` | Testa a edição do primeiro nome do jogador.                    | `editPlayerinfo`, `getFullName` |
| `DeveRetornarOkQuandoEditarInformacaoPlayerUltimoNome` | Verifica a edição do último nome do jogador.                   | `editPlayerinfo`, `getFullName` |
| `DeveRetornarOkQuandoEditarInformacaoPlayerNovoId`    | Testa a atualização do ID do jogador.                           | `editPlayerinfo`, `getID`   |
| `DeveRetornarOkQuandoEditarInformacaoPlayerNovoEmail` | Verifica a alteração do email do jogador.                       | `editPlayerinfo`, `getEmail` |
| `DeveRetornarOkQuandoEditarInformacaoPlayerNovoCelular` | Testa a modificação do número de celular do jogador.           | `editPlayerinfo`, `getPhone`  |
| `DeveRetornarOkQuandoEditarInformacaoPlayerNovoLocal` | Verifica a atualização da localização do jogador.               | `editPlayerinfo`            |
| `DeveRetornarOkQuandoEditarInformacaoPlayerNovaSenha` | Testa a mudança da senha do jogador.                            | `editPlayerinfo`, `getPassword` |
| `DeveRetornarOkQuandoDepositarSaldo`                  | Verifica a funcionalidade de depósito de saldo.                 | `getMoney`, `eWallet.getBalance` |
| `DeveRetornarOkQuandoAdicionarInbox`                  | Testa a adição de uma mensagem na caixa de entrada do jogador.  | `addInbox`                  |
| `DeveRetornarOkQuandoVisualizarInbox`                 | Verifica a visualização da caixa de entrada do jogador.         | `viewInbox`                 |

***

**Link para a classe de Teste:** [PlayerTest.java](https://github.com/hugolinhareso/GOFO-tests/blob/develop/GOFO%20Implementation/src/test/java/System/PlayerTest.java)