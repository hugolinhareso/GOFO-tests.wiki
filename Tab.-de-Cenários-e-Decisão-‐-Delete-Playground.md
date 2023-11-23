## Tabela de Cenários

| ID do Cenário | Descrição                                                          | Resultado Esperado                                  |
|---------------|--------------------------------------------------------------------|-----------------------------------------------------|
| DPG1          | Remoção de um campo existente por um administrador autorizado      | "Campo removido com sucesso."                       |
| DPG2          | Tentativa de remoção de campo por usuário sem autorização          | "Falha na remoção: usuário sem autorização."        |
| DPG3          | Tentativa de remoção de um campo não existente                     | "Falha na remoção: campo não encontrado."           |
| DPG4          | Remoção de um campo com reservas futuras                           | "Campo removido com sucesso, reservas afetadas notificadas." |
| DPG5          | Remoção de um campo sem reservas ativas                            | "Campo removido com sucesso, sem impacto em reservas." |

## Tabela de Decisão

| Condição / Ação                               | DPG1 Existente e Autorizado | DPG2 Sem Autorização | DPG3 Não Existente | DPG4 Com Reservas Futuras | DPG5 Sem Reservas |
|-----------------------------------------------|-----------------------------|----------------------|--------------------|---------------------------|-------------------|
| Campo Existente                               | Verdadeiro                  | Verdadeiro           | Falso              | Verdadeiro                | Verdadeiro        |
| Usuário com Autorização                       | Verdadeiro                  | Falso                | Verdadeiro         | Verdadeiro                | Verdadeiro        |
| Campo Não Existente                           | Falso                       | Falso                | Verdadeiro         | Falso                     | Falso             |
| Campo com Reservas Futuras                    | Falso                       | Falso                | Falso              | Verdadeiro                | Falso             |
| Realizar Remoção do Campo                     | "Campo removido com sucesso." | "Falha na remoção: usuário sem autorização." | "Falha na remoção: campo não encontrado." | "Campo removido com sucesso, reservas afetadas notificadas." | "Campo removido com sucesso, sem impacto em reservas." |
