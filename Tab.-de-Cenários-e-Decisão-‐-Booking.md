## Tabela de Cenários

| ID do Cenário | Descrição                                        | Resultado Esperado                          |
|---------------|--------------------------------------------------|---------------------------------------------|
| B1            | Reserva de campo em horário disponível           | "Reserva confirmada com sucesso."           |
| B2            | Reserva de campo em horário indisponível         | "Falha na reserva: horário indisponível."   |
| B3            | Reserva de campo sem estar autenticado           | "Falha na reserva: usuário não autenticado."|
| B4            | Reserva de campo que excede o limite de tempo    | "Falha na reserva: limite de tempo excedido." |
| B5            | Cancelamento de reserva antes do prazo permitido | "Reserva cancelada com sucesso."            |
| B6            | Cancelamento de reserva após o prazo permitido   | "Falha no cancelamento: prazo excedido."    |

## Tabela de Decisão

| Condição / Ação                      | B1 Horário Disponível | B2 Horário Indisponível | B3 Usuário Não Autenticado | B4 Limite de Tempo Excedido | B5 Cancelamento no Prazo | B6 Cancelamento Fora do Prazo |
|--------------------------------------|-----------------------|-------------------------|----------------------------|-----------------------------|--------------------------|-------------------------------|
| Horário de Campo Disponível          | Verdadeiro            | Falso                   | Verdadeiro                 | Verdadeiro                  | Não Aplicável            | Não Aplicável                 |
| Horário de Campo Indisponível        | Falso                 | Verdadeiro              | Falso                      | Falso                       | Não Aplicável            | Não Aplicável                 |
| Usuário Não Autenticado              | Falso                 | Falso                   | Verdadeiro                 | Falso                       | Verdadeiro               | Verdadeiro                    |
| Limite de Tempo de Reserva Excedido  | Falso                 | Falso                   | Falso                      | Verdadeiro                  | Não Aplicável            | Não Aplicável                 |
| Cancelamento Dentro do Prazo         | Não Aplicável         | Não Aplicável           | Não Aplicável              | Não Aplicável               | Verdadeiro               | Falso                         |
| Cancelamento Fora do Prazo Permitido | Não Aplicável         | Não Aplicável           | Não Aplicável              | Não Aplicável               | Falso                     | Verdadeiro                    |
| Realizar Reserva/Cancelamento        | "Reserva confirmada com sucesso." | "Falha na reserva: horário indisponível." | "Falha na reserva: usuário não autenticado." | "Falha na reserva: limite de tempo excedido." | "Reserva cancelada com sucesso." | "Falha no cancelamento: prazo excedido." |
