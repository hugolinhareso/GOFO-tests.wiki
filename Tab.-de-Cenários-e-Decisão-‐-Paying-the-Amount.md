## Tabela de Cenários

| ID do Cenário | Descrição                                                        | Resultado Esperado                                  |
|---------------|------------------------------------------------------------------|-----------------------------------------------------|
| PA1           | Pagamento com cartão de crédito válido e saldo suficiente        | "Pagamento realizado com sucesso."                  |
| PA2           | Pagamento com cartão de crédito inválido                         | "Falha no pagamento: dados do cartão inválidos."    |
| PA3           | Pagamento com cartão de crédito sem saldo suficiente             | "Falha no pagamento: saldo insuficiente."           |
| PA4           | Pagamento interrompido por falha de conexão                      | "Falha no pagamento: erro de conexão."              |
| PA5           | Pagamento com cartão de crédito expirado                         | "Falha no pagamento: cartão de crédito expirado."   |

## Tabela de Decisão

| Condição / Ação                            | PA1 Cartão e Saldo Válidos | PA2 Cartão Inválido | PA3 Saldo Insuficiente | PA4 Falha de Conexão | PA5 Cartão Expirado |
|--------------------------------------------|----------------------------|---------------------|------------------------|----------------------|---------------------|
| Cartão de Crédito Válido e Saldo Suficiente| Verdadeiro                 | Falso               | Falso                  | Verdadeiro           | Verdadeiro          |
| Dados do Cartão de Crédito Inválidos       | Falso                      | Verdadeiro          | Falso                  | Falso                | Falso               |
| Saldo Insuficiente no Cartão               | Falso                      | Falso               | Verdadeiro             | Falso                | Falso               |
| Falha de Conexão Durante o Pagamento       | Falso                      | Falso               | Falso                  | Verdadeiro           | Falso               |
| Cartão de Crédito Expirado                 | Falso                      | Falso               | Falso                  | Falso                | Verdadeiro          |
| Realizar Pagamento                         | "Pagamento realizado com sucesso." | "Falha no pagamento: dados do cartão inválidos." | "Falha no pagamento: saldo insuficiente." | "Falha no pagamento: erro de conexão." | "Falha no pagamento: cartão de crédito expirado." |
