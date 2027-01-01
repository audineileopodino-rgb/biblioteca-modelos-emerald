# Manifesto do pacote — Vigia de bugs da Emerald41

Repositório: audineileopodino-rgb/biblioteca-modelos-emerald
Pasta: vigia-sentry/
Enviado em: 01 jan 2027, após aprovação do dono.
Atualizado em: 01 jan 2027 com as duas correções do dono (publicação de restauração com relatório; retomada a cada minuto).

## Arquivos (4)

1. `ESPECIFICACAO.md` — especificação numerada do vigia (8 seções).
2. `FICHA-TREINAMENTO-IA.md` — ficha de treinamento do vigia (rotina horária, retomada, resolução de chamados, limites).
3. `PROMPT-PARA-O-CLAUDE.md` — prompt de implantação pro Claude (versão corrigida).
4. `MANIFESTO.md` — este arquivo.

## Decisões do dono neste pacote

- Caixa de entrada dos bugs: issues no GitHub do projeto, abertas automaticamente a partir dos alertas do Sentry.
- Agenda: o Claude faz a ronda na caixa **de hora em hora**; sem chamado, silêncio; com chamado, resolve até o fim.
- **Mecanismo da agenda:** a mesma regra que o Claude já roda dentro dele por ordem do dono (parou de trabalhar, um minuto depois ele volta — ele trabalha sem parar com essa regra). O vigia só acrescenta nessa agenda a ronda horária no GitHub e aplica a retomada de um minuto dentro das correções. Nada de mecanismo novo.
- **Retomada a cada minuto:** se o Claude parar no meio de uma correção, ele volta sozinho a cada minuto e só para quando terminar e publicar (ou deixar pronto esperando aprovação, se for mudança). Na próxima hora, a ronda recomeça.
- **Publicação:** correção que só **restaura** o que já funcionava → o Claude publica sozinho e entrega um **relatório do que fez**. Correção que **muda** alguma coisa (comportamento, tela, preço, regra, pagamento, saldo, dados, segurança) → só publica com o "sim" do dono. Na dúvida, é mudança.
- Erro grave avisa o dono na hora pelos alertas do Sentry, em paralelo.
