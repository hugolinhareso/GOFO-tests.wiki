| Nome do Teste                                        | Descrição                                                                      | Métodos/Funções Testadas                |
|------------------------------------------------------|--------------------------------------------------------------------------------|-----------------------------------------|
| `deveRetornarOkQuandoEmailAdminValido`               | Verifica se o email do administrador é válido.                                 | `getEmail`                              |
| `deveRetornarOkQuandoSenhaAdminValido`               | Testa se a senha do administrador é válida.                                    | `getPassword`                           |
| `DeveRetornarOkQuandoSolicitadoApprovePlayground`    | Verifica a funcionalidade de aprovação de playgrounds.                         | `approvePlayground`                     |
| `DeveRetornarOkQuandoSolicitadoListaPlaygrounds`     | Testa a exibição de todos os playgrounds aprovados.                            | `displayAllPlaygrounds`                 |
| `DeveRetornarOkQuandoPesquisarPorNomePLaygrounds`    | Verifica a busca de playgrounds pelo nome.                                     | `searchByName`                          |
| `DeveRetornarOkQuandoPesquisarPorLocal`              | Testa a busca de playgrounds por localização.                                   | `searchByLocation`                      |
| `DeveRetornarOkQuandoPesquisarPorTodosPlaygroundsDisponiveis` | Verifica a exibição de playgrounds disponíveis.                                | `displayAllavailablePlaygroundsLocations` |
| `DeveRetornarOkQuandoPesquisarPorTodosNomesDePlaygrounds` | Testa a exibição dos nomes de todos os playgrounds disponíveis.                | `displayAllavailablePlaygroundsNames`   |
| `DeveRetornarOkQuandoAdicionarComplaints`            | Verifica a adição de reclamações.                                              | `addComplaints`                         |
| `DeveRetornarOkQuandoSuspenderPlayground`            | Testa a suspensão de playgrounds.                                              | `suspendPlayground`                     |
| `DeveRetornarOkQuandoDeletarPlayground`              | Verifica a funcionalidade de deletar playgrounds.                              | `deletePlayground`                      |
| `DeveRetornarOkQuandoSolicitarPlayground`            | Testa a solicitação de playgrounds.                                            | `playgroundRequests`                    |
| `DeveRetornarCompliantsQuandoSolicitarListaDeCompliants` | Verifica a exibição da lista de reclamações.                                  | `showComplaints`                        |
| `DeveRetornarOkQuandoSolicitarRetomadaPlayground`    | Testa a retomada de playgrounds suspensos.                                     | `unSuspendPlayground`                   |
| `DeveRetornarOkQuandoSolicitarReservaPorLocal`       | Verifica a reserva de playgrounds por localização.                             | `bookByLocation`                        |
| `DeveRetornarOkQuandoSolicitarReservaPorNome`        | Testa a reserva de playgrounds pelo nome.                                      | `bookByName`                            |
| `DeveRetornarCustoQuandoSolicitarReservaPorNome`     | Verifica o cálculo do custo ao reservar um playground pelo nome.               | `bookByName`                            |
| `DeveRetornarErroQuandoSolicitadoApprovePlaygroundInexistentes` | Testa o cenário de tentativa de aprovação de um playground inexistente.        | `approvePlayground`                     |
| `DeveRetornarErroQuandoSolicitadoListaPlaygroundsInexistentes` | Verifica o cenário de tentativa de exibição de playgrounds inexistentes.       | `displayAllPlaygrounds`                 |
| `DeveRetornarErroQuandoPesquisarPorNomePLaygroundsInexistentes` | Testa a busca por um playground com um nome inexistente.                      | `searchByName`                          |
| `DeveRetornarErroQuandoPesquisarPorLocalInexistente` | Verifica o cenário de busca por uma localização inexistente de playgrounds.    | `searchByLocation`                      |
| `DeveContinuarSuspensoQuandoSolicitarRetomadaPlayground` | Testa o cenário de tentativa de retomada de um playground ainda suspenso.      | `unSuspendPlayground`                   |

***

**Link para a classe de Teste:** [AdministratorTest.java](https://github.com/hugolinhareso/GOFO-tests/blob/develop/GOFO%20Implementation/src/test/java/System/AdministratorTest.java)