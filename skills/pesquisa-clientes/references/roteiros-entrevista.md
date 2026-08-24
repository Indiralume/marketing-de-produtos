# Roteiros de entrevista e guia de análise de voz do cliente

Três instrumentos prontos para a skill `pesquisa-clientes`. Adapte os colchetes ao produto, mas preserve a lógica das perguntas: elas pedem comportamento passado e história real, nunca opinião sobre hipóteses. Grave sempre com permissão explícita e avise que trechos anônimos podem ser usados internamente.

Regras de condução válidas para os três instrumentos:

- Ouça 80% do tempo. Silêncio de 3-4 segundos após uma resposta costuma render a parte mais honesta.
- Aprofunde com "por quê?", "me conta mais sobre isso" e "me dá um exemplo concreto".
- Não venda, não defenda o produto, não corrija o entrevistado. Percepção "errada" é dado, não erro.
- Anote frases textuais entre aspas na hora — a transcrição ajuda, mas o destaque em tempo real captura o que soou forte.

---

## (a) Entrevista de descoberta / JTBD com cliente atual

**Duração:** 40-45 min · **Quem:** clientes que compraram há menos de 6 meses (memória fresca da decisão) ou usuários intensos.

### Abertura (3 min)

- Agradeça, explique o objetivo ("entender sua história com [problema], não avaliar o produto"), peça permissão para gravar.
- "Para começar: qual é o seu papel e como é um dia típico seu?"

### A primeira faísca (8 min)

- "Volte ao momento em que você pensou pela primeira vez 'preciso resolver [problema]'. O que estava acontecendo?"
- "Como vocês lidavam com isso antes? Por que isso deixou de funcionar?"
- "O que aconteceria se vocês simplesmente não fizessem nada?"
- "Teve algum episódio específico — uma gota d'água — que transformou o incômodo em prioridade?"

### A busca (8 min)

- "O que você tentou primeiro? Como foi?"
- "Como você descobriu as opções que existiam? Onde pesquisou, com quem falou?"
- "Quais alternativas você considerou seriamente, incluindo continuar como estava?"
- "Como você descreveria para um colega o que cada opção fazia de diferente?"

### A decisão (8 min)

- "O que fez vocês escolherem [produto] no fim das contas?"
- "O que quase fez você escolher outra coisa?"
- "Quem mais participou da decisão? O que importava para cada pessoa?"
- "Qual era o seu maior receio ao assinar?"

### O progresso (8 min)

- "O que mudou no seu dia a dia desde então? Me dá um exemplo da semana passada."
- "Se [produto] sumisse amanhã, o que você perderia primeiro?"
- "O que você esperava que acontecesse e ainda não aconteceu?"
- "Complete a frase com suas palavras: 'quando [situação], eu quero..., para...'." (Se soar artificial, extraia o job statement da história em vez de forçar a frase.)

### Fechamento (3 min)

- "Que pergunta importante eu deixei de fazer?"
- "Posso te procurar de novo se surgir dúvida na análise?" — e agradeça.

---

## (b) Entrevista com prospect / não-cliente

**Duração:** 30-40 min · **Quem:** prospects em avaliação, deals que esfriaram, ou pessoas do ICP que nunca avaliaram o produto. Para deals formalmente perdidos, prefira o processo da skill `ganho-perda`.

**Cuidado extra:** o entrevistado pode presumir que a conversa é venda disfarçada. Deixe claro logo no início: "não vou te apresentar o produto nem fazer follow-up comercial; quero entender como você lida com [problema] hoje". E cumpra.

### Abertura (3 min)

- Objetivo, permissão de gravação, reforço de que não é conversa de vendas.
- "Qual é o seu papel e o que ocupa a maior parte da sua semana?"

### O problema hoje (10 min)

- "Como vocês lidam com [área do problema] atualmente? Me descreve o processo de ponta a ponta."
- "O que nesse processo mais consome tempo ou gera retrabalho?"
- "Da última vez que isso deu errado, o que aconteceu? Qual foi o custo real?"
- "Numa escala honesta: isso é uma dor que arde todo dia ou um incômodo tolerável? Por quê?"

### Soluções e alternativas (8 min)

- "Vocês já tentaram resolver isso de outra forma — ferramenta, processo, contratação? Como foi?"
- "O que precisaria acontecer para esse tema virar prioridade com orçamento?"
- "Quando você pesquisa soluções nessa área, onde procura e em quem confia?"

### Percepções da categoria (8 min)

- "Que soluções você conhece nesse espaço, nem que seja de ouvir falar?"
- (Se conhecer o produto:) "O que você entende que [produto] faz? Como o descreveria para um colega?" — registre textualmente; o desalinhamento entre essa resposta e a mensagem oficial é ouro para `posicionamento-mensagem`.
- "O que te deixaria desconfiado ao avaliar um fornecedor nessa categoria?"
- (Se avaliou e não avançou:) "O que faltou para avançar? O que a opção escolhida — ou o status quo — te deu que as outras não deram?"

### Fechamento (3 min)

- "Se você pudesse mudar uma única coisa nesse processo amanhã, qual seria?"
- Agradeça e ofereça compartilhar um resumo dos aprendizados agregados, se fizer sentido.

---

## (c) Guia de análise de reviews e tickets

**Fontes típicas:** reviews públicos (G2 e similares para B2B; App Store e Google Play para apps; Reclame AQUI e avaliações do Google quando aplicável), tickets de suporte, respostas abertas de NPS/CSAT, transcrições de vendas, comunidade. Inclua também reviews dos concorrentes — as reclamações sobre eles indicam onde vocês podem atacar.

### Passo 1 — Montar o corpus

- Janela: últimos 3-6 meses (mais que isso dilui tendências recentes).
- Exporte para uma base única com colunas: fonte, data, segmento do cliente (se conhecido), texto, nota (se houver).
- Registre o tamanho do corpus por fonte — porcentagens sem denominador não sustentam conclusão.

### Passo 2 — Etiquetar

Aplique 1-3 etiquetas por trecho, usando uma taxonomia curta e estável. Ponto de partida sugerido:

| Etiqueta | O que captura |
|---|---|
| dor | problema que o cliente descreve |
| resultado | ganho ou progresso relatado |
| objeção | motivo de hesitação ou desistência |
| pedido | funcionalidade ou integração solicitada |
| concorrente | comparação espontânea com alternativa |
| onboarding | experiência de começo de uso |
| suporte | experiência com atendimento |
| preço | percepção de custo e valor |

Marque também o sentimento (positivo / neutro / negativo). Se uma etiqueta acumular mais de ~30% dos trechos, ela está larga demais — divida.

### Passo 3 — Quantificar e ler tendências

- Conte menções por etiqueta e por sentimento; compare com o período anterior, se houver base.
- Cruze com segmento: uma dor concentrada no ICP pesa mais que uma dor difusa.
- Distinga frequência de intensidade: dez menções mornas valem menos que três relatos de quase-cancelamento.

### Passo 4 — Extrair linguagem verbatim

- Selecione 15-30 citações que descrevam dor, resultado e comparações **nas palavras do cliente**.
- Copie textualmente, com fonte e data. Não edite nem "melhore" — parafrasear destrói o valor e beira a invenção.
- Anote padrões de vocabulário: que palavras eles usam para o problema? Que termos internos da empresa eles **não** usam? Essa diferença deve reorientar o copy.

### Passo 5 — Sintetizar

Estruture o achado em: top 5 temas (com contagem e sentimento), citações representativas por tema, contradições com as suposições internas, e 3-5 ações recomendadas com dono sugerido. Tudo que vier de amostra pequena ou fonte única, sinalize como "A validar" — reviews públicos sobre-representam extremos de satisfação e frustração, e tickets sobre-representam problemas; nenhuma fonte isolada representa a base inteira.
