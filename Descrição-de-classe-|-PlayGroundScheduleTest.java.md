| Nome do Teste                                   | Descrição                                                   | Métodos/Funções Testadas                    |
|-------------------------------------------------|-------------------------------------------------------------|---------------------------------------------|
| `DeveRetornarSlotsQuandoSolicitarAgendamento`   | Verifica se os slots de agendamento são retornados corretamente. | `setschedule`, `displayAllSlots`, `getDayIndex`, `getBegin`, `getEnd` |
| `DeveRetornarOkQuandoSetarPreco`               | Testa a funcionalidade de definir o preço por hora.        | `setPrice`, `getTimeSlotPerHour`            |
| `DeveRetornarSlotsDisponiveisQuandoSolicitado` | Verifica a exibição de slots disponíveis.                   | `displayFreeSlots`, `getDayIndex`           |
| `DeveRetornarOkQuandoSolicitadoPrecoHora`      | Testa a obtenção do preço por hora.                         | `setPrice`, `getTimeSlotPerHour`            |
| `DeveRetornarOkQuandoSolicitadoInicioBooking`  | Verifica a funcionalidade de início de agendamento.        | `setschedule`, `getBegin`                   |
| `DeveRetornarOkQuandoSolicitadoFimBooking`     | Testa a funcionalidade de fim de agendamento.              | `setschedule`, `getEnd`                     |
| `DeveRetornarOkQuandoSolicitadoDiaUm`          | Verifica a obtenção de índices de dias da semana.          | `getDayIndex`                               |
| `DeveRetornarOkQuandoSolicitadoSlot`           | Testa a reserva de um slot de agendamento.                  | `bookSlot`, acessos a `schedule`            |

***

**Link para a classe de teste:** [PlayGroundScheduleTest.java](https://github.com/hugolinhareso/GOFO-tests/blob/develop/GOFO%20Implementation/src/test/java/System/PlayGroundScheduleTest.java)