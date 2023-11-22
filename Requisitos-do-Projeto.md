### Requisitos Funcionais
1. Registro para os usuários: adicionar seu nome, id, senha, e-mail, número de telefone e localização padrão.
2. Registro para o playground: seu nome, localização, tamanho, horas disponíveis, preço por hora e período de cancelamento.
3. Administrador verificando os dados inseridos para a aprovação do playground para que os jogadores comecem a reservá-lo.
4. Suspensão do playground se o proprietário realizar atividades fraudulentas como dupla reserva ou se o playground receber muitas reclamações dos jogadores.
5. Administrador pode reativar o playground novamente ou deletá-lo completamente.
6. Denúncia do playground se os jogadores enfrentarem qualquer problema nele.
7. eWallet: permite que os jogadores paguem pelas reservas, permite que os proprietários dos terrenos coletem seu dinheiro, permite que os jogadores adicionem dinheiro à sua eWallet e que os proprietários dos terrenos retirem o dinheiro dela. Qualquer usuário pode verificar o dinheiro em sua eWallet ou transferir parte dele para outra eWallet.
8. Proprietário do playground definindo e alterando as horas disponíveis para reserva para o playground.
9. Jogador configurando o processo de reserva: Verificando terrenos disponíveis e horários, selecionando o(s) horário(s) livre(s).
10. Cálculo do preço total: pagamento do valor de sua eWallet para a eWallet do proprietário.
11. Jogador pode pesquisar os playgrounds usando uma localização específica em datas específicas e filtrá-los pelos horários e data selecionados.
12. Administrador atualiza o status do(s) horário(s) reservado(s) para que ninguém mais possa reservar.
13. Jogador enviando convite para seus membros da equipe por e-mail.
14. Jogador cria uma equipe: inserir nomes individuais (outros jogadores) e e-mails.
15. Jogador cancela uma reserva (dentro do período de cancelamento).

### Requisitos Não Funcionais

1. **Desempenho**: o processo de registro levará de 3 a 4 ms; criar o processo de equipe e escolher a equipe levará de 2,5 ms a 3,2 ms.
2. **Segurança**: Usaremos Aman como um serviço externo para conectar as eWallets dos jogadores e dos proprietários dos playgrounds.
3. **Acessibilidade**: Qualquer um poderá acessar o aplicativo e se registrar como jogador ou proprietário de playground se atingir os dados especificados no registro.
4. **Usabilidade**: O sistema não se limita a um nível específico da comunidade ou grau específico de educação, mas qualquer um pode usá-lo.
5. **Escalabilidade**: O sistema deve ser capaz de suportar até 500 jogadores e proprietários de playgrounds simultaneamente.
6. **Confiabilidade**: O sistema enviará um e-mail de verificação para verificar a validade das informações.
7. **Portabilidade**: O design será responsivo, então a portabilidade será fácil de qualquer dispositivo.

