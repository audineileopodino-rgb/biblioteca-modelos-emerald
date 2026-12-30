# ADENDO — DESENHOS VIRAIS: tela de criação (dono, 30 dez 2026, com fotos da tela dele)

O dono testou a tela de criação dos Vídeos de Desenhos Virais (projeto "Borrasco") e apontou:

## 0. Botão "NOVO PROJETO" na entrada (pedido dele, 13:35)
Quem entra nos Vídeos de Desenhos Virais precisa saber na hora o que fazer: na tela inicial do módulo, um botão grande e claro **"Novo projeto"**. A pessoa clica e já começa um desenho novo, do zero, direto no fluxo de criação (colar o link de referência / falar com o Vektor / escrever a ideia). Sem esse botão, quem chega não sabe por onde começar.

## 1. Falta botão de APAGAR e VOLTAR (pedido dele)
Se a pessoa não quer mais aquele vídeo/projeto, não há como sair: **não existe botão para apagar o projeto nem para voltar**.
- Adicionar na tela do projeto/criação, bem visível:
  - **"Apagar este vídeo"** (excluir o projeto) — com confirmação simples ("Tem certeza?") — que apaga e volta para a lista de projetos;
  - **"Voltar"** — sai da tela sem apagar, voltando para a lista/início dos Desenhos Virais.
- Vale também para projetos já gerados (apagar da lista e de dentro do projeto).

## 2. Os três cartões de qualidade NÃO respondem ao clique (relato dele)
Na etapa "Preço por qualidade" há três cartões (Econômico 18, Padrão 27, Premium 62 créditos/s) e o dono clica em cada um **e nada acontece** — não seleciona.
- Os três cartões têm que ser **clicáveis e selecionáveis**: clique marca o cartão escolhido (destaque visual claro), e o total exibido passa a ser o da qualidade escolhida.
- Só uma qualidade selecionada por vez; a escolhida é a que vale na geração e na cobrança.

## 3. Reforço com evidência nova: a leitura da referência falhou de novo
Na foto dele, a própria tela diz: **"Não deu para ler a duração do vídeo de referência. O seu vídeo vai ter 30 segundos"** e **"Não deu para ouvir o áudio do vídeo de referência"** — e ao mesmo tempo o campo "Duração do vídeo" mostra **60 segundos** (contradição na mesma tela).
- Isto é o item 3 do pacote COORDENADAS-DESENHOS-CORRECAO-E-FLUXO-NOVO (ler o vídeo de verdade): continua valendo e é prioridade.
- Enquanto a leitura automática falhar: avisar de forma clara, **perguntar a duração ao cliente** (campo editável já preenchível) em vez de chutar um número, e **nunca mostrar dois números diferentes na mesma tela** (duração escolhida = duração exibida = duração cobrada).

## 4. URGENTE: a última cena NÃO CARREGA — geração pendurada sem erro (dono, 30 dez 14:23)
Projeto "Borrasco" (6 cenas, 60 s): cenas 1–5 "pronta", a cena 6 ficou em **"desenhando"** sem concluir — confirmado pela Muse na tela às 14:23–14:25, estado idêntico por 2+ minutos, **sem mensagem de erro, sem tempo decorrido, sem saída**. O botão "Apagar este vídeo" fica desabilitado durante a geração ("Para apagar, espere o vídeo terminar") — ou seja, a pessoa fica PRESA num projeto que não termina.
- **Tempo limite por cena** com **nova tentativa automática** (a geração de uma cena não pode ficar pendurada para sempre).
- Se a cena falhar depois das tentativas: marcar a cena como falha, com botão **"Tentar de novo esta cena"** (sem recomeçar o projeto) e **devolução dos créditos daquela cena** enquanto não concluir.
- **Mostrar o tempo decorrido** da geração na tela.
- Permitir **cancelar a geração** a qualquer momento, com devolução das cenas não geradas — ninguém fica preso esperando.
- Teste de aceite: simular/forçar uma cena que não responde → o sistema tenta de novo sozinho; persistindo a falha, a cena aparece como falha com botão de tentar de novo e crédito da cena devolvido, e o projeto pode ser cancelado/apagado.

## Teste de aceite
1. Abrir um projeto de desenho: existem "Voltar" e "Apagar este vídeo"; apagar (com confirmação) remove o projeto e volta à lista.
2. Clicar em cada um dos três cartões de qualidade: o cartão clicado fica marcado e o total muda para o valor dele.
3. Colar um link de referência: ou a duração real é lida e exibida (um número só, consistente), ou a tela pede a duração ao cliente sem inventar número.
