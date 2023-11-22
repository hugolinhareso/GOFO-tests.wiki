|                    | CSU004 - Reserva |
|:------------------:|:----------------:|
| ID da História     | US #4            |
| Nome               | Reserva          |
| Atores             | Jogador          |
| Descrição          | Como Jogador, gostaria de escolher um playground disponível e um horário livre no sistema e convidar minha equipe por e-mail. |
| Pré-Condições      | O jogador deve estar registrado. |
| Pós-Condições      | O sistema confirma a reserva e o jogador paga o proprietário do playground através da carteira eletrônica. |
| Critérios de Aceitação | O jogador escolhe o playground disponível encontrado no sistema, os horários livres, e envia convites por e-mail para sua equipe. O aplicativo reserva o playground. |

***

### Fluxo Principal:
	1. O jogador escolhe um playground disponível.
	2. O sistema verifica se o playground está disponível.
	3. O jogador escolhe um horário livre.
	4. O sistema verifica se o horário está disponível.
	5. O jogador convida sua equipe por e-mail.
	6. O sistema envia e-mails com detalhes sobre o playground e o horário reservado.

***

### Fluxo de Exceção:
	1. O jogador escolhe um playground indisponível.
	2. O sistema recusa a reserva e oferece outro playground.
	3. O jogador convida sua equipe com e-mails incorretos.
	4. O sistema recusa os convites devido a e-mails incorretos.