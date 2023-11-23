## Tabela de Cenários

| ID do Cenário | Descrição                                          | Resultado Esperado                             |
|---------------|----------------------------------------------------|------------------------------------------------|
| R1            | Geração de relatório de reservas diárias           | "Relatório de reservas diárias gerado com sucesso." |
| R2            | Geração de relatório de receitas mensais           | "Relatório de receitas mensais gerado com sucesso." |
| R3            | Tentativa de geração de relatório sem permissão    | "Falha na geração de relatório: permissão insuficiente." |
| R4            | Geração de relatório com filtro de data inválido   | "Falha na geração de relatório: filtro de data inválido." |
| R5            | Geração de relatório em período sem dados          | "Falha na geração de relatório: sem dados para o período selecionado." |

## Tabela de Decisão

| Condição / Ação                      | R1 Reservas Diárias | R2 Receitas Mensais | R3 Sem Permissão | R4 Filtro Inválido | R5 Sem Dados |
|--------------------------------------|---------------------|---------------------|------------------|--------------------|--------------|
| Relatório de Reservas Diárias        | Verdadeiro          | Falso               | Verdadeiro       | Verdadeiro         | Verdadeiro   |
| Relatório de Receitas Mensais        | Falso               | Verdadeiro          | Verdadeiro       | Verdadeiro         | Verdadeiro   |
| Usuário Sem Permissão de Acesso      | Falso               | Falso               | Verdadeiro       | Falso              | Falso        |
| Filtro de Data Inválido              | Falso               | Falso               | Falso            | Verdadeiro         | Falso        |
| Período Sem Dados                    | Falso               | Falso               | Falso            | Falso              | Verdadeiro   |
| Gerar Relatório                      | "Relatório de reservas diárias gerado com sucesso." | "Relatório de receitas mensais gerado com sucesso." | "Falha na geração de relatório: permissão insuficiente." | "Falha na geração de relatório: filtro de data inválido." | "Falha na geração de relatório: sem dados para o período selecionado." |
