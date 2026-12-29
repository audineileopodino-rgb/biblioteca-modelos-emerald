# PROMPT — TAREFA 14: CENTRAL DE SALDOS (para o Claude)

Claude, execute a **TAREFA 14 — CENTRAL DE SALDOS** da Emerald Agency, na sequência das tarefas que você já recebeu (as 12 da varredura e a 13, de escala). A especificação completa está no arquivo **COORDENADAS-CENTRAL-SALDOS-TAREFA-14.md**, no repositório `biblioteca-modelos-emerald` — construa exatamente a partir dele, fase por fase, sem parar.

Resumo do que é: uma tela única no painel do administrador onde a plataforma acompanha sozinha o saldo e o consumo de todos os provedores pagos (fal.ai e HeyGen obrigatórios na v1, mais Anthropic e Stripe em bloco separado de recebimentos), com semáforo, consulta automática de hora em hora, alertas ao dono por e-mail e WhatsApp com previsão de dias, recarga automática opcional com teto (desligada por padrão) e o disjuntor que, se um provedor zerar, desliga só a função dele e põe as gerações em fila com posição visível ao cliente — sem travar a plataforma e sem nunca mostrar ao cliente nome de provedor ou dólar.

Regras que não mudam: chaves só nos segredos do projeto; a Central só lê saldo/uso (a única escrita é a recarga automática que o dono ligar, com valor e teto); valores em reais na tela do dono, com a cotação registrada; o que o cliente vê sai nos 4 idiomas (pt-BR, en-US, es, it) e fala só em créditos e marca Emerald. Não mexa nas tarefas anteriores nem no que já está no ar além do necessário para esta.

Teste tudo como administrador de verdade, seguindo os testes de aceitação do arquivo, e quando terminar me avise aqui o que ficou pronto, fase por fase — o que depende de mim (cadastrar as chaves nos segredos, definir limites e tetos, cartão nos provedores) deixe listado separado, sem travar o restante por isso.
