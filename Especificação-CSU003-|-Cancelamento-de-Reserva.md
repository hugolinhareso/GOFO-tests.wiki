|					|                            CSU003 - Cancelamento de Reserva                                 |
|:-----------------:|:-------------------------------------------------------------------------------------:|
| ID da História    | US #3                                                                                  |
| Nome              | Cancelamento de Reserva                                                               |
| Atores            | Jogador                                                                                |
| Descrição         | Como jogador, gostaria de poder cancelar a reserva do campo de futebol, desde que esteja dentro do período de cancelamento. |
| Pré-Condições     | O jogador fez uma reserva no sistema.                                                 |
| Pós-Condições     | Dado que o jogador pode acessar a página de cancelamento de reserva e optar por cancelá-la, o sistema removerá a reserva e liberará o horário novamente. |
| Critérios de Aceitação | O jogador deve acessar a página de cancelamento de reserva e pressionar o botão de cancelamento. O sistema então remove a reserva e torna o horário disponível novamente. |

***

### Fluxo Principal:
	1. O jogador solicita o cancelamento de sua reserva.
	2. O sistema permite ao jogador ou ao proprietário do campo editar seu perfil.
	3. O jogador ou proprietário do campo edita suas informações.
	4. O sistema atualiza o perfil com os novos dados.
	5. Após a alteração no perfil do jogador, o sistema muda o status do campo para disponível.
	
***

### Fluxo de Exceção:
	1. O jogador solicita o cancelamento de sua reserva.
	2. O sistema verifica se o período de cancelamento já terminou. Se sim, o sistema não pode cancelar ou atualizar a reserva.
