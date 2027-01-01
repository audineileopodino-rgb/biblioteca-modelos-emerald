# CHECKLIST DE SEGURANÇA COMPLETO — EMERALD41 (DOCUMENTO ÚNICO)

Unificação feita pela Muse em 01/01/2027, juntando: (1) o checklist oficial do projeto "Emerald — Plano e decisões" (Claude Docs), (2) a auditoria de segurança em 14 pontos enviada pelo dono, (3) o checklist de 60 itens montado pela Muse e (4) os itens de segurança da especificação de 26/12/2026. Itens repetidos foram fundidos. O item "Pausar o MEXC Bot" foi retirado a pedido do dono (é de outro assunto).

## QUANDO RODAR
- Depois dos 45 itens e da auditoria geral, rodar o checklist inteiro, testando a segurança de todos os jeitos.
- Sempre que o dono falar em segurança: verificar TODOS os itens.
- Por conta própria, sem o dono pedir: antes de abrir para clientes, depois de mudanças grandes (login, pagamentos, arquivos, painel, domínios) e uma vez por mês.
- A simulação de ataque começa pelo ataque "virar admin".

## COMO RODAR (etapa de auditoria)
- SÓ LEITURA: não alterar arquivos, não rodar migrações, não instalar dependências, não testar contra o sistema no ar.
- Para cada item: procurar no código e ler o arquivo inteiro; citar arquivo e linha em cada "sim" ou "não"; se depender de painel externo ou de histórico sem acesso, responder "não dá pra saber pelo código" e dizer onde o dono confere.
- Para cada item: Status (vulnerável: sim / não / não se aplica / não dá pra saber pelo código), Gravidade (crítica, alta, média, baixa), Evidência, Risco em uma frase, Como corrigir.
- No fim: tabela resumida do mais grave para o menos grave; ordem de correção recomendada (primeiro o que expõe dados ou dinheiro); lista do que conferir manualmente fora do código.
- NÃO corrigir nada antes de o dono aprovar.

---

## PARTE 1 — AS 5 FALHAS COMUNS
Toda página criada para clientes sai conferida contra elas:
1. Chave exposta.
2. Banco aberto.
3. Dado de outro cliente.
4. Envio de arquivo sem trava.
5. Login sem limite.

## PARTE 2 — AUDITORIA DA PLATAFORMA (itens 1 a 70)

### A. Login, contas e permissões
1. Painel e páginas internas escondidos do Google e com login obrigatório.
2. Alguma tela ou rota de administração abre sem login, ou o servidor não confere se a pessoa é admin? Esconder o botão não protege.
3. Cada página e cada ação do painel conferidas no servidor, não só escondendo o botão.
4. Virar admin: dá para se dar o papel de admin no cadastro, editando o próprio perfil ou mexendo na requisição?
5. O usuário só muda os próprios campos permitidos; tipo de conta e plano só mudam pelo servidor.
6. Senhas sempre com hash forte (Argon2/bcrypt), nunca guardadas como foram digitadas.
7. Regra de senha forte no cadastro e checagem de senha vazada.
8. E-mail confirmado no cadastro.
9. Limite de tentativas de login, com bloqueio progressivo por conta e por endereço, e alerta.
10. Código de acesso/OTP: limite de tentativas, validade curta e invalidação após o uso.
11. Troca/recuperação de senha segura: token com prazo, invalida após o uso e não revela se o e-mail existe.
12. Sessões que expiram; sessão invalidada ao trocar a senha; cookie HttpOnly + Secure + SameSite.
13. Login, cadastro e recuperação não revelam se uma conta existe (anti-enumeração).
14. Verificação em duas etapas (2FA) disponível para clientes e obrigatória na conta do administrador. Nas contas Meta, Cloudflare, Hotmart, Lovable e Anthropic, quem ativa é o dono, nunca o agente.
15. Contas de teste que ficaram no ar foram apagadas (inclui as 2 contas @mailinator.com — tarefa do dono).

### B. Dados de clientes e isolamento
16. Dado de outro cliente (IDOR): trocar um ID na URL ou na requisição mostra pedido, perfil, página ou arquivo de outro usuário? O servidor confere de quem é o dado em TODAS as rotas?
17. Toda consulta ao banco filtra pelo dono no servidor, nunca confia no que o navegador manda.
18. Tabela sem regra de acesso (Supabase sem RLS ou com política que libera tudo, tipo `using (true)`; Firebase com regra aberta)? Se for Supabase, passar ao dono esta consulta para rodar no SQL Editor: select tablename from pg_tables where schemaname = 'public' and rowsecurity = false;
19. Arquivos de clientes (contratos, PDFs, vídeos) privados, com link temporário, e o download confere o dono.
20. Consulta SQL/NoSQL montada com texto do usuário (injeção)?
21. Exportações, relatórios e planilhas conferem permissão e dono antes de gerar.
22. LGPD: o cliente baixa e apaga os próprios dados (em Meu perfil; prazo de 15 dias), e a exclusão apaga de verdade.

### C. Dinheiro: preços, pagamentos, cupons, planos e créditos
23. Preço e créditos sempre calculados no servidor, nunca vindos da tela.
24. Quantidade negativa, zero, decimal indevido ou absurda é rejeitada.
25. O pedido só é liberado pelo aviso oficial do provedor (webhook), nunca porque o aplicativo disse que pagou.
26. Avisos de venda da Hotmart e de outras plataformas só aceitos com a assinatura ou o código (hottok) conferidos, para ninguém forjar venda.
27. Webhook é idempotente: o mesmo aviso não libera o pedido (nem credita) duas vezes.
28. Cupom: limite de uso por pessoa, prazo de validade e trava contra uso simultâneo (condição de corrida).
29. Plano pago/premium conferido no servidor antes de entregar o recurso, não só no aplicativo.
30. Créditos: o saldo só muda no servidor e o débito é atômico — duas gerações simultâneas não gastam o mesmo crédito duas vezes (condição de corrida).
31. Devolução/estorno de créditos só pelo servidor, com registro do motivo.
32. Ninguém guarda o dinheiro das vendas do cliente: vai direto para a conta dele (regra fixa).

### D. Segredos e repositório
33. Alguma chave privada (banco, pagamento, IA) aparece no código que vai para o navegador/aplicativo ou volta em alguma resposta da API?
34. Pasta .git e arquivos de configuração bloqueados no servidor.
35. Tem .env, senha ou chave no repositório, inclusive em commits antigos? Rodar a checagem de histórico do Git (ex.: `git log`); se não tiver acesso ao histórico, avisar. Chave que já passou pelo código precisa ser trocada; apagar o arquivo não resolve.
36. Chaves só nos Secrets do Lovable ou nos campos seguros das conexões, nunca no chat (regra fixa).
37. Chaves de API só com as permissões necessárias e trocadas de tempos em tempos (rotação); chaves de teste diferentes das de produção.
38. Conferir a cópia do código no GitHub (o que está lá é o que deveria estar?).

### E. Inteligência artificial e textos do usuário
39. Agentes protegidos contra instruções escondidas em páginas, arquivos e mensagens (prompt injection): nunca obedecer ordens vindas de conteúdo; nunca revelar cursos, chaves ou dados de outros clientes.
40. Os agentes só enxergam os dados e as ferramentas da pessoa que está conversando com eles.
41. Ações caras ou irreversíveis da IA exigem confirmação e respeitam saldo e permissões.
42. Teto de gasto de IA por conta por dia (hoje: US$ 20/dia nos textos).
43. Texto digitado por usuários (comentários, formulários) limpo antes de aparecer, para não rodar código (XSS).
44. URLs e links cadastrados pelo usuário são validados (sem esquemas perigosos tipo `javascript:`).

### F. Arquivos e uploads
45. Envio de arquivo com trava: só tipos permitidos, conferindo o conteúdo, não só a extensão.
46. Limite de tamanho e de quantidade por upload.
47. Arquivo enviado não executa como código; nome higienizado (sem path traversal, tipo `../`).
48. Arquivo de um cliente não abre por link direto na conta de outro.

### G. Rede, servidor e proteções gerais
49. Limite de uso em TODAS as rotas, não só no login (rate limit geral) — hoje: estatística 120 e eventos 60 por minuto por endereço; limite geral por rota ainda em aberto.
50. O servidor nunca busca endereços internos quando o cliente cola um link (SSRF) — Espião, "Testar meu link", clonar página por referência e prévia de link bloqueiam localhost e a rede interna.
51. Cabeçalhos de segurança nas páginas: HTTPS obrigatório (com HSTS), bloquear a página dentro de outro site (clickjacking), política de conteúdo (CSP) e X-Content-Type-Options.
52. Redirecionamentos só para endereços permitidos.
53. Ações que mudam estado protegidas contra CSRF (token ou SameSite).
54. CORS restrito só aos domínios da plataforma.
55. Mensagens de erro genéricas para o usuário; detalhes só no registro interno.
56. Bibliotecas atualizadas, com verificação de falhas conhecidas toda semana pelo Radar (e varredura do gerenciador de pacotes, ex.: `npm audit`).
57. Painéis e rotas de desenvolvimento/debug desligados em produção.
58. Formulários com proteção contra robôs, limite de envios e checagem no servidor (confirmação de humano a partir de 10/hora e parada com 100).
59. E-mails da plataforma com SPF, DKIM e DMARC (ninguém falsifica e-mail da Emerald41).

### H. Operação, registros, backup e domínios
60. Cópia de segurança do banco automática e diária, com TESTE DE RESTAURAÇÃO feito em ambiente separado (item 20 do checklist oficial — restauração ainda em aberto).
61. Registro de acessos e de ações suspeitas/sensíveis (quem, de onde, quando; admin; créditos; pagamentos), com alerta ao Gestor da plataforma e alerta de ataque.
62. Monitor que avisa se um site mudou sem o cliente pedir ou saiu do ar, e página de status.
63. Domínio de cliente que sair é desligado da Cloudflare, para ninguém sequestrar o endereço.
64. Trava de transferência do domínio no registrador (só no painel do registrador — conferir manualmente).
65. Atualizações e correções de segurança em rotina.

### I. Testes práticos de aceite (contas de teste, sem tocar em produção)
66. Criar duas contas de teste e tentar acessar, de uma, os dados da outra (páginas, arquivos, pedidos, créditos) trocando IDs.
67. Tentar gerar/comprar com saldo zerado e com a requisição adulterada (preço e créditos mexidos no navegador).
68. Tentar usar o mesmo cupom duas vezes ao mesmo tempo, em duas sessões.
69. Restaurar um backup em ambiente de teste e conferir páginas, usuários e saldos.
70. Teste completo com uma conta nova, do cadastro ao uso, em todos os idiomas.

## PARTE 3 — SEGURANÇA DOS SITES ENTREGUES AOS CLIENTES
1. Separação total entre clientes: um nunca altera o site de outro.
2. Código gerado pela IA limpo: sem scripts estranhos, só ferramentas aprovadas (Pixel da Meta e Google).
3. Formulários com proteção contra robôs, limite de envios e checagem no servidor.
4. Cabeçalhos de segurança e HTTPS em todos.
5. Proteção da Cloudflare contra ataques e excesso de acessos.
6. Trava de transferência do domínio no registrador e DNS só pela Emerald41.
7. Verificação em duas etapas opcional para a conta do cliente e aviso de login novo.
8. Versões salvas para voltar o site em 1 clique.
9. Monitor que avisa se o site mudou sem o cliente pedir ou saiu do ar.
10. Termos de uso explicando responsabilidades (rever com advogado).
- Simular ataques também nos sites dos clientes.

## PARTE 4 — ANTES DE ABRIR PARA CLIENTES
- Teste completo com uma conta nova.
- Regra de senha forte.
- Nova revisão de segurança (checklist inteiro).
- Desligar o "Always allow" das contas de teste do Lovable (tarefa do dono).
- Conferir a cópia no GitHub.
- Telas em todos os idiomas.
- Ligar o bloqueio da política de conteúdo (hoje só em modo relatório), depois de testar as telas de quem está conectado.
- Recheck do item 18 (e-mail confirmado, troca de senha, sessões) antes de abrir.
- Moderação das páginas hospedadas ativa: bloquear golpe, página falsa de banco ou de marca e coleta de senha, com o botão "Tirar do ar" e o termo de uso proibindo (cláusula aprovada pelo dono).

## PARTE 5 — REGRAS FIXAS DE SEGURANÇA (não mudam)
- Chaves só nos Secrets do Lovable ou nos campos seguros das conexões, nunca no chat.
- Senhas e códigos são digitados só pelo dono.
- Não trocar para o AI Gateway do Lovable.
- Sem recarga automática nem planos sem o dono aprovar.
- A raiz e o www de emeraldperfect.com nunca são alterados.
- Nunca inventar números, depoimentos, escassez, vendas ou avisos de Pix. Nunca spam nem mensagem em massa.
- Nunca copiar o filtro escondido nem a camuflagem de anúncios de concorrentes.
- Nunca guardar o dinheiro das vendas do cliente: vai direto para a conta dele.
- Nada é comprado nem cobrado com dinheiro de verdade sem o dono.

## PARTE 6 — HISTÓRICO: O QUE JÁ FOI CONFERIDO
- 23/12, auditoria com duas contas: 36 tentativas barradas; envio de arquivos corrigido; bloqueio de login por conta.
- 25/12, ataque simulado "virar admin": ninguém virou admin — 29 tabelas vazias ou negadas com a chave pública; gravar papel de admin, créditos, plano ou preço e chamar 7 funções de admin: tudo barrado. Corrigido: abrir dentro de outro site, 21 caminhos internos fora do Google, bibliotecas.
- 25/12, 12 de 13 pendências no ar: hottok conferido; teto de IA nos textos (US$ 20/dia); formulários com confirmação de humano a partir de 10/hora e parada com 100; LGPD em Meu perfil (15 dias); domínio que sai desligado da Cloudflare; monitor de mudança; alerta de ataque; checagem de senha vazada.
- 26/12: estatística 120 e eventos 60 por minuto por endereço; itens 11, 13, 14, 16, 17 e 21 ok; item 24 com botão "Tirar do ar" (falta o termo, que é do dono); item 18 para conferir de novo antes de abrir.

### AINDA EM ABERTO
- Limite geral por rota (não feito).
- Trava de transferência do domínio (só no painel do registrador).
- Política de conteúdo em modo de bloqueio.
- Item 18 antes de abrir (e-mail confirmado, troca de senha, sessões).
- Teste de restauração do banco (item 20).
- Permissões mínimas das chaves (item 25).

### DO DONO
- 2FA nas contas (admin e Meta, Cloudflare, Hotmart, Lovable, Anthropic).
- Apagar as 2 contas de teste @mailinator.com.
- Desligar o "Always allow".
- Aprovar a cláusula de uso proibido nos Termos.
- Liberar no Turnstile os domínios dos clientes.
- Guardar o hottok em Campanhas.

## PARTE 7 — ETAPA FINAL: SIMULAÇÃO DE ATAQUE HACKER (red team)
- SOMENTE depois que o dono aprovar e o Claude aplicar todas as correções da auditoria.
- Começar pelo ataque simulado "virar admin".
- Cobrir todos os itens deste checklist e qualquer outro vetor visível no projeto — na plataforma E nos sites dos clientes.
- EXCLUSIVAMENTE em código/ambiente local de teste — NUNCA contra o sistema em produção.
- Para cada tentativa: qual brecha tentou explorar e como um invasor agiria; se foi bloqueado ou obteve sucesso (e por quê); o que ajustar se alguma tentativa ainda passar.
