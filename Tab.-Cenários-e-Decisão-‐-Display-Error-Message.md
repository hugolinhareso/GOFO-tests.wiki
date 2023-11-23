# Caso de uso: Display Error Message

## Tabela de Cenários

| ID do Cenário | Descrição                                          | Mensagem de Erro Esperada                                      |
|---------------|----------------------------------------------------|---------------------------------------------------------------|
| S1            | Usuário insere email inválido durante o cadastro   | "Formato de email inválido. Por favor, insira um email válido." |
| S2            | Usuário tenta reservar um campo em um horário indisponível | "Horário selecionado indisponível. Por favor, escolha outro horário." |
| S3            | Falha no processo de pagamento devido a um problema de rede | "Falha no pagamento devido a um erro de rede. Por favor, tente novamente." |
| S4            | Erro de servidor durante a recuperação de dados    | "Erro de servidor. Por favor, tente novamente mais tarde."     |

## Tabela de Decisão

| Condição / Ação                | S1 Email Inválido | S2 Horário Indisponível | S3 Problema de Rede | S4 Erro de Servidor |
|--------------------------------|-------------------|-------------------------|---------------------|---------------------|
| Entrada de Email Inválido       | Verdadeiro        | Falso                   | Falso               | Falso               |
| Escolha de Horário Indisponível | Falso             | Verdadeiro              | Falso               | Falso               |
| Erro de Rede Durante Pagamento  | Falso             | Falso                   | Verdadeiro          | Falso               |
| Erro de Servidor Durante Operação | Falso           | Falso                   | Falso               | Verdadeiro          |
| Exibir Mensagem de Erro         | "Formato de email inválido..." | "Horário selecionado indisponível..." | "Falha no pagamento devido a um erro de rede..." | "Erro de servidor. Por favor, tente novamente mais tarde." |
