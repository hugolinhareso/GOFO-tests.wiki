## Tabela de Cenários

| ID do Cenário | Descrição                                                | Resultado Esperado                                 |
|---------------|----------------------------------------------------------|----------------------------------------------------|
| E1            | Envio de e-mail com endereço de e-mail válido            | "E-mail enviado com sucesso."                      |
| E2            | Envio de e-mail com endereço de e-mail inválido          | "Falha no envio: endereço de e-mail inválido."     |
| E3            | Recebimento de e-mail                                    | "E-mail recebido com sucesso."                     |
| E4            | Falha na conexão durante o envio de e-mail               | "Falha no envio: problema de conexão."             |
| E5            | Tentativa de envio de e-mail sem conteúdo                | "Falha no envio: e-mail sem conteúdo."             |

## Tabela de Decisão

| Condição / Ação                           | E1 Endereço Válido | E2 Endereço Inválido | E3 Recebimento | E4 Conexão Falha | E5 Sem Conteúdo |
|-------------------------------------------|--------------------|----------------------|----------------|------------------|-----------------|
| Endereço de E-mail Válido                 | Verdadeiro         | Falso                | Não Aplicável  | Verdadeiro       | Verdadeiro      |
| Endereço de E-mail Inválido               | Falso              | Verdadeiro           | Não Aplicável  | Falso            | Falso           |
| Conexão de Rede Estável                   | Verdadeiro         | Verdadeiro           | Verdadeiro     | Falso            | Verdadeiro      |
| Conteúdo do E-mail Presente               | Verdadeiro         | Verdadeiro           | Verdadeiro     | Verdadeiro       | Falso           |
| Realizar Ação de E-mail                   | "E-mail enviado com sucesso." | "Falha no envio: endereço de e-mail inválido." | "E-mail recebido com sucesso." | "Falha no envio: problema de conexão." | "Falha no envio: e-mail sem conteúdo." |
