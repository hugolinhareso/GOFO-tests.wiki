|					|                            CSU001 - Cadastro de usuários                                  |
|:-----------------:|:-------------------------------------------------------------------------------------:|
| ID da História    | US #1                                                                                  |
| Nome              | Cadastro de Usuários                                                                  |
| Atores            | Jogador, Proprietário do Playground                                                    |
| Descrição         | Como um Jogador/Proprietário do Playground, gostaria de inserir minhas informações para criar meu perfil. |
| Pré-Condições     | Informações do usuário necessárias para registro no sistema. Página de perfil do usuário disponível. |
| Pós-Condições     | Dado que estou na página de cadastro, quando preencho "Nome de usuário", "Senha", "E-mail" e outros campos com minhas credenciais e clico no botão de cadastro, o sistema cria meu perfil. |
| Critérios de Aceitação | O usuário deve estar na página de cadastro. Os campos de "Nome de usuário", "Senha", "E-mail" devem ser preenchidos e o botão de cadastro pressionado. O sistema cria o perfil do usuário. |


***

### Fluxo Principal:
	1. O usuário insere o nome.
	2. O sistema salva os dados até a verificação.
	3. O usuário insere o e-mail.
	4. O sistema salva os dados até a verificação.
	5. O usuário insere a senha.
	6. O sistema salva os dados até a verificação.
	7. O usuário insere o número.
	8. O sistema salva os dados até a verificação.
	9. O usuário insere a localização padrão.
	10. O sistema salva os dados até a verificação.
	11. O usuário clica em enviar.
	12. O sistema salva os dados.

***

### Fluxo de Exceção:
	1. O usuário insere números no nome ou domínio de e-mail incorreto.
	2. O sistema recusa os dados incorretos.