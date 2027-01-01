# Prompt pro Claude — implantar o módulo Registro de Marca® (Emerald41)

Claude, chegou um módulo novo pra implantar na Emerald41: **Registro de Marca®**,
o serviço que oferece o registro da marca do cliente no INPI logo depois da
compra do domínio.

Os arquivos completos já estão no GitHub, no repositório
**audineileopodino-rgb/biblioteca-modelos-emerald**, pasta **registro-de-marca/**:

- `ESPECIFICACAO.md` — a especificação numerada do módulo (telas, fluxo,
  preços, bastidor, linha do tempo, testes de aceite).
- `FICHA-TREINAMENTO-IA.md` — a ficha de treinamento da inteligência do módulo
  (Agente de Marcas): papel, decisões, formatos de saída, limites e escaladas.
- `MANIFESTO.md` — a lista de conferência do pacote.

Baixe os arquivos e implante seguindo a especificação, **uma tarefa por vez,
até o fim**, conferindo o seu próprio resultado antes de dizer que terminou —
inclusive executando os testes de aceite do item 8 da especificação, com o
fluxo completo como cliente (nome livre liberando o pagamento com as contas
certas, e nome já registrado bloqueando).

Pontos que não podem mudar:
1. Serviço **somente Brasil**: o módulo só aparece pra conta brasileira; pra
   outros países ele não aparece em lugar nenhum.
2. Preços exatamente como definidos pelo dono: serviço R$ 497 por classe
   (1º ano de monitoramento incluído), taxa do INPI à parte por classe
   (R$ 440 com desconto / R$ 880 cheia, guia em nome do titular — repasse,
   nunca receita), monitoramento de R$ 197/ano a partir do 2º ano.
3. Nas telas do cliente, **não mencionar anuidade do INPI** — apresentar só o
   registro e o nosso monitoramento como o serviço de cuidado da marca.
4. Busca de anterioridade com semáforo **antes** de qualquer cobrança; com
   sinal vermelho, o pagamento não é liberado.
5. O protótipo aprovado pelo dono é o Space `registro-de-marca-emerald41`:
   reproduza o fluxo, as telas e os textos dele; você conecta e implanta.

Separe numa lista própria, no seu relatório, o que **depende do dono** (conta
do bastidor no e-INPI e procurações, quem do bastidor deposita e acompanha a
RPI) — isso não é defeito do módulo e não trava o restante da implantação.

Quando terminar, relate item por item da especificação o que foi implantado,
o que foi testado de verdade e o que ficou pendente, separando o que depende
do dono. A Muse vai conferir tudo pessoalmente depois.
