## Tabela de Cenários

| ID do Cenário | Descrição                                              | Resultado Esperado                                     |
|---------------|--------------------------------------------------------|--------------------------------------------------------|
| W1            | Retirada com quantia válida e saldo suficiente         | "Retirada realizada com sucesso."                      |
| W2            | Retirada com quantia maior que o saldo                 | "Falha na retirada: saldo insuficiente."               |
| W3            | Retirada por usuário não autenticado                   | "Falha na retirada: usuário não autenticado."          |
| W4            | Retirada que excede o limite diário                    | "Falha na retirada: limite diário excedido."           |
| W5            | Retirada com quantia inválida (ex: valores negativos)  | "Falha na retirada: quantia inválida."                 |

## Tabela de Decisão

| Condição / Ação                         | W1 Saldo Suficiente | W2 Saldo Insuficiente | W3 Usuário Não Autenticado | W4 Limite Excedido | W5 Quantia Inválida |
|-----------------------------------------|---------------------|-----------------------|----------------------------|-------------------|---------------------|
| Quantia de Retirada Válida e Saldo Suficiente | Verdadeiro      | Falso                 | Verdadeiro                 | Verdadeiro        | Verdadeiro          |
| Quantia Maior que o Saldo               | Falso               | Verdadeiro            | Falso                      | Falso             | Falso               |
| Usuário Não Autenticado                 | Falso               | Falso                 | Verdadeiro                 | Falso             | Falso               |
| Retirada Excede Limite Diário           | Falso               | Falso                 | Falso                      | Verdadeiro        | Falso               |
| Quantia de Retirada Inválida            | Falso               | Falso                 | Falso                      | Falso             | Verdadeiro          |
| Realizar Retirada                       | "Retirada realizada com sucesso." | "Falha na retirada: saldo insuficiente." | "Falha na retirada: usuário não autenticado." | "Falha na retirada: limite diário excedido." | "Falha na retirada: quantia inválida." |
