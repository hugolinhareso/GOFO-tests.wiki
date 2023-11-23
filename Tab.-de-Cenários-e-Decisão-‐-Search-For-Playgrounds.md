## Tabela de Cenários

| ID do Cenário | Descrição                                              | Resultado Esperado                                    |
|---------------|--------------------------------------------------------|-------------------------------------------------------|
| SP1           | Busca por campos disponíveis com critérios válidos     | "Campos encontrados com sucesso."                     |
| SP2           | Busca por campos com critérios inválidos               | "Falha na busca: critérios inválidos."                |
| SP3           | Busca sem campos disponíveis para os critérios         | "Nenhum campo disponível encontrado."                 |
| SP4           | Busca por campos em área fora do alcance do serviço    | "Falha na busca: área fora do alcance do serviço."    |
| SP5           | Busca por campos em horários indisponíveis             | "Falha na busca: nenhum campo disponível nesse horário." |

## Tabela de Decisão

| Condição / Ação                         | SP1 Critérios Válidos | SP2 Critérios Inválidos | SP3 Sem Campos Disponíveis | SP4 Fora do Alcance | SP5 Horário Indisponível |
|-----------------------------------------|-----------------------|-------------------------|----------------------------|---------------------|--------------------------|
| Critérios de Busca Válidos              | Verdadeiro            | Falso                   | Verdadeiro                 | Verdadeiro          | Verdadeiro               |
| Critérios de Busca Inválidos            | Falso                 | Verdadeiro              | Falso                      | Falso               | Falso                    |
| Campos Disponíveis para os Critérios    | Verdadeiro            | Verdadeiro              | Falso                      | Verdadeiro          | Falso                    |
| Busca em Área Fora do Alcance           | Falso                 | Falso                   | Falso                      | Verdadeiro          | Falso                    |
| Busca em Horários Indisponíveis         | Falso                 | Falso                   | Verdadeiro                 | Falso               | Verdadeiro               |
| Realizar Busca de Campos                | "Campos encontrados com sucesso." | "Falha na busca: critérios inválidos." | "Nenhum campo disponível encontrado." | "Falha na busca: área fora do alcance do serviço." | "Falha na busca: nenhum campo disponível nesse horário." |
