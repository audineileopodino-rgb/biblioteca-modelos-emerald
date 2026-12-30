# Coordenadas — Desenhos Virais: correção do som + fluxo novo (aprovado pelo dono em 30 dez 2026)

> Arquivos completos no GitHub: repositório `audineileopodino-rgb/biblioteca-modelos-emerald` — este documento + `FLUXO-NOVO-DESENHOS-VIRAIS.md`. Quem implementa é o **Claude**. Fazer item por item, na ordem, e avisar ao terminar cada um — a Muse vai conferir tudo pessoalmente, com dupla conferência.

## ITEM 1 — URGENTE: o vídeo final sai SEM SOM (relato do dono, 30 dez 2026)
O dono testou o "Bate, Bate, Tatá!" e o vídeo entregue **não tem narração nem música — não sai som nenhum**. A página promete "vídeo pronto… com a narração e a música por baixo da voz". Na conferência da Muse, as faixas "Narração (Laura)" e "Trilha animada" apareciam listadas na linha do tempo do editor, mas o arquivo/preview que o cliente assiste sai mudo.
- Investigar toda a cadeia: geração da narração → colocação na linha do tempo → **exportação/download do arquivo final** (é no arquivo exportado que o som tem que estar).
- O vídeo exportado/baixado pelo cliente TEM que tocar com narração + música mixadas (música ao fundo, com ducking sob a voz).
- Teste de aceite: gerar 1 vídeo curto de teste, exportar, e o arquivo final precisa ter áudio audível do início ao fim.

## ITEM 2 — Vídeo único costurado (nunca cenas soltas)
- Hoje o projeto mostra as cenas separadas e os números divergem entre telas (cartão "6 cenas · 60 s"; página do projeto com 2 cenas de 5 s; ficha "Cenas 10"; outra ficha "Cenas 30").
- A entrega é UM vídeo por parte, com as cenas **costuradas**, na duração combinada — e cartão, página do projeto, ficha e editor têm que mostrar OS MESMOS números (cenas, segundos, duração).

## ITEM 3 — Análise do formato = leitura REAL do vídeo de referência
- Hoje a ficha admite estimar duração/cenas "pela capa e algumas imagens" e que "não ouvimos o áudio". Isso acabou.
- A inteligência **lê o link e assiste ao vídeo inteiro**: duração exata em segundos, número real de cenas, ritmo, estilo, **e o áudio** (narração e música).
- Ao final da análise, a tela diz ao cliente: **"Seu vídeo de referência tem X segundos e N cenas. O seu vídeo vai ter X segundos."**
- Se algo não puder ser lido, a tela avisa claramente — nunca chutar número.

## ITEM 4 — Reconferir TODOS os preços dos Desenhos Virais
- Divergência encontrada: "Refazer esta cena" apareceu como **200 créditos (R$ 9,40)** na tela do dono e **110 créditos (R$ 5,17)** em outra sessão — o mesmo botão com dois preços.
- Conferir e unificar: preço por segundo das faixas (18/27/62), refazer cena, narração, música e o **total cobrado por vídeo** — o cliente precisa ver o total (créditos e reais) ANTES de gerar, e o extrato tem que bater com a tabela em todas as telas.

## ITEM 5 — Fluxo novo aprovado (documento `FLUXO-NOVO-DESENHOS-VIRAIS.md`)
Resumo (o documento completo manda):
1. Entrada por 3 caminhos: colar o link, **gravar um áudio** falando o que quer, ou ir pelos **botões**.
2. A inteligência da plataforma se chama **Vektor**: botão **"Peça pro Vektor criar a sua história"** e o nome **Vektor** escrito no cabeçalho do chat, pra pessoa saber que fala com a nossa inteligência.
3. O Vektor cria a história e entrega o **PROMPT completo**; no final ele instrui: "copie esse prompt e cole no campo da história" — com os botões **[Gerar a partir deste prompt]**, **[Refazer prompt]** e **[Copiar prompt]**.
4. Campo **"Cole o prompt da sua história"** pra quem já tem o prompt pronto.
5. Pergunta obrigatória com botões: **vídeo único** ou **dividido em quantos vídeos** (o cliente escolhe o número de partes; a tela mostra a duração de cada parte).
6. Qualidade e **preço total antes de gerar**; geração costurada com narração e música; partes da série agrupadas e numeradas ("Parte N de M") no editor.
7. Personagem/história/narração sempre originais — da referência, só o FORMATO.
