## Tabela de Cenários

| ID do Cenário | Descrição                                               | Resultado Esperado                                   |
|---------------|---------------------------------------------------------|------------------------------------------------------|
| SAH1          | Definir horários disponíveis sem conflitos              | "Horários disponíveis definidos com sucesso."        |
| SAH2          | Definir horários que entram em conflito com reservas existentes | "Falha na definição de horários: conflito com reservas existentes." |
| SAH3          | Definir horários fora do intervalo permitido             | "Falha na definição de horários: horário fora do intervalo permitido." |
| SAH4          | Usuário sem permissão tenta definir horários            | "Falha na definição de horários: permissão insuficiente." |
| SAH5          | Definir horários com formato inválido                   | "Falha na definição de horários: formato de horário inválido." |

## Tabela de Decisão

| Condição / Ação                         | SAH1 Sem Conflitos | SAH2 Conflito com Reservas | SAH3 Fora do Intervalo | SAH4 Sem Permissão | SAH5 Formato Inválido |
|-----------------------------------------|--------------------|----------------------------|------------------------|--------------------|-----------------------|
| Horários Definidos Sem Conflitos         | Verdadeiro         | Falso                      | Verdadeiro             | Verdadeiro         | Verdadeiro            |
| Conflito com Reservas Existentes         | Falso              | Verdadeiro                 | Falso                  | Falso              | Falso                 |
| Horário Fora do Intervalo Permitido      | Falso              | Falso                      | Verdadeiro             | Falso              | Falso                 |
| Usuário Sem Permissão                    | Falso              | Falso                      | Falso                  | Verdadeiro         | Falso                 |
| Formato de Horário Inválido              | Falso              | Falso                      | Falso                  | Falso              | Verdadeiro            |
| Definir Horários Disponíveis             | "Horários disponíveis definidos com sucesso." | "Falha na definição de horários: conflito com reservas existentes." | "Falha na definição de horários: horário fora do intervalo permitido." | "Falha na definição de horários: permissão insuficiente." | "Falha na definição de horários: formato de horário inválido." |
