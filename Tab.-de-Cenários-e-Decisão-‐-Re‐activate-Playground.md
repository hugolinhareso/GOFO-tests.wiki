## Tabela de Cenários

| ID do Cenário | Descrição                                                            | Resultado Esperado                                    |
|---------------|----------------------------------------------------------------------|-------------------------------------------------------|
| RAP1          | Reativação de um campo suspenso por um administrador autorizado      | "Campo reativado com sucesso."                        |
| RAP2          | Tentativa de reativação de campo por usuário sem autorização         | "Falha na reativação: usuário sem autorização."       |
| RAP3          | Reativação de um campo já ativo                                      | "Falha na reativação: campo já está ativo."           |
| RAP4          | Reativação de um campo com notificação eficaz aos usuários           | "Campo reativado e usuários notificados com sucesso." |
| RAP5          | Reativação de um campo não existente                                 | "Falha na reativação: campo não encontrado."          |

## Tabela de Decisão

| Condição / Ação                             | RAP1 Suspenso e Autorizado | RAP2 Sem Autorização | RAP3 Já Ativo | RAP4 Comunicação Eficaz | RAP5 Não Existente |
|---------------------------------------------|----------------------------|----------------------|---------------|-------------------------|--------------------|
| Campo Atualmente Suspenso                   | Verdadeiro                 | Verdadeiro           | Falso          | Verdadeiro              | Verdadeiro         |
| Usuário com Autorização                     | Verdadeiro                 | Falso                | Verdadeiro     | Verdadeiro              | Verdadeiro         |
| Campo Já Está Ativo                         | Falso                      | Falso                | Verdadeiro     | Falso                   | Falso              |
| Comunicação Eficaz aos Usuários             | Falso                      | Falso                | Falso          | Verdadeiro              | Falso              |
| Campo Não Existe                            | Falso                      | Falso                | Falso          | Falso                   | Verdadeiro         |
| Realizar Reativação do Campo                | "Campo reativado com sucesso." | "Falha na reativação: usuário sem autorização." | "Falha na reativação: campo já está ativo." | "Campo reativado e usuários notificados com sucesso." | "Falha na reativação: campo não encontrado." |
