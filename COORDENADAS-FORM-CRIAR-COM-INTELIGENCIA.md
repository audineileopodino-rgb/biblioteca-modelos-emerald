# COORDENADAS — URGENTE: formulário "Criar com a inteligência" trava o cliente (dono, 30 dez 2026, com vídeo dele)

O dono testou criar um site em **Sites → Criar com a inteligência**, gravou a tela e NÃO conseguiu criar. Problemas, na ordem em que ele encontrou:

## 1. O botão de criar NÃO fica clicável — e ninguém diz o porquê (o defeito central)
Ele preencheu nome ("Meu Carango"), tipo (Oficina), objetivo (Mostrar meu trabalho) e estilo (Moderno) — e o botão **"Criar site completo" continuou inclicável**, sem nenhuma mensagem do que falta. A pessoa fica perdida e desiste ("está mais difícil criar um site aqui do que na mão").
- O botão tem que liberar quando o essencial estiver preenchido (nome + tipo).
- Se faltar algo, a tela tem que **dizer o que falta, escrito, ao lado do botão** (ex.: "Falta escolher o tipo de site") — botão desabilitado em silêncio é proibido neste formulário.
- Suspeita a verificar: o campo "Para qual produto?" ficou em branco — se ele é o bloqueio, está errado (ver item 2).

## 2. "Para qual produto?" não pode ser obrigatório
O site pode ser pro negócio da pessoa sem produto cadastrado (foi o caso do dono: nenhum produto da lista servia). O campo vira **opcional**, com a opção clara **"É pro meu negócio (sem produto)"** — e o formulário inteiro funciona sem produto escolhido.

## 3. "Tipo de site": exemplos + a pessoa escreve o dela (desenho do dono)
Não cabe listar todos os tipos. Mostrar **2–3 exemplos** de tipos como botões e, ao lado/abaixo, o campo **"ou escreva o tipo do seu negócio"** para a pessoa digitar (oficina, padaria, advocacia, o que for). O tipo digitado vale igual ao dos botões. (Hoje há 15+ botões e mesmo assim a pessoa pode não se encontrar.)

## 4. UM caminho só de envio — e o botão de criar é o ÚLTIMO (ordem do formulário)
Hoje a tela tem DOIS envios confusos: o "Criar site completo" no meio do formulário e, mais embaixo, a caixa "Seu pedido ao Gerente" com outro botão "Pedir ao Gerente" — o dono perguntou "vou pedir o quê ao gerente, se eu já marquei tudo aqui em cima?".
- Fica **UM botão só, no FINAL do formulário**, depois de todas as escolhas (tipo, objetivo, estilo, campanha sim/não, cores): "Criar meu site".
- A caixa de texto livre continua como campo OPCIONAL único ("Quer detalhar alguma coisa?"), **com exemplo escrito dentro dela** (ex.: "Ex.: quero um site com fotos dos meus serviços, botão de WhatsApp e página de agendamento"), e faz parte do mesmo pedido — sem botão próprio.
- Reordenar o formulário numa sequência que faça sentido: produto (opcional) → nome → tipo → objetivo → estilo → campanha → cores (com a prévia "Empresa de exemplo", que o dono aprovou onde está) → detalhe livre (opcional) → **botão criar**.

## 5. Aplicar o mesmo padrão em "Páginas de vendas → Criar com a inteligência"
É o mesmo formulário-irmão: mesmas correções (botão que libera e explica, produto opcional, tipo com escrita livre, envio único no final, exemplos nos campos).

## Teste de aceite (a Muse vai executar como cliente)
1. Em Sites → Criar com a inteligência, SEM escolher produto: preencher nome, tipo (digitado no campo livre, ex.: "oficina"), objetivo e estilo → o botão "Criar meu site" fica clicável no fim do formulário e o pedido é criado.
2. Deixar um campo essencial vazio → a tela diz por escrito o que falta.
3. Não existe mais segundo botão de envio ("Pedir ao Gerente") dentro deste formulário.
