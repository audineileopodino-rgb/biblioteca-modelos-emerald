# COORDENADAS — Correções Rodada 2 da Emerald Agency (reauditoria de 30 dez 2026)

Origem: reauditoria completa somente leitura de 30/12/2026 (saldo de 10.346 → 10.097 créditos; a diferença de 249 foi o vídeo de teste dos Desenhos Virais). **Todos os itens abaixo foram conferidos DUAS vezes em leituras independentes que concordam.** Itens com leitura única ou contraditória foram excluídos ou corrigidos (ver "Itens retirados" no fim). A troca da lista de agentes NÃO entra aqui: já foi enviada ao Claude em prompt separado pelo dono.

Regras permanentes: executar um item por vez, na ordem; não alterar nenhum treinamento já instalado no Curso das IAs, exceto o item 10, que é acréscimo; não mudar preços (a tabela do dono está correta na tela: 500=R$ 29, 1.000=R$ 47, 3.000=R$ 97, 8.000=R$ 197); avisar ao terminar cada item. A Muse vai reconferir tudo na plataforma depois.

---

## Item 1 — Páginas mais largas que a tela do celular (CRÍTICO)
- **Evidência:** o dono gravou a tela do iPhone em 30/12: a página do Clone é mais larga que a tela, o conteúdo da direita fica cortado ("Nada no ar", preços e textos cortados no meio) e a página fica "solta, dançando" para os lados. Na auditoria de 29/12 o mesmo defeito apareceu no painel lateral do editor.
- **Fazer:** em TODAS as telas da plataforma, a página deve travar na largura do aparelho: sem rolagem lateral, sem conteúdo cortado, em celular, tablet e computador. Revisar tela por tela (começar por Clone, Editor e Painel) procurando elementos com largura fixa maior que a tela.
- **Aceite:** abrir Clone, Editor, Painel, Loja, Mini Apps e Campanhas num celular (ou emulação de celular): nada corta à direita e a página não se move para os lados.

## Item 2 — Conteúdo interno dos mini apps não traduz NA PLATAFORMA (o conteúdo traduzido já existe pronto)
- **Evidência:** na plataforma, no catálogo em inglês, título e descrição do tema traduzem, mas o conteúdo interno do app aberto continua em português ("Olá! Que bom te ver por aqui.", "Abrir a Aula 1"). Confirmado na auditoria de 29/12 e na reauditoria de 30/12. O agente Tradutor, testado em conversa, também não soube garantir a tradução do conteúdo interno.
- **IMPORTANTE — o conteúdo traduzido JÁ EXISTE:** no módulo Emerald Mini Apps construído pela Muse (repositório audineileopodino-rgb/emerald-mini-apps), o conteúdo interno dos 54 temas está nos 4 idiomas: boas-vindas, títulos e textos das aulas, passo a passo, quiz, progresso, seções internas e narração em áudio em pt/es/en/it (conferido em 30/12 em dupla leitura do código: data.ts, lessons.ts, audio-manifest.ts, App.tsx). Não é para traduzir do zero: é para a plataforma usar/implantar esse conteúdo e essa estrutura.
- **Fazer:** na plataforma, ao trocar o idioma, o conteúdo interno dos mini apps deve vir das versões já prontas nos 4 idiomas (mesma estrutura do módulo: conteúdo por idioma, salvamento por idioma). Textos que o próprio cliente digitar/salvar ficam no idioma em que ele escrever (comportamento aceitável, igual ao módulo).
- **Aceite:** abrir o mesmo mini app nos 4 idiomas na plataforma: todo o conteúdo interno muda de idioma, não só título/descrição.

## Item 3 — Editor de vídeos: "Pedir ao Gerente" e "Ouvir ajuda" mortos
- **Evidência:** em /editor-video, clicar em "Pedir ao Gerente" não abre painel nem diálogo; clicar em "Ouvir ajuda" não toca nada. Confirmado em 29/12 e reconfirmado em 30/12.
- **Fazer:** "Pedir ao Gerente" deve abrir a conversa com o Gerente/Diretor dentro do editor; "Ouvir ajuda" deve tocar a ajuda em áudio da ferramenta apontada.
- **Aceite:** os dois botões produzem ação visível/audível imediata.

## Item 4 — "Editar" da página não abre o editor (formulário e seções inalcançáveis)
- **Evidência:** em /sites, o botão "Editar" das páginas leva à tela do pedido (/pedido/…), com prévia e aprovações — não a um editor. Por esse caminho, o formulário da página com "Adicionar pergunta" e a lista de Seções da página não são alcançáveis. Confirmado por duas leituras em 30/12.
- **Fazer:** o botão "Editar" deve abrir o editor da página, com: lista de Seções editável e o Formulário da página com o botão "Adicionar pergunta" funcionando.
- **Aceite:** clicar em "Editar" abre o editor; dentro dele dá para ver as seções e adicionar uma pergunta ao formulário.

## Item 5 — Loja: ação "Fazer as fotos da coleção" não existe
- **Evidência:** busca no menu e na Loja (Catálogo e Gerente) não retorna a ação; a busca com IA sugere apenas telas vizinhas. Confirmado em 29/12 e 30/12.
- **Fazer:** criar a ação na Loja/Catálogo: gerar as fotos da coleção do produto a partir dos dados da Ficha, com preço em créditos mostrado antes e aprovação do cliente.
- **Aceite:** a ação aparece na Loja, mostra o preço antes e gera as fotos após a aprovação.

## Item 6 — Mini Apps: botão "Campanha com IA" morto
- **Evidência:** em /mini-apps, clicar em "Campanha com IA" (duas vezes, em duas leituras independentes) não muda a tela, não abre modal, formulário ou conversa — só recebe o foco.
- **Fazer:** o botão deve abrir o fluxo de criação de campanha do mini app (produto → criativos → campanha pausada para aprovação), como no restante da plataforma.
- **Aceite:** clicar abre o fluxo; a campanha nasce pausada aguardando aprovação.

## Item 7 — Aprovações: "Aprovar pacote completo" sem ação
- **Evidência:** em /aprovacoes existe a seção "Aprovar pacote completo de uma vez", mas sem botão/ação — o texto diz que cada pedido tem sua própria aprovação.
- **Fazer:** ou a seção ganha o botão que aprova todos os pedidos do pacote de uma vez (mostrando o total em créditos antes), ou a seção é removida para não prometer o que não faz.
- **Aceite:** aprovar o pacote inteiro com um clique (com o total visível antes) ou a seção some.

## Item 8 — Pixel: saúde em 90%, falta o evento de compra
- **Evidência:** em /campanhas, pixel 764660636662571 com "Saúde do Pixel: 90%" e o alerta de que falta o evento hottok (checkout/compra) para marcar venda. Confirmado por duas leituras em 30/12.
- **Fazer:** completar a instalação dos eventos do pixel criado pela plataforma (incluindo o evento de compra/checkout) para a saúde voltar a 100%.
- **Aceite:** a tela mostra saúde 100% e nenhum alerta de evento faltando.

## Item 9 — Desenhos Virais: mostrar as faixas de preço na tela de criação
- **Evidência:** a tela /desenhos-virais não mostra as faixas nem preços por segundo (duas leituras). Os valores corretos existem só na ficha da IA de Desenhos Virais: Econômico 18, Padrão 27, Premium 62 créditos por segundo (regra X5 do dono).
- **Fazer:** na etapa de escolha da qualidade, mostrar as três faixas com o preço por segundo e o total calculado para a duração escolhida, antes de gerar.
- **Aceite:** o cliente vê Econômico 18 / Padrão 27 / Premium 62 créditos por segundo e o total antes de confirmar.

## Item 10 — Treinamento: a jornada do cliente zero nas regras de todos os agentes
- **Evidência:** em 30/12, os 15 agentes foram testados em conversa. No preço dos pacotes, todos acertam (1.000 créditos = R$ 47). Mas NENHUM descreveu a jornada oficial do cliente que chega só com uma conta no Facebook; cada um descreveu uma versão diferente, em que o cliente cria link de pagamento externo, Página, conta de anúncios e pagamento por conta própria. As Regras gerais do Curso das IAs não contêm a jornada.
- **Fazer:** incluir nas Regras gerais do Curso das IAs — e referenciar na ficha de cada um dos 15 agentes e das IAs de função — o texto oficial abaixo, para todos descreverem a mesma jornada:
  > "JORNADA DO CLIENTE ZERO: o cliente pode chegar só com uma conta no Facebook, sem entender nada. Ele escolhe ou cria o produto dentro da Emerald (infoproduto, e-book, site, mini app, aplicativo ou clone). Os agentes criam os criativos, a página de vendas e o checkout. A plataforma cria o pixel e o token daquele produto na Meta e instala tudo sozinha. Quem não tem domínio vende, hospeda e ganha o e-mail pela própria plataforma. O cliente só coloca o dinheiro dos anúncios e decide o valor. Os agentes sobem a campanha pausada para a aprovação dele, e depois escalam e monitoram. Quem tem vídeo edita tudo dentro do editor da plataforma."
- **Aceite:** perguntar a qualquer agente "como é a jornada do cliente que chega só com uma conta no Facebook?" — todos descrevem essa jornada, sem transferir as tarefas da plataforma para o cliente.

## Item 11 — Central de Saldos: cartões sem leitura
- **Evidência:** em /admin/saldos, só fal.ai (R$ 276,43) e HeyGen (R$ 142,28) mostram saldo; OpenAI, Anthropic, Google Gemini, ElevenLabs, Meta, Asaas e Stripe aparecem sem leitura ("—"), mesmo com chaves cadastradas. Confirmado em 29/12 (Anthropic "sem leitura") e em 30/12.
- **Fazer:** a leitura automática de saldo deve funcionar para todos os fornecedores com chave cadastrada; onde a leitura for impossível pela API do fornecedor, o cartão deve dizer isso claramente em vez de ficar em branco.
- **Aceite:** todos os cartões mostram saldo ou a explicação clara de por que não há leitura.

## Item 12 — Lentidão de carregamento das telas
- **Evidência:** várias telas ficam segundos em "Carregando…/Buscando os seus dados…" antes de renderizar (prévia do pedido, Loja, Agenda, Central de Saldos, Curso das IAs, saldo do Painel). Observado em várias leituras de 29 e 30/12.
- **Fazer:** otimizar o carregamento dessas telas (carregar primeiro o conteúdo principal; não bloquear a tela inteira por um dado secundário).
- **Aceite:** as telas citadas abrem o conteúdo principal sem espera longa.

---

## Itens retirados após a reconferência (NÃO são defeitos — não mexer)
- **Lista de agentes:** os 15 oficiais estão corretos em /minha-equipe e /equipe (transcrição nome por nome em duas verificações, nuvem e iPhone). Um relatório inicial da auditoria leu uma lista genérica que não existe — erro da leitura, corrigido e reconhecido ao dono.
- **Preços dos pacotes avulsos:** corretos na tela (500=R$ 29, 1.000=R$ 47, 3.000=R$ 97, 8.000=R$ 197). Uma leitura inicial com valores diferentes não se confirmou na reconferência.
- **Contagem de Aprovações (5 × 4):** explicada — são 4 pedidos + 1 etapa aguardando; o total 5 está certo.
- **Botão "Confirmar e começar" desativado num pedido:** é o comportamento certo — ele ativa após o cliente confirmar os créditos, e a tela explica isso.
- **Ficha dos Desenhos Virais:** quem aprova o vídeo é o CLIENTE, como especificado (uma paráfrase inicial da auditoria dizia o contrário; a ficha está certa).
- **"Mandar aviso de teste" (Contatos):** aparece após salvar o endereço/webhook — comportamento previsto, não é defeito confirmado.

## Pendências que são do dono (não são desta rodada)
- Completar as Fichas Aurora (44%) e Estudar (33%): faltam preço, link de pagamento, garantia e arquivo do produto.
- Aprovar o plano de vigilância do Espião (a vigilância contínua aguarda essa aprovação).
- Preencher WhatsApp e serviço da Agenda para gerar o link público.
- As 5 aprovações que aguardam a resposta dele na plataforma.
