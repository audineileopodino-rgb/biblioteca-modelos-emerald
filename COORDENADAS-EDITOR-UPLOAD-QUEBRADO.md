# Coordenadas — URGENTE: upload de vídeo do Editor não funciona (confirmado em 30 dez 2026)

> Arquivo completo no GitHub: repositório `audineileopodino-rgb/biblioteca-modelos-emerald`. Quem implementa é o **Claude**. A Muse vai retestar com arquivo real depois da correção.

## Relato do dono (30 dez 2026, 10:10, com fotos)
No editor de vídeos, projeto "edição teste": ele clicou em **"Enviar vídeos, fotos ou músicas"**, escolheu um vídeo MP4 do computador ("video clone"), clicou em **Abrir** — e **nada acontece**: o vídeo não entra, a Mídia continua "Nenhum arquivo neste projeto ainda" e a linha do tempo fica vazia.

## Confirmação da Muse (teste funcional real, 30 dez 2026, 10:11–10:13)
Reproduzido exatamente: arquivo MP4 de teste (4,2 MB) anexado ao controle de envio **duas vezes** — em nenhuma apareceu barra de progresso, miniatura, nome do arquivo, erro ou qualquer aviso. Mídia seguiu vazia, linha do tempo em 0:00.0, e o carimbo "Salvo na nuvem" não mudou. Após recarregar a página, nada persistiu. **O arquivo chega ao controle, mas o editor não inicia/processa o envio.**

## O que corrigir
1. O botão "Enviar vídeos, fotos ou músicas" tem que completar o fluxo: selecionar o arquivo → mostrar progresso → o arquivo aparece na aba **Mídia** → pode ser posto na linha do tempo ("Pôr na linha do tempo") → fica **salvo na nuvem** (persiste ao recarregar).
2. Vale para todos os tipos prometidos na tela: vídeo (mp4, mov, webm), foto (jpg, png, webp) e música (mp3, wav, m4a), até 500 MB cada.
3. Se o envio falhar por qualquer motivo, mostrar **mensagem de erro visível** explicando o porquê — nunca silêncio.
4. Arrastar o arquivo para a área do botão também tem que funcionar (a tela promete: "Arraste para uma trilha ou toque em Pôr na linha do tempo").

## Teste de aceite (a Muse vai repetir)
Abrir o editor → enviar um MP4 real pelo botão → o arquivo aparece na Mídia com miniatura → pôr na linha do tempo → a prévia mostra o vídeo → recarregar a página → o arquivo continua lá.
