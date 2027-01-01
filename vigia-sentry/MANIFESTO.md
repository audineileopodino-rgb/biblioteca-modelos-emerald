# Manifesto do pacote — Vigia de bugs da Emerald41

Repositório: audineileopodino-rgb/biblioteca-modelos-emerald
Pasta: vigia-sentry/
Enviado em: 01 jan 2027, após aprovação do dono (com a regra da agenda de hora em hora definida por ele).

## Arquivos (4)

1. `ESPECIFICACAO.md` — especificação numerada do vigia (8 seções).
2. `FICHA-TREINAMENTO-IA.md` — ficha de treinamento do vigia (rotina horária, resolução de chamados, limites).
3. `PROMPT-PARA-O-CLAUDE.md` — prompt de implantação pro Claude.
4. `MANIFESTO.md` — este arquivo.

## Decisões do dono neste pacote

- Caixa de entrada dos bugs: issues no GitHub do projeto, abertas automaticamente a partir dos alertas do Sentry.
- Agenda: o Claude verifica a caixa **de hora em hora**; sem chamado, silêncio; com chamado, resolve até deixar a correção pronta e testada.
- Publicação de correção: **só com o "sim" do dono** — correção 100% automática no ar está fora do desenho.
- Erro grave avisa o dono na hora pelos alertas do Sentry, em paralelo.
