|                    | CSU005 - Ewallet |
|:------------------:|:----------------:|
| ID da História     | US #5            |
| Nome               | Ewallet          |
| Atores             | Jogador, Proprietário do Playground |
| Descrição          | Como um Jogador/Proprietário do Playground, gostaria de poder pagar o proprietário do playground pelo valor da reserva usando uma carteira eletrônica. |
| Pré-Condições      | O jogador deve estar registrado no aplicativo e ter uma reserva de playground. |
| Pós-Condições      | O jogador paga o dinheiro ao proprietário do playground. |
| Critérios de Aceitação | O jogador paga o dinheiro ao proprietário do playground através da carteira eletrônica, inserindo seu ID ou número da conta e senha. O sistema então transfere o pagamento. |

***

### Fluxo Principal:
	1. O jogador insere o ID e a senha.
	2. O sistema verifica o ID e a senha.
	3. O jogador envia o dinheiro da reserva.
	4. O sistema verifica o valor e transfere para a conta do proprietário do playground.

***

### Fluxo de Exceção:
	1. O jogador insere uma senha ou ID incorretos.
	2. O sistema solicita que o jogador reinsira o ID e a senha.
	3. O jogador envia um valor insuficiente para a reserva.
	4. O sistema recusa a reserva e solicita um valor adequado para a reserva.