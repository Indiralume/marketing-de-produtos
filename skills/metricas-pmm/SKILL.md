---
name: metricas-pmm
description: "Define a árvore de métricas de PMM (awareness → pipeline influenciado → adoção → receita/retenção), estabelece metas de lançamento por tier ANTES do lançamento, especifica a instrumentação mínima para data/eng, estrutura as leituras de D+7, D+30 e D+90 e produz o relatório executivo de uma página. Use ao definir metas de um lançamento, medir resultado de trabalho de PMM, montar reporte para liderança ou responder 'o lançamento funcionou?'. Gatilhos: 'métricas de PMM,' 'metas do lançamento,' 'como medir o lançamento,' 'relatório executivo,' 'resultado do lançamento,' 'KPIs de marketing de produto,' 'reporte de PMM,' 'pipeline influenciado.'"
metadata:
  version: 0.1.0
---

# Métricas e Reporte de PMM

Trabalho de PMM sem medição vira opinião: o lançamento "foi bem" porque o post teve engajamento, e ninguém sabe dizer se gerou pipeline ou adoção. Esta skill estabelece o que medir, com que meta, definida quando — e a resposta para o "quando" é inegociável: **antes** do lançamento. Meta definida depois do resultado não é meta, é legenda para o número que já existe.

## Antes de começar

**Verifique o contexto de marketing de produto:**
- Procure `.agents/contexto-marketing-produto.md`
- Se existir, leia por completo
- Só pergunte o que não estiver coberto lá ou for específico desta tarefa
- Se não existir, sugira: "Quer que eu crie o contexto de marketing de produto primeiro? Isso economiza perguntas daqui em diante."

## Princípios centrais

1. **Meta antes do resultado, sempre.** Metas definidas depois do lançamento são ajustadas — consciente ou inconscientemente — para o número que já saiu. Registrar a meta por escrito antes do dia D, com data, é o que separa medição de racionalização. Errar a meta é aprendizado; movê-la depois é autoengano.

2. **Métrica acionável vence métrica de vaidade.** Métrica de vaidade só sobe e não muda decisão nenhuma (visualizações acumuladas, impressões, downloads totais). Métrica acionável responde a uma pergunta de decisão: "a mensagem nova converte mais?", "a feature está sendo adotada pelo ICP?". O teste é simples: se o número vier ruim, você faria algo diferente? Se a resposta é não, é vaidade — corte do relatório.

3. **Cada métrica precisa de dono e de decisão associada.** Um dashboard que ninguém consulta para decidir nada é decoração. Antes de adicionar uma métrica, nomeie quem age sobre ela e qual ação o número dispara.

4. **Poucas métricas bem instrumentadas valem mais que muitas mal medidas.** Pedir 40 eventos para engenharia garante que nenhum chegue a tempo. Especifique o mínimo que responde às perguntas do lançamento — e peça cedo, porque instrumentação pedida na véspera não existe no dia D.

5. **Números reais, lacunas explícitas.** Nunca preencha relatório com estimativa disfarçada de medição. O que não foi instrumentado entra como "sem dado" ou "A validar" — uma lacuna visível provoca a correção; um número inventado esconde o problema e contamina decisões.

## A Árvore de Métricas de PMM

O trabalho de PMM influencia o negócio em cadeia. A árvore organiza as métricas em quatro camadas, do sinal mais rápido ao resultado mais lento — e cada camada explica a seguinte:

- **Awareness e interesse** (dias): tráfego às páginas do produto, menções, inscritos em webinar/waitlist, share of search. Sinal rápido, mas sozinho é vaidade.
- **Pipeline influenciado** (semanas): leads e oportunidades que tocaram material de PMM (página, campanha, evento do lançamento), taxa de conversão da página, uso de battlecards e win rate competitiva. É aqui que PMM conecta com receita futura.
- **Adoção** (semanas a meses): % do público-alvo que ativou a feature, profundidade e frequência de uso, adoção dentro do ICP versus fora dele. Adoção fora do ICP é sinal de mensagem atraindo o público errado.
- **Receita e retenção** (meses): receita atribuível/influenciada, expansão, impacto em churn. Move devagar — por isso as camadas superiores existem: são os indicadores antecedentes.

Ao montar a árvore para um produto, escolha 1-2 métricas por camada, cada uma com dono e decisão associada. Mais que isso dilui atenção.

## Processo passo a passo

### Etapa 1 — Montar a árvore do produto

Parta do objetivo de negócio do trimestre e desça a árvore: qual resultado de receita/retenção importa, que adoção o antecede, que pipeline alimenta essa adoção, que awareness alimenta o pipeline.

**Pergunte:** Qual é o objetivo de negócio que o trabalho de PMM deve mover neste ciclo? Que decisões vocês querem que os números destravem?

**Produza:** árvore com 1-2 métricas por camada, dono e decisão associada a cada uma, em `.agents/arvore-metricas-pmm.md`.

### Etapa 2 — Definir metas de lançamento por tier, antes do lançamento

O tamanho da meta acompanha o tier do lançamento (definido na skill `lancamento-gtm`): um lançamento Tier 1 (aposta da empresa) carrega metas nas quatro camadas; um Tier 2 (feature relevante) foca em adoção e pipeline; um Tier 3 (melhoria incremental) pode se limitar a adoção e comunicação feita. Metas seguem o padrão: métrica + número + prazo + baseline ("de X para Y até D+30").

Registre as metas no documento de lançamento **com data de registro anterior ao dia D**. Essa data é o selo de integridade do processo: é ela que impede a meta de "aparecer" depois do resultado.

**Pergunte:** Qual é o tier deste lançamento? Qual é a baseline atual de cada métrica escolhida? Quem assina as metas (PMM sozinho não deveria)?

**Produza:** tabela de metas por camada com baseline, meta, prazo e data de registro, em `.agents/metas-lancamento-[nome].md`.

### Etapa 3 — Especificar a instrumentação mínima

Traduza as metas em um pedido objetivo para data/engenharia — eles não adivinham o que PMM precisa:

```markdown
# Pedido de instrumentação — Lançamento [nome]

Necessário até: [data, mínimo 2 semanas antes do dia D]

| # | Evento/dado | Definição exata | Responde a qual meta |
|---|---|---|---|
| 1 | [ex.: feature_x_ativada] | [1º uso real, não pageview da tela] | Adoção D+30 |
| 2 | [origem de lead = lançamento] | [UTM/campo em CRM] | Pipeline influenciado |
| 3 | [conversão da página] | [visita → CTA, por fonte] | Interesse → pipeline |

- Baseline necessária: [métricas que precisam de valor pré-lançamento]
- Onde os dados ficam acessíveis: [dashboard/planilha/ferramenta]
- Dono do pedido: [PMM] · Dono técnico: [data/eng]
```

Definição exata importa: "usuário ativou a feature" pode significar abriu a tela ou completou o fluxo — e a diferença muda a conclusão do lançamento. A baseline precisa ser capturada antes do dia D, porque depois não existe mais "antes".

**Pergunte:** O que já é rastreado hoje? Qual é o prazo real do time de dados? Que evento define "ativação" desta feature?

**Produza:** pedido de instrumentação preenchido e enviado ao dono técnico.

### Etapa 4 — Ler os resultados em D+7, D+30 e D+90

Três leituras, três perguntas diferentes:

- **D+7 — a mensagem chegou?** Awareness e interesse: tráfego, conversão da página, primeiros sinais de ativação. Serve para corrigir rápido: canal fraco, página que não converte, fricção no primeiro uso. Não conclua nada sobre adoção ainda — é cedo.
- **D+30 — o comportamento mudou?** Adoção no ICP, pipeline influenciado, retenção do primeiro ciclo de uso. É a leitura principal contra as metas de lançamento.
- **D+90 — o negócio mudou?** Receita influenciada, retenção da coorte pós-lançamento, win rate. É a leitura que fecha o ciclo e alimenta o próximo lançamento.

Em cada leitura, compare com a meta registrada — não com a sensação — e escreva o aprendizado: o que explicou o desvio, para cima ou para baixo. Resultado acima da meta sem explicação também é lacuna de entendimento.

**Pergunte:** As leituras têm data marcada na agenda de quem decide? Quem recebe cada uma?

**Produza:** notas de leitura D+7/D+30/D+90 anexadas ao documento de metas.

### Etapa 5 — Reportar em uma página

O relatório executivo cabe em uma página porque liderança decide em minutos. Template:

```markdown
# Reporte de PMM — [Lançamento/Período] · [data]

## Destaque
[1-2 frases: a coisa mais importante que aconteceu e o que ela significa]

## Números vs. meta (registrada em [data pré-lançamento])
| Métrica | Baseline | Meta | Real | Status |
|---|---|---|---|---|
| [adoção no ICP] | X | Y | Z | ✓ / ✗ / sem dado |
| [pipeline influenciado] | X | Y | Z | ✓ / ✗ / sem dado |
| [conversão da página] | X | Y | Z | ✓ / ✗ / sem dado |

## Aprendizados
- [o que explicou os desvios — hipóteses marcadas como "A validar"]
- [o que faríamos diferente]

## Próximos passos
- [ação, dono, prazo]
- [ação, dono, prazo]
```

Regras do relatório: metas aparecem com a data em que foram registradas; "sem dado" é um status legítimo (melhor que número maquiado); métricas de vaidade não entram — cada linha da tabela precisa sustentar uma decisão.

**Pergunte:** Quem é a audiência do reporte e com que frequência ela espera recebê-lo? Que decisão essa audiência toma com base nele?

**Produza:** relatório de uma página em `.agents/reporte-pmm-[periodo].md`, enviado ao usuário como arquivo.

## Erros comuns

- **Meta retroativa:** definir (ou "ajustar") a meta depois de ver o resultado. É o erro capital desta disciplina — o relatório vira teatro.
- **Dashboard de vaidade:** impressões, likes e downloads acumulados que só sobem e não mudam decisão nenhuma.
- **Instrumentação de véspera:** pedir eventos uma semana antes do dia D e lançar sem baseline nem medição.
- **Adoção sem recorte de ICP:** celebrar ativação total quando o crescimento veio de fora do público-alvo — a mensagem pode estar atraindo o cliente errado.
- **Concluir no D+7 o que só o D+30 responde:** semana um mede alcance, não mudança de comportamento.
- **Relatório-inventário:** dez páginas de números sem destaque, sem aprendizado e sem próximo passo — ninguém lê e nada muda.
- **Atribuição heroica:** reivindicar 100% da receita "influenciada" por PMM destrói a credibilidade do reporte; declare o critério de influência e seja conservador.

## Entregáveis

1. `.agents/arvore-metricas-pmm.md` — árvore com métricas, donos e decisões associadas
2. `.agents/metas-lancamento-[nome].md` — metas por tier com baseline e data de registro pré-lançamento
3. Pedido de instrumentação para data/eng (no documento de metas ou arquivo próprio)
4. Notas de leitura D+7, D+30 e D+90 anexadas ao documento de metas
5. `.agents/reporte-pmm-[periodo].md` — relatório executivo de uma página, enviado ao usuário como arquivo

## Perguntas específicas da tarefa

Se faltar contexto, pergunte:

1. O que estamos medindo: um lançamento específico, o trabalho contínuo de PMM, ou ambos?
2. Qual é o tier do lançamento e qual objetivo de negócio ele serve?
3. Que dados já existem hoje (analytics de produto, CRM, site) e onde ficam?
4. Existe baseline capturada das métricas-chave? Desde quando?
5. Quem consome o reporte e que decisão toma com ele?
6. O lançamento já aconteceu? (Se sim, seja transparente: metas agora só valem para o próximo ciclo.)

## Skills relacionadas

- **contexto-produto** — ICP e objetivos que ancoram a árvore de métricas
- **lancamento-gtm** — define o tier do lançamento que dimensiona as metas
- **precificacao-pacotes** — métricas de conversão, ticket e churn pós-mudança de preço
- **inteligencia-competitiva** — win rate competitiva como métrica de pipeline
- **ganho-perda** — o "porquê" qualitativo por trás dos números de win rate
- **conteudo-produto** — desempenho das peças que alimentam awareness e pipeline

## Critérios de sucesso

- ✓ Toda meta tem baseline, número, prazo e data de registro anterior ao lançamento
- ✓ Cada métrica do relatório sustenta uma decisão e tem dono — zero métrica de vaidade
- ✓ A instrumentação foi pedida com antecedência e a baseline existe antes do dia D
- ✓ As leituras D+7/D+30/D+90 aconteceram nas datas e geraram aprendizado escrito
- ✓ Lacunas aparecem como "sem dado"/"A validar", nunca como número estimado disfarçado
- ✗ Falha se: a meta foi definida ou movida depois do resultado, o relatório celebra vaidade, ou os números não mudam nenhuma decisão de ninguém
