| Nome do Teste                                      | Descrição                                                                  | Métodos/Funções Testadas        |
|----------------------------------------------------|----------------------------------------------------------------------------|---------------------------------|
| `testSetAndGetCancellationPeriod`                  | Testa a definição e obtenção do período de cancelamento de um playground.  | `setCancellationPeriod`, `getCancellationPeriod` |
| `testSetAndGetName`                                | Verifica a definição e obtenção do nome do playground.                     | `setName`, `getName`            |
| `testSetAndGetOwner`                               | Testa a definição e obtenção do proprietário do playground.                | `setOwner`, `getOwner`          |
| `DeveRetornarOkQuandoSolicitadoSlotsDisponiveis`   | Verifica a disponibilidade de slots no playground.                         | `bookingTheSlot`, `setStatus`, `getStatus` |
| `DeveRetornarOkQuandoSolicitadoCancelamentoAgendamento` | Testa a funcionalidade de cancelamento de agendamento no playground.     | `cancelBooking`, `setStatus`, `getStatus`, `object.getBegin`, `object.getEnd` |

***

**Link para a classe de Teste:** [PlaygroundTest.java](https://github.com/hugolinhareso/GOFO-tests/blob/develop/GOFO%20Implementation/src/test/java/System/PlaygroundTest.java)