## Tabela de Cenários

| ID do Cenário | Descrição                                             | Resultado Esperado                                    |
|---------------|-------------------------------------------------------|-------------------------------------------------------|
| DA1           | Aprovação de dados válidos por um usuário autorizado  | "Dados aprovados com sucesso."                        |
| DA2           | Tentativa de aprovação de dados inválidos             | "Falha na aprovação: dados inválidos."                |
| DA3           | Usuário não autorizado tenta aprovar dados            | "Falha na aprovação: usuário não tem autorização."    |
| DA4           | Aprovação de dados em desacordo com as regras         | "Falha na aprovação: dados não estão em conformidade."|
| DA5           | Aprovação de dados pendentes por muito tempo          | "Dados aprovados, mas com atraso significativo."      |

## Tabela de Decisão

| Condição / Ação                              | DA1 Usuário Autorizado | DA2 Dados Inválidos | DA3 Usuário Não Autorizado | DA4 Fora das Regras | DA5 Atraso Significativo |
|----------------------------------------------|------------------------|---------------------|----------------------------|---------------------|--------------------------|
| Dados Válidos e Conformes                    | Verdadeiro             | Falso               | Verdadeiro                 | Falso               | Verdadeiro               |
| Usuário com Autorização de Aprovação         | Verdadeiro             | Verdadeiro          | Falso                      | Verdadeiro          | Verdadeiro               |
| Dados Inválidos ou Incompletos               | Falso                  | Verdadeiro          | Falso                      | Verdadeiro          | Falso                    |
| Aprovação em Desacordo com as Regras         | Falso                  | Falso               | Verdadeiro                 | Verdadeiro          | Falso                    |
| Atraso Significativo na Aprovação            | Falso                  | Falso               | Falso                      | Falso               | Verdadeiro               |
| Realizar Aprovação                           | "Dados aprovados com sucesso." | "Falha na aprovação: dados inválidos." | "Falha na aprovação: usuário não tem autorização." | "Falha na aprovação: dados não estão em conformidade." | "Dados aprovados, mas com atraso significativo." |
