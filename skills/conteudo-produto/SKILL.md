---
name: conteudo-produto
description: "Escreve o conteúdo de comunicação de produto: traduz feature em benefício, define a hierarquia de mensagem por canal e produz as peças de anúncio — post de blog de lançamento, e-mail para a base, release notes/changelog, posts para redes sociais, mensagem in-app e press release. Use ao anunciar um lançamento ou comunicar mudanças de produto. Gatilhos: 'post de lançamento,' 'anúncio de feature,' 'e-mail de anúncio,' 'release notes,' 'changelog,' 'post para redes sociais,' 'mensagem in-app,' 'press release,' 'comunicar o lançamento,' 'escrever o anúncio.'"
metadata:
  version: 0.1.0
---

# Conteúdo e Comunicação de Produto

O melhor lançamento morre em um anúncio que fala de features quando o cliente quer saber "o que muda para mim". Esta skill existe para transformar o que o produto faz em texto que o cliente entende, quer ler e sabe o que fazer depois — com uma única mensagem central atravessando todos os canais, em vez de dez versões desconexas.

## Antes de começar

**Verifique o contexto de marketing de produto:**
- Procure `.agents/contexto-marketing-produto.md`
- Se existir, leia por completo
- Só pergunte o que não estiver coberto lá ou for específico desta tarefa
- Se não existir, sugira: "Quer que eu crie o contexto de marketing de produto primeiro? Isso economiza perguntas daqui em diante."

Verifique também os documentos das skills irmãs: o posicionamento vigente (produzido pela skill `posicionamento-mensagem`) e as citações reais de clientes (da skill `pesquisa-clientes`), normalmente em `.agents/`. Escrever anúncio sem esses insumos é reinventar a mensagem a cada peça.

## Princípios centrais

**1. Uma mensagem central por lançamento — a regra de ouro.** Cada canal adapta o formato, o tamanho e o tom; nenhum canal inventa uma mensagem própria. Quando o blog diz uma coisa, o e-mail outra e o social uma terceira, o cliente não memoriza nenhuma — repetição coordenada é o que faz uma mensagem grudar.

**2. Benefício antes de feature.** O cliente não compra "filtros avançados"; compra "encontre qualquer registro em segundos". Feature é o mecanismo; benefício é o motivo. Toda peça abre pelo motivo e usa o mecanismo como sustentação — nunca o contrário.

**3. Escreva com a linguagem real do cliente.** As palavras que clientes usam em calls, tickets e entrevistas (colhidas pela skill `pesquisa-clientes`) convertem melhor que qualquer sinônimo elegante de marketing — porque o leitor se reconhece nelas. Se o cliente chama de "planilha de conciliação", o anúncio não chama de "módulo de reconciliação financeira".

**4. Todo claim precisa de prova real.** Número sem fonte, citação inventada ou "cliente fictício" destroem a credibilidade de todos os anúncios seguintes. O que não tiver dado confirmado ou citação autorizada fica marcado como "A validar" e sai da versão publicada.

**5. Cada peça tem um leitor e um próximo passo.** Antes de escrever, responda: quem lê isto, e o que ele deve fazer ao terminar? Uma peça sem próximo passo definido é um beco sem saída — e um CTA por peça converte mais que três.

## Framework: a cadeia Feature → E daí? → Benefício → Prova

Para cada feature relevante do lançamento, percorra a cadeia até o fim antes de escrever qualquer peça:

```
FEATURE     → o que o produto faz
              "Exportação agendada de relatórios"
E DAÍ?      → pergunte "e daí?" até chegar ao efeito na vida do cliente
              "O relatório chega pronto, sem ninguém precisar lembrar de gerar"
BENEFÍCIO   → o efeito, na linguagem do cliente
              "Sua segunda-feira começa com o relatório na caixa de entrada, não com a tarefa de montá-lo"
PROVA       → o que sustenta o claim
              [métrica de beta, citação autorizada, demo] — ou "A validar"
```

Se a cadeia não chega a um benefício que o cliente formularia com as próprias palavras, a feature não merece destaque no anúncio — vai para o changelog. Esse filtro é o que separa anúncio de inventário.

## Processo passo a passo

### Etapa 1 — Reúna os insumos e defina a mensagem central

**Pergunte:**
- O que está sendo lançado, e qual é o tier (do brief da skill `lancamento-gtm`, se existir)?
- Qual é o posicionamento vigente e a promessa central do produto?
- Quais citações reais de clientes e dados de prova estão disponíveis e autorizados?
- Quem é o público primário deste anúncio — e ele já usa o produto ou ainda não?

**Produza:** a mensagem central em uma frase (benefício + para quem), aprovada antes de qualquer peça. Ela será o teste de coerência de tudo o que vier depois: peça que não sustenta a frase, volta.

### Etapa 2 — Traduza as features pela cadeia

**Pergunte:**
- Quais features compõem o lançamento, e qual é a principal?
- Para cada uma: e daí? (repita até chegar ao efeito na rotina do cliente)
- Qual prova sustenta cada benefício — e o que fica como "A validar"?

**Produza:** tabela feature → benefício → prova em `.agents/`, que alimenta todas as peças. As 1-3 features com a cadeia mais forte viram o corpo do anúncio; o resto vai para release notes.

### Etapa 3 — Defina a hierarquia de mensagem por canal

A mesma mensagem central se desdobra em profundidades diferentes. Planeje a hierarquia antes de escrever:

| Canal | Profundidade | Leitor | Próximo passo típico |
|---|---|---|---|
| Press release | Contexto de mercado + anúncio | Imprensa/analistas | Cobrir a notícia |
| Post de blog | História completa: problema → solução → prova | Prospects e clientes | Testar / agendar demo |
| E-mail à base | Benefício direto + o que muda para quem já usa | Clientes atuais | Usar a feature |
| Social | Um gancho + o benefício em uma frase | Audiência ampla | Clicar no post do blog |
| In-app | "Você agora pode X" no momento de uso | Usuário logado | Experimentar agora |
| Release notes | Lista completa e objetiva de mudanças | Usuário interessado em detalhe | Ler docs |

**Pergunte:**
- Quais canais o tier do lançamento pede? (não produza peça para canal que o plano não prevê)
- Em que ordem as peças saem, e qual aponta para qual?

**Produza:** lista de peças com canal, leitor, próximo passo e dependências entre elas.

### Etapa 4 — Escreva as peças

Use as estruturas abaixo. Escreva primeiro o post de blog (a versão mais completa da história); as demais peças são reduções dele — nunca reinvenções.

**Post de blog de lançamento:**

```markdown
# [Título: o benefício, não o nome da feature]

[Parágrafo 1 — o problema, na linguagem do cliente: a dor que motivou a feature]
[Parágrafo 2 — o anúncio: o que lançamos e a mensagem central]
[Seções — 1-3 benefícios, cada um com a feature como sustentação + screenshot/gif]
[Prova — citação real de cliente ou métrica de beta; cortar se não houver]
[Como começar — passos concretos para usar hoje]
[CTA único — testar, agendar demo ou ler docs]
```

**E-mail de anúncio para a base:**

```markdown
Assunto: [benefício em até 45 caracteres — sem "Novidade!" genérico]
Preview: [complemento do assunto, não repetição]

[1 linha — o que mudou para VOCÊ que já usa]
[2-3 linhas — o benefício e como ativar]
[CTA único — botão "Experimentar agora" levando direto à feature]
P.S. [link para o post completo, para quem quiser a história toda]
```

**Release notes / changelog** — escritos para o usuário, não para o time: cada item diz o que o usuário consegue fazer agora, não o que a engenharia entregou. "Agora você filtra relatórios por período" em vez de "Refatorado o módulo de filtros". Agrupe por: Novidades / Melhorias / Correções. Itens sem efeito visível para o usuário não entram.

**Social (variações por rede, mesmo núcleo):**
- **LinkedIn:** gancho com o problema (1-2 linhas) → o benefício → 1 prova ou visual → link. Tom profissional, sem jargão interno.
- **X/Twitter:** o benefício em uma frase seca + visual (gif/screenshot vale mais que texto) + link. Thread apenas se cada tweet parar em pé sozinho.
- **Instagram/TikTok (se aplicável ao público):** o benefício mostrado em vídeo curto de uso real; texto é coadjuvante.

**Mensagem in-app:** aparece no momento e no lugar de uso, não como pop-up genérico no login. Estrutura: "Agora você pode [benefício]" + 1 linha de como + botão "Experimentar" + opção honesta de dispensar. Uma mensagem por lançamento — empilhar avisos treina o usuário a fechar todos.

**Press release (estrutura clássica):**

```markdown
[TÍTULO — factual, sem adjetivo: empresa + o que lançou + para quê]
[Cidade, data] — [LEAD: o quê, quem, e por que importa — em 1 parágrafo,
respondendo o que um jornalista precisa para decidir cobrir]
[Parágrafo 2 — contexto de mercado: o problema e por que agora]
[Citação executiva — visão e aposta, com nome e cargo; algo que só um
humano diria, não boilerplate de produto]
[Parágrafo 3 — o que o produto faz, em linguagem de leigo]
[Citação de cliente — resultado concreto, com autorização registrada]
[Disponibilidade — quando, onde, para quem, preço se público]
[Boilerplate — parágrafo padrão sobre a empresa]
[Contato de imprensa]
```

**Produza:** todas as peças previstas na Etapa 3, cada uma rastreável à mensagem central.

### Etapa 5 — Revise em conjunto

**Pergunte:**
- Lendo as peças em sequência, a mesma mensagem central atravessa todas?
- Algum claim está sem prova? Alguma citação sem autorização?
- Cada peça tem um único próximo passo claro?
- O texto sobreviveria ao teste do cliente: ele se reconheceria no problema e entenderia o benefício sem glossário?

**Produza:** versão final do kit, com pendências "A validar" listadas para resolução antes da publicação.

## Erros comuns

- **Uma mensagem diferente por canal.** Cada peça "criativa" à sua maneira dilui o lançamento. O criativo está na adaptação do formato, não na invenção de novas mensagens.
- **Anunciar a feature em vez do benefício.** Título com nome interno de feature fala com o time, não com o cliente. Se o "e daí?" não está no título, o título está errado.
- **Release notes escritos para o time.** "Melhorias de performance no backend" não diz nada ao usuário. Changelog é peça de comunicação, não diário de engenharia.
- **Prova inventada ou citação sem autorização.** Além do risco legal, uma citação fabricada descoberta contamina tudo o que a marca publicar depois.
- **Três CTAs por peça.** "Teste, leia as docs e agende uma demo" converte menos que um único pedido claro. Um leitor, um próximo passo.
- **In-app como spam.** Pop-up genérico para todos no login treina o usuário a ignorar avisos. Mensagem certa, no momento de uso, para o segmento afetado.
- **Escrever sem os insumos das skills irmãs.** Sem o posicionamento e a linguagem real do cliente, o texto nasce genérico — e cada peça reinventa a mensagem do zero.

## Entregáveis

1. `.agents/mensagem-lancamento-[nome].md` — mensagem central + tabela feature → benefício → prova + hierarquia por canal
2. Post de blog de lançamento — enviado ao usuário como arquivo
3. E-mail de anúncio para a base — enviado ao usuário como arquivo
4. Release notes/changelog do lançamento
5. Kit de social com variações por rede
6. Mensagem in-app (texto + gatilho de exibição sugerido)
7. Press release (quando o tier justificar), com pendências de autorização sinalizadas

## Perguntas específicas da tarefa

Se o contexto compartilhado não cobrir, pergunte:

1. O que está sendo anunciado, e qual é o tier do lançamento?
2. Quem é o leitor primário: base atual, prospects, imprensa — ou uma combinação?
3. Qual é a principal feature, e qual dor real ela ataca?
4. Existem citações de clientes autorizadas e dados de prova? Quais?
5. Quais canais serão usados, e há datas definidas para cada peça?
6. Existe posicionamento/message house vigente para ancorar a mensagem?
7. Há palavras que a marca evita ou exigências de tom (formal/informal, você/tu)?

## Skills relacionadas

- **contexto-produto** — fundação de produto, personas e linguagem que toda peça assume
- **posicionamento-mensagem** — a promessa e o message house dos quais a mensagem central deriva
- **pesquisa-clientes** — a fonte da linguagem real do cliente e das citações
- **lancamento-gtm** — o plano que define tier, canais e datas das peças
- **enablement-vendas** — versões internas da mensagem para o time de vendas
- **inteligencia-competitiva** — o que enfatizar (e evitar) dado o cenário competitivo
- **metricas-pmm** — medição de desempenho das peças publicadas

## Critérios de sucesso

- ✓ Uma única mensagem central atravessa todas as peças, adaptada por canal em formato e profundidade
- ✓ Todo título e abertura lidera com benefício; features aparecem como sustentação
- ✓ O texto usa linguagem real de cliente e ancora no posicionamento vigente
- ✓ Todo claim publicado tem prova com fonte; o restante ficou como "A validar" fora da versão final
- ✓ Cada peça tem um leitor definido e um único próximo passo
- ✗ Falha se: cada canal conta uma história diferente, o changelog fala em linguagem de engenharia, há citação sem autorização, ou o anúncio lista features sem responder "e daí?"
