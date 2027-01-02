# Implantar a Galeria de Aplicativos Prontos (Emerald41)

**ORDEM DE EXECUÇÃO (instrução do dono, 01 jan 2027): NÃO comece
este trabalho agora. A Galeria de Aplicativos Prontos só entra
DEPOIS que você terminar as três auditorias e correções que o dono
já te passou e que estão em andamento. Enquanto elas não estiverem
concluídas e entregues, este pacote fica guardado — não implante
nada dele, nem parcial. Quando as três estiverem prontas, aí sim
comece pelo passo 1 abaixo e siga a ESPECIFICACAO.md.**

Os arquivos completos estão no GitHub, na pasta
**galeria-aplicativos-prontos**: `ESPECIFICACAO.md`,
`FICHA-TREINAMENTO-IA.md`, este prompt, `MANIFESTO.md`, a pasta
`apps/` com os 21 aplicativos e a pasta `fotos/`.

O que fazer:

1. **Cada aplicativo vai MONTADO e completo**: em `apps/app-01…` até
   `apps/app-21…` está o ZIP original do sistema (todas as telas e
   botões, pelos nomes reais da ESPECIFICACAO.md) e a `FICHA-DO-APP.md`
   do app. **Não reconstrua telas do zero** — o seu trabalho é **só a
   configuração**.
2. **Ligar cada aplicativo ao motor único da plataforma**:
   - IA da plataforma (Claude por trás) onde a especificação indicar —
     onde o original diz Groq/OpenAI, na Emerald41 é o motor da casa,
     e o cliente nunca vê nome de modelo;
   - conector de WhatsApp da plataforma onde o original cita UaZapi
     ou "abrir o WhatsApp";
   - banco de dados da plataforma no lugar do armazenamento no
     navegador das cópias;
   - créditos da plataforma para compra e consumo;
   - integrações citadas na ficha de cada app (Apify, Google Agenda,
     HubSpot, Brevo, Resend, Asaas, Shopify, ClickUp, planilha) como
     integrações da plataforma.
3. **Implantar a galeria como acréscimo**: botão "Galeria de
   aplicativos prontos" na área Aplicativos, abrindo tela separada,
   seguindo o protótipo aprovado (Space
   `aplicativos-galeria-de-prontos-prototipo-emerald41`). **Não mexa
   no criador nem no motor atual de Aplicativos** — "construir um
   novo" continua abrindo a tela que já existe. Não misturar com a
   Biblioteca de Modelos nem com Mini Apps.
4. **4 idiomas** (pt-BR, en-US, es, it) na galeria e nos apps.
5. **Publicar e testar de verdade**: para cada app, execute o fluxo
   inteiro como cliente (instalar pela galeria, configurar, usar a
   função principal até o resultado final), em desktop e celular, e
   **relate o resultado app por app** — o que ligou, o que testou e o
   que ficou pendente. Botão abrindo não conta como teste.

Qualquer dúvida de escopo: vale a ESPECIFICACAO.md deste pacote, sem
adivinhar telas ou botões.
