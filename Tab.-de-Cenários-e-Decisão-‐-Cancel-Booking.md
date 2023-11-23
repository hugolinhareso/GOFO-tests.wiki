## Tabela de Cenários

| ID do Cenário | Descrição                                             | Resultado Esperado                                   |
|---------------|-------------------------------------------------------|------------------------------------------------------|
| CB1           | Cancelamento de reserva dentro do prazo permitido     | "Reserva cancelada com sucesso."                     |
| CB2           | Cancelamento de reserva fora do prazo permitido       | "Falha no cancelamento: prazo excedido."             |
| CB3           | Cancelamento de reserva por um usuário não autorizado | "Falha no cancelamento: usuário não autorizado."     |
| CB4           | Cancelamento de uma reserva já concluída              | "Falha no cancelamento: reserva já concluída."       |
| CB5           | Cancelamento de uma reserva não existente             | "Falha no cancelamento: reserva não encontrada."     |

## Tabela de Decisão

| Condição / Ação                              | CB1 Prazo Permitido | CB2 Prazo Excedido | CB3 Usuário Não Autorizado | CB4 Reserva Concluída | CB5 Reserva Não Existente |
|----------------------------------------------|---------------------|--------------------|----------------------------|-----------------------|---------------------------|
| Cancelamento Dentro do Prazo                 | Verdadeiro          | Falso              | Verdadeiro                 | Verdadeiro            | Verdadeiro                |
| Cancelamento Fora do Prazo                   | Falso               | Verdadeiro         | Falso                      | Falso                 | Falso                     |
| Usuário Não Autorizado para Cancelar         | Falso               | Falso              | Verdadeiro                 | Falso                 | Falso                     |
| Reserva Já Concluída                         | Falso               | Falso              | Falso                      | Verdadeiro            | Falso                     |
| Reserva Não Existe                           | Falso               | Falso              | Falso                      | Falso                 | Verdadeiro                |
| Realizar Cancelamento                        | "Reserva cancelada com sucesso." | "Falha no cancelamento: prazo excedido." | "Falha no cancelamento: usuário não autorizado." | "Falha no cancelamento: reserva já concluída." | "Falha no cancelamento: reserva não encontrada." |
