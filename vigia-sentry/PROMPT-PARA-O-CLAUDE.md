# Prompt pro Claude — implantar o Vigia de bugs da Emerald41

Claude, o dono aprovou o desenho do **vigia de bugs** da Emerald41. Os
arquivos completos já estão no GitHub, no repositório
**audineileopodino-rgb/biblioteca-modelos-emerald**, pasta **vigia-sentry/**:

- `ESPECIFICACAO.md` — a especificação numerada (desenho em 5 passos, agenda
  de hora em hora, gravidade, regras de proteção, registro e testes de aceite).
- `FICHA-TREINAMENTO-IA.md` — a ficha de treinamento do vigia: rotina horária,
  como resolver um chamado, formatos e o que ele nunca faz.
- `MANIFESTO.md` — a lista de conferência do pacote.

Resumo do desenho: o Sentry detecta o erro e abre o chamado sozinho na caixa
de entrada (issues do vigia neste repositório do GitHub); você verifica a
caixa **de hora em hora** — sem chamado novo, silêncio; com chamado, você
diagnostica, prepara a correção em ambiente de teste executando o fluxo
inteiro como cliente e deixa tudo pronto e relatado em linguagem simples.
**Nada publica sem o "sim" do dono.**

Antes de implantar, **mostre o plano ao dono**: principalmente como a agenda
horária vai rodar de verdade no seu ambiente (qual mecanismo de sessões
programadas você vai usar e como ele prova que rodou). Agenda que não roda
sozinha não vale como implantada — o teste de aceite 7.2 cobra a prova de
uma verificação real, com data e hora, sem ninguém pedir.

Regras que não podem mudar:
1. Verificação de hora em hora, só leitura quando não há chamado (caixa +
   resumo do Sentry) — sem relatório de "tudo bem" a cada hora.
2. Um bug de cada vez, sem duplicar: erro repetido atualiza o mesmo chamado.
3. Gravidade primeiro: erro que impede o cliente de usar/criar/pagar/entrar
   avisa o dono na hora pelos alertas do Sentry, em paralelo ao chamado.
4. Nunca gastar crédito de cliente em teste; nunca mexer em pagamento,
   saldo ou dados de cliente sem aprovação específica do dono pro caso.
5. Correção que falhar no teste não publica; correção é sempre em ambiente
   de teste; produção só recebe o que o dono aprovou.

Implante uma tarefa por vez, até o fim, e execute os testes de aceite do
item 7 da especificação (erro de teste abrindo o chamado sozinho, a agenda
rodando de verdade, o ciclo completo até a trava de publicação e a
não-duplicação). Quando terminar, relate item por item: o que foi
implantado, o que foi testado de verdade e o que ficou pendente. A Muse
vai conferir pessoalmente depois.
