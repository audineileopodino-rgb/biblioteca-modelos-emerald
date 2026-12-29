# Tarefa 13 — Escala e teste de carga (Emerald Agency)

Pedido do dono em 29/12/2026, depois das 12 tarefas da varredura: cada aplicativo e a plataforma inteira precisam suportar MUITAS pessoas usando ao mesmo tempo (dezenas → centenas → milhares). Dinheiro/crédito de IA não é o gargalo na visão do dono: "é só a gente abastecer e não deixar faltar" — ou seja, o teto de gasto deve ser operacional (abastecido e monitorado), nunca um bloqueio pequeno e fixo para todos.

## O que fazer
1. **Teste de carga real**: simular 100, 500 e 1.000 usuários simultâneos nos fluxos principais (login/painel, criar página, criar loja, gerar vídeo, clone, mini apps) e registrar onde quebra primeiro: servidor, banco de dados, fila de geração ou provedor de IA (fal.ai e demais).
2. **Fila de pedidos**: toda geração pesada (vídeo, clone, página, aplicativo) entra em fila com posição e andamento visíveis para o cliente ("seu pedido está na fila, posição X") — nunca erro seco nem tela travada quando houver muita gente.
3. **Teto de gasto por cliente + abastecimento**: trocar o teto único diário de IA (hoje US$ 20 no admin, estoura em minutos com muita gente) por: limite por cliente/plano, alerta automático de saldo baixo dos provedores e painel de abastecimento para o dono. O dono abastece; a plataforma avisa ANTES de faltar.
4. **Limites dos provedores**: levantar o limite de pedidos simultâneos de cada provedor de IA usado (fal.ai e outros) e pedir aumento de cota onde for preciso; registrar os números no painel do administrador.
5. **Escala automática**: servidor e banco devem subir de capacidade sozinhos com a demanda (ou plano de hospedagem que suporte milhares de contas), com os custos mensais estimados por faixa (100 / 1.000 / 10.000 clientes) apresentados ao dono.
6. **Proteções**: limite por conta contra abuso (uma conta não pode monopolizar a fila), tempo máximo de geração com aviso, e página de status simples para o dono ver se está tudo no ar.

## Critério de pronto
Relatório ao dono com: quantos usuários simultâneos a plataforma aguenta hoje em cada fluxo, onde quebrou no teste, o que foi ajustado e quanto custa por mês escalar para 1.000 e 10.000 clientes. Executar depois das 12 tarefas da varredura, sem parar no meio; se algo depender do dono (plano de hospedagem, cota de provedor), anotar e seguir.
