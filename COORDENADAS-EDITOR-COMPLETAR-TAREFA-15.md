# Tarefa 15 — Completar o Editor de Vídeos: as funções que faltam + 4 correções

**Para:** Claude (implantação na Emerald Agency)
**De:** Audinei Leopoldino (dono) — via Muse
**Data:** 29 dez 2026
**Pré-requisito:** Editor de Vídeos já construído (página única `/editor-video`). Esta tarefa COMPLETA o que falta da `ESPEC-EDITOR-VIDEO.md` (27 funções). Conferência somente leitura feita em 29 dez 2026, ~14:38, com saldo em 10.997 créditos e nenhum gasto.

---

## 1. O que já está pronto (NÃO refazer)

Página única com prévia, linha do tempo multipista (5 trilhas, Dividir/Cortar/Copiar/Colar/Excluir, travar/silenciar, zoom), EditPilot com plano grátis e preço antes de aplicar, geração de vídeo e imagem por texto, edição por trecho/timestamp, proporções 9:16/16:9/1:1/4:5, B-Roll e Criar curtos (exigem legendas primeiro), 8 templates, legendas automáticas com estilos/tradução 4 idiomas, importar/exportar SRT/ASS/LRC, narração TTS, música gerada com ducking, gravação tela/câmera/áudio com teleprompter e filtros, roteiro e ideias com os agentes, exportação MP4 720p/1080p/4K, histórico de créditos. Preços em créditos (o equivalente em R$ entre parênteses é aceitável; dólar nunca).

## 2. As funções que FALTAM (construir, nesta ordem)

Para cada uma: onde fica na página, texto exato do botão em pt-BR, motor, custo exibido antes de aplicar e teste de aceitação. Todas seguem os padrões da especificação original: preço em créditos ANTES de aplicar, desfazer possível, falha/reprovação do Revisor devolve os créditos automaticamente, cliente nunca vê provedor nem dólar.

### 15.1 — F5: Escolha de modelo de vídeo (falta o seletor)
- **Onde:** no diálogo "Gerar vídeo" (aba Gerar IA), campo novo acima da qualidade.
- **Como:** seletor "Modelo" com as opções reais ligadas na fal.ai: Seedance, Kling, Veo e PixVerse (SEM Sora). Ao trocar o modelo, duração, resoluções e preço mudam conforme o modelo. A qualidade Econômica/Padrão/Premium continua existindo, combinada com o modelo.
- **Aceitação:** gerar (ambiente de teste) um vídeo curto com 2 modelos diferentes e o resultado/preço de cada um bater com o modelo escolhido.

### 15.2 — F8: Aprimorador de vídeo (upscale)
- **Onde:** painel "Ajustes", com um clipe de vídeo selecionado na linha do tempo; botão também na barra de ferramentas da prévia.
- **Botão:** "Melhorar qualidade". Opções: 720p → 1080p e → 4K. Mostra preço em créditos antes.
- **Motor:** upscale de vídeo da fal.ai.
- **Aceitação:** clipe 720p sai 1080p de verdade (conferir resolução do arquivo exportado), sem marca d'água.

### 15.3 — F9: Removedor de fundo de vídeo
- **Onde:** painel "Ajustes" com clipe selecionado. **Botão:** "Remover fundo". Opções ao aplicar: fundo transparente, cor sólida (seletor de cor) ou outra imagem/vídeo da biblioteca do projeto.
- **Motor:** remoção de fundo de vídeo da fal.ai.
- **Aceitação:** pessoa falando sem o cenário original, bordas limpas, resultado utilizável sobre outro fundo.

### 15.4 — F11: Correção de contato visual
- **Onde:** painel "Ajustes" com clipe de pessoa selecionado. **Botão:** "Corrigir olhar". Liga/desliga simples, preço por segundo exibido antes.
- **Motor:** correção de olhar da fal.ai.
- **Aceitação:** clipe lendo teleprompter sai olhando para a câmera, sem deformar o rosto.

### 15.5 — F15: Edição de imagem por IA
- **Onde:** aba "Gerar IA" ou painel da imagem selecionada. **Botão:** "Editar imagem com IA": campo de texto ("troque o fundo por uma praia", "remova a pessoa da direita") + aplicar.
- **Motor:** edição de imagem da fal.ai.
- **Aceitação:** a edição pedida em linguagem simples acontece na imagem selecionada.

### 15.6 — F16: Remover fundo e aprimorar imagem
- **Onde:** painel da imagem selecionada. **Botões:** "Remover fundo" (transparente ou cor) e "Melhorar imagem" (nitidez/upscale de imagem).
- **Motor:** fal.ai (remoção de fundo e upscale de imagem).
- **Aceitação:** PNG com fundo transparente correto e imagem aprimorada em resolução maior real.

### 15.7 — F21: Aprimorador de voz e removedor de ruído
- **Onde:** aba "Áudio", com clipe de áudio/voz selecionado. **Botão:** "Limpar voz": remove ruído de fundo, eco e chiado; opção "Realçar voz".
- **Motor:** aprimoramento de áudio da fal.ai (ou equivalente já contratado — nunca um provedor novo sem avisar o dono).
- **Aceitação:** gravação com ventilador/eco sai limpa, voz inteligível e natural.

### 15.8 — F23: Extrair áudio de clipes
- **Onde:** menu do clipe na linha do tempo (clique direito ou botão de opções do clipe). **Item:** "Extrair áudio" — cria uma faixa de áudio separada na trilha de áudio, editável e com volume próprio; o vídeo original fica com opção de silenciar.
- **Motor:** processamento interno da plataforma (sem provedor pago).
- **Aceitação:** áudio extraído toca sozinho, pode ser cortado/movido sem afetar o vídeo.

### 15.9 — F22 (parte que falta): Sincronização com as batidas
- **Onde:** com uma música na trilha, botão "Sincronizar cortes com a batida": detecta as batidas e oferece cortar/alinhar os clipes nas batidas (com confirmação antes de aplicar).
- **Aceitação:** cortes caem nas batidas audíveis da música.

### 15.10 — F27 (parte que falta): Nuvem e custo de exportação
- Projetos e mídias salvos na conta do cliente, acessíveis de qualquer aparelho, com indicador simples "Salvo na nuvem ✓" no topo do editor (salvamento automático já deve existir — mostrar o estado).
- No diálogo de exportação, mostrar ANTES de exportar se há custo em créditos (ou "Exportar é grátis") — nunca cobrar surpresa.

## 3. Quatro correções observadas na conferência

1. **A janela "Meus projetos" não fecha** no botão X nem no Escape — só criando ou abrindo um projeto. Corrigir: X e Escape fecham a janela e voltam ao painel.
2. **Aviso de créditos do vídeo reprovado:** no topo do editor há um aviso truncado dizendo que os créditos do vídeo reprovado "voltaram". Garantir que a regra é UMA só em toda a plataforma: vídeo reprovado pelo Revisor = créditos devolvidos automaticamente, com lançamento visível no Histórico de créditos ("Estorno — vídeo reprovado"). Se o estorno da Aurora (180 créditos, varredura de 29 dez) ainda não aconteceu, fazê-lo e registrar.
3. **Saldo piscando "0 crédito"** ao carregar o editor antes de mostrar o valor real. Corrigir: mostrar "carregando…" ou o último saldo conhecido, nunca zero falso.
4. **Tema inconsistente:** o editor aparece escuro mesmo com a aparência em "Tela clara". Respeitar o tema escolhido pelo usuário em todas as telas do editor.

## 4. Regras firmes (valem para toda a tarefa)

- Nada muda no que já funciona; cada função nova entra no lugar indicado, sem mover os botões atuais.
- Preço em créditos SEMPRE antes de aplicar; provedor e dólar nunca aparecem para o cliente.
- Tudo nos 4 idiomas (pt-BR, en-US, es, it), incluindo os botões novos.
- Função que depende de clipe selecionado precisa ser DESCOBRÍVEL: com nenhum clipe selecionado, o painel Ajustes deve listar as ferramentas disponíveis (Melhorar qualidade, Remover fundo, Corrigir olhar etc.) desabilitadas com o texto "Selecione um clipe para usar".
- Ao terminar, avisar o dono função por função (15.1 a 15.10 + correções 1 a 4), com o teste de aceitação de cada uma.

## 5. Ordem com as outras tarefas

Esta é a **Tarefa 15**. Ordem de execução combinada: 12 tarefas da varredura → 13 (escala) → 14 (central de saldos) → 15 (esta). Se o editor entrou antes na fila do Claude, esta tarefa pode ser feita logo após ele, sem esperar as outras.
