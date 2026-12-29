# Especificação completa — Editor de Vídeos / Video Studio (Emerald Agency)

Data: 29 dez 2026. Base: lista de funções tipo CapCut aprovada pelo dono, com 3 exclusões dele (item 2 Modo Diretor, item 15 Design Studio/canvas infinito e o modelo Sora). Total especificado: **27 funções**.

## 1. Arquitetura obrigatória (decisão do dono)

- No menu da plataforma, o botão **"Editor de vídeo"** abre **direto uma única página**: o **Video Studio**. Não existem telas separadas por função.
- Tudo mora dentro dessa página: prévia, painéis, linha do tempo e todos os botões das 27 funções.
- A página abre no **último projeto** do cliente (ou na lista de projetos, se ele não tiver nenhum), nunca numa tela vazia de boas-vindas.
- Cada ação paga mostra o **custo em créditos ANTES** de executar, com botão de confirmar. Nunca mostrar dólar nem o nome do modelo/provedor por trás (regra da marca Emerald).
- Interface nos **4 idiomas** da plataforma: pt-BR, en-US, es, it. Os textos de botão abaixo estão em pt-BR; os demais idiomas seguem a tradução da plataforma.
- Onde couber, a explicação da função tem **áudio** (botão "Ouvir" ao lado das ajudas), seguindo a diretriz "tudo automático e por áudio".

## 2. Mapa da tela (layout fixo do Video Studio)

```
┌─────────────────────────────────────────────────────────────────┐
│ TOPO: ← Meus projetos · [Nome do projeto] · Desfazer Refazer    │
│       Salvar · Saldo: X créditos · Ouvir ajuda · Exportar       │
├──────────┬──────────────────────────────┬───────────────────────┤
│ PAINEL   │        PRÉVIA (centro)       │ PAINEL DIREITO        │
│ ESQUERDO │  vídeo tocando, com legenda  │ Abas: Ajustes ·       │
│ Abas:    │  sobre o vídeo quando ativa  │ Áudio · Texto ·       │
│ Mídia ·  │                              │ Efeitos · IA          │
│ Gerar IA │  Controles: ▶ ⏮ ⏭ tempo      │ (muda conforme o      │
│ Modelos ·│  atual/total · volume ·      │ clipe selecionado)    │
│ Áudio ·  │  tela cheia                  │                       │
│ Texto    │                              │                       │
├──────────┴──────────────────────────────┴───────────────────────┤
│ LINHA DO TEMPO: régua de tempo · trilhas (Vídeo 1, Vídeo 2,     │
│ Áudio, Música, Texto/Legendas) · tesoura · zoom da linha        │
└─────────────────────────────────────────────────────────────────┘
```

- **Topo:** voltar aos projetos, nome editável do projeto, desfazer/refazer, salvar (salvamento automático com indicador "Salvo às HH:MM"), saldo de créditos, ajuda em áudio, botão **Exportar**.
- **Painel esquerdo (abas):** Mídia (arquivos do cliente e do projeto), Gerar com IA (geração de vídeo/imagem/B-roll), Modelos (templates), Áudio (música, vozes, sons), Texto (títulos e legendas).
- **Prévia central:** o vídeo como vai sair, com os controles de reprodução e a legenda sobre o vídeo.
- **Painel direito (abas contextuais):** mostra as propriedades do que está selecionado na linha do tempo (clipe, texto, áudio) e as ações de IA daquele elemento.
- **Linha do tempo (embaixo):** multipista, com régua, cursor de reprodução, ferramenta de corte e zoom.

## 3. Padrões que valem para todas as funções

- **Custo em créditos:** crédito = US$ 0,01. Referência da plataforma: vídeo de 30s gerado = 200 créditos. Toda função paga exibe "Esta ação custa X créditos" antes do clique final, e o recibo fica no histórico do projeto.
- **Motores:** por trás, a plataforma usa os modelos disponíveis na **fal.ai** (vídeo, imagem, voz, upscale, fundo) e recursos do **navegador** (gravação, reprodução, corte simples). O cliente nunca vê esses nomes.
- **Fila e andamento:** geração pesada entra em fila com barra de progresso e estimativa; o cliente pode continuar editando enquanto gera.
- **Desfazer:** tudo que a IA faz pode ser desfeito com o botão Desfazer do topo.
- **Sem lives:** nenhuma função envolve transmissão ao vivo.

---

## 4. As 27 funções

### F1 — Linha do tempo multipista (item 1 da lista)
- **O que faz:** a base de toda a edição: trilhas separadas de vídeo, áudio, música e texto, com cortes, divisão de clipes, reorganização por arrastar e ajuste de ritmo (esticar/encurtar).
- **Onde fica:** faixa inferior inteira da página.
- **Botões exatos:** "Dividir" (tesoura), "Cortar", "Copiar", "Colar", "Excluir", "Travar trilha", "Silenciar trilha", "+", "−" (zoom da linha do tempo), ímã "Ajustar à grade".
- **Fluxo do cliente:** arrasta um clipe da aba Mídia para a trilha → clica no ponto de corte → "Dividir" → arrasta as partes para reorganizar → arrasta a borda do clipe para ajustar a duração/ritmo → confere na prévia.
- **Motor/provedor:** recurso do próprio editor (navegador); nenhum custo de IA.
- **Custo em créditos:** 0 (edição manual é gratuita; cobra-se a geração e a exportação conforme as outras funções).
- **Teste de aceitação:** criar projeto, colocar 2 vídeos e 1 música em trilhas diferentes, dividir um clipe no meio, trocar a ordem das partes, salvar, sair e reabrir: tudo deve estar como foi deixado.

### F2 — EditPilot, assistente de edição por IA (item 3)
- **O que faz:** o cliente escreve em linguagem simples o que quer ("corta os silêncios", "deixa mais rápido", "coloca legenda e música animada") e a IA executa as operações na linha do tempo, mostrando o plano antes de aplicar.
- **Onde fica:** aba "IA" do painel direito + campo fixo acima da linha do tempo: "Peça uma edição…".
- **Botões exatos:** campo "Peça uma edição…", "Gerar plano", "Aplicar", "Cancelar", "Desfazer edição da IA".
- **Fluxo do cliente:** escreve o pedido → a IA mostra o plano em etapas com o custo → "Aplicar" → confere na prévia → se não gostar, "Desfazer edição da IA".
- **Motor/provedor:** modelo de linguagem da plataforma (o mesmo dos agentes/Gerente) traduzindo o pedido em operações do editor.
- **Custo em créditos:** plano gratuito; aplicar custa conforme as operações envolvidas (ex.: legenda = custo da F16; corte de silêncios sozinho = 10 créditos por minuto de vídeo).
- **Teste de aceitação:** num vídeo com pausas, pedir "corta os silêncios e coloca legenda": o plano deve listar as duas ações com custo, aplicar as duas e o desfazer deve reverter ambas.

### F3 — Video Studio, a página em si (item 4)
- **O que faz:** o espaço único de trabalho: gerar, ajustar e compor vídeos sem sair da página; guarda a lista de projetos do cliente.
- **Onde fica:** é a página inteira; a lista de projetos abre pelo botão "Meus projetos" no topo.
- **Botões exatos:** "Editor de vídeo" (no menu da plataforma — abre esta página), "Meus projetos", "Novo projeto", "Duplicar projeto", "Excluir projeto", "Renomear".
- **Fluxo do cliente:** menu → "Editor de vídeo" → cai no último projeto (ou cria em "Novo projeto") → edita com os painéis e a linha do tempo → tudo salva sozinho.
- **Motor/provedor:** plataforma (navegador + nuvem, ver F26).
- **Custo em créditos:** 0 para abrir/editar projetos.
- **Teste de aceitação:** clicar em "Editor de vídeo" no menu deve abrir o Studio em uma única página, sem passar por nenhuma tela intermediária, com prévia, painéis e linha do tempo visíveis.

### F4 — Geração de vídeo por texto e por imagem (item 5)
- **O que faz:** cria clipes novos a partir de uma descrição escrita (text-to-video) ou animando uma foto/imagem (image-to-video), já caindo na linha do tempo.
- **Onde fica:** painel esquerdo, aba "Gerar IA", seção "Vídeo".
- **Botões exatos:** "Gerar vídeo por texto", "Animar uma imagem", campo "Descreva a cena…", seletor de duração (5s/10s), seletor de proporção, "Gerar — X créditos".
- **Fluxo do cliente:** escreve a cena (ou escolhe a imagem) → escolhe duração e proporção → vê o custo → "Gerar" → acompanha a fila → o clipe aparece na aba Mídia e pode ser arrastado para a linha do tempo.
- **Motor/provedor:** modelos de vídeo da fal.ai (ver F5).
- **Custo em créditos:** 100 créditos por 5s; 200 créditos por 10s (mesma régua do vídeo de 30s = 200 na geração por roteiro do Gerente; aqui o clipe curto é a unidade).
- **Teste de aceitação:** gerar um clipe de 5s por texto e um por imagem; ambos devem tocar na prévia, entrar na linha do tempo e o custo debitado deve ser exatamente o exibido antes.

### F5 — Múltiplos modelos de vídeo (item 6, SEM Sora)
- **O que faz:** o cliente escolhe o nível do resultado — rápido/econômico ou máxima qualidade — e a plataforma usa o melhor modelo disponível para aquele nível (famílias Seedance, Kling, Veo e PixVerse, conforme disponibilidade).
- **Onde fica:** dentro da aba "Gerar IA", seletor no topo do formulário de geração.
- **Botões exatos:** seletor "Qualidade: Econômica / Padrão / Premium" (nunca o nome do modelo), "Qual a diferença?" (explicação em texto e áudio).
- **Fluxo do cliente:** ao gerar (F4, F9 B-roll etc.), escolhe a qualidade → o custo muda na hora → confirma.
- **Motor/provedor:** fal.ai — Seedance, Kling, Veo, PixVerse (o que estiver disponível no plano/região). **Sora fora, por decisão do dono.**
- **Custo em créditos:** multiplicador sobre a geração base: Econômica ×0,6 · Padrão ×1 · Premium ×2,5, sempre exibido antes.
- **Teste de aceitação:** gerar o mesmo pedido nas três qualidades: os três clipes devem ser entregues, com custos proporcionais aos multiplicadores e sem exibir nome de modelo em nenhuma tela.

### F6 — Edição por timestamp / trecho (item 7)
- **O que faz:** corrigir um ponto específico de um clipe gerado ("aos 4 segundos, troca a cor da camisa") sem refazer o vídeo inteiro: só o trecho indicado é regerado e encaixado.
- **Onde fica:** painel direito, com o clipe selecionado, aba "IA": seção "Corrigir um trecho".
- **Botões exatos:** "Corrigir um trecho", campos "De (segundo)" e "Até (segundo)", campo "O que mudar…", "Corrigir — X créditos".
- **Fluxo do cliente:** seleciona o clipe → marca início e fim do trecho na régua → escreve a mudança → confirma o custo → o trecho novo substitui o antigo, com desfazer disponível.
- **Motor/provedor:** modelos de edição de vídeo da fal.ai (edição/inpainting de vídeo das famílias disponíveis).
- **Custo em créditos:** 20 créditos por segundo corrigido.
- **Teste de aceitação:** corrigir um trecho de 3s no meio de um clipe: só aquele trecho muda, o restante do clipe e o custo (60 créditos) conferem.

### F7 — Cortador e conversão de formato/proporção (item 8)
- **O que faz:** cortar trechos de qualquer vídeo e converter o projeto para as proporções das redes: 9:16 (Reels/TikTok/Shorts), 16:9 (YouTube), 1:1 e 4:5 (feed), com enquadramento inteligente do assunto.
- **Onde fica:** topo da prévia (seletor de proporção) + painel direito do projeto, seção "Formato".
- **Botões exatos:** seletor "Proporção: 9:16 · 16:9 · 1:1 · 4:5", "Enquadrar no assunto", "Cortar trecho" (na linha do tempo), "Exportar neste formato".
- **Fluxo do cliente:** escolhe a proporção → a prévia muda e mostra as margens seguras → ajusta o enquadramento se quiser → segue editando ou exporta.
- **Motor/provedor:** navegador (corte/enquadramento simples) + IA de enquadramento da fal.ai quando o assunto precisa ser seguido.
- **Custo em créditos:** 0 para trocar a proporção; 10 créditos quando usar "Enquadrar no assunto" com IA por vídeo.
- **Teste de aceitação:** converter um projeto 16:9 para 9:16: o assunto principal deve continuar enquadrado e a exportação deve sair exatamente em 9:16.

### F8 — Aprimorador de vídeo / upscale (item 9)
- **O que faz:** melhora nitidez e resolução de um clipe (ex.: de 720p para 1080p ou 4K), reduzindo ruído e borrão.
- **Onde fica:** painel direito, clipe selecionado, aba "IA": "Melhorar qualidade".
- **Botões exatos:** "Melhorar qualidade", seletor "1080p / 4K", "Melhorar — X créditos".
- **Fluxo do cliente:** seleciona o clipe → escolhe a resolução → confirma o custo → a versão melhorada substitui o clipe (original preservado na Mídia).
- **Motor/provedor:** modelos de upscale de vídeo da fal.ai.
- **Custo em créditos:** 15 créditos por 10s de vídeo (1080p); 30 créditos por 10s (4K).
- **Teste de aceitação:** melhorar um clipe de 10s para 1080p: o arquivo resultante deve ter a resolução prometida e tocar sem travar na prévia.

### F9 — Removedor de fundo de vídeo (item 10)
- **O que faz:** recorta a pessoa/objeto do fundo automaticamente, sem tela verde, para trocar o cenário ou sobrepor em outro vídeo.
- **Onde fica:** painel direito, clipe selecionado, aba "IA": "Fundo".
- **Botões exatos:** "Remover fundo", "Trocar fundo" (cor, imagem ou vídeo), "Restaurar fundo", "Aplicar — X créditos".
- **Fluxo do cliente:** seleciona o clipe → "Remover fundo" → confere o recorte na prévia → escolhe o novo fundo (ou deixa transparente para sobrepor) → aplica.
- **Motor/provedor:** modelos de segmentação/remoção de fundo de vídeo da fal.ai.
- **Custo em créditos:** 20 créditos por 10s de vídeo.
- **Teste de aceitação:** remover o fundo de um clipe de pessoa falando: bordas limpas, sem comer cabelo/roupa, e o novo fundo aparece atrás em toda a duração.

### F10 — Gerador de B-Roll (item 11)
- **O que faz:** cria cenas complementares automáticas a partir do roteiro/fala do vídeo principal (ex.: enquanto a narração fala de praia, gera a cena da praia) e encaixa nos pontos certos da linha do tempo.
- **Onde fica:** painel esquerdo, aba "Gerar IA", seção "B-Roll"; também sugerido pelo EditPilot.
- **Botões exatos:** "Gerar B-Roll automático", "Gerar cena…" (manual), "Inserir na linha do tempo", "Trocar cena".
- **Fluxo do cliente:** com o vídeo principal na linha do tempo → "Gerar B-Roll automático" → a IA propõe as cenas e os pontos de entrada → cliente aprova/troca as que quiser → cenas entram na trilha de vídeo 2.
- **Motor/provedor:** leitura do roteiro/legenda pelo modelo de linguagem + geração de vídeo da fal.ai (F4/F5).
- **Custo em créditos:** mesmo custo da geração de cada cena (F4), somado e exibido antes de gerar o pacote.
- **Teste de aceitação:** num vídeo de narração de 30s, gerar B-roll automático: devem vir pelo menos 2 cenas coerentes com a fala, posicionadas nos trechos correspondentes.

### F11 — Correção de contato visual (item 12)
- **O que faz:** ajusta o olhar da pessoa para parecer que ela está olhando para a câmera, mesmo quando leu um roteiro ao lado.
- **Onde fica:** painel direito, clipe de pessoa selecionado, aba "IA": "Olhar".
- **Botões exatos:** "Corrigir olhar para a câmera", controle "Intensidade do ajuste", "Aplicar — X créditos".
- **Fluxo do cliente:** seleciona o clipe → "Corrigir olhar" → ajusta a intensidade → confere na prévia (antes/depois) → aplica.
- **Motor/provedor:** modelo de correção de olhar (eye contact) da fal.ai.
- **Custo em créditos:** 15 créditos por 10s de vídeo.
- **Teste de aceitação:** aplicar num clipe em que a pessoa olha para o lado: o olhar deve passar a mirar a câmera de forma natural, sem distorcer os olhos.

### F12 — Vídeos curtos a partir de longos (item 13)
- **O que faz:** a IA assiste ao vídeo longo, encontra os trechos com mais potencial e monta versões curtas verticais para Shorts, Reels e TikTok, já com legenda.
- **Onde fica:** topo, menu do projeto: "Criar curtos"; também na tela de exportação.
- **Botões exatos:** "Criar curtos deste vídeo", seletor "Quantos curtos (1–5)", "Gerar curtos — X créditos", em cada curto: "Abrir no editor", "Exportar".
- **Fluxo do cliente:** abre o vídeo longo → "Criar curtos" → escolhe a quantidade → a IA entrega os cortes propostos com título sugerido → cliente abre, ajusta e exporta os que aprovar.
- **Motor/provedor:** modelo de linguagem (detecção dos melhores trechos pela legenda/transcrição) + corte e reenquadramento (F7).
- **Custo em créditos:** 30 créditos por curto gerado.
- **Teste de aceitação:** de um vídeo de 5 min, gerar 3 curtos: cada um deve ter começo/meio/fim compreensíveis, estar em 9:16 e com legenda sincronizada.

### F13 — Templates prontos de vídeo (item 14)
- **O que faz:** modelos editáveis de anúncio, vídeo UGC, apresentação de produto e formatos de redes sociais: o cliente troca texto, mídia e cores e o vídeo sai no padrão do modelo.
- **Onde fica:** painel esquerdo, aba "Modelos".
- **Botões exatos:** busca "Buscar modelo…", filtros "Anúncios · UGC · Produto · Redes sociais", "Usar este modelo", dentro do modelo: "Trocar vídeo", "Trocar texto", "Trocar cores".
- **Fluxo do cliente:** escolhe o modelo pela prévia → "Usar este modelo" → o projeto nasce montado → troca os elementos marcados → exporta.
- **Motor/provedor:** biblioteca própria da Emerald (modelos produzidos pela plataforma, originais) sobre a linha do tempo do Studio.
- **Custo em créditos:** usar o modelo = 0; exportar segue a F27. Modelos Premium (se houver) exibem o custo antes de aplicar.
- **Teste de aceitação:** abrir um template de anúncio, trocar vídeo, texto e cor: o projeto deve refletir as três trocas e exportar sem nenhum elemento do exemplo original.

### F14 — Geração de imagens (item 16)
- **O que faz:** cria imagens por descrição (text-to-image) e variações a partir de uma imagem (image-to-image), para capas, fundos, produtos e cenas do vídeo.
- **Onde fica:** painel esquerdo, aba "Gerar IA", seção "Imagem".
- **Botões exatos:** "Gerar imagem por texto", "Criar a partir de uma imagem", campo "Descreva a imagem…", seletor de proporção, "Gerar — X créditos".
- **Fluxo do cliente:** descreve a imagem (ou escolhe a base) → escolhe proporção → confirma custo → a imagem entra na Mídia e pode virar fundo, capa ou ser animada (F4).
- **Motor/provedor:** modelos de imagem da fal.ai (famílias de geração de imagem disponíveis).
- **Custo em créditos:** 15 créditos por imagem (padrão já usado na plataforma para imagem).
- **Teste de aceitação:** gerar uma imagem por texto e uma variação por imagem: ambas entram na Mídia, abrem na prévia e o débito é de 15 créditos cada.

### F15 — Edição de imagem por IA (item 17)
- **O que faz:** retoca partes específicas da imagem (pincel sobre a área + descrição da mudança), separa elementos em camadas, combina imagens e redimensiona com preenchimento inteligente das bordas.
- **Onde fica:** ao abrir uma imagem da Mídia, painel direito ganha a aba "Editar imagem".
- **Botões exatos:** "Retocar uma área", "Pincel de seleção", campo "O que mudar nesta área…", "Separar em camadas", "Combinar imagens", "Expandir imagem", "Aplicar — X créditos".
- **Fluxo do cliente:** abre a imagem → pinta a área → escreve a mudança → confirma → confere antes/depois → salva como nova versão na Mídia.
- **Motor/provedor:** modelos de edição/inpainting de imagem da fal.ai.
- **Custo em créditos:** 15 créditos por edição aplicada.
- **Teste de aceitação:** retocar um objeto numa imagem: só a área pintada muda; expandir uma imagem 1:1 para 16:9 deve preencher as laterais de forma coerente.

### F16 — Removedor de fundo e aprimorador de imagem (item 18)
- **O que faz:** tira o fundo de fotos (produto, pessoa) com um clique e melhora nitidez/resolução de imagens fracas.
- **Onde fica:** aba "Editar imagem" do painel direito (imagem selecionada).
- **Botões exatos:** "Remover fundo da imagem", "Melhorar imagem", "Aplicar — X créditos".
- **Fluxo do cliente:** seleciona a imagem → clica na ação → confere o resultado → salva a nova versão.
- **Motor/provedor:** modelos de remoção de fundo e upscale de imagem da fal.ai.
- **Custo em créditos:** 10 créditos por imagem (fundo) · 10 créditos por imagem (melhoria).
- **Teste de aceitação:** remover o fundo de uma foto de produto: recorte limpo e fundo transparente utilizável sobre qualquer cor no vídeo.

### F17 — Legendas automáticas com estilos e tradução (item 19)
- **O que faz:** transcreve a fala do vídeo e gera a legenda sincronizada sobre o vídeo, com estilos prontos (tamanho, cor, destaque de palavra) e tradução entre os 4 idiomas da plataforma.
- **Onde fica:** painel esquerdo, aba "Texto", seção "Legendas"; a legenda vive na trilha Texto/Legendas da linha do tempo.
- **Botões exatos:** "Gerar legenda automática", seletor "Idioma da fala", "Estilo da legenda" (Clássica · Destaque · Karaokê), "Traduzir legenda" + seletor de idioma, "Editar legenda".
- **Fluxo do cliente:** seleciona o clipe/projeto → "Gerar legenda automática" → escolhe o estilo → confere e corrige palavras na trilha de texto → se quiser, "Traduzir legenda" para outro idioma.
- **Motor/provedor:** modelo de transcrição de fala (speech-to-text) via fal.ai + tradução pelo modelo de linguagem da plataforma.
- **Custo em créditos:** 10 créditos por minuto de vídeo (legenda); tradução = 5 créditos por minuto.
- **Teste de aceitação:** legendar 1 min de fala em pt-BR: legenda sincronizada (erro de sincronia menor que meio segundo), estilo aplicado visível e tradução para espanhol gerada sem quebrar os tempos.

### F18 — Importar e editar legendas SRT/ASS/LRC (item 20)
- **O que faz:** o cliente sobe um arquivo de legenda pronto (SRT, ASS ou LRC), a plataforma encaixa nos tempos do vídeo e permite editar texto e tempos na linha do tempo; também exporta a legenda do projeto nesses formatos.
- **Onde fica:** aba "Texto", seção "Legendas", menu "⋯".
- **Botões exatos:** "Importar legenda (SRT, ASS, LRC)", "Exportar legenda", na trilha: editar texto/tempo de cada bloco.
- **Fluxo do cliente:** "Importar legenda" → escolhe o arquivo → a legenda aparece na trilha já sincronizada → ajusta o que precisar → exporta quando quiser.
- **Motor/provedor:** recurso do próprio editor (navegador); nenhum custo de IA.
- **Custo em créditos:** 0.
- **Teste de aceitação:** importar um SRT de teste: todos os blocos devem aparecer com texto e tempos idênticos aos do arquivo; exportar deve gerar arquivo válido no formato escolhido.

### F19 — Texto em fala, TTS (item 21)
- **O que faz:** transforma o roteiro escrito em narração com vozes naturais em vários idiomas, com ajuste de velocidade, direto para a trilha de áudio.
- **Onde fica:** painel esquerdo, aba "Áudio", seção "Narração".
- **Botões exatos:** campo "Escreva ou cole o texto…", "Escolher voz" (lista com prévia "Ouvir"), seletor "Velocidade", "Gerar narração — X créditos", "Inserir na linha do tempo".
- **Fluxo do cliente:** cola o texto → ouve as vozes e escolhe → ajusta a velocidade → confirma o custo → a narração entra na trilha de áudio já no ponto do cursor.
- **Motor/provedor:** modelos de TTS da fal.ai (vozes nos 4 idiomas da plataforma e outros).
- **Custo em créditos:** 5 créditos por 100 caracteres (mesma régua de roteiro/narração já usada na plataforma).
- **Teste de aceitação:** gerar uma narração de 200 caracteres em pt-BR: áudio claro, na voz escolhida, velocidade aplicada e débito de 10 créditos.

### F20 — Vozes personalizadas e clonagem de voz (item 22)
- **O que faz:** o cliente usa a própria voz clonada (criada no módulo **Meu Clone**) como voz das narrações do Studio, e pode reconhecer/separar vozes em áudios existentes.
- **Onde fica:** aba "Áudio", seção "Narração", no seletor de vozes: grupo "Minhas vozes".
- **Botões exatos:** "Escolher voz" → "Minhas vozes (Meu Clone)", "Criar minha voz" (atalho que abre o módulo Meu Clone), "Usar esta voz".
- **Fluxo do cliente:** se já tem clone de voz, ele aparece em "Minhas vozes" → seleciona → gera a narração (F19) com a própria voz. Se não tem, "Criar minha voz" leva ao Meu Clone e, ao voltar, a voz já está disponível.
- **Motor/provedor:** mesmo motor de clonagem do módulo Meu Clone (provedor de voz via fal.ai), reutilizado — não criar um segundo sistema de clone.
- **Custo em créditos:** usar a voz clonada na narração segue o custo da F19; a criação do clone é cobrada no módulo Meu Clone, não aqui.
- **Teste de aceitação:** com um clone de voz existente, gerar narração no Studio: o áudio deve ser reconhecível como a voz do cliente e a voz deve aparecer em "Minhas vozes" sem novo cadastro.

### F21 — Aprimorador de voz e removedor de ruído (item 23)
- **O que faz:** limpa gravações: remove ruído de fundo, eco e chiado, e iguala o volume da voz.
- **Onde fica:** painel direito, clipe de áudio selecionado, aba "Áudio": "Limpar voz".
- **Botões exatos:** "Remover ruído", "Melhorar voz", controle "Intensidade", "Aplicar — X créditos", "Ouvir antes/depois".
- **Fluxo do cliente:** seleciona o áudio → "Remover ruído" → ouve antes/depois → ajusta a intensidade → aplica.
- **Motor/provedor:** modelos de melhoria de áudio/voz da fal.ai.
- **Custo em créditos:** 10 créditos por minuto de áudio.
- **Teste de aceitação:** aplicar num áudio gravado com ventilador ao fundo: o ruído some ou reduz claramente sem deixar a voz metálica.

### F22 — Música de fundo e sincronização com batidas (item 24)
- **O que faz:** biblioteca de músicas e sons livres para uso comercial, com ajuste automático do volume sob a voz e corte/sincronização nos pontos de batida do vídeo.
- **Onde fica:** painel esquerdo, aba "Áudio", seção "Músicas".
- **Botões exatos:** busca "Buscar música…", filtros por clima, "Ouvir" (prévia), "Adicionar à linha do tempo", no clipe de música: "Abaixar sob a voz (automático)", "Sincronizar com as batidas", "Cortar no ritmo".
- **Fluxo do cliente:** escolhe a música pela prévia → adiciona → ativa "Abaixar sob a voz" → se quiser, "Sincronizar com as batidas" para os cortes acompanharem o ritmo.
- **Motor/provedor:** biblioteca de músicas licenciadas da plataforma + análise de batidas por IA (modelo de áudio via fal.ai ou análise no servidor).
- **Custo em créditos:** músicas da biblioteca = 0; sincronização com batidas = 10 créditos por projeto (uma vez).
- **Teste de aceitação:** adicionar música a um vídeo com narração: nos trechos de fala o volume da música baixa sozinho; com a sincronização ativa, os cortes caem nas batidas marcadas.

### F23 — Extrair áudio de clipes (item 25)
- **O que faz:** separa o áudio de qualquer clipe de vídeo e salva como faixa independente na Mídia (para reaproveitar narração, limpar a voz ou trocar o vídeo mantendo o som).
- **Onde fica:** painel direito, clipe selecionado, menu "⋯" / aba "Áudio".
- **Botões exatos:** "Extrair áudio", "Salvar na Mídia", "Substituir o vídeo mantendo o áudio".
- **Fluxo do cliente:** seleciona o clipe → "Extrair áudio" → a faixa aparece na Mídia e pode ser arrastada para a trilha de áudio.
- **Motor/provedor:** recurso do próprio editor/servidor (separação de faixas); nenhum custo de IA.
- **Custo em créditos:** 0.
- **Teste de aceitação:** extrair o áudio de um clipe de 30s: a faixa gerada tem a mesma duração e o mesmo som do original.

### F24 — Gravação de tela, webcam e só áudio (item 26)
- **O que faz:** o cliente grava sem sair do Studio: a tela (tutorial), a câmera (falando para o vídeo) ou só o microfone (narração), e a gravação cai direto na linha do tempo.
- **Onde fica:** painel esquerdo, aba "Mídia", topo: "Gravar".
- **Botões exatos:** "Gravar", opções "Tela · Câmera · Tela + câmera · Só áudio", "Iniciar gravação", "Pausar", "Parar e usar", "Descartar".
- **Fluxo do cliente:** "Gravar" → escolhe o modo → autoriza câmera/microfone/tela no navegador → grava com o teleprompter se quiser (F25) → "Parar e usar" → o clipe entra na Mídia e na linha do tempo.
- **Motor/provedor:** recursos do navegador (captura de tela/câmera/microfone nativos do browser); nenhum provedor externo.
- **Custo em créditos:** 0.
- **Teste de aceitação:** gravar 10s de webcam: o clipe deve tocar na prévia com imagem e som sincronizados, sem instalar nada.

### F25 — Teleprompter e filtros faciais na gravação (item 27)
- **O que faz:** durante a gravação pela câmera, o roteiro rola na tela na velocidade escolhida (teleprompter) e filtros leves de aparência (suavizar pele, luz) podem ser aplicados.
- **Onde fica:** dentro da tela de gravação (F24), barra sobre a prévia da câmera.
- **Botões exatos:** "Teleprompter", campo "Cole o roteiro…", controle "Velocidade do texto", "Tamanho da letra", "Filtros de aparência" (Nenhum · Suave · Luz), "Iniciar gravação".
- **Fluxo do cliente:** abre a gravação por câmera → cola o roteiro → ajusta velocidade e letra → escolhe o filtro → grava lendo o texto que rola junto à câmera.
- **Motor/provedor:** navegador (texto rolando sobre a prévia) + filtro leve em tempo real; correção de olhar pós-gravação é a F11.
- **Custo em créditos:** 0.
- **Teste de aceitação:** gravar lendo o teleprompter: o texto rola na velocidade configurada e o filtro escolhido aparece aplicado no clipe final.

### F26 — Ideação e roteiro com os agentes (item 28)
- **O que faz:** dentro do Studio, o cliente pede ideias e roteiros aos agentes da plataforma (o mesmo Gerente/equipe do restante da Emerald): brainstorm de temas, roteiro completo e organização das referências do projeto.
- **Onde fica:** painel direito, aba "IA", seção "Roteiro e ideias" + botão no topo da aba Mídia: "Pedir ao Gerente".
- **Botões exatos:** "Pedir ideia de vídeo", "Criar roteiro", campo "Tema do vídeo…", "Enviar para a narração" (manda o roteiro para a F19), "Salvar como referência".
- **Fluxo do cliente:** escreve o tema → o agente devolve ideias → escolhe uma → "Criar roteiro" → revisa → "Enviar para a narração" ou usa o roteiro no teleprompter (F25).
- **Motor/provedor:** agentes/modelo de linguagem da própria plataforma (Gerente e equipe) — integração, não um sistema novo.
- **Custo em créditos:** 5 créditos por roteiro gerado (régua de roteiro já usada na plataforma); ideias rápidas = 0.
- **Teste de aceitação:** pedir um roteiro de 30s sobre um produto fictício: o texto deve chegar estruturado (abertura, meio, chamada final) e o botão "Enviar para a narração" deve gerar a narração correspondente.

### F27 — Nuvem, exportação e créditos (itens 29 + 30)
- **O que faz:** (a) projetos salvos e sincronizados na nuvem — o cliente abre no computador ou no celular e continua de onde parou; (b) a exportação final do vídeo com escolha de formato/resolução e o controle de créditos de tudo que foi gasto no projeto.
- **Onde fica:** salvamento é automático (topo, indicador "Salvo"); exportação no botão **"Exportar"** do topo; o extrato em "Histórico de créditos do projeto" (menu do projeto).
- **Botões exatos:** "Exportar", seletores "Formato (MP4)", "Resolução (720p · 1080p · 4K)", "Proporção" (a do projeto), "Exportar — X créditos", "Baixar vídeo", "Ver histórico de créditos".
- **Fluxo do cliente:** termina a edição → "Exportar" → escolhe resolução → vê o custo → confirma → acompanha a renderização → "Baixar vídeo". Em outro aparelho, abre o Studio e o projeto está lá, sincronizado.
- **Motor/provedor:** armazenamento e renderização na nuvem da plataforma (fila de renderização no servidor); o arquivo final fica disponível para download no projeto.
- **Custo em créditos:** exportação 720p = 20 créditos por minuto de vídeo · 1080p = 40 créditos por minuto · 4K = 80 créditos por minuto; armazenamento dos projetos = 0.
- **Teste de aceitação:** exportar um projeto de 1 min em 1080p: arquivo MP4 baixa e toca fora da plataforma, o débito é de 40 créditos e o mesmo projeto abre sincronizado em outra sessão.

---

## 5. Ordem de construção (fases)

- **Fase 1 — A página e a base:** Studio em página única (F3), linha do tempo multipista (F1), nuvem/salvamento (parte da F27), cortador e proporções (F7), extrair áudio (F23), importar/editar legendas (F18). Sem isso, nada do resto se apoia.
- **Fase 2 — Áudio e legenda:** legendas automáticas (F17), TTS (F19), vozes do Meu Clone (F20), limpar voz (F21), músicas e batidas (F22).
- **Fase 3 — Geração de vídeo:** text-to-video/image-to-video (F4), modelos por qualidade (F5), B-Roll (F10), templates (F13).
- **Fase 4 — IA sobre o clipe:** correção por trecho/timestamp (F6), upscale (F8), remover fundo de vídeo (F9), contato visual (F11), curtos a partir de longos (F12).
- **Fase 5 — Imagem:** geração (F14), edição (F15), fundo/aprimorador de imagem (F16).
- **Fase 6 — Gravação e inteligência:** gravação tela/webcam/áudio (F24), teleprompter e filtros (F25), EditPilot (F2), roteiro com agentes (F26).
- **Fase 7 — Fechamento:** exportação completa com resoluções e extrato de créditos (resto da F27), revisão de custos × saldo e testes de aceitação de todas as funções, na ordem desta spec.

## 6. O que depende do dono

- **Chaves de API e saldo da fal.ai** (e de qualquer provedor de voz/transcrição que for ligado): sem chave ativa e saldo, as funções de IA (F4–F6, F8–F12, F14–F17, F19–F21) não geram — é abastecimento dele, igual ao restante da plataforma.
- **Biblioteca de músicas licenciadas** (F22): contratar/fornecer o acervo com licença comercial.
- **Templates iniciais** (F13): aprovar a primeira leva de modelos (anúncios, UGC, produto, redes).
- **Decisão de preços:** confirmar a tabela de créditos das funções novas (os valores desta spec são sugestão na régua atual da plataforma).

## 7. Regras firmes da Emerald (valem para o Studio inteiro)

- Marca **Emerald Agency** em tudo que o cliente vê; **nunca** mostrar nome de modelo, provedor ou dólar.
- **Não é white-label:** o cliente usa com a marca Emerald.
- Crédito = US$ 0,01; custo sempre em créditos e sempre **antes** da ação.
- Tudo o mais automático possível: a IA propõe e executa, o cliente só escolhe, aprova e acompanha.
- Explicações com opção **por áudio** onde couber.
- 4 idiomas em toda a interface e nas vozes/legendas: pt-BR, en-US, es, it.
- **Sem lives** em nenhuma função.
- Excluídos por decisão do dono: Modo Diretor (item 2), Design Studio/canvas infinito (item 15) e o modelo Sora (do item 6).
