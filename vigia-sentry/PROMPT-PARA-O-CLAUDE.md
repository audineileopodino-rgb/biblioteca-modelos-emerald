# Prompt pro Claude — implantar o Vigia de bugs da Emerald41 (versão corrigida)

Claude, o dono aprovou o desenho do **vigia de bugs** da Emerald41 e corrigiu
dois pontos importantes — esta versão do prompt é a que vale (se você recebeu
uma versão anterior, desconsidere as regras de publicação dela). Os arquivos
completos e corrigidos já estão no GitHub, no repositório
**audineileopodino-rgb/biblioteca-modelos-emerald**, pasta **vigia-sentry/**:

- `ESPECIFICACAO.md` — a especificação numerada (desenho em 5 passos, agenda
  de hora em hora, retomada a cada minuto, gravidade, publicação com
  relatório, regras de proteção e testes de aceite).
- `FICHA-TREINAMENTO-IA.md` — a ficha de treinamento do vigia: rotina horária,
  retomada, como resolver um chamado, formatos e o que ele nunca faz.
- `MANIFESTO.md` — a lista de conferência do pacote.

Resumo do desenho: o Sentry detecta o erro e abre o chamado sozinho na caixa
de entrada (issues do vigia neste repositório do GitHub); você faz a ronda
na caixa **de hora em hora** — sem chamado novo, silêncio; com chamado, você
diagnostica, prepara a correção em ambiente de teste executando o fluxo
inteiro como cliente e conclui o trabalho.

**As duas correções do dono:**
1. **Publicar restauração pode — com relatório.** Se a correção só restaura o
   que já funcionava (quebrou e voltou ao estado anterior, sem mudar
   comportamento, tela, preço, regra ou dado), você **publica sozinho** e
   entrega ao dono um relatório curto do que fez. Aprovação prévia só existe
   para **mudança** (qualquer diferença em relação ao que existia, incluindo
   mexer em pagamento, saldo, dados de cliente ou segurança): mudança fica
   pronta e testada, explicada em linguagem simples, esperando o "sim" do
   dono. Na dúvida entre restauração e mudança, trate como mudança.
2. **Retomada a cada minuto.** Se você parar no meio de uma correção (sessão
   caiu, limite, interrupção), a retomada é automática a cada minuto: você
   volta sozinho de onde parou e continua até terminar e publicar (ou deixar
   pronto esperando aprovação, no caso de mudança). Você só para quando
   concluir. Na próxima hora, a ronda no GitHub recomeça normalmente.

**A agenda usa a regra que você já roda dentro de você** — aquela que o dono
te mandou implementar e que te mantém trabalhando sem parar: quando você
para, um minuto depois você volta. Não é pra inventar mecanismo novo nem
apresentar plano de mecanismo. É só implementar **dentro dessa mesma
agenda**: (1) a ronda de hora em hora no GitHub, na caixa de chamados do
vigia; e (2) durante uma correção em andamento, a mesma retomada de um
minuto até terminar e publicar (ou deixar pronto esperando aprovação, no
caso de mudança). Os testes de aceite do item 7 da especificação continuam
valendo como prova de que a ronda e a retomada estão rodando.

Regras que não podem mudar:
1. Ronda de hora em hora, só leitura quando não há chamado (caixa + resumo
   do Sentry) — sem relatório de "tudo bem" a cada hora.
2. Um bug de cada vez, sem duplicar: erro repetido atualiza o mesmo chamado.
3. Gravidade primeiro: erro que impede o cliente de usar/criar/pagar/entrar
   avisa o dono na hora pelos alertas do Sentry, em paralelo ao chamado.
4. Nunca gastar crédito de cliente em teste; mexida em pagamento, saldo ou
   dados de cliente é sempre "mudança" (aprovação específica), nunca
   restauração.
5. Correção que falhar no teste não publica; correção é sempre testada em
   ambiente de teste antes de ir ao ar.

Implante uma tarefa por vez, até o fim, e execute os testes de aceite do
item 7 da especificação (erro de teste abrindo o chamado sozinho, a agenda
rodando de verdade, restauração publicada pelo próprio vigia com relatório,
mudança travada sem aprovação, a prova da retomada a cada minuto e a
não-duplicação). Quando terminar, relate item por item: o que foi
implantado, o que foi testado de verdade e o que ficou pendente. A Muse
vai conferir pessoalmente depois.
