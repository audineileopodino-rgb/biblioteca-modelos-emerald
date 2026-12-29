# TAREFA 14 — CENTRAL DE SALDOS (Emerald Agency)

**Objetivo em uma frase:** a plataforma acompanha sozinha o saldo e o consumo de TODAS as ferramentas pagas que ela usa, para nenhuma zerar sem aviso e travar os clientes.

**Contexto rápido:** a Emerald roda sobre provedores pagos de fora (fal.ai para vídeo/imagem/voz, HeyGen para o clone premium, Anthropic para os agentes de texto, Stripe para receber, e outros). Hoje ninguém sabe quanto cada um tem de saldo; quando um zera, a função correspondente para no meio do uso do cliente. A Central de Saldos resolve isso: consulta, mostra, alerta, recarrega (quando o dono autorizar) e protege o cliente quando algo falta.

**Regras firmes (valem para toda a tarefa):**
- Marca **Emerald Agency** em tudo que o cliente vê. O cliente **nunca** vê nome de provedor, nome de modelo nem dólar — só créditos e mensagens da Emerald.
- A tela da Central de Saldos é do **ADMINISTRADOR** (só o dono vê). Nela, valores aparecem em **reais (R$)**, com a cotação do dólar usada registrada ao lado.
- Tudo que o cliente possa ver (mensagem de fila, aviso de função pausada) sai nos **4 idiomas**: pt-BR, en-US, es, it.
- A Central **só LÊ** saldo e uso. Ela não movimenta dinheiro, exceto a recarga automática que o dono ligar expressamente, por provedor, com valor e teto definidos por ele (item 4).
- Chaves de API ficam nos **segredos do projeto** (Configurações do Projeto → Segredos). Nunca em texto puro no código, nunca na tela, nunca em log.

---

## 1) Tela única do administrador

Uma página só, no painel do administrador: **Central de Saldos**.

Para cada provedor cadastrado, um cartão/linha com:
- Nome do provedor (e para que ele é usado, em linguagem simples: ex. "vídeos e imagens", "clone premium", "agentes de texto", "recebimentos").
- **Saldo atual** (em R$, com o valor original e a cotação usada guardados no registro).
- **Consumo de hoje** e **consumo do mês** (em R$).
- **Semáforo:**
  - 🟢 Verde — saldo acima do limite amarelo definido pelo dono.
  - 🟡 Amarelo — saldo igual ou abaixo do limite amarelo (risco próximo).
  - 🔴 Vermelho — saldo igual ou abaixo do limite vermelho OU previsão de acabar em menos de 3 dias pelo ritmo de consumo.
- **Última consulta** (data/hora) e de onde veio o número (API automática ou lançamento manual).
- Botão **"Atualizar agora"** por provedor e um geral no topo da tela — força a consulta na hora, sem esperar o ciclo automático.
- **Consulta automática de hora em hora** para todos os provedores com API (tarefa agendada no servidor). Se uma consulta falhar (chave inválida, provedor fora do ar), o cartão mostra "consulta falhou" com o horário da última leitura boa e o dono é avisado uma vez (não repetir o aviso a cada hora pela mesma falha).

No topo da tela, um resumo: total estimado de custo do mês com provedores, provedor em pior situação e dias estimados até o primeiro saldo acabar.

## 2) Provedores da v1 e cadastro aberto

### 2.1) Ligados na v1 (consulta automática por API)

| Provedor | O que consultar | Observação obrigatória |
|---|---|---|
| **fal.ai** | Saldo da conta e consumo via API | **Corrigir o problema atual:** a chave hoje cadastrada não tem permissão de leitura de saldo (foi o que a varredura encontrou — o painel não mostrava o saldo). A tarefa inclui trocar/validar a chave com permissão de leitura e confirmar que o saldo aparece. Se a API da fal.ai não devolver saldo direto, registrar o consumo por período e o último valor de recarga conhecido, e marcar o cartão como "consumo medido, saldo estimado". |
| **HeyGen** | Saldo da **carteira da API** | A carteira da API do HeyGen é **separada** dos créditos do plano Creator. Consultar e mostrar **só a carteira da API** (é ela que alimenta o clone dos clientes). O segredo já está sendo cadastrado pelo dono como `HEYGEN_API_KEY`. |
| **Anthropic** | Uso e créditos da API (agentes de texto da plataforma) | Mostrar consumo do dia/mês e, quando a API devolver, o limite/crédito restante. |
| **Stripe** | Saldo da conta e repasses | Stripe é **receita**, não custo: mostrar num bloco separado ("Recebimentos"), nunca somar com os saldos de custo nem entrar no semáforo de risco de zerar serviço. Serve para o dono ver quanto tem a receber/repassado. |

### 2.2) Cadastro aberto de novos provedores

Botão **"Adicionar provedor"** com os campos:
- Nome (ex.: Network Solutions/domínios, Cloudflare, Lovable, ShortStack, KairoGen, ElevenLabs, PagBank).
- Para que é usado (texto curto, linguagem simples).
- **Tipo de consulta:**
  - **API automática** — dono cola a chave no segredo correspondente e informa qual segredo usar; a Central passa a consultar de hora em hora.
  - **Lançamento manual** — para provedor **sem API de saldo**: campo de **saldo manual com data** ("saldo em dd/mm: R$ X") e **lembrete de conferir** (a cada N dias a Central avisa o dono para atualizar o valor; enquanto não atualizar, o cartão mostra "saldo manual de dd/mm — conferir").
- Limite amarelo e limite vermelho (em R$).
- O que para de funcionar se zerar (texto que alimenta o alerta do item 3).
- Provedor alternativo, se houver (alimenta o item 5).
- Contato/onde recarregar (link ou instrução curta, visível só ao dono).

Os provedores listados acima (Network Solutions, Cloudflare, Lovable, ShortStack, KairoGen, ElevenLabs, PagBank) já entram **pré-cadastrados como lançamento manual**, para o dono só preencher saldo e limites quando começar a usá-los.

## 3) Alertas ao dono

- **Amarelo:** quando o saldo de qualquer provedor atingir o limite amarelo, avisar o dono por **e-mail e WhatsApp**, uma vez por entrada no amarelo.
- **Vermelho:** no limite vermelho, avisar na hora e **repetir o aviso a cada 24h** até o saldo voltar acima do vermelho (recarga detectada ou lançamento manual novo).
- **Conteúdo de todo aviso** (modelo fixo):
  - Provedor e para que ele serve.
  - Saldo atual (R$).
  - **Previsão de quantos dias o saldo dura**, pelo ritmo de consumo (média dos últimos 7 dias; se não houver 7 dias de histórico, usar o que houver e dizer "estimativa inicial").
  - **O que para de funcionar se zerar** (o texto cadastrado no item 2.2 / equivalente nos provedores da v1: fal.ai → geração de vídeos, imagens e vozes novas; HeyGen → clone premium de câmera; Anthropic → agentes de texto e o Gerente; Stripe não gera alerta de zerar serviço).
  - Botão/link direto para a Central de Saldos.
- Os avisos ao dono podem citar provedor e valores normalmente — a proibição de nomes/dólar vale só para o que o **cliente** vê.

## 4) Recarga automática (onde o provedor permitir)

- Válida para **fal.ai e HeyGen** (e futuros provedores cuja API permita recarga programável — só ligar caso a caso, com confirmação de que a API suporta).
- **Desligada por padrão.** O dono liga **por provedor**, na tela da Central, informando:
  - Valor de cada recarga (R$).
  - **Teto mensal** de recargas automáticas daquele provedor (R$/mês).
  - Saldo que dispara a recarga (normalmente o limite vermelho).
- Ao atingir o gatilho: recarregar o valor definido, **respeitando o teto mensal** (se a recarga passar do teto, NÃO recarrega; avisa o dono que o teto foi atingido).
- **Toda recarga é registrada no histórico**: data/hora, provedor, valor, forma (**automática** ou **manual** — recarga manual feita pelo dono fora da plataforma pode ser lançada por ele na tela para o histórico ficar completo).
- Cartão/forma de pagamento da recarga é o cadastrado **no provedor** (responsabilidade do dono, item "Depende do dono") — a Central não guarda número de cartão.

## 5) Proteção ao cliente (disjuntor)

Se um provedor **zerar ou falhar** (erro de saldo recusado pelo provedor, ou consultas/gens falhando repetidamente):

1. A plataforma **NÃO trava tudo**: desliga **só a função dependente** daquele provedor (ex.: sem fal.ai, param as gerações novas de vídeo/imagem, mas loja, páginas, painel e o resto seguem normais).
2. Gerações novas da função desligada entram em **fila**, com **posição visível ao cliente** ("Seu vídeo está na fila, posição 3") e aviso de que ele será avisado quando ficar pronto. Nada de erro técnico na tela do cliente.
3. O **dono é avisado na hora** (e-mail e WhatsApp), com o provedor, o motivo detectado e quantos clientes estão na fila.
4. Onde houver **provedor alternativo cadastrado** para aquela função, a tela do dono oferece a **troca** (um toque) e, se o dono já tiver deixado a troca pré-autorizada para aquele par de provedores, a troca é automática e registrada.
5. Quando o provedor voltar (saldo detectado na consulta seguinte), a fila **anda sozinha**, na ordem, e cada cliente é avisado que sua entrega ficou pronta.
6. Em nenhuma mensagem ao cliente aparece nome de provedor, modelo ou dólar — só a marca Emerald e créditos.

## 6) Registro, relatório e valores em reais

- **Histórico completo**: cada leitura de saldo (hora em hora) fica registrada, junto com recargas (item 4) e lançamentos manuais — nada é sobrescrito.
- **Relatório na tela** (e exportável em planilha):
  - Custo por provedor no mês (e no mês anterior).
  - Custo total de provedores no mês.
  - **Custo médio por geração** e **custo médio por cliente ativo** no mês (custo total ÷ gerações/clientes, para o dono comparar com o que cobra em créditos).
  - Histórico de recargas com forma (automática/manual).
- **Tudo em reais na tela do dono.** Cada leitura guarda: valor original na moeda do provedor, cotação do dólar usada na conversão e valor em R$ — para o relatório ser auditável depois.
- A cotação usada é a do dia da leitura (fonte de câmbio configurável pelo dono; registrar qual foi usada).

## 7) Segurança

- Chaves de API **somente nos segredos do projeto**; o código referencia o nome do segredo, nunca o valor.
- Nenhuma chave aparece em tela, log, relatório exportado ou mensagem (nem para o dono — a tela mostra só "chave cadastrada em dd/mm" / "sem chave").
- A Central é **somente leitura** de saldo/uso. A única movimentação possível é a recarga automática do item 4, ligada expressamente pelo dono, por provedor, com valor e teto — qualquer outra escrita em provedor está fora desta tarefa.
- A tela e as APIs da Central respondem **só para a conta administradora**; cliente comum não acessa nem descobre a rota.

---

## Ordem de construção (fases)

1. **Estrutura e tela:** rota do administrador, tabela de provedores/leituras/recargas, tela Central de Saldos com os cartões, semáforo e botão "Atualizar agora" (ainda com lançamento manual funcionando para todos).
2. **Consultas automáticas v1:** fal.ai (incluindo corrigir a permissão de leitura da chave e validar o saldo na tela), HeyGen (carteira da API), Anthropic (uso) e Stripe (bloco de recebimentos). Agendamento de hora em hora.
3. **Alertas:** cálculo da previsão de dias (média de 7 dias), avisos amarelo/vermelho por e-mail e WhatsApp com o modelo fixo de conteúdo, repetição de 24h no vermelho.
4. **Cadastro aberto:** formulário de novo provedor (API ou manual), pré-cadastro dos provedores manuais listados, lembrete de conferir saldo manual.
5. **Recarga automática:** fal.ai e HeyGen, desligada por padrão, com valor/teto/gatilho por provedor e registro no histórico.
6. **Disjuntor:** detecção de provedor zerado/falhando, desligamento só da função dependente, fila com posição visível ao cliente nos 4 idiomas, aviso imediato ao dono, troca para provedor alternativo e retomada automática da fila.
7. **Relatório:** custo por provedor/mês, custo médio por geração e por cliente, exportação, conversão em R$ com cotação registrada.
8. **Testes de aceitação** (abaixo), testando como administrador de verdade, e aviso ao dono ao terminar.

## O que depende do dono (não é defeito — é insumo dele)

- Cadastrar/renovar as **chaves de API de cada provedor** nos segredos do projeto (incluindo a chave da fal.ai com permissão de leitura de saldo e o `HEYGEN_API_KEY`).
- **Definir os limites** amarelo e vermelho de cada provedor e os textos de "o que para se zerar" dos provedores novos.
- Decidir **quais provedores terão recarga automática** e definir valor de recarga e **teto mensal** de cada um.
- Manter **cartão/forma de pagamento válida dentro de cada provedor** que tiver recarga automática (a Central não guarda cartão).
- Lançar os **saldos manuais** dos provedores sem API e atualizá-los quando o lembrete chegar.
- Definir a **fonte de cotação** do dólar usada nas conversões, se quiser outra além da padrão.

## Testes de aceitação

1. Abrindo a Central de Saldos como administrador, vejo todos os provedores da v1 com saldo, consumo do dia/mês, semáforo e última consulta; como cliente comum, a tela não existe/acesso negado.
2. O botão "Atualizar agora" muda a última consulta para o horário atual e atualiza o saldo; a consulta automática roda de hora em hora sem ninguém clicar.
3. O saldo da **fal.ai aparece de verdade** (problema da chave sem permissão resolvido) e o do **HeyGen é o da carteira da API**, não o do plano Creator.
4. Baixando um saldo de teste até o limite amarelo, o dono recebe **um** aviso (e-mail + WhatsApp) com saldo, previsão de dias e o que para se zerar; no vermelho, o aviso **repete a cada 24h** até reabastecer.
5. Com a recarga automática **desligada**, nada é recarregado sozinho; ligada num provedor de teste com valor e teto, a recarga acontece no gatilho, aparece no histórico como "automática" e **para ao atingir o teto mensal**, avisando o dono.
6. Zerando/falhando um provedor de teste, **só a função dele** para: novas gerações entram em **fila com posição visível** (nos 4 idiomas, sem nome de provedor nem dólar), o dono é avisado na hora, e ao voltar o saldo a fila anda sozinha.
7. Um provedor manual (ex.: PagBank) mostra "saldo manual de dd/mm", entra no semáforo pelos limites definidos e gera o lembrete de conferir no prazo configurado.
8. O relatório mostra custo por provedor no mês, custo médio por geração e por cliente, exporta em planilha, e cada valor em R$ tem a cotação usada registrada.
9. Nenhuma chave de API aparece em tela, log ou exportação; a tela mostra apenas "chave cadastrada/sem chave".
10. A Stripe aparece no bloco de **recebimentos**, separada dos saldos de custo, e não dispara alerta de "zerar serviço".
