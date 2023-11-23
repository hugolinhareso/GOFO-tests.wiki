## Tabela de Cenários

| ID do Cenário | Descrição                                         | Resultado Esperado                                 |
|---------------|---------------------------------------------------|----------------------------------------------------|
| CB1           | Usuário autenticado verifica seu saldo            | "Saldo exibido com sucesso."                       |
| CB2           | Usuário não autenticado tenta verificar o saldo   | "Falha na verificação: usuário não autenticado."   |
| CB3           | Erro no sistema ao tentar acessar o saldo         | "Falha na verificação: erro ao acessar as informações." |

## Tabela de Decisão

| Condição / Ação                      | CB1 Usuário Autenticado | CB2 Usuário Não Autenticado | CB3 Erro no Sistema |
|--------------------------------------|-------------------------|-----------------------------|---------------------|
| Usuário Autenticado                  | Verdadeiro              | Falso                       | Verdadeiro          |
| Usuário Não Autenticado              | Falso                   | Verdadeiro                  | Falso               |
| Erro ao Acessar Informações do Saldo | Falso                   | Falso                       | Verdadeiro          |
| Verificar Saldo                      | "Saldo exibido com sucesso." | "Falha na verificação: usuário não autenticado." | "Falha na verificação: erro ao acessar as informações." |
