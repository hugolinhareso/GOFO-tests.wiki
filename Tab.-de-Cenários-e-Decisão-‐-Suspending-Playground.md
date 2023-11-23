## Tabela de Cenários

| ID do Cenário | Descrição                                                      | Resultado Esperado                                    |
|---------------|----------------------------------------------------------------|-------------------------------------------------------|
| SPG1          | Suspensão de campo por razões válidas por um administrador     | "Campo suspenso com sucesso."                         |
| SPG2          | Tentativa de suspensão de campo sem autorização                | "Falha na suspensão: usuário sem autorização."        |
| SPG3          | Suspensão de campo por razões inválidas                        | "Falha na suspensão: motivo inválido."                |
| SPG4          | Suspensão de campo já suspenso                                 | "Falha na suspensão: campo já está suspenso."         |
| SPG5          | Suspensão de campo com comunicação eficaz aos usuários afetados | "Campo suspenso e usuários notificados com sucesso."  |

## Tabela de Decisão

| Condição / Ação                            | SPG1 Razões Válidas | SPG2 Sem Autorização | SPG3 Motivo Inválido | SPG4 Já Suspenso | SPG5 Comunicação Eficaz |
|--------------------------------------------|---------------------|----------------------|----------------------|-----------------|-------------------------|
| Razões Válidas para Suspensão              | Verdadeiro          | Verdadeiro           | Falso                | Verdadeiro      | Verdadeiro              |
| Usuário com Autorização                    | Verdadeiro          | Falso                | Verdadeiro           | Verdadeiro      | Verdadeiro              |
| Campo Já Está Suspenso                     | Falso               | Falso                | Falso                | Verdadeiro      | Verdadeiro              |
| Comunicação Eficaz aos Usuários            | Falso               | Falso                | Falso                | Falso           | Verdadeiro              |
| Realizar Suspensão do Campo                | "Campo suspenso com sucesso." | "Falha na suspensão: usuário sem autorização." | "Falha na suspensão: motivo inválido." | "Falha na suspensão: campo já está suspenso." | "Campo suspenso e usuários notificados com sucesso." |
