## Tabela de Cenários

| ID do Cenário | Descrição                                              | Resultado Esperado                                  |
|---------------|--------------------------------------------------------|-----------------------------------------------------|
| RG1           | Registro com todos os dados válidos                    | "Registro concluído com sucesso."                   |
| RG2           | Registro com email já existente                        | "Falha no registro: email já cadastrado."           |
| RG3           | Registro com senha fraca                               | "Falha no registro: senha não atende aos critérios."|
| RG4           | Registro sem aceitação dos termos de uso               | "Falha no registro: aceitação dos termos é obrigatória."|
| RG5           | Registro com dados incompletos                         | "Falha no registro: dados incompletos."             |

## Tabela de Decisão

| Condição / Ação                      | RG1 Dados Válidos | RG2 Email Existente | RG3 Senha Fraca | RG4 Sem Termos | RG5 Dados Incompletos |
|--------------------------------------|-------------------|---------------------|-----------------|----------------|-----------------------|
| Todos os Dados Válidos               | Verdadeiro        | Verdadeiro          | Verdadeiro      | Verdadeiro     | Falso                 |
| Email Já Cadastrado                  | Falso             | Verdadeiro          | Falso           | Falso          | Falso                 |
| Senha Não Atende aos Critérios       | Falso             | Falso               | Verdadeiro      | Falso          | Falso                 |
| Termos de Uso Não Aceitos            | Falso             | Falso               | Falso           | Verdadeiro     | Falso                 |
| Dados Incompletos                    | Falso             | Falso               | Falso           | Falso          | Verdadeiro            |
| Realizar Registro                    | "Registro concluído com sucesso." | "Falha no registro: email já cadastrado." | "Falha no registro: senha não atende aos critérios." | "Falha no registro: aceitação dos termos é obrigatória." | "Falha no registro: dados incompletos." |
