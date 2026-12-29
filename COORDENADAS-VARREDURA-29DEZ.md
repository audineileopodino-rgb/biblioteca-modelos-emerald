# Coordenadas — Varredura Emerald Agency 29 dez 2026 (para o Claude executar uma a uma, sem parar)

Base: varredura real com testes de ponta a ponta em 29/12/2026 (loja criada, aplicativo gerado, página gerada, vídeo tentado, clone tentado, 15 agentes testados). Saldo da conta após os testes: 11.125 créditos. Nada foi publicado.

## Regras firmes da Emerald Agency (valem para todas as tarefas)
- Não é white-label: cliente paga créditos e usa com a marca Emerald Agency; nunca mostrar qual modelo de IA de terceiro trabalha por trás.
- Crédito = US$ 0,01. Tudo automático com IA: o cliente só escolhe, aprova e acompanha. Tudo também POR ÁUDIO: instruções e aulas com botão "ouvir" nos 4 idiomas (pt-BR, en-US, es, it).
- Custo em créditos sempre ANTES da ação, em créditos (nunca dólar vazando para o cliente).
- Conteúdo gerado sai no idioma e na moeda da ficha do negócio do cliente — nunca herdar produto, idioma ou moeda de outro cadastro.
- Régua de qualidade: 85+. Se a entrega não atingir a régua, NÃO cobrar (devolver todos os créditos do plano, não só os da geração).

## TAREFAS (executar nesta ordem, uma a uma, testando como cliente novo ao fim de cada uma)

### 1. Preço dos créditos na tela
A tela de Créditos mostra R$ 56,80/1.000, R$ 170,40/3.000 e R$ 568/10.000. A tabela fechada pelo dono é R$ 47/1.000, R$ 97/3.000, R$ 197/8.000. Alinhar a tela à tabela do dono, incluindo o pacote de 8.000 créditos. (Se houver motivo técnico para outro valor, parar e explicar ao dono — não decidir por ele.)

### 2. Entrega de vídeo pelo Gerente (bug de cobrança)
Em 29/12 o Revisor reprovou o vídeo da Aurora (78/100, mínimo 85) por falta de foto real do produto; o vídeo não foi entregue e a tela disse "os créditos voltaram", mas os 180 créditos do plano NÃO voltaram (só os da geração). Corrigir: (a) pedir foto real do produto ANTES de cobrar o plano, quando o produto não tiver foto; (b) se a entrega for reprovada, devolver TODOS os créditos do plano; (c) a mensagem da tela deve dizer exatamente o que foi devolvido.

### 3. Clone digital não inicia
"Fazer o clone falar" clicado 2 vezes em 29/12 → "O teste não começou. Tente de novo." e nenhum vídeo gerado (0 cobrado). Corrigir o início da geração e testar gerando uma fala curta de verdade. Aproveitar: criar os níveis Econômico e Premium (hoje preço único de ~26 créditos/segundo ≈ R$ 14,80/10s, caro demais) e prévia de VOZ (hoje só há prévia de roupa/cenário).

### 4. Conteúdo trocado nos modelos e páginas (bug grave)
- Site criado do modelo "Barbearia Navalha de Ouro" saiu como página do e-book "The 5 Forbidden Codes of Wealth", em inglês, a US$ 12, com foto de barbearia — o formulário impôs o produto padrão da conta.
- Página de vendas da Aurora (produto brasileiro, R$ 149,90) saiu com prévia em inglês.
Corrigir: modelo e página usam SOMENTE o produto, idioma e moeda escolhidos naquele fluxo; nada de produto padrão herdado. Testar: modelo de barbearia gera site de barbearia em pt-BR e R$.

### 5. Editor de vídeos estilo CapCut com IA (nota atual 30/100)
Hoje é só comando de texto, sem linha do tempo. Construir: linha do tempo visual com trilhas de vídeo/áudio/texto; cortar/juntar/dividir vendo o corte; transições; efeitos e filtros; títulos e textos animados; legendas automáticas editáveis; narração por voz de IA (texto para fala, várias vozes); biblioteca de músicas e áudios; volume/mixagem; velocidade; zoom/movimento; correção de cor; seletor de formato (9:16, 16:9, 1:1) e de resolução/qualidade; capa/miniatura; biblioteca de modelos de vídeo; adesivos/elementos; desfazer/refazer; salvar rascunho. MANTER a camada de IA por cima: o cliente descreve ou cola o roteiro e a IA monta a edição sozinha (cortes por silêncio, legenda, narração, capa e redimensionamento por rede automáticos), e o cliente ajusta na linha do tempo se quiser.

### 6. Cópia de página que lê JavaScript
"Criar página a partir de uma referência" falhou com a URL da própria loja da plataforma: "Não deu para ler as partes dessa página (ela pode montar o conteúdo só depois de abrir)". O leitor precisa renderizar a página (navegador real) antes de mapear a estrutura. Manter a regra: copiar SÓ a ordem das partes — nunca textos, imagens ou marca da referência.

### 7. Loja virtual — correções
(a) Pergunta 5: com tudo preenchido menos o CPF/CNPJ, a tela listava como faltando "nome, o que você vende, WhatsApp, produto, entrega, pagamento e CPF" — a lista de pendências deve mostrar SÓ o que realmente falta. (b) Checkout da loja: hoje só Pix ou pagar na retirada/entrega — adicionar cartão. (c) Vitrine não pode exibir dados de teste (CPF de exemplo, texto "revisar com advogado") para o comprador. (d) Botão "Ver como o comprador vê" abriu o rastreio de um pedido antigo em vez da vitrine — corrigir o destino.

### 8. Tudo por áudio
Nenhuma instrução, explicação ou aula da plataforma tem versão em áudio. Adicionar botão "ouvir" com narração gerada nos 4 idiomas nas telas de criação, nas aulas/treinamentos e nas respostas longas do Gerente.

### 9. Tema e Configurações
(a) Padronizar o tema: hoje painel/lojas/sites abrem claros e pedidos/editor/Biblioteca/admin abrem escuros. Padrão mundial: tema CLARO fixo como padrão, escuro só como opção do cliente; paleta única esmeralda + neutros + um só acento dourado (hoje o dourado briga com o verde nas telas escuras); aumentar contraste dos textos secundários e o respiro/hierarquia dos títulos. Nota atual do visual: 78/100. (b) Criar a tela única "Configurações" (hoje /configuracoes dá 404 e as configs estão espalhadas em Ficha do negócio, Meu endereço, Meu perfil e Admin).

### 10. Tela de créditos limpa
Remover da tela de créditos do cliente os botões de desenvolvedor "Adicionar 1.000/3.000/10.000 créditos — Somente para a equipe". Isso é do painel do administrador, não da tela do cliente.

### 11. Agentes — nomes e execução
Os 15 agentes reais hoje são: Gerente, Espião, Estrategista, Criador, Diretor de vídeo, Designer de artes, Designer de páginas, Copywriter, Vendedor, Social Media, Revisor, Gestor de Escala, Tradutor, Treinador e Suporte técnico. Só o Gerente executa (monta plano com preço e a equipe entrega); os outros 14 só conversam pelo Gerente. Fazer cada agente executar a própria entrega pelo mesmo pipeline de plano+aprovação do Gerente, ou deixar claro na tela de cada um que ele só orienta. O Espião respondeu "de memória, sem pesquisa" — pesquisa real é o trabalho dele; ligar a pesquisa de verdade.

### 12. Ficha do negócio automática
Hoje o cliente preenche público, tom, promessa e links à mão. A IA deve inferir esses campos do site/loja/produtos já cadastrados e só pedir confirmação. Também unificar o e-mail oficial: a página do e-book mostra emeraldperfect.vendas@gmail.com e o rodapé da plataforma mostra contato@emerald-plataforma.com — usar um só.

## DEPENDE DO DONO (não travar as tarefas por isso — deixar anotado e seguir)
- Stripe: É DO DONO (confirmado por ele em 29/12: "A Stripe é comigo"). Não mexer.
- Domínio próprio: hoje teste.emeraldperfect.com — compra/DNS são do dono.
- Chave fal.ai no admin sem permissão de ler saldo — a chave é do dono.
- Foto real do produto principal na Ficha do negócio — o dono envia.
- Termos de Uso e Política de Privacidade — revisão com advogado, pelo dono.
- Preço econômico/premium do clone e teto diário de IA (hoje US$ 20) — decisão do dono.
- Limpar dados de teste visíveis (loja "Doces e Salgados da Ana (teste)", CPF de teste) — o dono decide se apaga.

## Ao terminar
Testar a plataforma inteira como cliente novo, tarefa por tarefa, e avisar o dono com a lista do que foi feito e do que ficou dependendo dele. Não parar no meio: se uma tarefa travar, anotar o motivo e seguir para a próxima.
