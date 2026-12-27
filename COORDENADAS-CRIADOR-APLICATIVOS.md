# Coordenadas — Criador de Aplicativos da Emerald Agency (tipo Lovable)

Problema: gerar aplicativo do zero a cada pedido, com a IA escrevendo tudo livre,
é lento, quebra, sai feio e caro — mesmo defeito do criador de sites.
Solução igual à da biblioteca: BASE PRONTA + IA PREENCHE E AJUSTA.

## Arquitetura que funciona
1. **Modelo-base único e testado** (template do app): login, banco, telas padrão
   (início, lista, detalhe, formulário, perfil, configurações), navegação,
   rodapé Emerald, 4 idiomas, responsivo celular/desktop, PWA instalável.
   Todo app novo nasce CLONANDO essa base — nunca do zero.
2. **Catálogo de blocos prontos** (componentes testados): agenda, cadastro de
   clientes, pedidos, estoque, financeiro simples, catálogo/loja, chat,
   notificações, relatórios/gráficos, área de membros, pagamento Pix/cartão.
   A IA MONTA o app escolhendo blocos do catálogo, não inventa código novo.
3. **IA só faz 3 coisas**: (a) entender o pedido e escolher blocos/campos;
   (b) preencher textos, cores, logo e dados de exemplo; (c) ajustes pontuais
   pedidos no chat. Código novo só quando nenhum bloco serve — e aí vira
   bloco novo do catálogo depois de testado.
4. **Prévia ao vivo em segundos** ao lado do chat (celular + desktop),
   atualizando a cada ajuste, antes de gastar crédito.
5. **Dados de exemplo realistas** já dentro, para o cliente ver funcionando;
   botão "limpar exemplos e começar do zero".
6. **Publicação em 1 clique**: link curto do cliente + domínio próprio depois;
   hospedagem/SSL automáticos; versão anterior guardada (voltar atrás).
7. **Custo previsível**: criar app = 100 créditos (tabela fechada), ajuste = 10;
   mostrar custo antes; teto de gasto do dia respeitado.
8. **Régua de qualidade 85+** antes de entregar: abre sem erro, botões funcionam,
   português correto, visual claro/luminoso no padrão Emerald, sem placeholder.
9. **Segurança desde a base**: senha com hash, isolamento por cliente (um não vê
   dados do outro), segredos em cofre, 2FA, backup testado, logs. Nunca mostrar
   qual modelo de IA trabalha por trás; marca Emerald Agency, não white-label.

## Fluxo do cliente (tudo automático, ele só escolhe e aprova)
Descreve a ideia → IA monta da base+blocos em segundos → prévia ao vivo →
pede ajuste no chat → aprova → publica com link → vende/usa.
Exemplos de nicho para os primeiros modelos-base: loja, agronegócio,
clínica/agenda, restaurante/delivery, academia, imobiliária, igreja, escola.

## Ordem de construção (não tentar tudo de uma vez)
1. Base única + prévia + publicação com link.
2. 8 blocos essenciais: login, cadastro, lista/busca, formulário, agenda,
   catálogo, financeiro simples, relatórios.
3. Chat de ajustes + créditos + régua 85.
4. Blocos novos conforme pedidos reais dos clientes.
