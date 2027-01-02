# ESPECIFICAÇÃO — Galeria de Aplicativos Prontos · Emerald41

Pacote montado em 01 jan 2027 a partir do inventário completo
(tela por tela, botão por botão) dos 21 sistemas do Núcleo de IA
comprados por Audinei. Fontes: `INVENTARIO-INICIAL.md` e
`SISTEMAS-02-21.md` (inventário fechado em 01 jan 2027).

**Regra central deste pacote: os 21 aplicativos vão MONTADOS e
completos** — cada um na sua pasta em `apps/`, com o ZIP original do
sistema e a ficha do app. O trabalho de implantação é **só a
configuração**: ligar cada aplicativo ao motor único da Emerald41
(IA, WhatsApp, banco de dados, créditos) e publicar na galeria.
**Nada de reconstruir telas do zero.**

---

## (a) Visão geral da galeria e regras fixas

1. **A galeria é um acréscimo, não uma substituição.** Na área
   **Aplicativos** da plataforma, um botão **"Galeria de aplicativos
   prontos"** abre uma **tela separada** só da galeria (o mesmo padrão
   de Mini Apps, que abre a tela dele).
2. **O criador atual fica INTOCADO.** Clicar em Aplicativos abre a
   tela que já existe (criador + botão da galeria). Escolher
   "construir um novo" abre exatamente a tela/criador que já existe
   hoje — **sem mexer em nada no criador nem no motor atual**.
3. **Não misturar** a galeria com a **Biblioteca de Modelos** existente
   nem com **Mini Apps** — são três coisas separadas.
4. **Protótipo aprovado** (referência visual e de fluxo obrigatória):
   Space `aplicativos-galeria-de-prontos-prototipo-emerald41`,
   construído, conferido e corrigido pelo dono em 01 jan 2027:
   - tela de Aplicativos com o criador e o cartão em destaque da
     galeria com o botão **"Ver a galeria"**;
   - tela separada da galeria: busca, filtros **Todos / Atendimento /
     Vendas / Marketing / Automação**, cartões com desenho (maquete)
     do app, nome, categoria e preço em créditos;
   - detalhes do app em modal, com botão único **"Ver detalhes"**
     (não existe botão "Ver desenho" separado);
   - cartão "Não achou o que queria?" → construir um novo (abre o
     criador que já existe);
   - SEM bloco "Meus aplicativos" duplicado na tela, SEM nota de
     rodapé no menu lateral, SEM frase de rodapé de protótipo;
   - desenho dos apps no protótipo é **esquemático** (decisão do dono:
     não desenhar os botões reais no protótipo) — os botões reais
     estão nesta especificação e no código de cada ZIP.
5. **4 idiomas em tudo**: pt-BR, en-US, es, it — seletor de idioma
   funcionando de verdade, com todos os textos da galeria e de cada
   aplicativo traduzidos (nomes de telas e botões desta especificação
   são os originais em português; a tradução segue o padrão já usado
   na plataforma).
6. **Fluxo do cliente**: escolhe um aplicativo pronto e compra com
   créditos → o app é instalado na conta dele, ligado ao motor →
   ele usa. Ou pede um aplicativo novo → a IA constrói pelo criador
   atual → o novo app entra na galeria (ver seção d).
7. **Preços de referência** (os do protótipo aprovado; a tabela final
   de créditos é a da plataforma): ver a tabela na seção (c).

---

## (b) O motor único compartilhado

Os 21 sistemas originais são variações do mesmo motor. Na plataforma
deles, o ZIP entregue ao comprador é só a casca (front-end que guarda
dados no navegador); o motor — conexões e IA — só funciona dentro da
plataforma deles. Na Emerald41, **um único motor compartilhado**
atende os 21 (e os próximos), e cada aplicativo é "roupa + roteiro"
sobre esse motor:

1. **IA por trás = Claude** (decisão do dono, 01 jan 2027). Onde o
   sistema original diz **Groq** ou **OpenAI** (botões "Conectar minha
   OpenAI", "Conectar minha IA (Groq)", "Reescrever com minha OpenAI"
   etc.), na Emerald41 quem responde é o motor de IA da plataforma,
   com o Claude por trás. **Nunca revelar ao cliente qual modelo de
   IA trabalha por trás** — para o cliente, é a inteligência da
   Emerald41. Os botões de "conectar chave própria" das cópias NÃO
   existem na versão da plataforma: a IA já vem ligada ao motor, e o
   consumo é cobrado em créditos da plataforma.
2. **Conector de WhatsApp da plataforma**: onde a cópia cita **UaZapi**
   (envio) ou "abrir o WhatsApp com a mensagem pronta", a plataforma
   usa o seu conector de WhatsApp. Dois modos preservados do original:
   (i) abrir a conversa com o texto pronto para a pessoa apertar
   enviar; (ii) envio pela conta conectada, sempre com a confirmação
   e as regras de proteção do número (limites, horários, aceite do
   contato) que cada app descreve.
3. **Banco de dados da plataforma** substitui o armazenamento no
   navegador das cópias (`src/nucleo.ts` / localStorage). Tudo que a
   cópia guarda localmente (leads, conversas, produtos, cobranças,
   campanhas etc.) passa a viver no banco da plataforma, por conta de
   cliente, com os dados de exemplo marcados como exemplo e removíveis
   ("Apagar dados de exemplo" / "Apagar exemplos", como no original).
4. **Créditos da plataforma**: compra/instalação de cada app pelo
   preço da galeria e consumo de IA/uso pelo sistema de créditos que
   já existe — nada de cobrança paralela.
5. **Roteiros/agentes por aplicativo**: cada app mantém o seu roteiro
   (o "Agente" do sistema 1, o "Roteiro do atendimento" do 13, a
   "Régua de cobrança" do 18 etc.) — o roteiro é a configuração que a
   IA do motor segue naquele app. O assistente de criação de roteiro
   (ex.: responder 6 perguntas e receber o roteiro pronto, no app 1)
   faz parte do fluxo.
6. **Conectores externos viram integrações da plataforma** (não chaves
   do cliente dentro do app): Apify (busca no Google Maps), Google
   Agenda, HubSpot, Brevo (e-mail), Resend (e-mail), Asaas (cobrança),
   Shopify, ClickUp e conector de planilha — citados app a app na
   seção (c). Onde o original pede a chave do próprio usuário, a
   plataforma decide a forma de conexão; o fluxo e os botões do app
   não mudam.
7. **Honestidade herdada dos originais**: cada LEIA-ME declara o que a
   cópia NÃO faz. A versão da plataforma só promete o que o motor
   ligado realmente faz — ver "O que o motor precisa ligar" em cada
   app e as regras da FICHA-TREINAMENTO-IA.md.

---

## (c) Os 21 aplicativos — telas e botões pelos nomes reais

Tabela de referência (categoria e preço do protótipo aprovado):

| # | Aplicativo | Categoria | Preço (créditos) |
|---|------------|-----------|------------------|
| 1 | Atendimento automático no WhatsApp | Atendimento | 600 |
| 2 | Follow-up automático de leads | Vendas | 450 |
| 3 | Agendamento inteligente | Atendimento | 500 |
| 4 | SDR de I.A: prospecção ativa | Vendas | 700 |
| 5 | Criador de conteúdo com I.A | Marketing | 400 |
| 6 | Recuperação de carrinho abandonado | Vendas | 550 |
| 7 | Coleta automática de avaliações | Marketing | 350 |
| 8 | Disparos de campanha via WhatsApp | Marketing | 500 |
| 9 | Qualificação automática de leads | Vendas | 450 |
| 10 | Email marketing com I.A | Marketing | 450 |
| 11 | Notificação automática de clientes | Atendimento | 300 |
| 12 | Catálogo de produtos com I.A | Vendas | 550 |
| 13 | Multiatendimento com I.A | Atendimento | 650 |
| 14 | Prospecção automática no Google Maps | Vendas | 600 |
| 15 | Assistente de vendas com I.A | Vendas | 650 |
| 16 | Reativação de clientes inativos | Marketing | 450 |
| 17 | Onboarding automático de clientes | Atendimento | 400 |
| 18 | Cobrança automática com I.A | Automação | 500 |
| 19 | Gerador de propostas comerciais | Vendas | 500 |
| 20 | Dashboard de gestão com I.A | Automação | 600 |
| 21 | Sistema de lançamento com I.A | Marketing | 650 |

Casca comum da plataforma de origem (não faz parte dos apps; é só
referência): botões **Editar Sistema**, **Download do Código** e
**Ações do sistema**; bloco "Primeiro uso" com a frase de cada sistema
e o botão **Configuração guiada** — este último inspirou o fluxo de
primeira configuração de cada app na galeria.

---

### App 1 — Atendimento automático no WhatsApp
Pasta: `apps/app-01-atendimento-automatico-no-whatsapp/` · ZIP:
`atendimento-automatico-no-whatsapp.zip` (56.088 bytes, 23 arquivos)
Categoria: Atendimento · Preço de referência: 600 créditos

Nome interno/estrutura: projeto Vite + React 18 + TypeScript; telas da
cópia: Agentes, Assistente, Guia, Resultado; lib gerarPrompt/useAgentes/
evoluir; `src/nucleo.ts` = armazenamento no navegador. App ao vivo na
plataforma de origem: `atendimento-novo/?plataforma=1&somenteGroq=1`.

**Telas e botões (nomes reais):**
- **Conversas** (caixa de entrada): lista de conversas — quem espera
  aparece primeiro, com a hora em azul; painel "Abra uma conversa para
  ver os dados do cliente".
- **Configuração**, com os blocos:
  - **Atendimento**: chave liga/pausa; estado "Pausado: as mensagens
    chegam, mas a IA não responde. Falta conectar o WhatsApp."; link
    **Ir para Conexões**.
  - **Conexões**: "Onde a IA conversa e qual modelo ela usa." — linhas
    **WhatsApp** ("Nenhuma conta: cadastre em Conectores") e **Groq**
    ("Nenhuma conta: cadastre em Conectores"); texto "As contas ficam
    na aba Conectores e valem para todos os seus sistemas. Aqui você
    só escolhe qual o atendimento usa."; botão **Gerenciar em
    Conectores**.
  - **Agente**: "O roteiro que a IA segue." — estado "Você ainda não
    criou um agente / Responda 6 perguntas e receba o roteiro pronto.";
    botões **Criar agente** e **Escrever meu roteiro**.
  - **Mais opções** (recolhível): **Horário de atendimento** — "Fora
    dele, a IA avisa que a equipe responde depois."; campos **Dias**
    (ex.: "Segunda a sexta"), **Das** (ex.: 8h), **Até** (ex.: 18h);
    nota "Horário de Brasília."; **Guardar conversas por** — campo de
    número de **dias**, "Depois disso, as conversas são apagadas."
    (ambos com o selo "Disponível quando o atendimento for
    atualizado." na origem).
- Abas do topo do app: **Conversas / Configuração / Ajuda para
  configurar**; link **Abrir a Configuração** dentro de Conversas.

**O que a cópia NÃO faz** (LEIA-ME do vendedor): não conecta o
WhatsApp, não responde clientes, não qualifica nem agenda e não usa
I.A. — a cópia só monta o roteiro (prompt) do atendente para revisar e
copiar.

**O que o motor precisa ligar:**
- Conector de WhatsApp da plataforma (receber e responder conversas;
  liga/pausa do bloco Atendimento).
- IA do motor (Claude por trás) executando o roteiro do Agente —
  substitui a linha "Groq" das Conexões.
- Assistente de 6 perguntas que gera o roteiro pronto (**Criar
  agente**) e o editor **Escrever meu roteiro**.
- Banco da plataforma: conversas, dados do cliente, roteiros;
  regra de retenção de **Guardar conversas por** N dias e a regra de
  **Horário de atendimento** (fora dele, avisar que a equipe responde
  depois).

---

### App 2 — Follow-up automático de leads
Pasta: `apps/app-02-follow-up-automatico-de-leads/` · ZIP:
`follow-up-automatico-de-leads.zip` (70.545 bytes, 25 arquivos)
Categoria: Vendas · Preço de referência: 450 créditos

Nome interno: **"Q7 Pipeline — Seu CRM de WhatsApp"** (no diálogo de
download: "Configurando Seu CRM com IA"). Primeiro uso: "Organize seu
primeiro retorno comercial" + **Configuração guiada**.

**Menu do sistema (nomes reais): Funil · Follow-up · Painel ·
Mensagens · Ajuda.**

**Telas e botões (nomes reais):**
- **Funil**: botão **Novo** (novo lead); etapas do funil com soma de
  valores; estado "Vazio".
- **Detalhe do lead**: "Etapa do funil", "Mensagem para o WhatsApp",
  **Escolher mensagem pronta**, **Abrir no WhatsApp** ("A conversa abre
  com o texto pronto. Você aperta enviar."), **Contato feito**,
  **Editar**, **Apagar** / **Confirmar exclusão**.
- **Formulário do lead**: campos Nome, WhatsApp com DDD, Origem,
  Etapa, Valor (R$), Próximo follow-up, Anotações; **Cancelar** e
  salvar.
- **Follow-up**: lista por próximo follow-up; "Sem mensagens".
- **Mensagens** (Modelos): **Nova**, **Editar**, **Salvar**,
  **Cancelar**, **Apagar** / **Confirmar**; variável {nome} no texto
  ("Use {nome} no texto para entrar o primeiro nome do contato").
- **Painel**: "Contatos por etapa", "De onde vêm os contatos", "Sem
  dados ainda."
- **Ajuda**: "O que já funciona", "O que é feito à mão", "Rotina
  sugerida", "Dados de exemplo", **Apagar exemplos**.
- Cartão RotinaComercial: "Sua próxima conversa", **Usar meu conector
  de WhatsApp**, **Ajustar o CRM ao meu negócio**.

**O que a cópia NÃO faz** (LEIA-ME): não envia sozinha nem percebe
resposta — a pessoa envia e registra cada passo. O botão de conectar
WhatsApp (UaZapi) existe na tela; na cópia só mostra aviso.

**O que o motor precisa ligar:**
- Conector de WhatsApp da plataforma (abrir conversa com texto pronto;
  substitui o aviso da UaZapi da cópia).
- Banco da plataforma: contatos/leads, etapas do funil, mensagens
  prontas (modelos com {nome}), registro de follow-ups.
- Sem IA generativa obrigatória neste app: o fluxo é funil + mensagens
  prontas + registro manual de cada passo.

---

### App 3 — Agendamento inteligente
Pasta: `apps/app-03-agendamento-inteligente/` · ZIP:
`agendamento-inteligente.zip` (89.788 bytes, 29 arquivos)
Categoria: Atendimento · Preço de referência: 500 créditos

Nome interno: **"Recepcionista de I.A que agenda sozinha"**; na cópia:
"Recepcionista de I.A — Horário livre, marcado e lembrado". Primeiro
uso: "Confira seu primeiro agendamento" + **Configuração guiada**.

**NO AR (plataforma de origem) — menu: Agenda · Conversas ·
Configuração.**
- **Agenda**: "Sua agenda", botão **Atualizar**, "0 horários conhecidos
  hoje. Podem faltar compromissos.", "A IA está pausada", legendas
  "IA · Marcado pela IA" e "Google · Google Agenda", "Conecte o Google
  Agenda para ligar a IA.", grupo Google Agenda com botão **Abrir
  Conectores**, período: **Semana anterior**, **Hoje**, **Esta
  semana**, **Próxima semana**; grade semanal.
- **Conversas**: "O atendimento está pausado: a IA não responde.",
  "Nenhuma conversa ainda", "Quando um cliente escrever, a conversa
  aparece aqui.", "Escolha uma conversa", "As que esperam por você
  aparecem primeiro, com a hora em azul.", botão **Fechar conversas**,
  link **Abrir a Configuração**.
- **Configuração**: "Configuração essencial" — "O essencial para a IA
  atender e marcar seus horários." / "Escolha o WhatsApp e a IA e salve
  as alterações."; botão **Salvar alterações**; bloco "Para ligar,
  falta:" (Conectar o WhatsApp. / Conectar a IA.); seção **Conexões**
  ("WhatsApp, inteligência artificial e Google Agenda.") com status
  "Falta conectar" e **Abrir Conectores**; botão **Fechar
  configuração**.

**NA CÓPIA (ZIP) — telas: Hoje, Agenda, NovoAgendamento, Clientes,
Profissionais, Servicos, Lembretes, Textos, Ajustes.** Botões reais:
**Marcar horário**, **Confirmar**, **Concluído**, **Faltou**,
**Remarcar**, **Novo** (cliente), **Salvar**, **Abrir no WhatsApp**,
**Já enviei**, **Abrir a agenda**, "Revisar na agenda →", **Usar meu
conector do Google Agenda**, **Ajustar horários e regras ao meu
negócio**; cartões "Próximo atendimento" e "Prepare a recepção";
cliente: campos Nome, Telefone, Observação, Mensagens, WhatsApp e
"Pediu para não receber mais mensagens".

**O que a cópia NÃO faz** (LEIA-ME): não conversa com o cliente, não
marca sozinho, não envia lembrete sozinho e não lê o Google Agenda.

**O que o motor precisa ligar:**
- Conector de WhatsApp da plataforma (conversas + lembretes).
- IA do motor (Claude por trás) atendendo e marcando horários, com
  liga/pausa.
- Integração **Google Agenda** da plataforma (ler/escrever eventos;
  botão **Usar meu conector do Google Agenda**).
- Banco da plataforma: agenda, clientes, profissionais, serviços,
  lembretes e textos.

---

### App 4 — SDR de I.A: prospecção ativa
Pasta: `apps/app-04-sdr-de-i-a-prospeccao-ativa/` · ZIP:
`sdr-de-i-a-prospeccao-ativa.zip` (187.101 bytes, 47 arquivos)
Categoria: Vendas · Preço de referência: 700 créditos

Nome interno: **"Prospector de I.A que escreve a primeira mensagem"**.
Primeiro uso: "Encontre empresas e envie a primeira mensagem" +
**Configuração guiada**.

**Menu do sistema (nomes reais): Buscar · Mensagens · Respostas ·
Empresas · Minha oferta · Ajuda para configurar.**

**Telas e botões (nomes reais):**
- **Buscar**: "Para buscar, conecte sua conta do Apify." / "Escolha
  qual conta do Apify usar.", campo "Quantas empresas", **Sim,
  buscar** / **Não**, "Pode levar alguns minutos. Deixe esta tela
  aberta.", "Já tem as empresas? Cole as linhas de uma planilha ou
  cadastre uma por vez.", **Importar planilha**, **Adicionar à mão**,
  **Ver mensagens**.
- **Cartão de envio**: **Escrever com a I.A**, **Abrir no WhatsApp**,
  **Já enviei**, **Abrir a conversa**; aviso "Empresa de exemplo: não
  usa a I.A e não recebe mensagem."
- **Cartão de resposta**: **Analisar com a I.A**, **Abrir no
  WhatsApp**, **Já enviei**; "Pediu para sair. Nada mais é enviado
  para essa empresa."
- **Empresas**: **Buscar empresas**, filtro "Todas as situações",
  **Voltar para a lista**, "Pediu para sair", "Fica guardada aqui para
  nunca mais ser procurada."
- **Minha oferta**: "Conte o que você vende", **Salvo** (confirmação);
  FormEnvio: "Ritmo de envio".
- **Ajuda para configurar**: "Prepare sua prospecção", "Conferindo sua
  conta...", **Usar outra conta**, **Escolher conta**, **Fazer
  depois**.
- **Confirmar** (modal): **Não** / confirmação de perigo.

**Como funciona / o que a cópia NÃO faz** (LEIA-ME): com as chaves do
próprio usuário, busca empresas no Google Maps (**Apify**), escreve a
primeira mensagem com I.A (**Groq**), envia pela **UaZapi** (paga)
quando o usuário aprova e mostra as respostas. A cópia NÃO envia
sozinha, não busca todo dia sozinha e só lê respostas com o sistema
aberto. O ZIP traz `ponte-local.mjs` e `MINHAS-CHAVES.txt` (arquivo de
chaves — nunca lido).

**O que o motor precisa ligar:**
- Integração **Apify** da plataforma (busca de empresas no Google
  Maps).
- IA do motor (Claude por trás) em **Escrever com a I.A** e **Analisar
  com a I.A** — substitui o Groq da origem.
- Conector de WhatsApp da plataforma para o envio aprovado (substitui
  a UaZapi) e leitura das respostas.
- Banco da plataforma: empresas, oferta, envios (com ritmo de envio),
  respostas e lista de "pediu para sair".

---

### App 5 — Criador de conteúdo com I.A
Pasta: `apps/app-05-criador-de-conteudo-com-i-a/` · ZIP:
`criador-de-conteudo-com-i-a.zip` (93.184 bytes, 29 arquivos)
Categoria: Marketing · Preço de referência: 400 créditos

Nome interno: **"Social Media com Claude"**. Primeiro uso: "Prepare
seu primeiro conteúdo" + **Configuração guiada**.

**Menu do sistema (nomes reais): Carrosséis · Com Claude · Ideias.**

**Telas e botões (nomes reais):**
- **Carrosséis** (Lista): "Meus carrosséis", botão **Novo**, "Sua mesa
  de produção — Revise o texto, exporte os slides e publique no seu
  canal.", filtro "Todos os perfis", "Nenhum carrossel ainda — Toque em
  Novo, ou use a aba Com Claude para gerar o texto.", cartão "Uma
  operação de conteúdo para o seu negócio / O Claude dentro da sua
  produção", **Usar meu conector do Claude**, "Qual operação você quer
  montar?", **Preparar adaptação no Builder**.
- **Com Claude**: "Criar conteúdo", "1. Conte o que você quer" — campos
  Assunto do carrossel*, Para quem é, O que você quer que a pessoa
  faça, Tom de voz, Número de slides; **Conectar minha OpenAI**, **Usar
  o Claude ou outra ferramenta**, **Copiar pedido para o Claude**;
  "2. Revise os slides", "Seu @ nos slides".
- **Ideias**: "Banco de ideias", "Nova ideia de conteúdo", **Guardar**,
  colunas Ideia / Formato / Situação e ações, **Virar carrossel**.
- **Editor**: **Salvar**, **Voltar**, **Baixar**, **Baixar tudo
  (ZIP)**, **Só este slide (PNG)**; "Visual e perfil", "Seu @ (aparece
  nos slides)", "Cores", "Situação"; slide: "Tipo do slide" (Capa /
  Conteúdo (numerado) / Final (chamada para ação)), Título, Texto de
  apoio, Antes, Depois; **Apagar** / **Não** (confirmação).

**Como funciona / o que a cópia NÃO faz** (LEIA-ME): organiza e monta
carrosséis e ideias; com a chave da **OpenAI** do usuário, escreve o
rascunho do texto para revisar. A cópia NÃO publica em redes sociais,
não agenda postagem e não cria vídeo. O ZIP traz `ponte-local.mjs` e
`MINHAS-CHAVES.txt` (não lido).

**O que o motor precisa ligar:**
- IA do motor (Claude por trás) escrevendo o rascunho em **Com
  Claude** — substitui o botão **Conectar minha OpenAI** da cópia.
- Banco da plataforma: carrosséis, slides, banco de ideias, perfis.
- Exportação de slides (PNG por slide e **Baixar tudo (ZIP)**).

---

### App 6 — Recuperação de carrinho abandonado
Pasta: `apps/app-06-recuperacao-de-carrinho-abandonado/` · ZIP:
`recuperacao-de-carrinho-abandonado.zip` (75.771 bytes, 24 arquivos)
Categoria: Vendas · Preço de referência: 550 créditos

Nome interno: **"Resgate de orçamento esquecido"**; na cópia: "Resgate
de Orçamento". Primeiro uso: "Organize o retorno de um orçamento" +
**Configuração guiada**.

**Menu do sistema (nomes reais): Hoje · Orçamentos · Painel** (mais
Importar e Ajustes nas telas internas).

**Telas e botões (nomes reais):**
- **Hoje**: "Para acompanhar hoje", "Prioridade da fila" (Mais
  atrasados / Maior valor / Validade mais próxima), "Próximos toques",
  cartão "Acompanhamento com seu WhatsApp": **Usar meu conector do
  WhatsApp**, **Adaptar para o meu tipo de orçamento**.
- **Cartão do toque**: **Abrir no WhatsApp com a mensagem**, **Já
  enviei**, **Respondeu**, **Pausar este orçamento**.
- **Orçamentos**: **Importar**, **Novo**, "Novo orçamento"; colunas
  Cliente / O que foi orçado / Valor; na linha: **Conversar**,
  **Respondeu**, **Fechou**, **Perdi** / **Confirmar perda**,
  **Pausar**, **Reabrir**, **Editar**, **Apagar** / **Confirmar:
  apagar**, **Voltar**, "Pediu para sair".
- **Importar**: colunas na ordem nome, telefone, descricao, valor,
  enviado_em, vendedor.
- **Ajustes**: "Quantos dias depois do envio", "O que é feito à mão
  aqui", "Feriados não são conferidos: use o bom senso nesses dias.",
  **Apagar dados de exemplo**.

**O que faz de verdade / NÃO faz** (LEIA-ME): guarda os orçamentos
enviados, mostra quem está na hora de um retorno ("toques") e abre o
WhatsApp com a mensagem pronta. **NÃO se liga à loja nem vê carrinho
abandonado de verdade**, não envia sozinho e não percebe respostas —
apesar do nome no catálogo. (Na galeria, a descrição do app deve
manter essa honestidade: é resgate de orçamentos.)

**O que o motor precisa ligar:**
- Conector de WhatsApp da plataforma (abrir conversa com a mensagem
  do toque).
- Banco da plataforma: orçamentos, fila de toques, importação de
  planilha, ajustes de prazo.

---

### App 7 — Coleta automática de avaliações
Pasta: `apps/app-07-coleta-automatica-de-avaliacoes/` · ZIP:
`coleta-automatica-de-avaliacoes.zip` (77.199 bytes, 27 arquivos)
Categoria: Marketing · Preço de referência: 350 créditos

Nome interno: **"Avaliações no Google no automático"**; na cópia:
"Avaliações no Google". Primeiro uso: "Prepare um convite de
avaliação" + **Configuração guiada**.

**Menu do sistema (nomes reais): Painel · Atendimentos · Reclamações**
(mais Retorno e Ajustes internos).

**Telas e botões (nomes reais):**
- **Painel**: "Pós-atendimento", "Falta o link de avaliação do
  Google." + **Colar agora**, "Toque para abrir a fila e enviar pelo
  WhatsApp.", "Responsáveis pelo retorno", métricas Profissional /
  Atendimentos / Pedidos pendentes / Reclamações abertas, "Últimos 7
  dias", cartão "Leve os convites para o seu WhatsApp": **Usar meu
  conector do WhatsApp**, "Uma rotina para o seu negócio", "O que é
  feito à mão", **Apagar dados de exemplo**.
- **Atendimentos**: botão **Novo**; tabela com colunas Cliente /
  Serviço / Atendido em / Pedido previsto / Situação / Ações;
  **Confirmar pedido enviado** ("Enviou no WhatsApp? Confirme aqui."),
  **O número não funcionou**, "Como foi", "Este cliente pediu para
  não receber mensagens."
- **Retorno**: **Perguntar como foi no WhatsApp**, "É uma reclamação
  para eu resolver".
- **Reclamações**: **Chamar para resolver**.
- **Ajustes**: seções "Sua empresa e o Google", "Quando enviar",
  "Mensagens"; "Ajustes salvos."; genéricos **Cancelar**, **Apagar**.
  (Sem o link do Google colado em Ajustes, o envio fica bloqueado:
  "Cole o link do Google em Ajustes para liberar o envio.")

**O que a cópia NÃO faz** (LEIA-ME): não envia o pedido sozinho depois
do atendimento e não lê as avaliações do Google.

**O que o motor precisa ligar:**
- Conector de WhatsApp da plataforma (envio do convite de avaliação).
- Configuração do link de avaliação do Google por cliente (Ajustes).
- Banco da plataforma: atendimentos, pedidos de avaliação,
  reclamações, responsáveis pelo retorno.

---

### App 8 — Disparos de campanha via WhatsApp
Pasta: `apps/app-08-disparos-de-campanha-via-whatsapp/` · ZIP:
`disparos-de-campanha-via-whatsapp.zip` (95.031 bytes, 25 arquivos)
Categoria: Marketing · Preço de referência: 500 créditos

Primeiro uso: "Monte uma campanha em rascunho" + **Configuração
guiada**.

**Menu do sistema (nomes reais): Painel · Campanhas · Nova campanha**
(mais Contatos e Configurações internos).

**Telas e botões (nomes reais):**
- **Nova campanha**: filtros de público — Etiqueta (Todas), Última
  compra (Qualquer data / Nos últimos 90 dias / Parado há mais de 60
  dias); campos Nome da campanha, Objetivo; "Revisão do texto: nada
  suspeito encontrado."; **Trocar frase**, **Editar**, **Voltar**,
  **Continuar**.
- **Campanhas**: **Nova campanha**, **Conectar minha UAZAPI**,
  **Enviar pela minha UAZAPI**, **Abrir WhatsApp**, **Já enviei**,
  **Conferi no WhatsApp: não foi enviada**, **Respondeu**, **Pediu
  para sair**, **Virou venda**, **Salvar**, **Concluir**, **Confirmar
  apagar**; situações: "Contato sem autorização para receber", "Contato
  de exemplo não recebe", "Aguardando horário ou limite", "Campanha
  fora de envio", "Esta campanha ainda não tem mensagens."; métricas
  enviadas / respostas / vendas.
- **Contatos**: **Novo**, **Salvar**, **Cancelar**; filtros Todos /
  Recebem campanha / Pediram para sair; colunas Nome / Telefone /
  Etiquetas / Aceite / Situação; origens do aceite: "Aceitou ao
  comprar", "Aceitou em formulário", "Aceitou no balcão", "Aceitou no
  site", "Outro"; "Esta pessoa aceitou receber novidades pelo
  WhatsApp"; **Confirmar apagar dados**.
- **Configurações**: Limite de envios por dia, Dias entre campanhas
  para o mesmo contato (mínimo 3), Custo estimado por envio (R$),
  Começa às (hora), Termina às (hora), "Envio de segunda a sábado, no
  horário de Brasília.", **Salvar**, seção "Regras que protegem o seu
  número".

**O que a cópia NÃO faz** (LEIA-ME): monta o público e o texto; a
pessoa revisa e confirma **uma mensagem por vez**, pela **UaZapi**
(paga) ou abrindo o WhatsApp. NÃO envia em massa de uma vez, não
envia sozinho e NÃO mede entrega, leitura nem cliques. O ZIP traz
`ponte-local.mjs` e `MINHAS-CHAVES.txt` (não lido).

**O que o motor precisa ligar:**
- Conector de WhatsApp da plataforma com envio confirmado um a um
  (substitui **Conectar minha UAZAPI** / **Enviar pela minha
  UAZAPI**), respeitando as regras de Configurações (limite diário,
  intervalo mínimo de 3 dias por contato, janela de horário seg–sáb,
  horário de Brasília).
- Banco da plataforma: contatos com aceite e origem do aceite,
  campanhas, fila de envio e métricas registradas manualmente
  (enviadas / respostas / vendas).
- Sem promessa de medição automática de entrega/leitura/cliques: o
  original não mede; só prometer se o conector da plataforma medir de
  verdade.

---

### App 9 — Qualificação automática de leads
Pasta: `apps/app-09-qualificacao-automatica-de-leads/` · ZIP:
`qualificacao-automatica-de-leads.zip` (108.058 bytes, 28 arquivos)
Categoria: Vendas · Preço de referência: 450 créditos

Primeiro uso: "Qualifique seu primeiro lead" + **Configuração
guiada**.

**Menu do sistema (nomes reais): Fila · Painel · Novo lead.**
Telas da cópia: Fila, Painel, Cadastro, Ficha, Decidir, Criterios,
Qualificar, Config.

**Botões e textos pelo nome real:**
- **Fila**: "Fila de leads — Quem está mais perto de comprar aparece
  primeiro.", contador "quentes esperando", filtros **Todas as faixas
  / Todas as origens / Em aberto / Todos**, busca "Buscar leads por
  nome ou texto", colunas **Nota / Lead e porquê / Entrada / Ação**;
  ações **Organizar a qualificação para o meu time**, **Usar meu
  conector do HubSpot**, **Adaptar os critérios para meu nicho**; selo
  "Sugerido descartar" e botão **Conferir**.
- **Cadastro (menu "Novo lead")**: "Cole a conversa do WhatsApp ou
  anote a ligação. A nota sai na hora.", **Abrir a ficha**.
- **Ficha**: "O que o lead escreveu", **Conectar minha OpenAI**, "Por
  que esta nota", "Não disse", "Próxima pergunta:", "Mensagem sugerida
  (você pode editar)", **Ligar**, **Confirmar contato feito** ("O
  WhatsApp abre com o texto pronto. Quem aperta enviar é você."),
  **Histórico**, **Apagar dados (LGPD)**, **Apagar de vez**, **Fechar**;
  aviso "? A leitura teve dúvida num critério de peso. Confira abaixo."
- **Decidir**: "Decidir (a decisão é sempre sua)", **Atender agora**,
  **Nutrir**, **Descartar**, **Ganho**, **Perdido**, **Confirmar**,
  **Cancelar**.
- **Critérios**: "Critérios da nota", chave **Ativo**, "Eliminatório:
  só sugere descartar. Quem decide é uma pessoa.", **Simular nos
  últimos 30 leads**, **Salvar critérios**; campos **Pergunta ao lead /
  Opção / Pontos / "Palavras que provam esta opção, separadas por
  vírgula"**.
- **Qualificar**: "Onde a I.A trabalha", "Como funciona, com
  honestidade:", "Teste ao vivo: escreva como um lead", "Nada é salvo
  aqui. É só para ver a leitura funcionando.", **Refazer as notas
  depois de mudar os critérios**, "Nenhum lead com dúvida na leitura."
- **Painel**: "Leads por faixa", "Leads por origem", **Vendas**, "Taxa
  de venda".
- **Config (Ajustes)**: "Sua empresa e o time", **Salvar ajustes**.
- App: título "Qualificação de Leads"; dados de exemplo com **Apagar
  exemplos** ("Você está vendo dados de exemplo.").

**O que a cópia NÃO faz** (LEIA-ME): "Dá nota aos leads que você
cadastra e monta a fila de prioridade. Com a sua chave da **OpenAI**,
revisa a leitura de um lead por vez." NÃO capta leads, não recebe
mensagens e não conversa com ninguém. Traz ponte-local.mjs e
MINHAS-CHAVES.txt (não lido).

**O que o motor precisa ligar:**
- IA do motor (Claude por trás) fazendo a leitura e a nota do lead —
  substitui **Conectar minha OpenAI**.
- Conector de WhatsApp da plataforma (abrir conversa com a mensagem
  sugerida; quem envia é a pessoa).
- Integração **HubSpot** da plataforma (botão **Usar meu conector do
  HubSpot**).
- Banco da plataforma: leads, critérios de nota, histórico, decisões;
  exclusão LGPD (**Apagar dados (LGPD)**).

---

### App 10 — Email marketing com I.A
Pasta: `apps/app-10-email-marketing-com-i-a/` · ZIP:
`email-marketing-com-i-a.zip` (103.168 bytes, 27 arquivos)
Categoria: Marketing · Preço de referência: 450 créditos

Primeiro uso: "Revise seu primeiro e-mail" + **Configuração guiada**.

**Menu do sistema (nomes reais): Início · Contatos · Campanhas.**
Telas da cópia: Painel, Contatos, FormContato, Campanhas, Assistente,
Fila, Config. Lib: `redator.ts` (quem escreve os textos) e `ia.ts`.

**Botões e textos pelo nome real:**
- **Painel**: "Sua próxima campanha", "Público com aceite registrado",
  **Revisar contatos e aceites**, "Texto e aprovação", "Campanhas
  aprovadas", "Domínio do remetente", "Confirmação do domínio"
  (Confirmado por você / Pendente), "Seu envio pelo Brevo", **Usar meu
  conector do Brevo**, **Criar uma operação de e-mail para o meu
  nicho**, "Campanhas enviadas", "Quentes: clicaram nos últimos 7 dias
  — Bom momento para chamar no WhatsApp."
- **Contatos**: filtro "Todos os status", **Exportar**, **Novo
  contato**, **Descadastrar**, **Apagar contato (LGPD)**, busca "Buscar
  por nome ou e-mail". FormContato: campos **Nome / E-mail / Telefone
  com DDD / Cidade / Etiquetas (separe por vírgula)**; origens Balcão /
  Formulário do site / Checkout.
- **Campanhas**: "Nada sai sem a sua aprovação. O texto vem do redator,
  você revisa.", **Nova campanha**, **Aprovar e agendar**, **Aprovar**,
  **Apagar campanha**; nota "*Aberturas são aproximadas: o iPhone abre
  e-mail sozinho."
- **Assistente** (monta a campanha): campos **Nome da campanha**,
  objetivo, **Assunto**, **Pré-cabeçalho**, **Texto do botão
  (opcional)**, **Seu nome (quem aprova)**; botões **Reescrever**,
  **Conectar minha OpenAI**, prévia **Celular / Computador**, **Mandar
  teste pra mim**, **Salvar rascunho**, **Continuar**, **Aprovar e
  agendar**; aviso "Aprovação travada: confirme o domínio em Ajustes."
- **Fila**: "Hoje:", **Abrir no meu e-mail**, aviso de horário ("Agora
  está fora desse horário.").
- **Config**: **Marca** ("É só isso que o redator pode usar nos
  textos") com campos Nome da empresa / O que vende / Tom de voz /
  Palavras proibidas (vírgula) / E-mail de contato; **Domínio e teto
  diário**; **Ofertas** com **Adicionar oferta** / **Apagar oferta**
  (Nome da oferta, Descrição, Preço, Link da oferta); "Regras que não
  se quebram"; **Salvar ajustes**.
- App: título "Email Marketing"; dados de exemplo (Empório Vitta).

**O que a cópia NÃO faz** (LEIA-ME): "Organiza contatos e campanhas e
prepara o texto do e-mail. Com a sua chave da **OpenAI**, escreve o
rascunho." NÃO envia e-mail e não mede aberturas nem cliques — o envio
é feito na ferramenta de e-mail do usuário (**Brevo**).

**O que o motor precisa ligar:**
- IA do motor (Claude por trás) como o "redator" — substitui
  **Conectar minha OpenAI**; o redator só usa o que está em **Marca**
  e respeita as "Regras que não se quebram".
- Integração **Brevo** da plataforma para o envio real (**Usar meu
  conector do Brevo**), com confirmação do domínio do remetente e teto
  diário.
- Banco da plataforma: contatos com aceite, campanhas, ofertas, fila.

---

### App 11 — Notificação automática de clientes
Pasta: `apps/app-11-notificacao-automatica-de-clientes/` · ZIP:
`notificacao-automatica-de-clientes.zip` (128.790 bytes, 36 arquivos)
Categoria: Atendimento · Preço de referência: 300 créditos

Primeiro uso: "Prepare um aviso para um cliente" + **Configuração
guiada**.

**Menu do sistema (nomes reais): Hoje · Pedidos · Agenda.**
Telas da cópia: Hoje, Pedidos, Agenda, Clientes, Cobrancas, Avisos,
Configuracoes, Ajuda.

**Botões e textos pelo nome real:**
- **Hoje**: "Fila de atendimento", "Use seu WhatsApp na operação",
  **Como ligar minha UaZapi**, seção "Precisa de você" com **Avisar o
  atraso** e **Chamar no WhatsApp**, "Horários de amanhã" com estados
  Confirmou / Remarcar / Aguardando, "Avisos com o jeito da sua
  operação" com modelos por ramo: "Oficina: aprovação e retirada",
  "Salão: confirmar e remarcar".
- **Pedidos**: cartões com **Com foto**, **Tirar foto**, **Ver página
  do cliente**. **Novo item** com tipos: Pedido / Horário marcado /
  Cobrança / Novo cliente.
- **Agenda**: colunas **Horário / Cliente / Confirmação / Avisar**;
  selo "parou avisos".
- **Clientes**: "Recebe avisos", **Abrir WhatsApp**, "Itens", "Avisos
  recebidos", busca "Buscar por nome ou telefone".
- **Cobranças**: "A receber", estados Vencida / Vence hoje / Em aberto
  / Recebido, colunas **Cliente / Valor / Vencimento / Situação**,
  botões **Avisar** e **Marcar como pago**.
- **Avisos**: **Preparar aviso**; prévia com **Abrir WhatsApp**,
  **Conferi no WhatsApp: não foi enviada**, **Conectar minha UAZAPI**;
  modelos de mensagem com **Salvar / Editar / Copiar para a Meta /
  Status na Meta**.
- **Página do cliente** (o que o cliente vê): "Foto do atendimento",
  "Seu horário", "Presença confirmada", botões **Confirmo**, **Preciso
  remarcar**, **Copiar Pix**, **Ver no mapa**, **Parar avisos** ("Sim,
  parar avisos").
- **Configurações**: "Sua empresa", "Aviso discreto", **Salvar**.
- **Ajuda**: "Ajustes e ajuda", "O que ainda é feito à mão", "Regras
  que não se quebram".
- App: título "Notificação de Clientes", "Acompanhamento interno",
  **Novo item**; dados de exemplo do pet shop fictício "Pet Feliz".

**O que a cópia NÃO faz** (LEIA-ME): "Mostra quem precisa ser avisado e
prepara a mensagem. Você revisa e confirma um aviso por vez, pela sua
**UaZapi** (paga) ou abrindo o WhatsApp." NÃO envia avisos sozinho nem
em horário marcado, e não recebe as respostas.

**O que o motor precisa ligar:**
- Conector de WhatsApp da plataforma (aviso confirmado um a um;
  substitui **Como ligar minha UaZapi** / **Conectar minha UAZAPI**).
- Página pública do cliente (confirmação/remarcação, **Copiar Pix**,
  **Parar avisos**) ligada ao banco da plataforma.
- Banco da plataforma: pedidos, agenda, clientes, cobranças, modelos
  de aviso (incl. modelos para a Meta: **Copiar para a Meta / Status
  na Meta**).

---

### App 12 — Catálogo de produtos com I.A
Pasta: `apps/app-12-catalogo-de-produtos-com-i-a/` · ZIP:
`catalogo-de-produtos-com-i-a.zip` (144.092 bytes, 40 arquivos)
Categoria: Vendas · Preço de referência: 550 créditos

Primeiro uso: "Adicione um produto à sua vitrine" + **Configuração
guiada**.

**Menu do sistema (nomes reais): Resumo · Pedidos · Produtos ·
Vitrine · Conversas · Sem resposta · Respostas da loja · Entrega.**
Telas da cópia: Resumo, Pedidos, PedidoDetalhe, NovoPedido, Produtos,
ProdutoForm, Vitrine, Conversas, SemResposta, BuscaTeste, Cadastros,
Config, Ajuda, Mais. Sem ponte-local e sem MINHAS-CHAVES (não usa
chave de IA — catálogo local).

**Botões e textos pelo nome real:**
- **Resumo**: "Vendas pagas nos últimos 7 dias", "Produtos mais
  pedidos"; cartão **O que falta para vender** com **Ver minha
  vitrine**, **Responder sobre estes produtos no WhatsApp**,
  **Configurar atendimento do catálogo**, **Usar meu conector
  Shopify** ("Já vende na Shopify?") e **Montar o catálogo do meu
  segmento** ("Moda: tamanho, cor e medidas", "Confeitaria: encomendas
  e prazos").
- **Produtos**: **Novo produto / Cadastrar produto**, filtro "Todas as
  categorias", busca "Buscar por nome, código ou apelido", colunas
  **Produto / Categoria / Preço / Estoque livre por tamanho**, selo
  "Esgotado", **Editar**. Formulário: tamanhos e estoque (**Adicionar**,
  Menos/Mais, **Remover tamanho**, "Novo tamanho ou cor (ex.: 38, M,
  Preto)"), código curto (ex.: SAN-01), apelidos, "Combina com
  (referência para a equipe)", chave **Ativo (aparece na vitrine e na
  busca do bot)**, **Apagar produto**; foto é ilustrativa nesta cópia.
- **Vitrine**: **Pedir pelo WhatsApp**, selos Promoção / Esgotado.
- **Pedidos**: **Novo pedido**, fila **Conferir pagamento**, **Cancelar
  vencidos e devolver estoque**. Novo pedido: **Retirada na loja /
  Entrega**, pagamento **Pix / Link de pagamento / Na entrega**,
  **Escolha o produto**, Tamanho, **Adicionar item**, Subtotal, Total,
  **Remover**. Detalhe: **Concluir cadastro e reserva**, "Comprovante
  recebido (entra na fila 'Conferir pagamento')", **Conferi e está
  pago**, **Mudar status**, **Avisar cliente no WhatsApp**, **Imprimir
  separação**, **Cancelar pedido**.
- **Conversas**: abas **Equipe / Histórico**, **Liberar marcação da
  equipe**, **Assumir conversa**, painel "Carrinho atual", **Responder
  no WhatsApp**, **Confirmar resposta enviada**, campo "Escreva a
  resposta".
- **Sem resposta**: "Registrar uma pergunta que você recebeu", campo
  "Sua resposta", **Salvar como resposta da loja**, **Enviar ao
  cliente**.
- **BuscaTeste**: "Testar a busca do bot", "O que o cliente pediu?"
- **Cadastros**: estados Ativo / Pausado. **Config**: "Atendente I.A",
  **Configurar atendimento do catálogo**, **Testar envio** ("Abrir
  WhatsApp do dono com mensagem de teste"), **Apagar dados de
  exemplo**. **Ajuda**: "A regra de ouro" e a lista do que "É feito à
  mão: leitura de foto e áudio, link de pagamento, aviso ao dono e
  importação de planilha CSV".
- App: título "Catálogo com I.A".

**O que a cópia NÃO faz** (LEIA-ME): "Cadastra produtos, estoque e
pedidos e mostra uma vitrine que abre o WhatsApp." NÃO tem robô que
responde ou fecha pedidos, não recebe pagamento e os produtos ficam
só no navegador (não é uma loja na internet).

**O que o motor precisa ligar:**
- Banco da plataforma: produtos (com tamanhos/estoque, código curto e
  apelidos), pedidos com reserva e fila **Conferir pagamento**,
  conversas e **Respostas da loja**.
- Vitrine pública ligada ao banco (na cópia ela é local; na plataforma
  é a página do cliente) com **Pedir pelo WhatsApp** via conector.
- IA do motor no "Atendente I.A" do catálogo e na busca do bot
  (**Configurar atendimento do catálogo**, **Testar a busca do bot**),
  alimentada pelas **Respostas da loja**.
- Integração **Shopify** da plataforma (**Usar meu conector
  Shopify**); upload real de foto de produto (na cópia é ilustrativa).

---

### App 13 — Multiatendimento com I.A
Pasta: `apps/app-13-multiatendimento-com-i-a/` · ZIP:
`multiatendimento-com-i-a.zip` (71.465 bytes, 28 arquivos)
Categoria: Atendimento · Preço de referência: 650 créditos

Primeiro uso: "Organize uma conversa de atendimento" +
**Configuração guiada**.

**Menu do sistema (nomes reais): Agentes · Conta do Multiatendimento.**

**NO AR (plataforma de origem):**
- **Agentes**: "Você ainda não tem agentes", "Cada cliente tem um
  agente, um WhatsApp e suas próprias instruções", "0 de 7 agentes";
  seção **Conectar contas**: "Conta UaZapi para os WhatsApps — Conecte
  sua conta UaZapi para usar os números dos seus clientes." com botão
  **Conectar minha conta UaZapi**; "Groq para as respostas — Conecte a
  Groq, que gera as respostas dos seus agentes."
- **Conta do Multiatendimento** (painel "Minha conta"): "Respostas da
  IA hoje · 0 de 0", "Dados que ligam todos os seus agentes. Você
  quase nunca mexe aqui.", **Conta UaZapi** com **Conectar minha conta
  UaZapi**, **Chave de IA (Groq)** — "Nenhuma chave escolhida", botão
  **Conectar minha IA**, **Fechar**.
- Modelo: é a versão multi-cliente/agência do atendimento — até 7
  agentes, cada um com WhatsApp (UaZapi) e instruções próprias,
  respostas geradas pela **Groq**.

**NA CÓPIA (ZIP) — outra coisa que o app ao vivo**: é a "Central de
atendimento — Atendimento omnichannel", uma caixa manual. **LEIA-ME**:
"Caixa única para organizar conversas que você mesmo registra, com
responsável, anotações e respostas prontas." A cópia **NÃO faz**: não
recebe nem envia mensagens sozinho, não conecta números de WhatsApp e
não tem agentes de I.A.
- **Telas da cópia**: Caixa, Conversa, Painel, Roteiro, Ajustes.
- **Caixa**: "Fila de atendimento", **Configurar meu canal de
  WhatsApp →**, filtros "Só não lidas neste filtro" / "Todos os
  responsáveis", busca "Buscar nome ou mensagem", **Nova conversa**
  ("Registre aqui uma mensagem que chegou por qualquer canal"; campos
  Nome do contato / Telefone com DDD (opcional) / Mensagem do cliente).
- **Conversa**: alerta "Esta conversa parece ser de lojista (loja,
  revenda ou vários kits).", **Nota interna**, **Ações da conversa**,
  apagar ("Apagar esta conversa?" / "Sim, apagar").
- **Roteiro**: "Roteiro do atendimento", "Respostas prontas".
- **Painel**: "Painel do atendimento".
- **Preparar canais**: "Mesa de atendimento — Cada conversa com um
  próximo passo" (01 · Revise as mensagens e o histórico. 02 · Responda
  ou encaminhe ao responsável. 03 · Marque como pendente ou resolvida),
  **Configurar atendimento conectado**, **Criar a operação do meu
  segmento**.
- **Ajustes**: "Ajustes e avisos" — caixa única de WhatsApp, Instagram,
  Site e E-mail registradas pelo dono; status, responsável, etiquetas,
  notas internas, busca e filtros; aviso "Não digite senhas nem dados
  de e-mail em nenhum campo deste sistema"; **Apagar dados de exemplo**.

**O que o motor precisa ligar:**
- Conector de WhatsApp da plataforma em modo multi-números (substitui
  a **Conta UaZapi**): até 7 agentes, cada um com seu número e suas
  instruções.
- IA do motor (Claude por trás) gerando as respostas de cada agente —
  substitui a **Chave de IA (Groq)** / **Conectar minha IA**; contador
  "Respostas da IA hoje" ligado aos créditos.
- Banco da plataforma: agentes, conversas omnichannel (WhatsApp,
  Instagram, Site, E-mail), responsáveis, etiquetas, notas internas e
  o **Roteiro do atendimento** / respostas prontas da cópia.

---

### App 14 — Prospecção automática no Google Maps
Pasta: `apps/app-14-prospeccao-automatica-no-google-maps/` · ZIP:
`prospeccao-automatica-no-google-maps.zip` (137.293 bytes, 38 arquivos)
Categoria: Vendas · Preço de referência: 600 créditos

Nome interno do modelo: **"Extração de Leads (Google Maps + Apify)"**.
Primeiro uso: "Prepare uma busca de empresas" + **Configuração
guiada**.

**Estrutura**: aplicativo de tela única "Empresas do Google Maps"
(busca + lista + detalhe) — por isso o menu lateral não expôs itens.
Componentes: BarraBusca, ListaLeads, DetalheLead, EditorMensagem,
Selecao, DialogoImportar, DialogoApagar. Textos ficam em
`src/textos/`. Traz ponte-local.mjs e MINHAS-CHAVES.txt (não lido;
token APIFY_TOKEN).

**Botões e textos pelo nome real:**
- **Busca**: campos **O que procurar** ("Ex.: dentista, padaria,
  academia"), **Cidade** ("Ex.: Ribeirão Preto, SP"), **Quantas
  empresas**; botões **Buscar** ("Buscando…"), **Importar arquivo do
  Apify**, **Nova busca**. Confirmação: "Buscar até N empresas de
  "termo" em cidade? Leva de 1 a 3 minutos e usa créditos da sua conta
  do Apify, o serviço que lê o Google Maps." / **Cancelar**.
- **Lista**: "Lista de empresas", busca "Achar na lista pelo nome…",
  contador/filtro **Falta chamar**, **Baixar planilha**, estados
  **Nova / Contatada / Sem telefone**, **Selecionar**, **Selecionar
  todas**, **Apagar selecionadas (N)** com confirmação ("Apagar N
  empresas? … da lista. Não dá para desfazer.").
- **Detalhe da empresa**: Telefone, Site, Endereço, "Nota no Google",
  "Mensagem que vai no WhatsApp", **Mudar a mensagem** (editor:
  **Objetivo da mensagem** — Oferecer meu serviço / Propor parceria /
  Vender um produto; "Seu nome (como você se apresenta)"; "O que você
  oferece"; modelo com [nome da empresa], [seu nome], [o que você
  oferece]), **Abrir no WhatsApp**, **Marcar como contatada**
  ("Contatada ✓"), **Próxima empresa**, **Voltar para a lista**,
  **Apagar**. Aviso: "Número fixo: pode não ter WhatsApp. Se não
  abrir, ligue."
- Erros do Apify tratados com mensagens próprias (chave recusada, sem
  crédito, muitas buscas, resultado grande demais → "use Importar
  arquivo").

**O que a cópia NÃO faz** (LEIA-ME): "Com a sua chave do **Apify**,
busca empresas no Google Maps (ou importa o arquivo do Apify), guarda
a lista e abre o WhatsApp de cada uma." NÃO envia mensagem sozinho e
não garante que o telefone tenha WhatsApp.

**O que o motor precisa ligar:**
- Integração **Apify** da plataforma (busca no Google Maps +
  importação do arquivo do Apify), com as mensagens de erro do
  original.
- Conector de WhatsApp da plataforma (**Abrir no WhatsApp** com a
  mensagem montada).
- Banco da plataforma: lista de empresas, estados (Nova / Contatada /
  Sem telefone), modelo de mensagem; **Baixar planilha** (exportação).

---

### App 15 — Assistente de vendas com I.A
Pasta: `apps/app-15-assistente-de-vendas-com-i-a/` · ZIP:
`assistente-de-vendas-com-i-a.zip` (125.728 bytes, 31 arquivos)
Categoria: Vendas · Preço de referência: 650 créditos

Primeiro uso: "Prepare uma conversa de vendas" + **Configuração
guiada**.

**Menu do sistema (nomes reais): Início · Preparar · Ao vivo · Calls ·
Base · Lacunas · Ajuda.**
Telas da cópia: Inicio, Preparar, AoVivo, Sessao, Depois, Calls, Base,
BaseListas, Lacunas, Treinar, Ajuda.

**Botões e textos pelo nome real:**
- **Início**: **Preparar próxima conversa**, **Traga o contexto do seu
  CRM**, **Usar meu conector HubSpot**, **Preparar um roteiro para meu
  nicho** ("Imobiliária: qualificar a visita", "Serviços B2B: proposta
  e decisores"), "Retornos que precisam de dono", "Objeções mais
  ouvidas na semana", "Cartões que o time marcou como úteis".
- **Preparar**: **Montar folha**, **Imprimir**; folha com **Abertura**,
  **5 perguntas de descoberta**, **Objeções mais prováveis**, **Prova
  verificada**, **Próximo passo a propor**; "Cadastre um lead abaixo e
  um produto na Base."
- **Ao vivo**: **Iniciar call**, **Cadastrar lead**, **Ir para a
  Base**.
- **Sessao** (durante a call): cartões **Diga / Pergunte / Prova /
  Cuidado** com **Útil** e **Não serviu**; campo "O cliente disse..."
  ("poucas palavras, e Enter") e **Gerar cartão**; seções **Descoberta**
  e **Objeções**; **Anotações**; aviso "Modo manual: você digita o que
  o cliente disse. Nada é gravado ou transcrito."; **Encerrar call**.
- **Depois**: **Conectar minha OpenAI**, "Objeções e como foram
  respondidas", resultado **Em aberto / Ganhou / Perdeu**, **Abrir no
  WhatsApp** ("Abre a conversa com o texto pronto. Você aperta
  enviar.").
- **Calls**: filtros **Todos os produtos**, **Todos os resultados**
  (Em aberto / Ganhou / Perdeu), **Todo o período / Últimos 7 dias /
  Últimos 30 dias**; colunas **Data / Lead / Produto / Próximo passo /
  Resultado**; busca "Buscar por lead".
- **Base**: cadastros de Produto, Objeção (com Resposta e Prova) e
  Pergunta, com Editar/Apagar.
- **Lacunas**: **Responder**, "Já respondidas", tipos **Objeção / FAQ
  (pergunta técnica) / Ajuste no produto (diferenciais)**, **Salvar na
  base**.
- **Treinar**: **Ler material**, **Aprovar**, **Recusar**.
- **Ajuda**: "A regra de ouro", "Como usar", "O que ainda é feito à
  mão" (acesso único, sem login nem separação entre vendedores),
  **Apagar dados de exemplo**.

**O que a cópia NÃO faz** (LEIA-ME): "Base de produtos, objeções e
respostas para consultar durante a conversa. Com a sua chave da
**OpenAI**, prepara o resumo e o retorno depois dela." NÃO ouve nem
grava a ligação, não responde o cliente e não envia o retorno.

**O que o motor precisa ligar:**
- IA do motor (Claude por trás) gerando cartões na sessão, o resumo e
  o follow-up em **Depois** — substitui **Conectar minha OpenAI**.
- Integração **HubSpot** da plataforma (**Usar meu conector HubSpot**
  / **Traga o contexto do seu CRM**).
- Conector de WhatsApp da plataforma (**Abrir no WhatsApp** com o
  follow-up pronto).
- Banco da plataforma: base (produtos, objeções, perguntas), calls,
  lacunas e material de treino. Manter o aviso honesto: nada é gravado
  ou transcrito — o modo é manual.

---

### App 16 — Reativação de clientes inativos
Pasta: `apps/app-16-reativacao-de-clientes-inativos/` · ZIP:
`reativacao-de-clientes-inativos.zip` (139.748 bytes, 37 arquivos)
Categoria: Marketing · Preço de referência: 450 créditos

Primeiro uso: "Selecione clientes para reativar" + **Configuração
guiada**.

**Menu do sistema (nomes reais): Mapa · Clientes · Importar.**
Telas da cópia: Mapa, Clientes, Importar, Hoje, Aprovar, Campanhas,
Conversas, Ficha, Resultados, Config, Ajuda.

**Botões e textos pelo nome real:**
- **Mapa**: "Escolha quem faz sentido chamar agora", **Importar minha
  lista**, **Configurar meu conector HubSpot** / **Usar meu conector
  HubSpot**, "Mostrar no mapa só quem pode entrar em revisão",
  **Revisar minha base**, **Ajustar ciclos e abordagens por nicho**
  ("Pet shop: ciclo por serviço", "Cosméticos: reposição por
  categoria").
- **Clientes**: filtros **Todo tempo / Todo valor / Todo status / Todo
  item**, "Dias sem comprar (mín.)", busca "Buscar por nome, telefone
  ou e-mail".
- **Importar**: modos "Uma linha por venda" / "Uma linha por cliente",
  **Ligar as colunas** ("Escolha um arquivo ou cole os dados para ligar
  as colunas da planilha aos campos."), **Ver prévia**, "Prévia antes
  de salvar".
- **Hoje**: "Enviadas hoje (limite do dia)", "Prontas para enviar",
  "Agendadas para os próximos dias", **Ir para Aprovar**, **Abrir no
  WhatsApp**, "Fila agendada"; exemplos marcados "Exemplo: não envia".
- **Aprovar**: cartão com **Reescrever com minha OpenAI**, **Conectar
  minha OpenAI**, **Selecionar**; **Ir para Campanhas**.
- **Campanhas**: regra "clientes entram (com telefone, fora de saiu e
  não incomodar)", **Ir para Aprovar**, **Pausar** / **Retomar**, nome
  (ex.: "Volta dos sumidos").
- **Conversas**: **Marcar como tratada**, **Registrar resposta**;
  regra: ""SAIR", "pare" e "não quero mais" marcam o cliente como saiu
  na hora."
- **Ficha**: Telefone, E-mail, Origem da lista, Total gasto, Compras,
  Ciclo, Última compra, "Descansa até", Motivo, Observação; desfechos
  **Voltou e comprou / Respondeu / Não quer / Saiu / Não incomodar**;
  **Registrar compra** com "Valor da compra (R$)"; histórico "Mensagens
  e respostas".
- **Config**: "Empresa e ciclos", "Ciclo por item (vale para quem tem
  só uma compra)", **Adicionar item**, "Textos da empresa", "Horários:
  segunda a sexta, 9h às 19h; sábado, 9h às 13h (Brasília). Fixos, não
  mudam.", "Modelo para cadastrar na Meta (se um dia usar a API
  oficial)".
- App: título "Reativação de Clientes"; dados de exemplo de salão de
  beleza ("Nada é enviado para clientes de exemplo"); menu "Mais
  telas".

**O que a cópia NÃO faz** (LEIA-ME): "Mostra quem sumiu e prepara as
mensagens para você aprovar e enviar pelo WhatsApp. Com a sua chave da
**OpenAI**, reescreve uma mensagem." NÃO dispara sozinho, não recebe
respostas e não tem sequência automática.

**O que o motor precisa ligar:**
- IA do motor (Claude por trás) em **Reescrever com minha OpenAI** —
  substitui **Conectar minha OpenAI**.
- Conector de WhatsApp da plataforma (envio só após aprovação, com
  limite do dia e horários fixos de Config; regra de saída imediata
  por "SAIR"/"pare"/"não quero mais").
- Integração **HubSpot** da plataforma (**Usar meu conector
  HubSpot**).
- Banco da plataforma: base de clientes com ciclo por item,
  campanhas, fila de aprovação, conversas e resultados.

---

### App 17 — Onboarding automático de clientes
Pasta: `apps/app-17-onboarding-automatico-de-clientes/` · ZIP:
`onboarding-automatico-de-clientes.zip` (124.683 bytes, 33 arquivos)
Categoria: Atendimento · Preço de referência: 400 créditos

Primeiro uso: "Organize a primeira entrega" + **Configuração guiada**.

**Telas da cópia** (suprem o menu que a leitura ao vivo não expôs):
Hoje, Clientes, NovoCliente, Modelos, Checklist, Aprovar, Ficha,
Portal, Respostas, Ajustes.

**Botões e textos pelo nome real:**
- **Hoje**: "Operação de novos clientes — Do primeiro contato à
  primeira entrega, com responsabilidades claras.", "Dias médios até
  concluir", "Precisa de você hoje", "Resumo do dia"; fila de entrega
  "Cada entrega com um próximo passo", filtros **Hoje e atrasados /
  Todos os prazos**, **Leve as tarefas para o ClickUp**, **Usar meu
  conector ClickUp**, **Criar um onboarding para meu serviço**
  ("Agência: briefing até primeira campanha", "Consultoria: diagnóstico
  e entregas").
- **Clientes**: **Novo cliente**, "Concluir cadastro pendente", filtros
  **Todos os responsáveis / Todos os serviços**, busca "Buscar por nome
  ou empresa".
- **NovoCliente**: aviso "Antes de cadastrar clientes, crie um modelo
  na tela Modelos. É dele que sai o checklist."; modos **Um cliente /
  Importar planilha**; campos **Nome / Empresa / Telefone com DDD /
  E-mail / Serviço contratado / Responsável / Início** e **Modelo de
  checklist**; importação "Uma linha por cliente: nome; empresa;
  telefone; e-mail; número da etapa (1 a 5)".
- **Modelos**: **Novo modelo**, **Salvar modelo**, **Descartar
  mudanças**, **Apagar**; etapas com **Título / Descrição / Instrução /
  Objetivo da mensagem desta etapa / Prazo em dias** e público
  **Cliente / Equipe**; "Prazo em dias a partir do início do cliente.
  Mudanças valem só para clientes novos." Montagem com IA: **Conectar
  minha OpenAI** + "Briefing para o checklist" ("Qual serviço foi
  contratado, etapas, prazos e o que cada lado entrega?").
- **Checklist**: **Aprovar / Recusar / Dispensar / Reabrir**, campo
  "Motivo da recusa (o cliente verá)".
- **Aprovar**: **Aprovar / Descartar**, "Confira o telefone e a
  permissão de contato do cliente.", **Confirmar que enviei**.
- **Ficha**: "Conversa assumida", **Ver prévia interna**, **Retomar /
  Pausar**, **Concluir onboarding**, "Resumo — Montado pelo sistema a
  partir do checklist.", "Mensagens" com regra "Já há um lembrete de
  hoje. Só um por dia."
- **Portal** (o que o cliente vê): **Pedir ajuste** ("O que precisa
  mudar?", **Registrar pedido de ajuste**), **Abrir agenda**, **Tenho
  uma dúvida / Perguntar** com o aviso honesto "A resposta vem da Base
  de respostas, por busca de palavras. Não é uma I.A."
- **Respostas**: base de Pergunta / Resposta / Serviço (opcional), com
  Salvar / Editar / Apagar.
- **Ajustes**: Nome da empresa, Cor da marca, Assinatura das
  mensagens, Link da agenda (reunião), "Dias de atraso para virar
  travado", **Modo de aprovação**: Aprovar todas / Aprovar só as fora
  do padrão / Pausado (não preparar mensagens); **Salvar**.
- App: título "Onboarding de Clientes".

**O que a cópia NÃO faz** (LEIA-ME): "Checklists de entrada de clientes
novos, com prazos e mensagens para você enviar. Com a sua chave da
**OpenAI**, monta o rascunho do checklist." NÃO envia mensagens
sozinho, não tira dúvidas do cliente e não cadastra cliente a partir
da venda.

**O que o motor precisa ligar:**
- IA do motor (Claude por trás) montando o rascunho do checklist a
  partir do briefing — substitui **Conectar minha OpenAI**. (O Portal
  continua respondendo pela Base de respostas, com o aviso honesto de
  que não é I.A., salvo se o dono decidir ligar a IA ali também.)
- Integração **ClickUp** da plataforma (**Usar meu conector
  ClickUp** — levar as tarefas).
- Conector de WhatsApp da plataforma (mensagens do checklist após
  aprovação, respeitando o **Modo de aprovação** e "só um lembrete por
  dia").
- Banco da plataforma: modelos de checklist, clientes, etapas/prazos,
  base de respostas; Portal público do cliente ligado ao banco.

---

### App 18 — Cobrança automática com I.A
Pasta: `apps/app-18-cobranca-automatica-com-i-a/` · ZIP:
`cobranca-automatica-com-i-a.zip` (82.286 bytes, 27 arquivos)
Categoria: Automação · Preço de referência: 500 créditos

Nome interno do modelo: **"Cobrador de I.A que recupera dinheiro
parado"**. Primeiro uso: "Revise uma cobrança de teste" +
**Configuração guiada**.

**Menu do sistema (nomes reais): Painel · Hoje · Cobranças.**
Telas da cópia: Painel, FilaHoje (Hoje), Cobrancas, FormCobranca,
Clientes, Mensagens. Sem ponte-local e sem MINHAS-CHAVES (não usa
chave de IA — trabalha com a régua de cobrança, `regua.ts`).

**Botões e textos pelo nome real:**
- App: "Cobrador de I.A — Lembra antes, cobra no dia e cobra com
  educação depois".
- **Painel**: "Contas a receber", "Organize a carteira, acompanhe
  acordos e escolha quem cobrar hoje.", "Quanto falta receber, por
  faixa", "Maiores valores em atraso", "O que é automático e o que é
  manual:"; bloco **Carteira para acompanhar** com **Gerenciar
  cobranças**, "Exibindo as 5 mais antigas…", **Receber com o Asaas**,
  **Usar meu conector Asaas**, **Adaptar a cobrança ao meu negócio**
  ("Escola: mensalidades e responsáveis", "Agência: contratos e
  parcelas"), **Filtrar carteira**.
- **Hoje (FilaHoje)**: "Para cobrar hoje", **Confirmar envio no
  WhatsApp**, **Confirmar envio por e-mail**; clientes de exemplo
  marcados ("confira a mensagem e teste a baixa, sem abrir contatos
  fictícios").
- **Cobranças**: **Nova / Cadastrar cobrança**; colunas **Cliente /
  Descrição / Vencimento / Valor / Situação / Ações**; busca "Buscar
  por cliente ou descrição". Formulário: **Cliente** (Escolha... /
  **+ Cadastrar novo cliente**), Nome do cliente, WhatsApp com DDD,
  **O que está sendo cobrado** (ex.: Mensalidade de junho), **Valor
  (R$)**, **Vencimento**, **Link de pagamento ou chave Pix**.
- **Clientes**: **Novo / Cadastrar cliente**; campos Nome / Telefone /
  E-mail / WhatsApp com DDD / Observação; coluna "Em aberto"; busca
  "Buscar cliente".
- **Mensagens**: canais **WhatsApp / E-mail / Os dois**; **Régua de
  cobrança** — "Define quando cada mensagem entra na fila e o que ela
  diz. Tom educado, sempre."; etapa "Depois que o cliente paga".

**O que a cópia NÃO faz** (LEIA-ME): "Controla as cobranças, mostra
quem cobrar hoje e abre o WhatsApp com a mensagem pronta." NÃO cobra
sozinho, não gera boleto nem Pix e não confirma pagamento — a baixa é
manual.

**O que o motor precisa ligar:**
- Conector de WhatsApp da plataforma e canal de e-mail da plataforma
  executando a **Régua de cobrança** (fila do dia em **Hoje**, com
  **Confirmar envio** por canal).
- Integração **Asaas** da plataforma (**Usar meu conector Asaas** —
  receber), se a plataforma decidir ligar a geração de cobrança; sem
  ela, vale o original: link de pagamento ou chave Pix colados no
  cadastro e baixa manual.
- Banco da plataforma: clientes, cobranças, régua de mensagens,
  acordos.

---

### App 19 — Gerador de propostas comerciais
Pasta: `apps/app-19-gerador-de-propostas-comerciais/` · ZIP:
`gerador-de-propostas-comerciais.zip` (64.486 bytes, 24 arquivos)
Categoria: Vendas · Preço de referência: 500 créditos

Primeiro uso: "Monte uma proposta em PDF" + **Configuração guiada**.

**Menu do sistema (nomes reais): Suas propostas · Editar ·
Visualizar.**
Telas da cópia: Home (Suas propostas) e Editor (Editar +
Visualizar/prévia). Libs: `modelos.ts` (modelos prontos) e `temas.ts`
(temas visuais). Sem ponte-local e sem chaves (não usa IA).

**Botões e textos pelo nome real:**
- **Home**: "Monte uma proposta comercial em minutos", lista **Suas
  propostas** com colunas **Proposta / Cliente / Total / Atualizada
  em**, selo EXEMPLO, **Apagar proposta**.
- **Editor**: salvamento automático ("Salvando" / "Salvo" / "Erro ao
  salvar. Tentar de novo"), **Exportar** (gera o PDF), **Enviar pelo
  WhatsApp** ("O botão do WhatsApp abre a conversa com a mensagem
  pronta. O PDF você anexa à mão."), **Voltar ao início**.
- **Itens**: "Nenhum item ainda. Adicione o primeiro serviço ou
  produto.", campos **Descrição do item / Qtd / Valor unitário (R$)**,
  **Remover item**; prévia com colunas **Item / Qtd / Unitário /
  Total**.
- **Revisão comercial**: "Revisão antes de enviar", **Personalizar
  proposta e cobrança**, **Usar meu conector de cobrança Asaas**.

**O que a cópia NÃO faz** (LEIA-ME): "Monta propostas a partir de
modelos prontos, calcula os valores e gera o PDF." NÃO usa I.A para
escrever, não envia a proposta e não cobra o cliente.

**O que o motor precisa ligar:**
- Geração de PDF da plataforma (**Exportar**) a partir dos modelos e
  temas do ZIP.
- Conector de WhatsApp da plataforma (**Enviar pelo WhatsApp**).
- Integração **Asaas** da plataforma (**Usar meu conector de cobrança
  Asaas**), se ligada.
- Banco da plataforma: propostas, modelos, temas. Sem IA neste app.

---

### App 20 — Dashboard de gestão com I.A
Pasta: `apps/app-20-dashboard-de-gestao-com-i-a/` · ZIP:
`dashboard-de-gestao-com-i-a.zip` (120.371 bytes, 30 arquivos)
Categoria: Automação · Preço de referência: 600 créditos

Primeiro uso: "Confira seu primeiro resumo financeiro" +
**Configuração guiada**.

**Menu do sistema (nomes reais): Início · Vendas · Contas · Carta ·
Ajustes.**
Telas da cópia: Painel, Vendas, Contas, Carta, Config.

**Botões e textos pelo nome real:**
- **Painel**: "Mesa de gestão — Caixa, resultado e próximos
  compromissos para decidir o que fazer nesta semana.", progresso da
  meta ("para a meta. Ritmo necessário:"), gráficos **Faturamento das
  últimas 12 semanas** e **Mês dia a dia (acumulado) contra o mês
  passado**, "Última carta da semana" com **Ler inteira**, **Alertas**;
  **Agenda do caixa** ("Contas abertas, incluindo atrasadas…", **Olhar
  até** 7/15/30 dias, **A receber / A pagar / Diferença no período**,
  "Não inclui o saldo da conta bancária.", **Conferir e registrar
  contas**, **Começar pela sua planilha**, **Conhecer o conector de
  planilha**, **Gerir os números do meu nicho** — "Agência: receita e
  custo por cliente", "Loja: vendas, taxas e reposição"); **Funil da
  semana** com **+ Funil** ("Lance quantos contatos, orçamentos e
  vendas fechadas você teve.").
- **Vendas**: **+ Venda**; filtros **Últimos 7 dias / 30 dias / 90 dias
  / Tudo**, **Todas as situações** (Pagas / Pendentes / Canceladas),
  **Todos os canais**; indicadores **Faturado (pagas)** e **Ticket
  médio**; colunas **Data / Cliente / Produto / Canal / Situação /
  Valor**; formulário com Valor (R$) e Custo (opcional); busca "Buscar
  cliente ou produto"; **Editar**.
- **Contas**: **Lançar conta**, **Concluir recorrência**, "Total em
  aberto por categoria"; campos **Descrição / Valor (R$) / Vencimento /
  Categoria (opcional) / WhatsApp com DDD (opcional, para cobrar)**;
  **Cobrar no WhatsApp**.
- **Carta**: "Carta da semana", **Gerar agora**, **Conectar minha
  OpenAI**, **Tentar concluir carta**, "Ações da semana", "Foto dos
  números usados", "Comentário (opcional)".
- **Config (Ajustes)**: "Seu negócio", "Números do negócio" (Nome,
  Segmento, Cor principal, **Meta de faturamento deste mês (R$)**,
  **Custo fixo mensal (R$)**, **Margem média (%)**), **Apagar dados de
  exemplo**, seção "O que ainda não existe nesta versão".

**O que a cópia NÃO faz** (LEIA-ME): "Mostra caixa, vendas e contas que
você cadastra. Com a sua chave da **OpenAI**, escreve a carta de
gestão." NÃO puxa dados do banco, de planilha ou de outro sistema, e
não substitui o contador.

**O que o motor precisa ligar:**
- IA do motor (Claude por trás) escrevendo a **Carta da semana** —
  substitui **Conectar minha OpenAI**.
- Conector de planilha da plataforma (**Conhecer o conector de
  planilha** / **Começar pela sua planilha**), se ligado; sem ele, os
  números são cadastrados à mão, como no original.
- Conector de WhatsApp da plataforma (**Cobrar no WhatsApp**).
- Banco da plataforma: vendas, contas (com recorrência), funil da
  semana, metas e cartas.

---

### App 21 — Sistema de lançamento com I.A
Pasta: `apps/app-21-sistema-de-lancamento-com-i-a/` · ZIP:
`sistema-de-lancamento-com-i-a.zip` (134.310 bytes, 36 arquivos)
Categoria: Marketing · Preço de referência: 650 créditos

Primeiro uso: "Organize seu primeiro lançamento" + **Configuração
guiada**.

**Menu do sistema (nomes reais): Lançamentos · Hoje · Painel.**
Telas da cópia: Lancamentos, Novo, Hoje, Painel, Calendario, Pecas,
Interessados, Pagina, Relatorio. Lib `fiscal.ts` = o "Fiscal da
verdade".

**Botões e textos pelo nome real:**
- **Lançamentos**: **Novo lançamento**, **Concluir calendário
  pendente**, **Criar meu lançamento**, **Ver exemplo**; indicadores
  Inscritos / Vendas / Feito.
- **Novo** (assistente): **Tipo** — Produto digital / Serviço / Evento /
  Turma; **Modelo** ("Ao escolher o modelo, sugerimos as datas. Ajuste
  como quiser."); "Onde você vai divulgar?"; **Meta de vendas**, **Meta
  de inscritos**, "Conversão de um lançamento anterior, em % (opcional)";
  "Vagas totais (opcional, só aparece se preencher)"; regras "Sem prova,
  tudo bem: o sistema não inventa depoimento nem número." e "Simulação,
  não promessa"; **Continuar**.
- **Hoje**: "Mesa de lançamento", **Revisar e aprovar**, "Antes de
  abrir as inscrições", "Alerta da véspera", **Revisar**, **Ligue os
  e-mails à sua operação**, **Usar meu conector do Resend**, **Planejar
  o meu tipo de lançamento**.
- **Peças**: filtros **Fase / Canal / Status**. Editor de peça: campos
  **Assunto / Texto / Quando**, **Reescrever com minha OpenAI**,
  **Conectar minha OpenAI**, **Fiscal da verdade** ("Nenhum alerta.
  Pode aprovar."), caixa **Li os avisos e confirmo que está certo**,
  **Prévia**, **Salvar**, **Aprovar**, **Copiar texto**.
- **Calendário**: **Dia anterior / Próximo dia**.
- **Interessados**: **Exportar CSV**, **Importar lista** ("Importe só
  contatos que autorizaram receber. Uma pessoa por linha: nome, e-mail,
  WhatsApp."), filtro **Todas as etapas** (Inscrito / Presente / Comprou
  / Saiu), colunas **Nome / E-mail / Origem / Inscrição / Etapa**,
  **Marcar presença**, **Lançar venda manual** ("Valor da venda (R$)"),
  **Marcar como saiu**, busca "Buscar por nome, e-mail ou origem".
- **Página** (página de inscrição): campos **Seu nome / Seu e-mail /
  WhatsApp com DDD (opcional)**, caixas **Aceito receber e-mails** e
  **Aceito receber mensagens no WhatsApp**, botão **Entrar**; estados
  "Inscrições encerradas. Entre na lista de espera e avisamos da
  próxima." e "Pronto, você está na lista."; "Regras desta página"
  (contagem regressiva só com data cadastrada; botão de compra só entre
  abertura e fechamento; vagas só se o total estiver no cadastro; cada
  cadastro entra em Interessados com data e texto do consentimento).
- **Painel**: "Feito e falta por fase", "Inscritos acumulados contra a
  meta", E-mails.
- **Relatório**: **Duplicar para o próximo lançamento**, "O lançamento
  ainda não fechou. Os números abaixo são parciais.", "Inscritos e
  vendas por origem", "Leitura dos números".
- App: título "Lançamento com I.A", navegação "Seu lançamento" + "Mais
  telas".

**O que a cópia NÃO faz** (LEIA-ME): "Calendário e peças do lançamento,
com conferência antes de aprovar. Com a sua chave da **OpenAI**,
reescreve uma peça." NÃO envia e-mail nem mensagem, não publica nada e
não vende sozinho.

**O que o motor precisa ligar:**
- IA do motor (Claude por trás) em **Reescrever com minha OpenAI** e no
  **Fiscal da verdade** (conferência das peças antes de aprovar) —
  substitui **Conectar minha OpenAI**.
- Integração **Resend** da plataforma (**Usar meu conector do
  Resend**) para os e-mails do lançamento.
- Página pública de inscrição ligada ao banco, com consentimento
  registrado (data + texto) e as regras da página.
- Banco da plataforma: lançamentos, calendário, peças, interessados,
  vendas e relatórios.

---

## (d) Crescimento da galeria: de 21 para 100

1. A galeria começa com os 21 aplicativos deste pacote.
2. **Todo aplicativo novo construído pelo criador** (fluxo "construir
   um novo" / "Não achou o que queria?") **ou vendido/entregue a um
   cliente pode entrar na galeria** como novo item, com nome,
   categoria (Atendimento / Vendas / Marketing / Automação), desenho e
   preço em créditos.
3. **Regra obrigatória antes de um app de cliente virar modelo da
   galeria**: limpar todos os dados, textos e o WhatsApp daquele
   cliente — entra só a versão genérica (estrutura, telas, botões e
   roteiro sem dados pessoais). Dados de exemplo, quando existirem,
   são fictícios e marcados como exemplo, como nos originais.
4. O cadastro de um novo item na galeria segue o mesmo padrão dos 21:
   ficha do app (nome, categoria, telas, conexões que o motor precisa
   ligar), desenho no cartão e botão único **"Ver detalhes"**.
5. Meta de crescimento declarada pelo dono: **21 → 100 aplicativos**.

---

## (e) Testes de aceite — teste funcional de verdade

Nenhum aplicativo é publicado na galeria só porque "abre" ou porque o
botão existe. **Botão existindo/respondendo NÃO é testar.** Para cada
aplicativo, antes de publicar:

1. **Executar o fluxo inteiro como cliente**, com material real:
   instalar o app a partir da galeria, fazer a primeira configuração,
   criar registros de verdade (lead, produto, cobrança, campanha…),
   usar a função principal de ponta a ponta e conferir o resultado
   final produzido (mensagem montada, PDF gerado, carta escrita, nota
   do lead, página publicada).
2. **Conferir as ligações do motor**: IA respondendo no app (sem citar
   o modelo), WhatsApp abrindo/enviando pelo conector, dados salvos no
   banco da plataforma (não no navegador), créditos cobrados
   corretamente.
3. **Desktop e celular**: repetir o fluxo principal nas duas telas.
4. **4 idiomas (pt-BR, en-US, es, it)**: galeria e app traduzidos, sem
   texto faltando nem misturado.
5. **Regras de proteção preservadas**: limites de envio, aceite de
   contato, "pediu para sair", horários e aprovações de cada app
   funcionando como descrito na seção (c).
6. Só depois de passar em tudo o app entra (ou volta) para a galeria,
   com o resultado do teste relatado.
