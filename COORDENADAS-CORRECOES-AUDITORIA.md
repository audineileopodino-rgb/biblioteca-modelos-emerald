# Coordenadas — Correções da auditoria completa da Emerald Agency (29 dez 2026)

Origem: auditoria da Muse na plataforma real (393 funções × 113 itens de IA × testes práticos com os 15 agentes), conferida tela por tela, sem gastar créditos. **Executar UMA correção por vez, na ordem, até finalizar todas.** Ao terminar cada item, registrar o que foi feito. Quando tudo estiver pronto, avisar: **a Muse vai entrar e conferir TUDO pessoalmente, função por função e agente por agente, inclusive refazendo os testes de conversa — só vale como pronto depois dessa conferência.**

## PARTE A — Funções declaradas que NÃO existem (criar ou corrigir a lista oficial)
A1. Página de obrigado da loja (tela própria, ligada ao checkout).
A2. Formulário da página com seção própria + "Adicionar pergunta ao formulário".
A3. Lista de Seções da página visível no pedido (hoje só citada numa dica).
A4. Ação "Fazer as fotos da coleção" na Coleção premium (hoje as fotos só aparecem "prontas").
A5. **Publicar o aplicativo** (não há botão em lugar nenhum) e **Baixar cópia do aplicativo**.
A6. Certificado de conclusão + Baixar certificado + Conferir certificado (Academia).
A7. Liberar acesso a cada venda (Área de membros).
A8. Avaliações dos clientes na Comunidade + Mostrar avaliação na página.
A9. Botão de verdade "Baixar contatos em planilha" (hoje é só uma frase no texto).
A10. Mandar aviso de teste (Contatos).
A11. Relatório por campanha (tela própria em Campanhas).
A12. Aprovar pacote completo (aprovar tudo de uma vez em Aprovações).
A13. Compartilhar (função/botão nos pedidos).
A14. Acompanhar pedido de exclusão da conta (status visível após pedir).
A15. Busca com IA no menu (a busca atual é comum; ou ganha o modo IA de verdade, ou sai da lista).
A16. Página interna "Conheça a Emerald".
A17. Seção de Alertas urgentes do Radar.
A18. Teste de carga (admin).
A19. "Salvar como referência" no editor de vídeos.
A20. **Modelo PixVerse** no seletor de modelos do editor (prometido na Tarefa 15; hoje só Automático, Seedance, Kling e Veo).

## PARTE B — Quebrado ou pela metade (corrigir o funcionamento)
B1. **E-mail profissional não carrega nunca** (fica em "Carregando…"): Criar e-mail, Caixa de e-mail e Ligar a caixa ao domínio estão mortos.
B2. **Conteúdo dos mini apps não traduz**: o catálogo traduz nos 4 idiomas, mas o mini app por dentro fica em português; e /mini-apps não segue o idioma da plataforma. A promessa é 54 temas × 4 idiomas NO CONTEÚDO.
B3. Seções da aba Pedidos da Loja (Carrinhos deixados, Gerente da loja, Equipe da loja) somem ao recarregar.
B4. SPA mostra o conteúdo da página anterior por segundos e telas pretas ao navegar (plataforma e admin).
B5. Botões intermitentes: "Entrevista inicial", "Conversas da equipe" e "Seus próximos passos" aparecem numa carga e somem noutra.
B6. Selo "Aprovar" oscila (5 → 1 → 5) sem mudança real.
B7. Rota /negociacoes devolve 404 (a função existe em /funil-de-vendas; corrigir a rota ou o link).
B8. Dentro do editor: botão "Pedir ao Gerente" não abre nada; "Ouvir ajuda" não abre nada visível.
B9. Painel esquerdo do editor mais largo que a tela: textos cortados e a aba Texto inalcançável pelo mouse.
B10. Texto de ajuda do botão "Cortar" copiado do "Dividir" (corrigir a descrição).
B11. Relatório da semana do Radar sempre vazio (gerar de verdade ou tirar da lista).
B12. Grafia "VENDENDOR" em Aprovações (corrigir para VENDEDOR).
B13. Marcação "##" vazando no texto do capítulo 1 do e-book "Estudar depois do expediente" (limpar a renderização de markdown nos capítulos).
B14. Página publicada: texto do topo nasce com contraste quase invisível na animação e o botão flutuante de compra fica meio escondido atrás do cabeçalho ao rolar.

## PARTE C — Divergências para unificar (uma verdade só)
C1. Conexão com a Meta: /campanhas diz "conectado" e a Ficha de todos os produtos diz "não conectada". Unificar o estado real nas duas telas.
C2. **Pixel**: a plataforma criou o pixel 764660636662571, mas na Hotmart está ligado o 1656268962068345. Conferir e deixar UM pixel oficial por produto, igual na plataforma e no checkout.
C3. Preço de criar loja: 142 créditos na tela de criação × texto divergente na aba Minha loja ("US$ 0,1856… 10 créditos/mês" + "a definir pelo dono"). Um preço só, em créditos e reais.
C4. Mini apps: tema avulso R$ 27 e "pacote completo 216 versões" também R$ 27 — explicar a diferença ou corrigir o preço do pacote.
C5. **Pacote extra de 500 créditos por R$ 29** (tabela do dono) não está na tela de Comprar créditos. Incluir.
C6. Planos mensais: tirar a palavra "ilimitada" das inclusões ("Criação ilimitada de sites/páginas/vídeos/textos") — o dono proibiu prometer ilimitado. Trocar por os limites reais de cada plano.
C7. Central de Saldos: totais divergentes (topo R$ 344,18 × relatório R$ 335,29; HeyGen R$ 28,06 no cartão × R$ 19,17 no relatório). Uma conta só.
C8. Elenco de agentes: /minha-equipe alternou entre DUAS listas de 15 no mesmo dia. Fechar a lista oficial única (a da NOTA-LISTA-DE-AGENTES) e mapear as fichas.

## PARTE D — Agentes e IAs (treinamento e regras)
D1. **Gestor de Escala — MUDAR A REGRA DO CORTE (decisão do dono em 29 dez):** o desligamento por falta de venda NÃO pode ser valor fixo (hoje a plataforma mostra R$ 75). Tem que ser **PERCENTUAL do orçamento diário do cliente** (ex.: se o cliente investe R$ 100/dia, o corte não pode ser R$ 75) e tem que ser **uma OPÇÃO que o cliente escolhe** nas regras da campanha (mostrar o percentual escolhido e o que ele significa em reais com a verba atual). Atualizar: a tela de regras, a ficha do Gestor e a resposta dele ao cliente. Manter: pausa no teto diário automática; aumento de verba só com aprovação; relatório às 8h; decisões por regras fixas, nunca por "achismo" de IA.
D2. **Espião — vigilância de verdade:** hoje a vigilância está PARADA (aguardando aprovação) e os "concorrentes" mapeados são livros famosos genéricos (O Código Da Vinci etc.), que não são concorrentes dos produtos. Exigir: mapa inicial com concorrentes REAIS de cada produto (mesma categoria e mesma promessa), rotina ativa 2× por semana sem depender de aprovação a cada ciclo (a aprovação é do PLANO uma vez), alerta no mesmo dia, e honestidade permanente: ele NÃO acessa a Biblioteca de Anúncios da Meta — a ficha e as respostas devem dizer isso e usar as fontes públicas alternativas.
D3. **Copywriter × Criador — alinhar o roteiro:** na lista oficial, o Copywriter escreve o texto que o clone vai falar e co-escreve o roteiro do vídeo de vendas com o Diretor; na conversa ele disse que roteiro "não é dele". Unificar a divisão nas duas fichas (ideia = Criador; textos de venda/página/anúncio = Copywriter; roteiro do vídeo de vendas = Copywriter + Diretor; roteiro de curtos = Criador/Diretor conforme a ficha).
D4. **Diretor de vídeo — música:** tirar das respostas a ressalva inventada de que "vídeo de 15 segundos deixa a voz sem música" quando o assunto é o editor; no editor, música por baixo da voz com fade é pedido legítimo do cliente e ele executa.
D5. **Robô do site / Vendedor:** o robô só responde o que está na Ficha — criar por produto um bloco de **perguntas frequentes prontas** (formato, preço, garantia, entrega, pagamento) que alimenta o robô, e avisar o dono quando uma pergunta ficar sem resposta (hoje ele errou "What format is the book?" com a Ficha do produto a 100%).
D6. **Fichas das IAs de função (nenhuma tem treinamento hoje):** criar a ficha de cada uma, no seu módulo, com papel, o que sabe fazer, limites e quando chamar um agente: IA de imagens, IA de vídeo, IA de voz, IA de áudio, IA de música, IA de transcrição, IA de dublagem, IA do clone, IA do clone premium, IA de formulários, IA de quiz, IA do blog, Robô do site, IA de prospecção, IA de teste (admin), IA de triagem (e-mail admin), Assistente de busca, IA de aplicativos, IA de Suporte, Gerente da loja e os 7 membros da Equipe da loja (Designer da loja, Redator de produtos, Atendente de pedidos, Gerente de pagamentos, Entregador, Estoquista, Atendente de redes sociais).

## PARTE E — Música e voz no editor (especificação anexa)
E1. Implantar a especificação do arquivo **ESPEC-MUSICA-E-VOZ-EDITOR.md** (neste repositório): biblioteca de trilhas prontas sem direitos autorais por clima (além de gerar com IA e enviar a própria), controles de volume/fade in/fade out/ducking ajustável/loop até o fim/ponto de início, e **todas** essas ações também por pedido de voz/texto ao Diretor — nenhuma função de música só no botão.

## Fora do escopo (itens do dono — NÃO mexer)
Recarga da fal.ai e da HeyGen; Stripe da loja; limpeza dos dados de teste; completar as Fichas dos produtos; aprovações pendentes do dono; escolha da conta do Instagram em Publicações.
