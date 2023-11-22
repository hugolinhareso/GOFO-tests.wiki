|                    | CSU007 - Relatório            |
|:------------------:|:-----------------------------:|
| ID da História     | US #7                         |
| Nome               | Relatório                     |
| Atores             | Jogador                       |
| Descrição          | Como Jogador, gostaria de poder explicar problemas que enfrentei, utilizando a página de relatórios para informar sobre o playground. |
| Pré-Condições      | O jogador deve estar registrado no sistema para fazer um relatório. |
| Pós-Condições      | O jogador pode descrever seu problema ao reservar um playground ou problemas enfrentados com o proprietário do playground. |
| Critérios de Aceitação | O jogador pode fazer um relatório descrevendo os problemas enfrentados ao reservar um playground ou com o proprietário do playground. O relatório é enviado ao administrador do aplicativo para resolução. |

***

### Fluxo Principal:
	1. O jogador insere seu problema.
	2. O sistema envia o relatório ao administrador.
	3. O administrador resolve o problema, e o sistema notifica o jogador que o problema foi resolvido e o playground pode ser reativado.

***

### Fluxo de Exceção:
	1. O jogador insere seu problema.
	2. O sistema envia o relatório ao administrador.
	3. O administrador não consegue resolver o problema, e o sistema notifica o jogador que o problema não foi resolvido e o playground pode ser excluído.