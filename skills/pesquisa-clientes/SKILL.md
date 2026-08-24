---
name: pesquisa-clientes
description: "Conduz pesquisa de clientes e análise de voz do cliente: define ICP, constrói personas baseadas em evidência, aplica Jobs-to-be-Done e minera a linguagem real do cliente para uso em copy. Use quando precisar: criar personas de comprador, definir perfil de cliente ideal, entender os jobs do cliente, analisar entrevistas, tickets, reviews ou respostas de NPS, ou validar posicionamento com dados primários. Gatilhos: 'persona,' 'ICP,' 'perfil de cliente ideal,' 'jobs-to-be-done,' 'JTBD,' 'voz do cliente,' 'entrevistar clientes,' 'analisar reviews,' 'pesquisa com clientes.'"
metadata:
  version: 0.1.0
---

# Pesquisa de Clientes

Todo o resto do trabalho de PMM — posicionamento, preço, lançamento, enablement — só é tão bom quanto o entendimento do cliente que o sustenta. Times que pulam pesquisa acabam escrevendo mensagem para um cliente imaginário, com a linguagem da própria empresa, e depois se surpreendem quando nada converte. Esta skill estrutura como coletar, analisar e documentar evidência real: quem é o cliente ideal, que progresso ele quer fazer, e com que palavras ele descreve o próprio problema.

## Antes de começar

**Verifique o contexto de marketing de produto:**
- Procure `.agents/contexto-marketing-produto.md`
- Se existir, leia por completo
- Só pergunte o que não estiver coberto lá ou for específico desta tarefa
- Se não existir, sugira: "Quer que eu crie o contexto de marketing de produto primeiro? Isso economiza perguntas daqui em diante."

## Princípios centrais

1. **Evidência antes de opinião.** Persona construída em brainstorming interno é ficção com foto de banco de imagem. Cada afirmação sobre o cliente precisa rastrear até uma fonte: entrevista, ticket, review, dado de uso. O que não tiver fonte entra como "A validar".
2. **Clientes contratam produtos para fazer um progresso.** O framework Jobs-to-be-Done revela a motivação por trás da compra — o job — que é mais estável e mais útil para mensagem do que qualquer lista de funcionalidades desejadas.
3. **Comportamento vale mais que demografia.** Cargo e tamanho de empresa ajudam a segmentar, mas o que prediz compra é comportamento: o que dispara a busca, como avaliam, quem decide, o que quase os fez desistir.
4. **Qualitativo primeiro, quantitativo depois.** Entrevistas revelam o porquê e o como; pesquisas quantitativas medem o quanto. Inverter a ordem gera surveys que perguntam as coisas erradas com precisão estatística.
5. **A linguagem do cliente é matéria-prima de copy.** As palavras exatas que clientes usam para descrever dor e resultado convertem melhor que qualquer frase de agência — por isso capturar citações verbatim é parte do método, não detalhe.

## Framework: Jobs-to-be-Done

O coração da análise é o **job statement**:

> "Quando [situação], quero [motivação], para [resultado]."

Exemplo de formato (ilustrativo): "Quando fecho o mês e a diretoria pede números, quero um relatório confiável em minutos, para não passar duas noites conferindo planilhas."

Complemente o job funcional com:
- **Jobs emocionais** — como a pessoa quer se sentir ("confiante de que o número está certo")
- **Jobs sociais** — como quer ser percebida ("vista como alguém que domina os dados")
- **Momento de troca** — o evento que fez a solução anterior deixar de servir (é aí que a compra acontece)

## Processo passo a passo

### Etapa 1 — Definir a pergunta de pesquisa

**Pergunte:** Que decisão esta pesquisa vai informar (posicionamento, ICP, roadmap, copy)? O que já sabemos com evidência e o que é suposição? Qual é o prazo?

**Produza:** Objetivo de pesquisa em uma frase e lista das 3-5 suposições mais arriscadas a testar. Pesquisa sem decisão associada vira relatório de gaveta.

### Etapa 2 — Definir o ICP a partir da base atual

**Pergunte:** Quais clientes têm maior retenção, expansão e menor custo de aquisição? O que eles têm em comum (porte, segmento, stack, maturidade)? E o que os piores clientes têm em comum?

**Produza:** Definição de ICP com critérios firmográficos e comportamentais, e um **anti-ICP** explícito — saber quem não atender economiza mais dinheiro do que qualquer campanha. Sem dados de base, registre o ICP como hipótese "A validar" nas entrevistas.

### Etapa 3 — Coletar voz do cliente nas fontes existentes

Antes de agendar entrevistas, minere o que já está disponível — é rápido e orienta o roteiro:

**Pergunte:** Quais fontes existem — tickets de suporte, reviews (G2 e similares para B2B; App Store/Google Play para apps; Reclame AQUI e Google quando aplicável), respostas de NPS, transcrições de vendas, comunidade?

**Produza:** Corpus organizado dos últimos 3-6 meses, com cada trecho etiquetado por tema (dor, resultado, objeção, pedido de funcionalidade, comparação com concorrente) e sentimento. Para o método detalhado, veja o guia (c) em [references/roteiros-entrevista.md](references/roteiros-entrevista.md).

### Etapa 4 — Entrevistar clientes e não-clientes

**Pergunte:** Quem podemos entrevistar em cada grupo — clientes recentes (compraram há menos de 6 meses, memória fresca da decisão), clientes antigos, prospects que não compraram, churned? Quantas entrevistas o prazo permite (referência: 5 por segmento já revela padrões)?

**Produza:** Agenda de entrevistas de 30-45 minutos, gravadas com permissão, usando os roteiros prontos em [references/roteiros-entrevista.md](references/roteiros-entrevista.md) — roteiro (a) para clientes atuais (descoberta/JTBD) e roteiro (b) para prospects e não-clientes. Regra de condução que muda tudo: ouça 80% do tempo, pergunte "por quê?" e "me conta mais" em vez de sugerir respostas, e jamais venda o produto durante a entrevista.

### Etapa 5 — Sintetizar padrões e escrever job statements

**Pergunte:** Que dores, gatilhos e critérios de decisão se repetem em 3+ entrevistas? Que linguagem aparece de forma recorrente? O que contradiz nossas suposições da Etapa 1?

**Produza:** 2-4 job statements no formato padrão, cada um ancorado em trechos reais, e a lista de suposições confirmadas versus refutadas. Padrão que aparece em uma única entrevista é anedota; registre, mas não generalize.

### Etapa 6 — Construir as personas

**Pergunte:** Quais papéis participam da compra (comprador econômico, usuário, influenciador técnico, champion)? Temos evidência suficiente para cada um, ou alguma persona ficará marcada como rascunho?

**Produza:** 2-4 personas usando o template abaixo — uma por papel de compra relevante, nunca uma por cargo que existe no mercado.

### Etapa 7 — Montar o banco de linguagem do cliente

**Pergunte:** Quais citações descrevem melhor a dor, o resultado e a comparação com alternativas, nas palavras do cliente?

**Produza:** Banco de citações verbatim organizado por tema, com fonte e data de cada citação, pronto para uso em copy pelas skills `posicionamento-mensagem` e `conteudo-produto`. Nunca edite uma citação para "melhorá-la" — parafraseou, perdeu o valor e vira invenção.

## Template de persona

```markdown
# Persona: [nome fictício] — [cargo]

> Baseada em [N] entrevistas e [fontes de VoC] · Última atualização: [data]
> Itens marcados como **A validar** ainda não têm evidência suficiente.

## Contexto
- **Cargo e reporte:** ...
- **Papel na compra:** [econômico / usuário / técnico / champion]
- **Perfil de empresa típico:** ...

## Objetivos e métricas
1. ...
2. ...

## Dores principais
1. **[manchete da dor]:** [descrição] — *"[citação real]"*
2. ...

## Job-to-be-Done principal
"Quando [situação], quero [motivação], para [resultado]."

## Como avalia e compra
- **Gatilho de compra:** ...
- **Critérios de decisão (ordenados):** ...
- **Objeções típicas:** ...
- **Onde se informa:** ...

## Guia de mensagem
- **Abrir com:** ...
- **Evitar:** ...
- **Palavras que essa pessoa usa:** "[termo dela]" em vez de "[termo nosso]"

## Citações de referência
- *"..."* — [fonte, data]
```

## Erros comuns

- **Persona de imaginação coletiva.** Se ninguém consegue apontar a entrevista ou fonte por trás de uma afirmação, ela é palpite — marque "A validar" ou remova.
- **Perguntas que induzem resposta.** "Você acha que economizaria tempo com X?" convida a um sim educado. Pergunte pelo passado real: "como você resolveu isso da última vez?"
- **Entrevistar só clientes felizes.** Churned e prospects perdidos carregam os insights mais valiosos, justamente porque contrariam a narrativa interna.
- **ICP vago.** "Empresas B2B em crescimento" não filtra nada; um ICP útil deixa claro quem fica de fora.
- **Pesquisa como projeto único.** Voz do cliente envelhece; trate como ciclo contínuo (referência: algumas conversas com clientes por mês, todo mês).
- **Confundir pedido de funcionalidade com job.** "Quero um dashboard" é solução proposta; o job por trás ("provar resultado para meu chefe sem montar planilha") abre mais caminhos.

## Entregáveis

1. `.agents/pesquisa-clientes-icp.md` — definição de ICP com anti-ICP e critérios
2. `.agents/pesquisa-clientes-personas.md` — personas baseadas em evidência (template acima)
3. `.agents/pesquisa-clientes-jtbd.md` — job statements com trechos de suporte
4. `.agents/pesquisa-clientes-voz.md` — banco de citações verbatim por tema, com fontes
5. Resumo executivo com suposições confirmadas/refutadas e recomendações, enviado ao usuário como arquivo
6. Atualização das seções de ICP, personas e linguagem em `.agents/contexto-marketing-produto.md`

## Perguntas específicas da tarefa

Se o contexto compartilhado não cobrir, pergunte:

1. Que decisão esta pesquisa precisa informar, e até quando?
2. Que pesquisa já foi feita antes? Onde está?
3. A quem temos acesso: clientes, churned, prospects, transcrições, tickets, reviews?
4. Existe alguém (CS, vendas) que possa facilitar agendamentos de entrevista?
5. Há segmentos ou personas prioritários, ou o mapa ainda está aberto?

## Skills relacionadas

- `contexto-produto` — registra o resultado da pesquisa como contexto compartilhado
- `posicionamento-mensagem` — consome ICP, jobs e linguagem do cliente para posicionar
- `ganho-perda` — pesquisa focada em decisões de compra recentes; complementa esta skill
- `inteligencia-competitiva` — usa as comparações espontâneas que clientes fazem com concorrentes
- `conteudo-produto` — usa o banco de linguagem em copy
- `metricas-pmm` — acompanha a cadência contínua de pesquisa

## Critérios de sucesso

- ✓ Cada persona e cada job statement rastreia até entrevistas ou fontes identificadas
- ✓ O ICP inclui um anti-ICP e é específico o bastante para desqualificar leads
- ✓ O banco de citações contém linguagem verbatim, com fonte e data, sem edição
- ✓ Pelo menos uma suposição interna foi refutada ou revisada — pesquisa que só confirma o que o time já pensava merece desconfiança
- ✓ Lacunas de evidência estão marcadas como "A validar", não preenchidas com plausibilidade
- ✗ Falha se: as personas são perfis demográficos sem comportamento de compra, as entrevistas induziram respostas, ou o resultado não alterou nenhuma decisão de mensagem, segmentação ou produto
