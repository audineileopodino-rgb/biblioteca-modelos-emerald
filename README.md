# Biblioteca de Modelos — Emerald Agency (130 modelos)

Pacote para implantar em outro sistema (Fábrica de modelos / galeria).
Cada modelo é um site completo, claro e luminoso, rolável (2–3 páginas de
conteúdo), com movimento ao rolar, menu no topo + botão, capa grande,
serviços, galeria, sobre, depoimentos, preço, perguntas frequentes e
contato/rodapé. **Nenhum link externo**: fontes do sistema, foto local,
âncoras internas — abre offline, direto do arquivo.

## Estrutura

```
biblioteca-modelos-emerald-agency/
  README.md          este arquivo
  lista-geral.csv    número, nome, nicho, páginas e pasta de cada modelo
  lista-geral.md     a mesma lista, para leitura
  modelos.json       manifesto dos 130 (para importar no sistema)
  modelos/
    001-capa-de-ouro--livro-e-book/
      index.html     página pronta
      style.css      visual (cor em --cor_principal)
      dados.json     valores dos campos variáveis
      foto-capa.webp foto do nicho
    ... (130 pastas, numeradas 001–130)
```

## Campos variáveis — mesmos nomes em todos os modelos

| Campo | Onde está marcado |
|---|---|
| `nome_negocio` | `data-field="nome_negocio"` no HTML + chave no `dados.json` |
| `titulo` | `data-field="titulo"` + `dados.json` |
| `subtitulo` | `data-field="subtitulo"` + `dados.json` |
| `preco` | `data-field="preco"` + `dados.json` |
| `texto_botao` | `data-field="texto_botao"` + `dados.json` |
| `cor_principal` | variável `--cor_principal` no topo do `style.css` + `dados.json` |
| `foto_capa` | arquivo `foto-capa.webp` (`data-field="foto_capa"` nas imagens) |
| `servicos` | seção `data-field="servicos"` (lista título+texto no `dados.json`) |
| `depoimentos` | seção `data-field="depoimentos"` (lista texto+autor) |
| `perguntas` | seção `data-field="perguntas"` (lista pergunta+resposta) |
| `contato` | seção `data-field="contato"` (texto, botão e WhatsApp no `dados.json`) |

Para preencher um modelo com os dados do cliente: troque os textos marcados
com `data-field`, a variável `--cor_principal` e o arquivo `foto-capa.webp`
— ou leia o `dados.json` da pasta e gere a página a partir dele. Os valores
que vêm no pacote são os exemplos aprovados de cada nicho (textos e fotos
ilustrativos, rotulados na página).

## Regras da casa

- Marca Emerald Agency; nunca mostrar qual modelo de IA trabalha por trás.
- Prévia ao vivo (desktop e celular) antes de gastar crédito; custo em
  créditos mostrado antes de gerar; preço único consistente em toda a
  página; nenhum placeholder publicado; régua mínima de qualidade 85.
