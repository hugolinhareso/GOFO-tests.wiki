## Tabela de Cenários

| ID do Cenário | Descrição                                        | Resultado Esperado                               |
|---------------|--------------------------------------------------|--------------------------------------------------|
| CT1           | Criação de equipe com todos os dados válidos     | "Equipe criada com sucesso."                     |
| CT2           | Criação de equipe sem nome                       | "Falha na criação da equipe: nome é obrigatório."|
| CT3           | Criação de equipe por usuário não autenticado    | "Falha na criação da equipe: usuário não autenticado."|
| CT4           | Criação de equipe excedendo o limite de membros  | "Falha na criação da equipe: limite de membros excedido."|
| CT5           | Criação de equipe com nome já existente          | "Falha na criação da equipe: nome já em uso."    |

## Tabela de Decisão

| Condição / Ação                      | CT1 Dados Válidos | CT2 Sem Nome | CT3 Usuário Não Autenticado | CT4 Limite de Membros | CT5 Nome Existente |
|--------------------------------------|-------------------|--------------|-----------------------------|-----------------------|--------------------|
| Todos os Dados Válidos               | Verdadeiro        | Falso        | Verdadeiro                  | Verdadeiro            | Verdadeiro         |
| Nome da Equipe Ausente               | Falso             | Verdadeiro   | Falso                       | Falso                 | Falso              |
| Usuário Não Autenticado              | Falso             | Falso        | Verdadeiro                  | Falso                 | Falso              |
| Limite de Membros Excedido           | Falso             | Falso        | Falso                       | Verdadeiro            | Falso              |
| Nome da Equipe Já em Uso             | Falso             | Falso        | Falso                       | Falso                 | Verdadeiro         |
| Criar Equipe                         | "Equipe criada com sucesso." | "Falha na criação da equipe: nome é obrigatório." | "Falha na criação da equipe: usuário não autenticado." | "Falha na criação da equipe: limite de membros excedido." | "Falha na criação da equipe: nome já em uso." |
