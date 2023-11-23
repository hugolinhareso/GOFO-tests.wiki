## Tabela de Cenários

| ID do Cenário | Descrição                                                    | Resultado Esperado                                          |
|---------------|--------------------------------------------------------------|-------------------------------------------------------------|
| CTS1          | Verificação de horários disponíveis para um campo específico | "Horários disponíveis encontrados com sucesso."             |
| CTS2          | Verificação de horários já reservados para um campo          | "Horários já reservados. Nenhuma disponibilidade."          |
| CTS3          | Verificação de horários com critérios de busca inválidos     | "Falha na verificação: critérios de busca inválidos."       |
| CTS4          | Verificação de horários para um campo fora do alcance        | "Falha na verificação: campo fora do alcance do serviço."   |
| CTS5          | Verificação de horários sem especificar o campo              | "Falha na verificação: especificação do campo é necessária."|

## Tabela de Decisão

| Condição / Ação                              | CTS1 Disponível | CTS2 Reservado | CTS3 Critérios Inválidos | CTS4 Fora do Alcance | CTS5 Campo Não Especificado |
|----------------------------------------------|-----------------|----------------|--------------------------|----------------------|-----------------------------|
| Horários Disponíveis para o Campo            | Verdadeiro      | Falso          | Verdadeiro               | Verdadeiro           | Verdadeiro                  |
| Horários Já Reservados para o Campo          | Falso           | Verdadeiro     | Falso                    | Falso                | Falso                       |
| Critérios de Busca Inválidos                 | Falso           | Falso          | Verdadeiro               | Falso                | Falso                       |
| Campo Fora do Alcance do Serviço             | Falso           | Falso          | Falso                    | Verdadeiro           | Falso                       |
| Campo Não Especificado na Busca              | Falso           | Falso          | Verdadeiro               | Verdadeiro           | Verdadeiro                  |
| Verificar Disponibilidade de Horários        | "Horários disponíveis encontrados com sucesso." | "Horários já reservados. Nenhuma disponibilidade." | "Falha na verificação: critérios de busca inválidos." | "Falha na verificação: campo fora do alcance do serviço." | "Falha na verificação: especificação do campo é necessária." |
