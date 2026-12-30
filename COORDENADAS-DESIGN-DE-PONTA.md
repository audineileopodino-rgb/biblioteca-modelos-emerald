# COORDENADAS — DESIGN DE PONTA (sistema de design + componentes + movimento)
Aprovado pelo dono em 30 dez 2026, a partir de: (1) pesquisa de estado da arte em construtores de sites com IA e design premiado (dez/2026, relatório guardado pela Muse); (2) avaliação das páginas reais da Emerald feita pela Muse em 30 dez.

## Diagnóstico (evidências de hoje)
- Único site publicado da conta (livro The 5 Forbidden Codes) nasceu do modelo "Construtora": foto de canteiro de obras na seção do autor; a página de vendas não mostra a capa do livro; sem depoimentos; preço num quadro branco destoante; grade de cartões idênticos. O que salva: capa tipográfica escura e revelação ao rolar.
- Página de entrada do mini app publicado: capa = retângulo preto vazio, fonte genérica única, zero movimento, um bloco só — "cara de 2015".
- Causa raiz (Anthropic, nov/2025): sem direção de design, o modelo gerador cai no padrão genérico (fonte padrão, capa centralizada, cartões iguais, sem movimento). **O problema é a ausência de um sistema de design mandando na geração — não os modelos um a um.**

## O pacote (Fase 1 = P0+P1; Fase 2 = P2, só depois da Fase 1 conferida)

### 1. SISTEMA DE DESIGN POR CLIENTE (o coração)
- Antes de gerar qualquer site/página/mini app de um cliente/produto, a plataforma gera e salva o **sistema de design** dele: paleta (fundo, texto, acento), **par de fontes** (display + texto, de uma lista curada de fontes variáveis), escala tipográfica fluida, escala de espaçamento, raio/sombra e **direção de arte** escolhida entre opções reais e distintas (no mínimo: **Escuro Cinematográfico** e **Editorial Claro** — nunca travar a plataforma inteira num tema só).
- TODA geração daquele cliente (site, página de vendas, captura, capa de mini app, e-book) usa esse sistema. Nada de modelo de outro ramo vazando conteúdo/imagem estranha: modelo fornece ESTRUTURA; conteúdo, imagens e sistema são do cliente.
- O cliente vê e pode trocar a direção de arte e o acento; a troca se aplica às páginas dele.

### 2. COMPONENTES v2 (substituem a fórmula capa + 3 cartões)
- Capa tipográfica ou com vídeo curto (produto como herói — a capa do produto/livro aparece SEMPRE na página dele);
- Grade bento viva (cartões de tamanhos variados, não 6 iguais);
- História em rolagem (seções que se revelam/fixam ao rolar);
- Depoimentos em vídeo e prova com números específicos (blocos prontos);
- Preço integrado ao tema (nada de quadro branco destoante) com alternância quando houver planos;
- Rodapé com chamada gigante;
- **Mínimo de 3 variantes por tipo de seção**, escolhidas pelo sistema conforme a direção de arte — proibido repetir a mesma grade em todas as páginas.

### 3. MOVIMENTO COMO PADRÃO (leve)
- Biblioteca de movimento aplicada por padrão em tudo que é gerado: rolagem suave, revelação ao rolar (CSS scroll-driven / IntersectionObserver), micro-interações em botões e cartões. Sem biblioteca pesada nesta fase; a página continua rápida (metas: LCP ≤ 2,5s, CLS ≤ 0,1 — trava de publicação no item 5).

### 4. CAPAS E IMAGENS SOB MEDIDA
- Capa de site/página/mini app é **gerada pro produto** (imagem/vídeo curto gerado ou foto real do cliente) — nunca retângulo vazio, nunca foto de banco desencontrada, nunca imagem de outro ramo. Se não houver imagem, a capa é tipográfica (título grande no sistema de design), jamais um bloco vazio.

### 5. REVISÃO VISUAL AUTOMÁTICA + TRAVA DE VELOCIDADE
- Antes de entregar/publicar, uma revisão automática (captura + modelo de visão) confere a página pronta contra a lista: produto visível na capa? imagem do ramo certo? alguma seção vazia ou genérica? contraste ok? cabe no celular? Se reprovar, a equipe corrige antes de entregar e o relatório da revisão fica no pedido.
- Página só publica se passar nas metas de velocidade (LCP/CLS acima); se não passar, otimiza e tenta de novo.

### 6. KIT PÁGINA DE VENDAS (P1)
- Blocos prontos no sistema novo: VSL/vídeo curto legendado, quiz/diagnóstico, calculadora, prova verificável (depoimento em vídeo, números), título que muda conforme a origem do anúncio (parâmetro da URL), botão de compra fixo no celular, formulário curto/em etapas.

### FASE 2 (depois, pacote separado)
Seções cinematográficas com GSAP + ScrollTrigger + Lenis e acentos 3D/WebGL opcionais (carregamento preguiçoso, só onde combina com o produto).

## Cláusulas
- **Nenhuma função se perde** (vale a cláusula de proteção da reorganização): muda o sistema de geração e os componentes; motores, preços e funções atuais continuam.
- Páginas já publicadas NÃO são alteradas automaticamente; o cliente pode regenerar no sistema novo se quiser.
- Vale para os 4 idiomas.

## Teste de aceite (a Muse vai executar)
1. Criar um produto de teste e gerar uma página de vendas: existe sistema de design salvo do produto; a capa mostra o produto; direção de arte aplicada; movimento ao rolar presente; depoimento/prova entre as seções; preço integrado ao tema; revisão visual registrada no pedido; publica dentro das metas de velocidade.
2. Gerar um site do mesmo produto: mesmo sistema de design (coerência entre site e página).
3. Gerar a capa de um mini app: capa com imagem do tema ou tipográfica — nunca retângulo vazio; fontes do sistema.
4. Trocar a direção de arte do produto e regenerar: a página muda de direção de verdade (não é só trocar uma cor).
