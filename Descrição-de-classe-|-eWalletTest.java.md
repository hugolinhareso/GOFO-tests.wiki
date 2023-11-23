| Nome do Teste                                  | Descrição                                                          | Métodos/Funções Testadas     |
|------------------------------------------------|--------------------------------------------------------------------|------------------------------|
| `DeveRetornarOkQuandoTiverSaldo`               | Testa a definição e obtenção do saldo na carteira eletrônica.      | `setBalance`, `getBalance`   |
| `DeveRetornarOkQuandoTentativaDeposito`        | Verifica a funcionalidade de depósito na carteira eletrônica.      | `setBalance`, `deposit`, `getBalance` |
| `DeveRetornarOkQuandoSaldoSairDaConta`         | Testa a funcionalidade de retirada de saldo da carteira eletrônica.| `setBalance`, `withdraw`, `getBalance` |
| `DeveRetornarOkQuandoSolicitarVisualizacaoSaldop` | Verifica a visualização do saldo na carteira eletrônica.          | `setBalance`, `getBalance`   |

***

**Link para a classe de Teste:** [eWalletTest.java](https://github.com/hugolinhareso/GOFO-tests/blob/develop/GOFO%20Implementation/src/test/java/System/eWalletTest.java)