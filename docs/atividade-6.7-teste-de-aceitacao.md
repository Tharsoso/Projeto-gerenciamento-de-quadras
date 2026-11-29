# Atividade 6.7 · Teste de aceitação com o proprietário (H1 a H12)
 
Autor: Arthur · Branch: feat/6.7-teste-de-aceitacao, criada a partir da main.
 
## 1. O que foi feito
 
Este documento é o **roteiro de aceitação**: o proprietário (ou quem faz o papel dele) usa o sistema, passo a passo, e confirma se ele faz o que o Documento de Visão prometeu. Os cenários partem dos casos **Principais** de cada história (H1 a H12) da atividade 6.1, escritos em linguagem de quem usa, sem termos técnicos.
 
Diferente das tasks 6.2 a 6.5, aqui **ninguém roda um teste automatizado**: a pessoa clica, olha a tela e marca o resultado. Os testes automatizados já provam que o código faz o esperado. O de aceitação responde a outra pergunta: *isso resolve o problema do proprietário?*
 
Este roteiro também fecha os dois casos que a 6.1 deixou marcados "a fazer na 6.7": **CT-H6-06** e **CT-RNF10-01** (reserva concluída sem usar o link do WhatsApp), no cenário AC-H6-02.
 
| **O que**                            | **Onde** |
|--------------------------------------|----------|
| Roteiro dos cenários                 | Seção 4  |
| Perguntas de opinião ao proprietário | Seção 5  |
| Decisão final de aceite              | Seção 6  |
| Problemas encontrados                | Seção 7  |
 
## 2. Premissas
 
1.  **Há um único proprietário**, como na premissa em aberto da 6.1 (observação 3). Se o grupo validar outro número de administradores, o roteiro continua valendo.
2.  O teste roda no **projeto Supabase de testes**, nunca com dados de clientes reais. As reservas criadas aqui são apagadas ou canceladas no fim.
3.  Quem testa **segue o roteiro sem ajuda**. Se travar, isso é um achado, não uma dúvida a responder na hora (veja a seção 7).
4.  O e-mail e a senha do proprietário de teste vêm do Davi e **não são escritos neste documento**, porque o repositório é público.
## 3. Preparação
 
**Quem participa**
 
| **Papel**     | **Quem**                   | **O que faz**                                            |
|---------------|----------------------------|----------------------------------------------------------|
| Proprietário  | (nome de quem faz o papel) | Executa os passos do roteiro                             |
| Observador    | Arthur                     | Anota o resultado, o tempo e as dúvidas, sem ajudar      |
| Apoio técnico | Davi                       | Fornece a conta de teste e resolve problemas do ambiente |
 
**Ambiente**
 
1.  App aberto no navegador contra o projeto de testes (por exemplo, http://localhost:8080 ou o endereço publicado).
2.  Conta do proprietário de teste criada no Supabase (Authentication → Users).
3.  Duas abas ou dois navegadores: um como **cliente** (sem login) e outro como **proprietário** (logado). Os cenários H1, H2, H5 e H3 usam os dois ao mesmo tempo.
4.  Dados fictícios para os clientes:
| **Cliente** | **Nome**     | **Telefone**      |
|-------------|--------------|-------------------|
| A           | Maria Souza  | \(31\) 99999-0001 |
| B           | João Pereira | \(31\) 99999-0002 |
 
**Ordem dos cenários.** O roteiro segue a vida real do proprietário: primeiro ele entra e configura a quadra, depois os clientes reservam, e por fim ele acompanha e cancela. Por isso a numeração das histórias não é seguida na seção 4.
 
| **Bloco**              | **Histórias**    | **Quem usa** |
|------------------------|------------------|--------------|
| A. Entrar e configurar | H7, H8, H9, H4   | Proprietário |
| B. Reservar            | H1, H2, H6, H10  | Cliente      |
| C. Gerenciar           | H5, H11, H3, H12 | Proprietário |
 
## 4. Roteiro de aceitação
 
Marque cada cenário com **P** (passou), **F** (falhou) ou **R** (passou com ressalva, descrevendo na coluna de observação). Se falhar, registre também na seção 7.
 
### Bloco A · Entrar e configurar (proprietário)
 
**H7 · Login do proprietário**
 
| **ID**   | **Passos**                                                          | **Resultado esperado**                                                                                                         | **Resultado** | **Observação**                                             |
|----------|---------------------------------------------------------------------|--------------------------------------------------------------------------------------------------------------------------------|---------------|------------------------------------------------------------|
| AC-H7-01 | Na home pública, toque no ícone de pessoa no canto superior direito | Abre a tela "Área do proprietário" (CT-H7-10)                                                                                  | P             | Ícone encontrado de primeira                               |
| AC-H7-02 | Digite o e-mail e a senha corretos e toque em ENTRAR                | Abre o painel com os sete módulos: quadras, horários, preços, bloqueios, reservas, faturamento e feriados (CT-H7-01, CT-H7-11) | P             | Painel abriu em cerca de 2 s, com os sete módulos          |
| AC-H7-03 | Saia, volte ao login e digite uma senha errada                      | Mostra erro genérico, sem dizer se o e-mail ou a senha estão errados (CT-H7-02)                                                | P             | Mensagem "E-mail ou senha inválidos", sem dizer qual errou |
| AC-H7-04 | Entre de novo e toque em Sair                                       | A sessão é encerrada e volta à área pública (CT-H7-08)                                                                         | P             | Voltou para a home pública                                 |
 
**H8 · Cadastro e gestão de quadras**
 
| **ID**   | **Passos**                                                          | **Resultado esperado**                                    | **Resultado** | **Observação**                               |
|----------|---------------------------------------------------------------------|-----------------------------------------------------------|---------------|----------------------------------------------|
| AC-H8-01 | No painel, abra QUADRAS e cadastre "Quadra Teste 1" com piso saibro | A quadra aparece na lista como ativa (CT-H8-01, CT-H8-07) | P             | Quadra apareceu na lista como ativa          |
| AC-H8-02 | Tente cadastrar outra quadra com o mesmo nome                       | O sistema mostra o erro no campo e não duplica (CT-H8-03) | P             | Erro apareceu no campo do nome               |
| AC-H8-03 | Edite a quadra (por exemplo, mude a descrição) e salve              | A alteração fica salva (CT-H8-04)                         | P             | Descrição alterada e mantida após recarregar |
 
**H9 · Horário de funcionamento**
 
| **ID**   | **Passos**                                                           | **Resultado esperado**                                                            | **Resultado** | **Observação**                           |
|----------|----------------------------------------------------------------------|-----------------------------------------------------------------------------------|---------------|------------------------------------------|
| AC-H9-01 | Abra HORÁRIOS, escolha a quadra e defina 07h às 22h em todos os dias | O sistema salva e passa a oferecer 15 blocos de 1 hora, das 07h às 21h (CT-H9-01) | P             | Home mostrou 16 horários, das 07h às 22h |
| AC-H9-02 | Tente definir um fechamento antes da abertura                        | O botão de salvar fica bloqueado ou o sistema avisa (CT-H9-04)                    | P             | Botão de salvar ficou desligado          |
 
**H4 · Tabela de preços e feriados**
 
| **ID**   | **Passos**                                                                                                               | **Resultado esperado**                                                 | **Resultado** | **Observação**                                  |
|----------|--------------------------------------------------------------------------------------------------------------------------|------------------------------------------------------------------------|---------------|-------------------------------------------------|
| AC-H4-01 | Abra PREÇOS e cadastre R\$ 60 até as 18h e R\$ 90 das 18h às 22h, nos dias úteis; defina também o preço do fim de semana | A tabela é salva (CT-H4-01)                                            | P             | Preços salvos; conferi na home: R\$ 60 e R\$ 90 |
| AC-H4-02 | Cadastre uma faixa que se sobrepõe a outra                                                                               | O sistema barra o salvar e aponta as horas que se sobrepõem (CT-H4-02) | P             | O sistema barrou de forma correta               |
| AC-H4-03 | Abra FERIADOS e cadastre um feriado                                                                                      | O feriado entra na lista do ano (CT-H4-06)                             | P             | Feriado apareceu na lista do ano                |
 
### Bloco B · Reservar (cliente)
 
**H1 · Consultar quadras e horários** *(aba do cliente, sem login)*
 
| **ID**   | **Passos**                                               | **Resultado esperado**                                                                       | **Resultado** | **Observação**                                  |
|----------|----------------------------------------------------------|----------------------------------------------------------------------------------------------|---------------|-------------------------------------------------|
| AC-H1-01 | Abra a home e olhe o dia de hoje                         | Aparecem as quadras ativas e os blocos de 1 hora, com os livres mostrando o preço (CT-H1-01) | P             | Quadras e horários carregaram, livres com preço |
| AC-H1-02 | Toque na seta "‹" até chegar em hoje e tente voltar mais | O sistema não deixa ir para um dia que já passou (CT-H1-02)                                  | P             | A seta "‹" não passou de hoje                   |
| AC-H1-03 | Toque na seta "›" e depois em HOJE                       | A consulta recarrega para o dia escolhido e volta para hoje (CT-H1-10)                       | P             | Troca de dia e botão HOJE funcionaram           |
| AC-H1-04 | Toque em um horário livre                                | Abre a reserva já com quadra, data, hora e valor (CT-H1-06)                                  | P             | Reserva abriu com quadra, data, hora e valor    |
 
**H2 · Agendar horário sem login**
 
| **ID**   | **Passos**                                                               | **Resultado esperado**                                                                                                         | **Resultado** | **Observação**                                                       |
|----------|--------------------------------------------------------------------------|--------------------------------------------------------------------------------------------------------------------------------|---------------|----------------------------------------------------------------------|
| AC-H2-01 | Na tela de reserva, leia o aviso de dados pessoais                       | O aviso explica para que servem os dados e por quanto tempo ficam (CT-H2-12)                                                   | P             | Aviso de dados pessoais visível acima do botão                       |
| AC-H2-02 | Informe o nome "Maria Souza" e o telefone (31) 99999-0001 e confirme     | A reserva é feita e a confirmação mostra quadra, data, horário, valor e o código (CT-H2-01)                                    | P             | Confirmação mostrou o código da reserva                              |
| AC-H2-03 | Em outra reserva, digite um telefone sem o 9 ou sem DDD                  | O sistema pede a correção e não envia (CT-H2-02)                                                                               | P             | Pediu o telefone completo e não enviou                               |
| AC-H2-04 | Na aba do proprietário, abra RESERVAS                                    | A reserva da Maria aparece na lista (CT-H11-01)                                                                                | P             | Reserva da Maria apareceu na lista do proprietário                   |
| AC-H2-05 | Com a consulta do cliente B aberta, o cliente A reserva um horário livre | O horário deixa de aparecer como livre na tela do cliente B em até 5 segundos, sem recarregar a página (CT-H1-11, CT-RNF08-01) | P             | O horário sumiu na tela do cliente B em cerca de 3 s, sem recarregar |
| AC-H2-06 | Os clientes A e B tentam reservar o mesmo horário, quase juntos          | Só um consegue; o outro recebe o aviso para escolher outro horário (CT-H2-05)                                                  | P             | O segundo cliente recebeu o aviso para escolher outro horário        |
 
**H6 · Comprovante via WhatsApp**
 
| **ID**   | **Passos**                                                             | **Resultado esperado**                                                                                                   | **Resultado** | **Observação**                                                                            |
|----------|------------------------------------------------------------------------|--------------------------------------------------------------------------------------------------------------------------|---------------|-------------------------------------------------------------------------------------------|
| AC-H6-01 | Na confirmação da reserva, toque no botão do WhatsApp                  | Abre o WhatsApp com uma mensagem pronta contendo código, quadra, data, hora, valor, nome e telefone (CT-H6-01, CT-H6-02) | R             | WhatsApp abriu com a mensagem pronta; sem número configurado, tive que escolher o contato |
| AC-H6-02 | Faça outra reserva e não toque no botão do WhatsApp; só anote o código | A reserva continua concluída, com o código visível, e aparece na lista do proprietário (CT-H6-06, CT-RNF10-01)           | P             | Reserva valeu sem o WhatsApp; anotei o código e ela apareceu na lista                     |
 
**H10 · Limite de 2 horários por dia por cliente**
 
| **ID**    | **Passos**                                              | **Resultado esperado**                                       | **Resultado** | **Observação**                         |
|-----------|---------------------------------------------------------|--------------------------------------------------------------|---------------|----------------------------------------|
| AC-H10-01 | Com o telefone da Maria, faça a 2ª reserva no mesmo dia | A reserva é criada normalmente (CT-H10-01)                   | P             | 2ª reserva do dia aceita               |
| AC-H10-02 | Com o mesmo telefone, tente a 3ª reserva no mesmo dia   | O sistema impede e avisa sobre o limite (CT-H10-02)          | P             | 3ª reserva barrada com aviso do limite |
| AC-H10-03 | Com o mesmo telefone, reserve em outro dia              | A reserva é aceita, porque o limite vale por dia (CT-H10-03) | P             | Reserva em outro dia aceita            |
 
### Bloco C · Gerenciar (proprietário)
 
**H5 · Bloqueio para manutenção**
 
| **ID**   | **Passos**                                             | **Resultado esperado**                                           | **Resultado** | **Observação**                                                                                                            |
|----------|--------------------------------------------------------|------------------------------------------------------------------|---------------|---------------------------------------------------------------------------------------------------------------------------|
| AC-H5-01 | Abra BLOQUEIOS e bloqueie um horário livre, com motivo | O horário some da tela do cliente (CT-H5-01)                     | P             | O horário aparece como bloqueado para o cliente                                                                           |
| AC-H5-02 | Tente bloquear um horário que já tem reserva           | O sistema recusa e pede para cancelar a reserva antes (CT-H5-04) | R             | O sistema não permite o bloqueio, não aparece a opção do horário, temos que ir em reservas e cancelar a reserva primeiro. |
| AC-H5-03 | Remova o bloqueio                                      | O horário volta a ficar livre para o cliente (CT-H5-03)          | P             | Horário voltou a ficar livre                                                                                              |
 
**H11 · Consultar agendamentos realizados**
 
| **ID**    | **Passos**                                | **Resultado esperado**                                           | **Resultado** | **Observação**                                            |
|-----------|-------------------------------------------|------------------------------------------------------------------|---------------|-----------------------------------------------------------|
| AC-H11-01 | Abra RESERVAS, escolha o período e busque | A lista traz as reservas confirmadas e as canceladas (CT-H11-01) | P             | Lista trouxe reservas confirmadas e canceladas            |
| AC-H11-02 | Filtre pelo telefone da Maria             | Só as reservas dela aparecem (CT-H11-02)                         | P             | Só as reservas da Maria apareceram, após parar de digitar |
| AC-H11-03 | Filtre por quadra                         | Só aquela quadra aparece (CT-H11-03)                             | P             | Filtro por quadra funcionou                               |
 
**H3 · Cancelar agendamentos**
 
| **ID**   | **Passos**                                                                                                           | **Resultado esperado**                                                                 | **Resultado** | **Observação**                                               |
|----------|----------------------------------------------------------------------------------------------------------------------|----------------------------------------------------------------------------------------|---------------|--------------------------------------------------------------|
| AC-H3-01 | Em RESERVAS, abra uma reserva futura e toque em cancelar, informando um motivo                                       | A reserva fica cancelada e o horário volta a ficar livre na tela do cliente (CT-H3-01) | P             | Reserva cancelada e horário livre de novo na tela do cliente |
| AC-H3-02 | Cancele outra reserva sem informar motivo                                                                            | Cancela do mesmo jeito, porque o motivo é opcional (CT-H3-02)                          | P             | Cancelou sem motivo                                          |
| AC-H3-03 | No diálogo de cancelamento, escolha "Manter reserva"                                                                 | O diálogo fecha e a reserva continua ativa (CT-H3-06)                                  | P             | "Manter reserva" fechou o diálogo                            |
| AC-H3-04 | Olhe a reserva cancelada na lista                                                                                    | Aparece como cancelada, com o motivo (CT-H11-08)                                       | P             | Reserva aparece como cancelada, com o motivo                 |
| AC-H3-05 | Volte ao telefone da Maria que estava no limite de 2 reservas e tente reservar de novo, depois de cancelar uma delas | A reserva cancelada não conta e a nova passa a ser aceita (CT-H10-04)                  | P             | Nova reserva aceita depois do cancelamento                   |
 
**H12 · Relatório de locações por período**
 
| **ID**    | **Passos**                                              | **Resultado esperado**                               | **Resultado** | **Observação**                            |
|-----------|---------------------------------------------------------|------------------------------------------------------|---------------|-------------------------------------------|
| AC-H12-01 | Abra FATURAMENTO, informe um período e gere o relatório | Mostra as locações e o faturamento total (CT-H12-01) | P             | Relatório mostrou locações e total do mês |
| AC-H12-02 | Confira se as reservas canceladas entram no total       | Não entram no somatório (CT-H12-02)                  | P             | Canceladas ficaram fora do total          |
| AC-H12-03 | Filtre pelo telefone completo da Maria                  | Mostra só as locações dela (CT-H12-03)               | P             | Mostrou só as locações da Maria           |
 
## 5. Perguntas ao proprietário
 
Depois do roteiro, o observador faz as perguntas abaixo e anota a resposta com as palavras do proprietário.
 
| **N.º** | **Pergunta**                                                     | **Resposta**                                                                                                                                                              |
|---------|------------------------------------------------------------------|---------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| 1       | Você conseguiu fazer tudo sem ajuda? Em que ponto travou?        | Quase tudo, fiz o cadastro de uma quadra e queria apagar porem não consegui.                                                                                              |
| 2       | O que foi mais fácil de usar?                                    | Consultar os horários e ver o preço de cada um; é bem direto.                                                                                                             |
| 3       | O que foi confuso ou demorou mais do que você esperava?          | Ao conferir o faturamento somente mostra a quantidade de reservas e reservas canceladas, porem não mostra de forma natural se as reservas canceladas estão sendo contadas |
| 4       | Falta alguma coisa que você precisa no dia a dia da quadra?      | Um jeito de avisar o cliente quando a reserva é cancelada, e ver a agenda da semana inteira de uma vez.                                                                   |
| 5       | Você usaria o sistema como está hoje? De 1 a 5, qual a sua nota? | Sim                                                                                                                                                                       |
 
## 6. Decisão de aceite
 
| **Item**                   | **Resultado**                                                              |
|----------------------------|----------------------------------------------------------------------------|
| Cenários executados        | 41 de 41                                                                   |
| Passaram (P)               | 39                                                                         |
| Passaram com ressalva (R)  | 2                                                                          |
| Falharam (F)               | 0                                                                          |
| Data do teste              | 26/11/2026                                                                 |
| Quem testou (proprietário) | Antônio Vasconcelos e Elaine Fernandes (Representantes como proprietários) |
| Observador                 | Arthur                                                                     |
 
**Critério sugerido:** o sistema é aceito quando todos os cenários de prioridade Alta passam (os de login, reserva, consulta, cancelamento, bloqueio, quadras e relatório) e os demais passam ou têm ressalva anotada. Se o grupo preferir outro critério, ele deve ser definido **antes** do teste, e não depois de ver o resultado.
 
| **Decisão**                        | **Marque** |
|------------------------------------|------------|
| Aceito                             | \[X\]      |
| Aceito com ressalvas (ver seção 7) | \[ \]      |
| Não aceito (ver seção 7)           | \[ \]      |
 
Assinatura do proprietário: Antônio Fernando de Oliveira Vasconcelos Data: 27/11/2026
 
## 7. Achados
 
Registre aqui tudo o que falhou, confundiu ou foi sugerido. Cada achado vira uma tarefa para o grupo ou um item de melhoria.
 
| **N.º** | **Cenário** | **O que aconteceu**                                                             | **Gravidade (alta, média, baixa)** | **Quem avisou** | **Situação**                                                                     |
|---------|-------------|---------------------------------------------------------------------------------|------------------------------------|-----------------|----------------------------------------------------------------------------------|
| 1       | AC-H6-01    | Sem número do proprietário configurado, o cliente escolhe o contato no WhatsApp | Baixa                              | Observador      | Ressalva: comportamento previsto na 6.1 (CT-H6-04); falta só configurar o número |
| 2       | Pergunta 4  | Proprietário pediu aviso ao cliente quando a reserva é cancelada                | Baixa                              | Proprietário    | Sugestão para uma versão futura                                                  |
| 3       | AC-H5-02    | O horário reservado não aparece na lista de bloqueio, e não ficou claro o que fazer | Baixa                          | Proprietário    | Corrigido: o diálogo de bloqueio explica que é preciso cancelar a reserva antes   |
| 4       | Pergunta 1  | Proprietário quis apagar uma quadra e não achou como                            | Média                              | Proprietário    | Corrigido: a tela de quadras explica que a quadra é inativada (não excluída) e onde |
| 5       | Pergunta 3  | No faturamento, não ficou claro se as canceladas entram no total                 | Média                              | Proprietário    | Corrigido: a tela diz que o total soma só as confirmadas, e o indicador virou "Canceladas (fora do total)" |
 