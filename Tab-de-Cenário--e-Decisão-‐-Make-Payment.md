## Tabela de Cenários

| ID do Cenário | Descrição                                          | Resultado Esperado                           |
|---------------|----------------------------------------------------|----------------------------------------------|
| MP1           | Pagamento com cartão de crédito válido             | "Pagamento realizado com sucesso."           |
| MP2           | Pagamento com cartão de crédito expirado           | "Falha no pagamento: cartão expirado."       |
| MP3           | Pagamento com saldo insuficiente                   | "Falha no pagamento: saldo insuficiente."    |
| MP4           | Pagamento interrompido por falha de conexão        | "Pagamento não realizado: falha de conexão." |
| MP5           | Pagamento com dados do cartão incorretos           | "Falha no pagamento: dados do cartão inválidos." |

## Tabela de Decisão

| Condição / Ação                 | MP1 Cartão Válido | MP2 Cartão Expirado | MP3 Saldo Insuficiente | MP4 Falha de Conexão | MP5 Dados Inválidos |
|---------------------------------|-------------------|---------------------|------------------------|----------------------|---------------------|
| Cartão de Crédito Válido        | Verdadeiro        | Falso               | Verdadeiro             | Verdadeiro           | Falso               |
| Cartão de Crédito Expirado      | Falso             | Verdadeiro          | Falso                  | Falso                | Falso               |
| Saldo Insuficiente              | Falso             | Falso               | Verdadeiro             | Falso                | Falso               |
| Falha de Conexão Durante Pagamento | Falso           | Falso               | Falso                  | Verdadeiro           | Falso               |
| Dados do Cartão Incorretos      | Falso             | Falso               | Falso                  | Falso                | Verdadeiro          |
| Realizar Pagamento              | "Pagamento realizado com sucesso." | "Falha no pagamento: cartão expirado." | "Falha no pagamento: saldo insuficiente." | "Pagamento não realizado: falha de conexão." | "Falha no pagamento: dados do cartão inválidos." |
