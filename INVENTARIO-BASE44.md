# INVENTÁRIO BASE44 — extraído da conta do dono, 30 dez 2026 (sessão web logada)
Site de teste criado e publicado: "Oficina Mecânica do Zé" — https://ze-mec-pro.base44.app (prompt único, ~3–3,5 min do envio ao "pronto", publicado com 1 clique, sem pagamento).

## O segredo da velocidade (evidência no código do app gerado)
- Pilha fixa: **React + Vite + Tailwind + biblioteca de componentes (Radix/shadcn) + framer-motion**; o gerador ESCREVE componentes sobre um esqueleto pronto (name "base44-tanstack-app", @base44/sdk, wrangler.jsonc/Cloudflare) — não monta do zero.
- **Um campo de prompt só, ZERO perguntas antes de gerar** (modo Criar/Planejar). Dados que faltam são inventados como exemplo e depois o assistente oferece trocar pelos reais.
- Geração com **linha do tempo visível** (Pensando → Gerando imagens 3 → páginas → **verificação automática: testa fluxos, corrige erros, confere imagens**) antes de dizer "pronto".
- Publicar = 1 botão, subdomínio *.base44.app imediato; domínio próprio sugerido grátis 1 ano.

## Estrutura
- **Tudo é "app"**: não há escolha site vs aplicativo — o prompt decide; a mesma base entrega página única com seções-componentes (Header/Hero/Services/About/Testimonials/Contact/Footer/WhatsAppFloat) e, quando pedido, dados/login.
- **Editor** (alternância Pré-visualização / Painel / Código): chat de edição (com sugestões e histórico de versões) + editor visual (clicar e editar elemento) + prévia Desktop/Tablet/Celular + Claro/Escuro.
- **Painel do app** (17 itens): Visão geral, Usuários, Dados (entidades criadas sozinhas a partir dos formulários — ex.: "Agendamento" com campos tipados), Análises, Marketing (SEO & GEO, Conteúdo social, Google Ads, FB/Instagram Ads), Domínios, Integrações (catálogo 100+: Stripe, WhatsApp, Gmail, Sheets, Notion, Supabase, OpenAI/Claude/Gemini, ElevenLabs…), Segurança (verificação executável), Código (ver, editar e baixar .zip), Agentes (agentes que operam o app), Fluxos de trabalho (automações — Builder+), E-mails (transacionais prontos + marketing Builder+), Monitoramento (logs/alertas), API (OpenAPI + SDK npm), Configurações (app + Autenticação: e-mail/senha, Google, Microsoft, Facebook, Apple ligados por padrão; SSO/MFA Builder+), MCP (usar via ChatGPT/Claude), Segredos.
- Modelos prontos com contador de uso (Project Management 8,5k, Product Landing Page 5,3k…); criação também pelo WhatsApp ("Trabalhe nos seus apps pelo chat").

## Qualidade do site gerado (visto no ar)
Identidade coerente (azul-marinho/laranja, tipografia condensada), textos específicos do ramo em PT fluente, 3 imagens geradas sob medida, preços do pedido, formulário que já nasce virando tabela de dados, responsivo com WhatsApp flutuante no celular. **Defeito deles:** TODOS os dados de contato/prova são inventados (endereço, telefone, CNPJ 00.000.000/0001-00, depoimentos, estatísticas) — trocar depois é problema do cliente. Selo "Edit with Base44" no plano gratuito.

## Preços (resumo, tela de planos em R$)
Grátis: ~6 créditos/dia compartilhados (chat, agentes, fluxos, LLM, uploads, e-mails), com selo e limites (sem fluxos/alertas/SSO). Starter R$ 79/mês (100 créditos), Builder R$ 199→140 (250), Pro R$ 399→280 (500), Elite R$ 799→560 (1.200) — anuais com 30% na oferta vista; apps e colaboradores ilimitados, domínio grátis 1 ano, remover marca (Pro+ p/ selo no site; planos listam "remover marca Base44").
