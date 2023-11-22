|					|                            CSU002 - Cadastro de playground                                  |
|:-----------------:|:-------------------------------------------------------------------------------------:|
| ID da História    | US #2                                                                                  |
| Nome              | Cadastro de Playground                                                                |
| Atores            | Proprietário do Playground                                                             |
| Descrição         | Como Proprietário de Playground, gostaria de inserir informações do meu playground para adicioná-lo ao aplicativo. |
| Pré-Condições     | Informações do playground |
| Pós-Condições     | Dado que o proprietário do playground está na página de criação do playground, quando ele preenche "Localização", "Horas disponíveis", "Preço por hora" e outros campos e clica no botão "Enviar solicitação para administração", o sistema envia a solicitação para o administrador e cria o playground. |
| Critérios de Aceitação | O proprietário do playground deve preencher os campos de "Localização", "Horas disponíveis", "Preço por hora" e outros, e clicar no botão de envio. O sistema envia a solicitação para o administrador e cria o playground. |

***

### Fluxo Principal:
	1. Inserir localização.
	2. O sistema salva os dados até a verificação.
	3. Inserir tamanho.
	4. O sistema salva os dados até a verificação.
	5. Inserir horas disponíveis.
	6. O sistema salva os dados até a verificação.
	7. Inserir preço por hora.
	8. O sistema salva os dados até a verificação.
	9. Inserir período de cancelamento.
	10. O sistema salva os dados até a verificação.
	11. Clicar em enviar solicitação para administração.
	12. O sistema salva os dados e cria o playground.

***

### Fluxo de Exceção:
	1. O usuário não preenche um dos campos de entrada.
	2. O sistema envia uma mensagem solicitando o preenchimento do campo faltante.