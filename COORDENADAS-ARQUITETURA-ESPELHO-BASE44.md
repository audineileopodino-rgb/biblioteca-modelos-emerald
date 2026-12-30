# COORDENADAS — ARQUITETURA ESPELHO (estrutura tipo Base44) para a Emerald Agency
Aprovado pelo dono em 30 dez 2026 ("pegar toda essa estrutura e planejar tudo, deixar arquitetado pra passar pro Claude"). Base: INVENTARIO-BASE44.md (mesma pasta no GitHub). Espelhar FUNCIONALIDADES e FLUXOS com nomes, textos e código próprios da Emerald — nunca copiar marca, textos ou código do Base44.

## O que muda na Emerald (5 frentes)

### 1. Criação por UM campo (mata o formulário que travou o dono)
- Nas telas de criar Site, Página e Aplicativo, o caminho principal passa a ser **um campo só** ("Descreva o que você quer criar", com microfone e anexos) + alternância **Criar / Planejar** (Planejar = a IA conversa e monta o plano antes; Criar = gera direto).
- **Zero perguntas obrigatórias antes de gerar.** O que faltar, a geração preenche com dados de exemplo **claramente marcados como exemplo** e, ao terminar, o assistente oferece: "Quer trocar pelos seus dados reais agora?" (NÃO copiar o defeito deles de inventar depoimento/CNPJ silenciosamente: na Emerald, todo dado inventado aparece marcado "exemplo" na prévia e na lista do que falta trocar.)
- O formulário guiado atual continua existindo como caminho alternativo ("Prefiro preencher passo a passo"), já com as correções do pacote do formulário (botão único no fim, tipo com escrita livre, produto opcional).

### 2. Geração com linha do tempo e AUTOVERIFICAÇÃO
- Durante a geração, mostrar as etapas acontecendo (pensando → gerando imagens → montando páginas → **verificando: testando fluxos, corrigindo erros, conferindo imagens**) e só dizer "pronto" depois da verificação passar; erro encontrado na verificação é corrigido pela própria equipe antes de entregar (é a nossa Revisão Visual do pacote Design de Ponta, aplicada a tudo).
- Meta de tempo: site simples pronto em até ~3 minutos.

### 3. Esqueleto fixo + componentes (a fonte da velocidade e da qualidade)
- Sites/páginas/apps gerados passam a nascer de **um esqueleto único da Emerald** (estrutura fixa, rápida e responsiva) preenchido com **componentes da biblioteca v2** do pacote Design de Ponta (sistema de design por cliente aplicado sobre esse esqueleto). Nada de gerar estrutura do zero a cada pedido.
- Todo projeto já nasce responsivo (Desktop/Tablet/Celular conferidos na geração) e com SEO básico.

### 4. Editor em 3 vistas + Painel do projeto
- Cada site/app criado ganha a alternância **Prévia / Painel / Código** (Código = ver e baixar o projeto; edição de código é avançada e opcional).
- Prévia: chat de edição ("Descreva sua próxima edição") + sugestões prontas + **histórico de versões** + editor visual (clicar no elemento e editar texto/imagem) + prévia Desktop/Tablet/Celular.
- **Painel do projeto** (o que o projeto tem de bastidor, agrupado e com nomes nossos): Visão geral (endereço, status, visitantes), **Dados** (tabelas criadas sozinhas a partir dos formulários do site — ex.: agendamentos viram tabela com campos, busca e adicionar registro), **Usuários** (quem acessa, convites e funções), **Análises** (visitantes), **Marketing** (SEO, conteúdo social, campanhas Google/Meta — ligado aos nossos agentes), **Domínio** (subdomínio emeraldperfect imediato + conectar domínio próprio), **Integrações** (catálogo: pagamentos, WhatsApp, e-mail, planilhas, etc.), **E-mails** (transacionais prontos: senha, verificação, convite), **Configurações + Acesso** (login por e-mail/senha e Google ligado por padrão quando o projeto pede área logada).

### 5. Publicar em 1 clique
- Botão único "Publicar" → modal de sucesso com o endereço no ar e botões de compartilhar (WhatsApp/Facebook/X/LinkedIn/copiar). Sem plano/pagamento para publicar no subdomínio da Emerald.

## Ordem de implantação (fases)
- **Fase A:** criação por um campo (Criar/Planejar) em Sites, Páginas e Aplicativos + linha do tempo com autoverificação (itens 1–2).
- **Fase B:** esqueleto fixo + componentes v2 em toda geração (item 3; depende do pacote Design de Ponta Fase 1).
- **Fase C:** editor 3 vistas + Painel do projeto (item 4) e publicar em 1 clique (item 5).

## Integrações — o catálogo deles (100+) e o nosso recorte
O catálogo do Base44 (visto na tela, nenhum conectado no teste) inclui, por categoria: **pagamentos** Stripe; **mensageria** WhatsApp, Telegram, Slack, Discord; **e-mail** Gmail, Resend, SendGrid, Mailchimp, Brevo; **dados/planilhas** Google Sheets, Notion, Airtable, Supabase, Firebase; **Google** Calendar, Drive, Docs, Maps, Meet, Analytics; **vendas/CRM** HubSpot, Salesforce, Shopify, QuickBooks; **anúncios** Meta Ads, Google Ads; **IA** OpenAI/ChatGPT, Claude, Gemini, Azure OpenAI, Perplexity, DALL·E, ElevenLabs; **arquivos** Dropbox, Backblaze B2, Cloudflare R2; **trabalho** Asana, ClickUp, Monday.com, Jira, Microsoft Teams, Zoom, Zapier; **social** Facebook, Instagram, LinkedIn, TikTok, X, YouTube, WordPress, Figma, GitHub.
Na Emerald, o Painel do projeto oferece Integrações com o recorte que serve ao nosso cliente (pagamentos, WhatsApp, e-mail, planilhas, Meta/Google, armazenamento) ligadas de verdade — **integração listada tem que conectar e funcionar; nada de cartão decorativo**.

## Cláusula TUDO FUNCIONA (a mais importante deste pacote — palavra do dono)
O Base44 tem menos que a Emerald, mas tudo lá funciona; a Emerald tem mais, com funções quebradas. Por isso: **nenhuma fase deste pacote é dada como pronta por existir na tela.** Cada entrega só vale com o TESTE DE EXECUÇÃO completo, executado de ponta a ponta: criar pelo prompt → publicar → abrir o endereço público funcionando; formulário enviado → registro na tabela de Dados; edição no chat e no visual → mudança visível na prévia e no ar; voltar versão → versão anterior restaurada de verdade. Botão que existe mas não executa = fase NÃO entregue. A Muse vai executar cada teste como cliente antes de confirmar ao dono.

## Cláusulas
- Nenhuma função atual se perde (cláusula de proteção): os agentes, créditos e módulos atuais continuam; esta arquitetura reorganiza a criação/edição de sites, páginas e apps.
- Dados de exemplo sempre marcados; nunca publicar depoimento, CNPJ, endereço ou estatística inventados como se fossem reais sem o selo "exemplo".
- Vale para os 4 idiomas.

## Teste de aceite (a Muse executa)
1. Criar um site de oficina por UM prompt só: pronto em ~3 min, com linha do tempo e verificação visíveis; no ar com 1 clique; dados de exemplo marcados.
2. O formulário do site virou tabela em Dados, com os campos certos.
3. Editar pelo chat ("troque a cor principal para verde") e pelo editor visual; desfazer pela versão anterior no histórico.
4. Prévia no celular sem vazar; publicar e abrir o endereço público funcionando.
