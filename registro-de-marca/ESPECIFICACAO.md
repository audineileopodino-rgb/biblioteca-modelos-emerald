# Registro de Marca® — Especificação do módulo (Emerald41)

Módulo novo da Emerald41: o cliente compra um domínio e a plataforma oferece o
registro da marca dele no INPI, com busca de anterioridade antes de cobrar,
protocolo pelo bastidor e acompanhamento em linha do tempo no painel.

Protótipo aprovado pelo dono fora da plataforma (Space `registro-de-marca-emerald41`):
reproduzir o fluxo, as telas e os textos dele; o Claude conecta e implanta.

## 1. Onde o módulo aparece

1.1. **Somente Brasil.** O serviço só existe para cliente brasileiro. O cartão e
as telas do módulo aparecem apenas quando a conta é do Brasil (país da conta
Brasil e/ou idioma pt-BR). Para clientes de outros países, o módulo **não
aparece em lugar nenhum** — nem na prateleira de serviços, nem no painel.
A plataforma é vendida no mundo inteiro; este serviço é uma exceção nacional
(INPI é o órgão brasileiro; cada país tem o seu).

1.2. **Momento principal:** na tela de sucesso da compra/registro de um domínio,
abaixo da confirmação, o cartão: "Proteja esse nome: registre sua marca ®",
com o nome da empresa já preenchido a partir do site/domínio do cliente.

1.3. **Entradas secundárias:** cartão no painel do site do cliente ("Marca") e
item na prateleira de serviços (visível só para contas do Brasil).

1.4. Botão "Ouvir esta tela" em todas as telas do módulo, com a voz do sistema,
começando na hora do clique — padrão da plataforma.

## 2. Fluxo do cliente (5 passos, igual ao protótipo)

2.1. **Nome da marca.** Campo já preenchido com o nome do negócio; o cliente
escolhe: só o nome (nominativa) ou nome + logo (mista, com envio da imagem da
logo). Botões grandes, poucos, primeiro botão é a ação.

2.2. **Atividade.** O cliente escreve com as próprias palavras o que a empresa
vende ou faz (campo livre, com exemplos mostrados só como exemplos). A
inteligência do módulo traduz para as classes da Classificação de Nice do
INPI e sugere as classes (normalmente 1 a 3), cada uma explicada em linguagem
simples, com o preço por classe visível antes de continuar. O cliente pode
tirar ou adicionar classe.

2.3. **Busca de anterioridade (antes de cobrar).** A inteligência pesquisa a
base do INPI por marcas iguais ou parecidas nas classes escolhidas e devolve
o semáforo:
- **Verde** — caminho livre: nenhuma marca conflitante encontrada; libera o
  pagamento.
- **Amarelo** — risco médio: existe marca parecida em área próxima; a tela
  explica o risco em linguagem simples e o cliente decide continuar ou trocar
  o nome.
- **Vermelho** — esse nome já tem dono: o botão de pagamento **some** e a tela
  oferece "Escolher outro nome". Não cobrar por registro condenado.
A busca é uma primeira análise de viabilidade — a tela diz isso com clareza e
**nunca promete aprovação** do INPI.

2.4. **Titular e resumo.** Dados do titular puxados do cadastro da conta
(nome/razão social, CPF/CNPJ, endereço), com revisão pelo cliente. Resumo com
os valores abertos, por classe (item 3), e o total. Só então o pagamento,
pelo checkout padrão da plataforma.

2.5. **Protocolo e acompanhamento.** Pago, o pedido entra na fila do bastidor
(item 4). O cliente vê o número do protocolo assim que o depósito é feito e
acompanha a linha do tempo (item 5) no painel, com aviso a cada mudança.

## 3. Preços (definidos pelo dono — não alterar)

3.1. **Serviço Emerald41: R$ 497 por classe.** Inclui a busca de anterioridade,
a montagem completa do pedido e o **1º ano de monitoramento incluído**.

3.2. **Taxa do INPI (à parte, por classe): R$ 440** com desconto (pessoa
física, MEI, microempresa e empresa de pequeno porte) ou **R$ 880** valor
cheio, usando a especificação pré-aprovada do INPI (código 389). A taxa é
paga por guia (GRU) **em nome do titular do processo** — a plataforma nunca
segura dinheiro de taxa como se fosse receita; o valor da taxa é repasse.

3.3. Total de referência (1 classe, com desconto): R$ 497 + R$ 440 = **R$ 937**.

3.4. **Monitoramento: R$ 197 por ano por marca, a partir do 2º ano** (o 1º ano
está incluído no serviço). Renovação opcional, oferecida no painel antes de
vencer, sem cobrança automática escondida.

3.5. **Regra de texto do dono:** nas telas do cliente **não mencionar anuidade
do INPI** nem comparar com taxas do órgão nesse ponto. Apresentar apenas o
registro e o nosso monitoramento como o serviço de cuidado da marca.

3.6. Prazo honesto na tela: o processo no INPI leva em média **12 a 22 meses**
(estimativa do próprio INPI: até 18 meses sem oposição e até 22 com oposição).
Não prometer data de concessão em nenhuma tela ou mensagem.

## 4. Bastidor (operação interna)

4.1. O INPI não aceita envio automático por robô: o depósito é feito por
pessoa do bastidor no sistema e-INPI, com tudo já montado pela inteligência
do módulo (formulário preenchido, especificação pré-aprovada escolhida,
guia gerada). Fila interna de pedidos pagos aguardando depósito, com
responsável e prazo interno de depósito (sugerido: 2 dias úteis).

4.2. Depois do depósito, o número do protocolo é lançado no pedido e aparece
na linha do tempo do cliente.

4.3. O bastidor acompanha as publicações semanais da Revista da Propriedade
Industrial (RPI) de todos os processos ativos e alimenta a linha do tempo e
os alertas (publicação, oposição recebida, exigência, deferimento,
indeferimento). Em exigência, oposição ou indeferimento, o caso sobe para
revisão humana antes de qualquer resposta ao INPI — a inteligência prepara
o rascunho, a pessoa confere e envia.

4.4. **Itens que dependem do dono (não são defeito do módulo):** conta do
bastidor no e-INPI e procurações dos clientes, definição de quem do bastidor
faz os depósitos e o acompanhamento da RPI, e o meio de cobrança já existente
da plataforma. Esses itens vão na lista separada "depende do dono".

## 5. Linha do tempo do cliente (painel)

Etapas, nesta ordem, com data quando acontecer:
1. Pedido recebido (pagamento confirmado)
2. Protocolado no INPI (com o número do protocolo)
3. Publicado na revista do INPI (RPI)
4. Prazo de oposição (60 dias — "outras empresas podem se opor; estamos de olho")
5. Exame do INPI
6. Deferido — marca aprovada
7. Certificado emitido ® (marca registrada, válida por 10 anos)

Eventos fora do trilho (exigência, oposição, indeferimento) aparecem na linha
do tempo em linguagem simples, com o que a Emerald41 está fazendo a respeito.
Ao final: aviso da renovação da marca no 10º ano (prorrogação no INPI:
R$ 1.000 por classe, ou R$ 500 com desconto — valor da tabela do INPI).

## 6. Monitoramento (o serviço anual)

6.1. Enquanto o monitoramento estiver ativo, a plataforma vigia: andamentos
do processo do cliente, pedidos novos de marcas parecidas nas classes dele e
os prazos do processo. Qualquer novidade vira aviso no painel (e no canal de
avisos que a conta já usa).

6.2. Estado do monitoramento visível no painel: ativo até quando, e o botão
de renovar por R$ 197/ano quando estiver perto de vencer.

## 7. Dados e segurança

7.1. CPF/CNPJ e documentos do titular são dados sensíveis: guardar com o
mesmo padrão de segurança do restante da plataforma, mostrar mascarado nas
telas e nunca expor em links, relatórios ou mensagens a terceiros.

7.2. Pagamento só pelo checkout padrão da plataforma. Nenhum valor de taxa do
INPI entra como receita da Emerald41 nos relatórios — taxa é repasse, serviço
é receita. Os relatórios financeiros separam os dois.

7.3. Registrar no histórico do pedido cada ação (busca feita e resultado,
pagamento, depósito, número do protocolo, mudanças de etapa) com data e hora.

## 8. Testes de aceite (executar o fluxo inteiro, como cliente)

8.1. Conta brasileira compra domínio → o cartão de registro de marca aparece
na tela de sucesso; conta de outro país compra domínio → o cartão **não**
aparece.

8.2. Nome livre → semáforo verde → pagamento liberado; contas conferidas:
1 classe com desconto = R$ 497 + R$ 440 = R$ 937; sem desconto = R$ 497 +
R$ 880 = R$ 1.377; 3 classes recalculam por classe nos dois cenários.

8.3. Nome de marca famosa já registrada (ex.: "Nike") → semáforo vermelho,
botão de pagamento some, opção de escolher outro nome aparece.

8.4. Pagamento confirmado → pedido aparece na fila do bastidor; lançamento do
protocolo → número aparece na linha do tempo do cliente.

8.5. Nenhuma tela do módulo menciona anuidade do INPI; os textos de preço são
exatamente os do item 3.

8.6. "Ouvir esta tela" funciona em todas as telas do módulo.

## 9. Fora do escopo desta implantação

- Registro de marca em outros países (USPTO etc.) — serviço é só Brasil.
- Patentes, desenho industrial e direitos autorais — não fazem parte.
- Defesa judicial de marca — oposição/exigência seguem o item 4.3, com
  revisão humana; litígio fica fora da plataforma.
