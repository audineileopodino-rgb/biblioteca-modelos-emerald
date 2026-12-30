# Coordenadas — Nova função: "Vídeos de Desenhos Virais" (a partir do link de referência)

Decisão do dono (29 dez 2026): criar a função, preço ao cliente = **custo × 5 (X5)**, fornecedor = **fal.ai**. Executar item por item, na ordem. Ao terminar, avisar o dono: **a Muse vai entrar e conferir tudo pessoalmente, função por função e agente por agente, inclusive gerando um vídeo de teste pelo fluxo completo — só vale como pronto depois dessa conferência.**

## 1. Fornecedor e motores (não trocar)
- Fornecedor único: **fal.ai** (a mesma chave e a mesma Central de Saldos já existentes; nenhum fornecedor novo).
- Motor padrão (Econômico): **Seedance 1.0 Lite, 720p** — custo US$ 0,036/s.
- Motor Padrão: **Seedance 1.0 Pro, 720p** — custo US$ 0,054/s.
- Motor Premium: **Seedance 1.0 Pro, 1080p** — custo US$ 0,124/s.
- Voz da narração: a IA de voz da plataforma (a mesma do editor). Música: a biblioteca do editor (ver ESPEC-MUSICA-E-VOZ-EDITOR.md). Montagem: o editor de vídeos da plataforma.
- Se um motor estiver fora do ar, o Gerente oferece o motor vizinho da mesma faixa e mostra o novo preço ANTES de gerar; nunca trocar em silêncio.

## 2. Preço ao cliente — regra X5 (fixa, sem exceção)
Preço em créditos por segundo = **custo em créditos × 5** (1 crédito = US$ 0,01):
- Econômico (Seedance Lite 720p): custo 3,6 créditos/s → **18 créditos/s**
- Padrão (Seedance Pro 720p): custo 5,4 créditos/s → **27 créditos/s**
- Premium (Seedance Pro 1080p): custo 12,4 créditos/s → **62 créditos/s**
Exemplos que a tela mostra ao cliente antes de gerar: 10s econômico = 180 créditos; 30s = 540; 60s = 1.080.
- A narração e a música usam os preços que o editor já cobra hoje (sem X5 novo por cima).
- O custo estimado TOTAL (vídeo + voz + música) aparece antes de qualquer geração, em créditos e em reais, e o cliente aprova — mesma regra do restante da plataforma.
- Geração que falhar por erro do fornecedor: estorno automático dos créditos daquele trecho (regra que a plataforma já usa).
- Trecho refeito a pedido do cliente (ele não gostou): cobra de novo, e a tela avisa isso antes do clique.

## 3. Onde fica e como aparece
- Botão novo na **aba de Criação**, com o nome exato: **"Vídeos de Desenhos Virais"**, ao lado das demais criações (site, página, aplicativo, clone etc.).
- Ao abrir, a primeira tela pede UMA coisa: **colar o link do vídeo de referência** (YouTube; aceitar também link de Shorts). Botão grande: "Criar meu vídeo".
- Tudo nos 4 idiomas da plataforma (menus, botões, ajudas e áudios de ajuda), como no restante da plataforma.

## 4. O fluxo, passo a passo (o cliente só escolhe e aprova)
1. **Colar o link.** O cliente cola o link do vídeo viral de referência e clica em criar.
2. **Análise do formato (automática, sem custo de vídeo).** O agente lê o vídeo de referência e monta a "ficha do formato": duração, número de cenas, ritmo, tipo de história (começo/meio/fim), estilo visual (2D, 3D, cores), tipo de narração e de música. Mostrar essa ficha ao cliente em linguagem simples.
3. **Personagem ORIGINAL (obrigatório).** O sistema cria um personagem NOVO para o cliente (bichinho/personagem próprio, com nome sugerido editável), em imagem realista de desenho (estilo consistente com o formato). **Nunca** copiar o personagem, o nome, a logo, a música nem a história exata do vídeo de referência — copia-se o FORMATO, nunca o conteúdo protegido. Mostrar a imagem do personagem e pedir aprovação. O personagem aprovado fica salvo na conta do cliente para os próximos vídeos (série).
4. **História e roteiro (aprovação).** Com o formato + personagem, os agentes escrevem uma história nova e a narração completa. Mostrar o texto ao cliente para aprovar ou pedir ajuste (por texto ou por voz).
5. **Escolha da faixa e do tamanho.** Cliente escolhe: Econômico/Padrão/Premium, duração alvo (10s, 15s, 30s, 45s, 60s; acima de 60s o sistema monta por capítulos de cenas), formato Em pé 9:16 ou Deitado 16:9. A tela mostra o preço total em créditos e reais (regra X5) antes de gerar.
6. **Geração das cenas.** Gerar cena por cena no motor escolhido (trechos de 5–10s), sempre com o personagem aprovado como referência visual, no estilo do formato. Barra de progresso com o nome da etapa ("Gerando a cena 2 de 5…").
7. **Narração e música.** Gerar a narração com a voz escolhida (infantil/alegre como padrão neste botão, editável), aplicar a música de fundo da biblioteca com fade e ducking (especificação do editor), e montar tudo no editor.
8. **Entrega no editor.** O vídeo pronto abre DENTRO do editor de vídeos, já montado, para o cliente assistir, pedir ajustes pontuais (trocar uma cena, mudar a música, ajustar a narração) e exportar. Fica salvo nos projetos dele.
9. **Publicar (opcional, fase seguinte se o dono pedir).** Nada de postar automaticamente nesta entrega; o cliente baixa e posta. (A integração com Publicações fica fora desta tarefa.)

## 5. Regras de proteção (valem para a função inteira)
- Análise do link: se o vídeo de referência for de marca/personagem protegido (ex.: canais oficiais de estúdios), a análise continua permitida, mas o personagem e a história DEVEM ser originais — o Revisor confere antes de gerar (ver ficha dele).
- Nunca prometer visualização, viralização ou monetização ao cliente, em nenhuma tela ou resposta de agente.
- Aviso curto e claro na tela de aprovação do roteiro: "Feito a partir do formato de um vídeo de referência, com personagem e história originais, criados para você."
- Marcação de conteúdo gerado por IA segue a regra geral da plataforma.
- Custo antes de gerar, sempre; saldo insuficiente = aviso com o botão de comprar créditos, sem gerar nada.

## 6. O que entra no Admin/Central de Saldos
- A função aparece nos relatórios como "Desenhos Virais" (custo em fal.ai por faixa, créditos cobrados, margem X5).
- Nenhuma chave nova: usa a chave fal.ai existente. Se a fal.ai estiver sem saldo, o botão mostra o aviso padrão de indisponibilidade (nunca erro técnico cru ao cliente).

## 7. Aceite (como a Muse vai conferir)
- Criar um vídeo de teste pelo fluxo inteiro a partir de um link real: análise → personagem original → roteiro → geração econômica de 10s → narração + música → abrir no editor tocando, com som.
- Conferir: preço exibido = X5 da tabela desta coordenada; personagem diferente do da referência; custo debitado igual ao exibido; estorno funcionando em falha simulada; telas nos 4 idiomas.
