## Tabela de Cenários

| ID do Cenário | Descrição                                               | Resultado Esperado                                       |
|---------------|---------------------------------------------------------|----------------------------------------------------------|
| SI1           | Envio de convite para usuário existente                 | "Convite enviado com sucesso."                           |
| SI2           | Envio de convite para usuário não existente             | "Falha no envio do convite: usuário não encontrado."     |
| SI3           | Envio de convite por usuário sem permissão de envio     | "Falha no envio do convite: permissão insuficiente."     |
| SI4           | Envio de convite duplicado para o mesmo usuário         | "Falha no envio do convite: convite já enviado."         |
| SI5           | Envio de convite quando o limite de convites foi atingido | "Falha no envio do convite: limite de convites atingido."|

## Tabela de Decisão

| Condição / Ação                             | SI1 Usuário Existente | SI2 Usuário Não Existente | SI3 Sem Permissão | SI4 Convite Duplicado | SI5 Limite Atingido |
|---------------------------------------------|-----------------------|---------------------------|-------------------|-----------------------|---------------------|
| Destinatário do Convite Existe              | Verdadeiro            | Falso                     | Verdadeiro        | Verdadeiro            | Verdadeiro          |
| Destinatário do Convite Não Existe          | Falso                 | Verdadeiro                | Falso             | Falso                 | Falso               |
| Usuário Sem Permissão de Envio              | Falso                 | Falso                     | Verdadeiro        | Falso                 | Falso               |
| Convite Já Enviado Anteriormente            | Falso                 | Falso                     | Falso             | Verdadeiro            | Falso               |
| Limite de Convites Enviados Atingido        | Falso                 | Falso                     | Falso             | Falso                 | Verdadeiro          |
| Enviar Convite                              | "Convite enviado com sucesso." | "Falha no envio do convite: usuário não encontrado." | "Falha no envio do convite: permissão insuficiente." | "Falha no envio do convite: convite já enviado." | "Falha no envio do convite: limite de convites atingido." |
