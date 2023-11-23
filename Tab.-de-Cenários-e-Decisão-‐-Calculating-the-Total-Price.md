## Tabela de Cenários

| ID do Cenário | Descrição                                               | Resultado Esperado                                        |
|---------------|---------------------------------------------------------|-----------------------------------------------------------|
| CTP1          | Cálculo do preço para uma reserva de duração padrão     | "Preço total calculado com sucesso."                       |
| CTP2          | Cálculo do preço com aplicação de desconto              | "Preço total com desconto calculado com sucesso."          |
| CTP3          | Cálculo do preço para uma reserva fora do horário padrão | "Preço total para horário não padrão calculado com sucesso."|
| CTP4          | Cálculo do preço com dados de reserva inválidos         | "Falha no cálculo: dados de reserva inválidos."            |
| CTP5          | Cálculo do preço sem disponibilidade do campo           | "Falha no cálculo: campo não disponível."                  |

## Tabela de Decisão

| Condição / Ação                          | CTP1 Duração Padrão | CTP2 Com Desconto | CTP3 Fora do Horário Padrão | CTP4 Dados Inválidos | CTP5 Campo Indisponível |
|------------------------------------------|---------------------|-------------------|-----------------------------|----------------------|-------------------------|
| Reserva de Duração Padrão                | Verdadeiro          | Verdadeiro        | Falso                       | Verdadeiro           | Verdadeiro              |
| Aplicação de Desconto                    | Falso               | Verdadeiro        | Falso                       | Falso                | Falso                   |
| Reserva Fora do Horário Padrão           | Falso               | Falso             | Verdadeiro                  | Falso                | Falso                   |
| Dados de Reserva Inválidos               | Falso               | Falso             | Falso                       | Verdadeiro           | Falso                   |
| Campo Não Disponível para a Reserva      | Falso               | Falso             | Falso                       | Falso                | Verdadeiro              |
| Calcular Preço Total                     | "Preço total calculado com sucesso." | "Preço total com desconto calculado com sucesso." | "Preço total para horário não padrão calculado com sucesso." | "Falha no cálculo: dados de reserva inválidos." | "Falha no cálculo: campo não disponível." |
