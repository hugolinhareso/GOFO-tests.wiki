## Tabela de Cenários

| ID do Cenário | Descrição                                                       | Resultado Esperado                                    |
|---------------|-----------------------------------------------------------------|-------------------------------------------------------|
| CAG1          | Verificação de campos disponíveis em data e horário específicos | "Campos disponíveis encontrados com sucesso."         |
| CAG2          | Verificação de campos em data e horário já reservados           | "Nenhum campo disponível encontrado para a data e horário." |
| CAG3          | Verificação de campos com critérios de busca inválidos          | "Falha na verificação: critérios de busca inválidos." |
| CAG4          | Verificação de campos em área fora do alcance do serviço        | "Falha na verificação: área fora do alcance do serviço." |
| CAG5          | Verificação de campos sem especificar data ou horário           | "Falha na verificação: data e horário são necessários."|

## Tabela de Decisão

| Condição / Ação                               | CAG1 Data e Horário Específicos | CAG2 Reservado | CAG3 Critérios Inválidos | CAG4 Fora do Alcance | CAG5 Sem Data ou Horário |
|-----------------------------------------------|---------------------------------|----------------|--------------------------|----------------------|--------------------------|
| Data e Horário Específicos Informados         | Verdadeiro                      | Verdadeiro     | Verdadeiro               | Verdadeiro           | Falso                    |
| Campo Já Reservado para Data e Horário        | Falso                           | Verdadeiro     | Falso                    | Falso                | Verdadeiro               |
| Critérios de Busca Inválidos                  | Falso                           | Falso          | Verdadeiro               | Falso                | Verdadeiro               |
| Busca em Área Fora do Alcance                 | Falso                           | Falso          | Falso                    | Verdadeiro           | Verdadeiro               |
| Sem Data ou Horário Especificado              | Falso                           | Falso          | Verdadeiro               | Verdadeiro           | Verdadeiro               |
| Verificar Disponibilidade de Campos           | "Campos disponíveis encontrados com sucesso." | "Nenhum campo disponível encontrado para a data e horário." | "Falha na verificação: critérios de busca inválidos." | "Falha na verificação: área fora do alcance do serviço." | "Falha na verificação: data e horário são necessários." |
