# Vigia de bugs da Emerald41 — Especificação

Sistema de vigilância da Emerald41: o Sentry detecta os erros da plataforma
no ar, cada bug vira um chamado numa caixa de entrada fixa (GitHub), e o
Claude verifica essa caixa **de hora em hora**, resolve o que aparecer
(diagnóstico + correção testada) e só publica com a aprovação do dono.

Aprovado pelo dono em 01 jan 2027, com a regra da agenda de hora em hora
definida por ele.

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

2.4. **O Claude resolve até a porta da publicação:** diagnostica a causa no
código, prepara a correção em ambiente de teste e executa o fluxo inteiro
como cliente (teste funcional de verdade — não basta a tela abrir nem o botão
existir), deixando no chamado e na conversa: o que quebrou, a causa, o que a
correção muda (em linguagem simples) e o resultado do teste.

2.5. **Publica só com o "sim" do dono.** Correção 100% automática direto no
ar não existe neste desenho, em hipótese nenhuma.

## 3. A agenda (regra do dono)

3.1. **De hora em hora**, o Claude verifica a caixa de entrada (issues do
vigia no GitHub) e o resumo de erros novos do Sentry.

3.2. **Se não houver nada novo: silêncio.** Nenhum relatório, nenhuma ação —
a verificação é leve, só de leitura, para não queimar limite do plano à toa.

3.3. **Se houver chamado:** ele trabalha nele naquela mesma rodada, na ordem
de gravidade (item 4), até deixar a correção pronta e testada esperando
aprovação (item 2.4). Um chamado por vez, até concluir ou registrar o
impedimento.

3.4. O mecanismo da agenda é o que o ambiente do Claude oferecer para
sessões programadas (tarefas/rotinas agendadas). Antes de implantar, o
Claude apresenta ao dono **como** a agenda vai rodar no ambiente dele e só
implanta depois dessa apresentação — agenda que não roda de verdade não
vale como implantada. O teste de aceite do item 7 cobra essa prova.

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

5.2. **Nunca mexer em pagamento, saldo ou dados de cliente** sem aprovação
específica do dono para aquele caso — nem para "testar a correção".

5.3. **Correção que falhar no teste não publica.** O chamado registra o
motivo em português simples e o que falta para destravar.

5.4. **Nada de correção em produção fora do fluxo:** diagnóstico e correção
sempre em ambiente de teste; produção só recebe a correção aprovada.

5.5. **Um bug de cada vez, sem duplicar:** chamados repetidos do mesmo erro
são um item só, com contador e histórico.

5.6. **Custo vigiado:** a verificação horária é só leitura (caixa + resumo do
Sentry). Trabalho pesado (diagnóstico/correção) só com chamado aberto de
verdade.

## 6. Registro (o relatório do vigia)

6.1. Cada chamado guarda: detecção (quando, onde, quantos afetados), causa
encontrada, correção preparada, resultado do teste, aprovação do dono
(quando e por onde) e publicação (quando).

6.2. Resumo diário curto pro dono (na conversa de construção): chamados
abertos, resolvidos aguardando aprovação, publicados e os leves do dia —
sem chamado, sem resumo.

## 7. Testes de aceite (provar funcionando, não só instalado)

7.1. Provocar um erro de teste na plataforma (como já foi feito pro Sentry)
e mostrar: o chamado abrindo sozinho na caixa do GitHub com todos os campos
do item 2.2.

7.2. Mostrar a agenda rodando: uma verificação horária real acontecendo sem
ninguém pedir (registro com data e hora), e o comportamento de silêncio
quando não há chamado.

7.3. Com o chamado de teste aberto, mostrar o ciclo completo: diagnóstico,
correção em ambiente de teste executando o fluxo como cliente, relatório em
linguagem simples e a trava de publicação funcionando (nada vai ao ar antes
do "sim" do dono; com o "sim", publica e o chamado fecha com o registro).

7.4. Repetir o erro de teste depois da publicação: o chamado não duplica —
atualiza o item existente ou reabre o mesmo, com o contador.

## 8. Fora do escopo

- Correção automática em produção sem aprovação — proibida por desenho.
- Monitoramento de desempenho/marketing (isso é do relatório de anúncios e
  das outras rotinas, não do vigia).
- Erros de serviços de terceiros fora da plataforma (painéis externos) — o
  vigia cuida dos erros que o Sentry captura na Emerald41.
