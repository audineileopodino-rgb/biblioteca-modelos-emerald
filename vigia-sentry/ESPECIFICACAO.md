# Vigia de bugs da Emerald41 — Especificação

Sistema de vigilância da Emerald41: o Sentry detecta os erros da plataforma
no ar, cada bug vira um chamado numa caixa de entrada fixa (GitHub), e o
Claude verifica essa caixa **de hora em hora**. Achando um chamado, ele
resolve até o fim — diagnóstico, correção testada e **publicação** — e
entrega ao dono um **relatório do que fez**. Correção que só restaura o que
já funcionava **não precisa de aprovação para publicar**; aprovação só é
necessária quando a correção **muda** alguma coisa em relação ao que existia.

Aprovado pelo dono em 01 jan 2027, com as regras da agenda de hora em hora,
da publicação com relatório e da retomada a cada minuto definidas por ele.

## 1. Estado atual (o que já existe)

1.1. O Sentry está conectado e capturando os erros da plataforma publicada
(erro de teste provocado pelo Claude chegou ao painel do Sentry).

1.2. Hoje o Claude apenas **consulta** o Sentry quando está trabalhando numa
sessão. O Sentry **não avisa o Claude sozinho** — falta o disparo. É esse
disparo que esta especificação monta.

1.3. O GitHub do projeto (audineileopodino-rgb) já está conectado ao ambiente
do Claude, e as ferramentas MCP (Sentry, GitHub, Playwright e demais) estão
instaladas na conversa nova de construção.

## 2. O desenho (5 passos)

2.1. **Sentry detecta** um erro novo, ou a piora clara de um erro conhecido
(muito mais ocorrências do que o normal dele).

2.2. **O chamado abre sozinho na caixa de entrada:** um alerta automático do
Sentry grava o chamado como uma *issue* no repositório do projeto no GitHub,
com: título do erro, tela/rota onde aconteceu, horário da primeira ocorrência,
quantas vezes já se repetiu e quantos clientes foram afetados, e o link do
erro no Sentry. Erro repetido **não** abre chamado novo: entra como
atualização do mesmo chamado, com o contador subindo.

2.3. **O Claude verifica a caixa de hora em hora** (item 3) e pega o chamado
aberto mais grave primeiro.

2.4. **O Claude resolve até o fim:** diagnostica a causa no código, prepara a
correção em ambiente de teste e executa o fluxo inteiro como cliente (teste
funcional de verdade — não basta a tela abrir nem o botão existir). Passando
no teste, ele **publica** (item 2.5) e registra tudo no chamado.

2.5. **Publicação e aprovação (regra do dono):**
- Se a correção **só restaura o que já funcionava** (estava funcionando,
  quebrou, e a correção devolve ao estado anterior, sem mudar comportamento,
  tela, preço, regra ou dado): o Claude **publica sozinho**, sem esperar
  aprovação, e entrega o relatório do item 6.
- Se a correção **muda alguma coisa** em relação ao que existia (comporta-
  mento novo ou diferente, tela diferente, regra nova, mexida em pagamento,
  saldo, dados de cliente ou segurança): ele **não publica** — deixa tudo
  pronto e testado, explica a mudança em linguagem simples e espera o "sim"
  do dono.
- Na dúvida se é restauração ou mudança, tratar como **mudança** (espera o
  dono).

## 3. A agenda (regras do dono)

3.1. **De hora em hora**, o Claude verifica a caixa de entrada (issues do
vigia no GitHub) e o resumo de erros novos do Sentry. É a "ronda" horária.

3.2. **Se não houver nada novo: silêncio.** Nenhum relatório, nenhuma ação —
a verificação é leve, só de leitura, para não queimar limite do plano à toa.

3.3. **Se houver chamado:** ele trabalha nele até terminar (item 2.4/2.5).
Enquanto houver correção em andamento, vale a retomada do item 3.4 — o
trabalho não fica esperando a próxima hora.

3.4. **Retomada a cada minuto (regra do dono):** se, no meio de uma correção,
o Claude parar de trabalhar (sessão caiu, limite, interrupção qualquer), a
retomada é **automática a cada minuto**: ele volta sozinho de onde parou e
continua, minuto a minuto, e **só para quando terminar e publicar** (ou
deixar pronto esperando aprovação, no caso de mudança — item 2.5). Nada de
correção abandonada no meio até a próxima ronda. É a mesma regra de agenda
que o Claude já roda dentro dele (item 3.6).

3.5. Terminado o chamado (publicado ou pronto esperando aprovação), na
**próxima hora** a ronda se repete: ele volta ao GitHub verificar a caixa
novamente, e o ciclo continua.

3.6. **O mecanismo é a agenda que o Claude já usa.** O Claude já trabalha
rodando uma agenda própria, sem parar há dias, com a regra que o dono mandou
ele implementar dentro dele: parou de trabalhar, **um minuto depois ele
volta**. O vigia não inventa mecanismo novo — ele acrescenta nessa mesma
agenda duas coisas: (a) a **ronda de hora em hora no GitHub** (a caixa de
chamados do vigia); e (b) dentro dessa ronda, quando houver correção em
andamento, a **mesma retomada de um minuto** até terminar e publicar. Os
testes de aceite do item 7 cobram a prova de que a ronda e a retomada estão
rodando de verdade.

## 4. Gravidade (ordem de atendimento)

4.1. **Grave (na hora):** erro que impede o cliente de usar a plataforma,
criar/publicar, pagar ou entrar na conta. Além do chamado, o dono recebe o
aviso imediato pelos canais de alerta do Sentry (e-mail/aplicativo), em
paralelo — não espera a rodada da hora.

4.2. **Médio:** função quebrada com caminho alternativo, erro repetido em
tela secundária. Entra na fila normal da agenda.

4.3. **Leve:** erro raro, sem impacto visível pro cliente. Vai pro resumo do
dia no relatório do vigia, sem acordar ninguém.

## 5. Regras de proteção (não negociáveis)

5.1. **Nunca gastar crédito de cliente** em teste: os testes do vigia usam
conta de teste e saldo de desenvolvimento/construção, nunca saldo de cliente.

5.2. **Nunca mexer em pagamento, saldo ou dados de cliente** como parte de
uma correção sem aprovação específica do dono para aquele caso — isso é
sempre "mudança" (item 2.5), nunca restauração.

5.3. **Correção que falhar no teste não publica.** O chamado registra o
motivo em português simples e o que falta para destravar; a retomada a cada
minuto não transforma correção reprovada em publicada — se o teste falhar de
forma definitiva, o chamado fica aberto com o motivo, aguardando o dono ou
nova tentativa fundamentada.

5.4. **Diagnóstico e correção sempre em ambiente de teste primeiro;**
produção só recebe a correção que passou no teste (e, no caso de mudança, a
que o dono aprovou).

5.5. **Um bug de cada vez, sem duplicar:** chamados repetidos do mesmo erro
são um item só, com contador e histórico.

5.6. **Custo vigiado:** a verificação horária é só leitura (caixa + resumo do
Sentry). Trabalho pesado (diagnóstico/correção) só com chamado aberto de
verdade. A retomada a cada minuto só existe enquanto há correção em
andamento — sem chamado, não há retomada.

## 6. Registro e relatório ao dono (obrigatório)

6.1. Cada chamado guarda: detecção (quando, onde, quantos afetados), causa
encontrada, o que a correção fez, resultado do teste, se foi restauração
(publicada direto) ou mudança (aguardando/obtendo aprovação), publicação
(quando) e a conferência no ar depois de publicar.

6.2. **Relatório do que foi feito:** a cada chamado concluído, o dono recebe
um relatório curto e em linguagem simples do que o Claude fez: o que
quebrou, a causa, o que foi corrigido, o que foi testado e quando publicou.
É esse relatório — e não um pedido de aprovação — que acompanha as
correções de restauração.

6.3. Resumo diário curto (na conversa de construção) quando houve chamado no
dia: abertos, resolvidos e publicados, aguardando aprovação e os leves do
dia. Sem chamado no dia, sem resumo.

## 7. Testes de aceite (provar funcionando, não só instalado)

7.1. Provocar um erro de teste na plataforma (como já foi feito pro Sentry)
e mostrar: o chamado abrindo sozinho na caixa do GitHub com todos os campos
do item 2.2.

7.2. Mostrar a agenda rodando: uma verificação horária real acontecendo sem
ninguém pedir (registro com data e hora), e o comportamento de silêncio
quando não há chamado.

7.3. Com o chamado de teste aberto, mostrar o ciclo completo de uma
**restauração**: diagnóstico, correção em ambiente de teste executando o
fluxo como cliente, **publicação feita pelo próprio vigia** e o relatório
do que foi feito chegando ao dono, com a conferência no ar.

7.4. Simular uma correção que é **mudança** (não restauração): mostrar que
ela **não** publica sozinha — fica pronta e testada, esperando o "sim" do
dono, com a explicação da mudança em linguagem simples.

7.5. **Prova da retomada:** interromper o Claude no meio de uma correção de
teste e mostrar a retomada automática (a cada minuto) continuando o trabalho
até terminar e publicar — sem ninguém chamar.

7.6. Repetir o erro de teste depois da publicação: o chamado não duplica —
atualiza o item existente ou reabre o mesmo, com o contador.

## 8. Fora do escopo

- Publicar mudança (que não seja restauração) sem aprovação — proibida por
  desenho (item 2.5).
- Monitoramento de desempenho/marketing (isso é do relatório de anúncios e
  das outras rotinas, não do vigia).
- Erros de serviços de terceiros fora da plataforma (painéis externos) — o
  vigia cuida dos erros que o Sentry captura na Emerald41.
