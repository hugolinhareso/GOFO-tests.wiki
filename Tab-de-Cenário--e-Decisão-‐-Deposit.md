## Tabela de Cenários

| ID do Cenário | Descrição                                              | Resultado Esperado                                 |
|---------------|--------------------------------------------------------|----------------------------------------------------|
| D1            | Depósito com quantia válida                            | "Depósito realizado com sucesso."                  |
| D2            | Depósito com quantia inválida (ex: valores negativos)  | "Falha no depósito: quantia inválida."             |
| D3            | Depósito por usuário não autenticado                   | "Falha no depósito: usuário não autenticado."      |
| D4            | Depósito que excede o limite máximo da carteira        | "Falha no depósito: limite da carteira excedido."  |
| D5            | Depósito com falha de conexão ao sistema de pagamento  | "Falha no depósito: erro de conexão com o sistema."|

## Tabela de Decisão

| Condição / Ação                         | D1 Quantia Válida | D2 Quantia Inválida | D3 Usuário Não Autenticado | D4 Limite Excedido | D5 Falha de Conexão |
|-----------------------------------------|-------------------|---------------------|----------------------------|-------------------|---------------------|
| Quantia de Depósito Válida              | Verdadeiro        | Falso               | Verdadeiro                 | Verdadeiro        | Verdadeiro          |
| Quantia de Depósito Inválida            | Falso             | Verdadeiro          | Falso                      | Falso             | Falso               |
| Usuário Não Autenticado                 | Falso             | Falso               | Verdadeiro                 | Falso             | Falso               |
| Depósito Excede Limite da Carteira      | Falso             | Falso               | Falso                      | Verdadeiro        | Falso               |
| Falha de Conexão com Sistema de Pagamento| Falso            | Falso               | Falso                      | Falso             | Verdadeiro          |
| Realizar Depósito                       | "Depósito realizado com sucesso." | "Falha no depósito: quantia inválida." | "Falha no depósito: usuário não autenticado." | "Falha no depósito: limite da carteira excedido." | "Falha no depósito: erro de conexão com o sistema." |
