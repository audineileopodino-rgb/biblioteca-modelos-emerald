# Coordenadas — Correções da varredura funcional de 30 dez 2026

> Arquivo completo no GitHub: repositório `audineileopodino-rgb/biblioteca-modelos-emerald` (+ `RELATORIO-VARREDURA-FUNCIONAL-30DEZ.md`). Quem implementa é o **Claude**. Defeitos encontrados EXECUTANDO as funções como cliente, com arquivo e geração reais. A Muse vai retestar cada item do mesmo jeito depois da correção. (O upload do editor tem pacote próprio, enviado hoje mais cedo.)

## 1. "Melhorar qualidade" do editor cobra e não entrega
Aplicado a um clipe real (1080p, 16 créditos): ficou "em andamento" por mais de 16 minutos, sem resultado e **sem a devolução prometida** ("Se não ficar pronto, os créditos voltam"). Corrigir o processamento e cumprir a devolução automática quando não concluir.

## 2. Adicionar seção à página: cobrança sem entrega
Na "Conversa com a IA" da página (70 créditos/tentativa), pedir uma seção nova ("Como usar") retornou "Pronto, a mudança está na prévia. Versão 3" — mas a seção **não apareceu** nem na lista de seções nem na prévia, e os 70 créditos **não voltaram**. Nunca dizer "pronto" sem a mudança estar de fato na página; se não aplicar, estornar na hora.

## 3. Página de captura não é entregue + botão fantasma
A criação de página de captura foi **reprovada pelo Revisor** e não entregue (créditos estornados, ok), mas a mensagem ao cliente cita um botão **"Tentar de novo" que não existe** na página do pedido. Corrigir: (a) a captura tem que ser entregue (investigar por que o Revisor reprova o trabalho da própria equipe); (b) toda ação citada em mensagem tem que existir na tela.

## 4. Página gerada em inglês com pedido em português
A página de vendas criada a partir de pedido em português saiu com o conteúdo em inglês ("The quiet secret of a daily glow: the Facial Care Kit"). O idioma da página segue o idioma do pedido do cliente, sempre.

## 5. Biblioteca: vídeo não reproduz
O vídeo "Personagem falando" da Biblioteca abre o player mas fica em carregamento infinito (0:00, sem progresso). Conferir a reprodução dos vídeos da Biblioteca (arquivo/streaming) até tocar de verdade.

## 6. Mini app publicado sem "Despublicar"
Depois de publicar um mini app, as ações são Editar, Página de vendas, Funil, Anunciar e Excluir — **não há Despublicar**. Adicionar a ação de despublicar (tirar do ar sem excluir).

## 7. Botão "Ouvir esta tela" nos Mini Apps
Na varredura página por página, o botão existe em 16 de 17 páginas — falta só no **Mini Apps** (layout próprio). Incluir no mesmo padrão. (Este item complementa o pacote da voz já enviado.)
