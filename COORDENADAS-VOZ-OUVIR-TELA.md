# Coordenadas — Trocar a voz do "Ouvir esta tela" (relato do dono, 30 dez 2026)

> Arquivo completo no GitHub: repositório `audineileopodino-rgb/biblioteca-modelos-emerald`. Quem implementa é o **Claude**. A Muse confere depois, ouvindo de verdade.

## O que o dono disse (30 dez 2026, 08:13)
O botão **"Ouvir esta tela"** existe e **funciona perfeitamente** — o problema é a **voz do locutor: muito robotizada**. Ele pede: **voz mais humanizada e leitura um pouco mais rápida**.

## ESCOPO — MUITO IMPORTANTE (dono, 30 dez 2026 08:20)
A voz única é **SOMENTE a voz das nossas inteligências**: a voz que lê as telas ("Ouvir esta tela", "Ouvir ajuda") e a voz com que os agentes/Vektor falam com o cliente.
**NÃO trocar — perigo apontado pelo dono:** as vozes de CONTEÚDO gerado pros clientes: narradores/locutores dos vídeos do editor, narradores das aulas dos mini apps, narração dos Desenhos Virais, vozes dos clones e qualquer voz que faça parte de um produto/vídeo gerado. Essas vozes são escolha de cada projeto/cliente e ficam exatamente como estão.

## Decisão da voz (dono, 30 dez 2026 08:19)
No editor de vídeos, o botão **"Ouvir ajuda"** tem uma **voz feminina que ele ouviu e aprovou** ("ficou muito bem explicado"). Decisão: **unificar a plataforma inteira nessa voz** — a mesma voz feminina do "Ouvir ajuda" do editor passa a ser a voz única de todas as leituras da plataforma ("Ouvir esta tela", "Ouvir ajuda" e leituras automáticas), mantendo o padrão humanizado. Se por algum motivo técnico essa voz exata não puder ser reaproveitada nas outras telas, usar outra voz feminina humanizada equivalente (TTS premium) — nunca a voz robotizada atual.

## ADENDO URGENTE — a leitura DEMORA pra começar (dono, 30 dez 2026 11:14)
Com a voz nova (feminina), ao clicar em "Ouvir esta tela" a página fica **carregando de 4 a 10 segundos** antes de começar a ler. A voz antiga (masculina robotizada) começava **na hora**. **Não pode demorar: a leitura tem que começar imediatamente ao clicar** (meta: menos de 1 segundo).
- Como resolver (sugestões técnicas): gerar o áudio em **streaming** (começa a tocar no primeiro trecho enquanto o resto gera), gerar em **pedaços** (primeira frase primeiro), **cachear** a leitura de cada tela (tela repetida toca na hora) e/ou pré-gerar as telas fixas.
- Vale pra todas as páginas. Teste de aceite: clicar e a leitura começar na hora, em telas diferentes, inclusive na primeira visita.

## O que fazer
1. **Unificar a voz** de todas as leituras na voz feminina aprovada do "Ouvir ajuda" do editor (ou equivalente humanizada, ver acima), em pt-BR e nos demais idiomas da plataforma com o mesmo padrão de qualidade.
2. **Velocidade de leitura um pouco mais rápida** que a atual (na faixa de 1,05×–1,15×), sem prejudicar a clareza.
3. **O botão "Ouvir esta tela" tem que existir em TODAS as páginas** (pedido dele, 30 dez 08:18): hoje FALTA em pelo menos Painel, Falar com o Gerente, Aprovações e Meus Pedidos (na Biblioteca tem). Conferir página por página — todas as rotas da plataforma, dos 12 módulos e das telas internas — e colocar o botão onde não houver, no mesmo padrão visual/posição das páginas que já têm.
4. **A leitura para sozinha quando a página tem som próprio** (pedido dele, 30 dez 08:18): se a pessoa está ouvindo a leitura e aperta o play de um vídeo/áudio da página (ex.: editor de vídeo, aulas, prévias), a leitura da tela **para automaticamente** pra pessoa ouvir o vídeo. Ao pausar/terminar o vídeo, NÃO retomar a leitura sozinha — só volta se a pessoa apertar "Ouvir esta tela" de novo.
5. Teste de aceite: (a) ler uma tela longa em pt-BR — voz humana, ritmo ágil, sem som robotizado; (b) abrir cada página da plataforma e confirmar o botão presente; (c) no editor, começar a leitura, dar play num vídeo e confirmar que a leitura parou na hora.

## Observação
Preferencia antiga e repetida do dono (vídeo do livro, vídeo de IRPF): ele rejeita voz lenta/robotizada e pede voz humana e mais rápida, sempre. Vale como padrão para qualquer narração nova da plataforma.
