---
name: precificacao-pacotes
description: "Desenvolve estratégia de precificação e desenho de pacotes: escolha da métrica de valor, seleção de modelo (freemium, trial, tiers, uso, híbrido), tiers Good/Better/Best com lógica de fence, pesquisa de disposição a pagar (Van Westendorp e entrevistas de valor), análise competitiva de preço e gestão de mudanças de preço com grandfathering. Use ao precificar produto novo, revisar pacotes, justificar aumento ou responder 'quanto cobrar'. Gatilhos: 'estratégia de preço,' 'quanto cobrar,' 'pacotes,' 'tiers,' 'métrica de valor,' 'aumento de preço,' 'freemium ou trial,' 'página de preços,' 'disposição a pagar.'"
metadata:
  version: 0.1.0
---

# Precificação e Pacotes

Preço é a decisão de marketing com efeito mais direto na receita — e a mais barata de errar sem perceber: cada real deixado na mesa ou cada cliente errado atraído por preço baixo é invisível no dia a dia. Preço também é posicionamento: ele diz ao mercado para quem o produto é e quanto vale. Esta skill estrutura a decisão do valor ao número final, com pesquisa real no lugar de chute.

## Antes de começar

**Verifique o contexto de marketing de produto:**
- Procure `.agents/contexto-marketing-produto.md`
- Se existir, leia por completo
- Só pergunte o que não estiver coberto lá ou for específico desta tarefa
- Se não existir, sugira: "Quer que eu crie o contexto de marketing de produto primeiro? Isso economiza perguntas daqui em diante."

## Princípios centrais

1. **Precifique o valor, não o custo.** Custo-mais-margem ignora a pergunta que importa: quanto vale o problema resolvido para o cliente? Se o produto economiza R$ 100 mil por ano, cobrar R$ 5 mil porque "cobre o custo" é doar R$ 95 mil de valor — e ainda sinaliza que o produto vale pouco.

2. **A métrica de valor vem antes do número.** Errar o número em 20% custa margem; errar a métrica (cobrar por algo que não acompanha o valor percebido) quebra o modelo inteiro: clientes pequenos pagam caro demais e saem, clientes grandes pagam barato demais para sempre.

3. **Pacotes existem para segmentar disposição a pagar.** Clientes diferentes extraem valores diferentes do mesmo produto. Um preço único cobra caro de quem extrai pouco e barato de quem extrai muito. Good/Better/Best deixa cada segmento se autosselecionar.

4. **Preço sem pesquisa é opinião.** Van Westendorp, entrevistas de valor e benchmark competitivo cabem em duas semanas de trabalho. Nunca invente números de disposição a pagar nem preços de concorrente: pesquise fontes reais (pricing pages via busca na web, entrevistas, dados de deals), cite-as, e marque o que não foi confirmado como "A validar".

5. **É mais fácil baixar do que subir.** Lançar barato "para ganhar tração" atrai cliente sensível a preço, ancora a percepção de valor lá embaixo e transforma qualquer aumento futuro em crise. Comece no valor justo e use desconto tático, não preço de tabela baixo.

## A Escada de Precificação

A decisão sobe cinco degraus, nesta ordem — cada um depende do anterior: **Valor** (o que o cliente ganha) → **Métrica** (o que escala com esse ganho) → **Modelo** (como cobrar) → **Pacotes** (como segmentar) → **Preço** (o número, validado por pesquisa). Pular direto para o número — o erro mais comum — é construir a escada de cima para baixo.

### Etapa 1 — Nomear o valor e escolher a métrica

Comece pelo valor: o que o cliente ganha em tempo, receita ou risco evitado, em números. Depois escolha a métrica de valor — a unidade pela qual você cobra. Boas métricas passam em três testes:

- **Escala com o valor percebido:** cliente que extrai 10x mais valor paga naturalmente mais (assentos para produto colaborativo, volume de uso para infraestrutura, resultado para produto de performance).
- **Previsível para o cliente:** ele consegue estimar a fatura do próximo trimestre sem medo.
- **Difícil de burlar:** se compartilhar login mata sua receita, a métrica está errada, não o cliente.

**Pergunte:** Quando um cliente dobra o valor que extrai do produto, o que dobra junto — pessoas, volume, resultado? O que os clientes já tentam "economizar" hoje?

**Produza:** métrica de valor definida com justificativa e teste dos três critérios, em `.agents/estrategia-preco.md`.

### Etapa 2 — Escolher o modelo

| Modelo | Quando faz sentido | Risco principal |
|---|---|---|
| Assinatura por tier | Valor segmenta por maturidade/necessidade | Fences mal desenhados |
| Por assento | Valor cresce com o time | Login compartilhado; freia adoção |
| Por uso | Valor correlaciona com volume | Medo de fatura-surpresa |
| Híbrido (base + uso) | Precisa de previsibilidade e escala | Complexidade de explicar |
| Freemium | Motion PLG, custo de servir baixo, loop viral | Grátis generoso demais canibaliza o pago |
| Trial (tempo limitado) | Valor fica claro em dias de uso | Trial longo demais vira grátis eterno |

Freemium e trial resolvem problemas diferentes: freemium é canal de aquisição permanente (o usuário grátis tem valor mesmo sem converter — indica, expande, gera rede); trial é aceleração de decisão. Se o custo de servir usuários grátis é alto ou não há efeito de rede, trial costuma ser a escolha mais segura.

**Pergunte:** Qual é o motion de venda (self-service, vendas, híbrido)? O que o mercado já espera como padrão de cobrança nessa categoria?

**Produza:** modelo recomendado com justificativa e alternativa descartada (registrar o porquê evita reabrir o debate a cada trimestre).

### Etapa 3 — Desenhar os tiers (Good/Better/Best)

Três tiers é o equilíbrio: menos que isso não segmenta, mais que isso paralisa a escolha. O desenho gira em torno dos **fences** — as limitações deliberadas que fazem um cliente em crescimento sentir o teto do tier e subir. Um fence bom é sentido naturalmente por quem cresce (limite de volume, de usuários, feature de escala) e invisível para quem o tier atende bem. Um fence ruim segura refém uma capacidade básica — o cliente não faz upgrade, ele se ressente e cancela.

Distribuição-alvo saudável: o tier do meio concentra a maioria dos clientes; o de entrada existe para reduzir fricção de adoção; o topo captura contas de alto valor com necessidades de segurança, controle e suporte.

Template de matriz de pacotes:

```markdown
# Matriz de pacotes — [Produto]

| | Essencial | Profissional ★ | Avançado |
|---|---|---|---|
| **Para quem** | [perfil de entrada] | [perfil principal] | [contas grandes] |
| **Job central** | [o que resolve] | [o que resolve] | [o que resolve] |
| **Preço** | R$ [X]/[métrica]/mês | R$ [~3X] | Sob consulta ou R$ [~3X do Pro] |
| **[Métrica de valor]** | até [limite] | até [limite maior] | ilimitado/negociado |
| **[Capacidade core]** | ✓ | ✓ | ✓ |
| **[Capacidade de escala]** | — | ✓ | ✓ |
| **[Segurança/controle]** | — | — | ✓ (SSO, auditoria, SLA) |
| **Suporte** | docs + e-mail | prioritário | dedicado |
| **Fence de upgrade** | [o que faz subir p/ Pro] | [o que faz subir p/ Avançado] | — |

★ = tier recomendado (destaque na página)
```

**Pergunte:** Que capacidade um cliente pequeno dispensa sem dor, mas um cliente em crescimento não vive sem? Onde os clientes atuais "esbarram" hoje?

**Produza:** matriz de pacotes preenchida, com o fence de cada fronteira explicitado.

### Etapa 4 — Pesquisar disposição a pagar

**Van Westendorp, sem mistério:** pergunte a 30+ pessoas do ICP quatro coisas sobre o produto — a partir de que preço ele fica (1) caro demais para considerar, (2) caro mas ainda aceitável, (3) uma pechincha, (4) barato a ponto de desconfiar da qualidade. Cruzando as respostas surge a faixa aceitável de preço e o ponto ótimo dentro dela. Não dá o número exato, mas elimina o chute grosseiro — e custa uma pesquisa de formulário.

**Entrevistas de valor:** com clientes e prospects reais, quantifique o problema ("quanto custa isso hoje em horas/receita/risco?"), pergunte com o que comparam o preço e o que tornaria o valor óbvio. Grave as citações — elas viram argumento de vendas.

**Análise competitiva de preço:** levante as pricing pages dos concorrentes via busca na web (com data de acesso — elas mudam sem aviso), normalize para a mesma base ("por usuário/mês no plano equivalente") e registre a fonte de cada número. O que vier de boato de vendas entra como "A validar". Benchmark posiciona sua faixa; ele não decide seu preço — quem decide é o valor que você entrega.

**Pergunte:** Temos acesso a quantos clientes/prospects para pesquisa? Existe histórico de deals com desconto que revele o preço realmente pago?

**Produza:** faixa de preço recomendada por tier com as evidências (pesquisa, entrevistas, benchmark com fontes) em `.agents/pesquisa-preco.md`.

### Etapa 5 — Publicar e comunicar

Template de página de preços:

```markdown
# [Headline: promessa de valor, não "Preços"]
[Subheadline: para quem é + garantia de baixo risco, ex.: "cancele quando quiser"]

[Toggle: Mensal / Anual (economize X%)]

| Essencial — R$ X/mês | Profissional — R$ Y/mês ★ Mais popular | Avançado — Fale conosco |
| [3-5 bullets de valor] | [tudo do Essencial +] | [tudo do Profissional +] |
| [CTA: Começar grátis]  | [CTA: Testar 14 dias]  | [CTA: Falar com vendas] |

## Perguntas frequentes
- Como funciona a cobrança por [métrica de valor]?
- O que acontece se eu passar do limite?
- Posso mudar de plano depois? / Como cancelo?
- [objeção nº 1 que vendas ouve sobre preço]

[Prova social: logos + 1 citação com número]
```

Bullets descrevem resultado ("automatize X", "até N usuários"), não nome interno de feature. A FAQ existe para desarmar as objeções antes que virem tíquete ou deal travado.

### Etapa 6 — Gerir mudanças de preço

Aumentar preço para a base é operação delicada; a sequência que preserva confiança:

1. **Justifique com valor entregue** desde a última tabela (features, resultados), não com "nossos custos subiram" — o cliente não paga pelos seus custos.
2. **Grandfathering explícito:** clientes atuais mantêm o preço vigente por um período definido (6-12 meses) ou o travam ao migrar para contrato anual. Isso converte o anúncio de "aumento" em "oportunidade de travar".
3. **Aviso com antecedência real** (mínimo 30-60 dias), por e-mail e no produto, com o número novo claro — vagueza gera mais atrito que o valor em si.
4. **Prepare o front:** vendas e suporte recebem FAQ interna e política de exceção antes do anúncio sair.
5. **Meça churn e reclamações** nas semanas seguintes contra uma linha de base definida antes do anúncio.

**Pergunte:** Quando foi o último reajuste? Que parcela da base está em contrato anual? Existe cláusula contratual sobre reajuste?

**Produza:** plano de mudança com cronograma, e-mail de anúncio e FAQ interna, em `.agents/plano-mudanca-preco.md`.

## Erros comuns

- **Começar pelo número:** escolher "R$ 99" antes de definir métrica e pacote é construir a escada de cima para baixo.
- **Custo-mais-margem:** ignora o valor entregue e quase sempre subprecifica.
- **Copiar o preço do concorrente:** o benchmark contextualiza; ele não sabe quanto valor *você* entrega.
- **Fence-refém:** trancar capacidade básica no tier caro gera ressentimento, não upgrade.
- **Métrica imprevisível:** fórmula que o cliente não consegue estimar gera medo de fatura e trava a venda.
- **Grátis generoso demais:** freemium sem teto sentido por quem cresce vira produto gratuito com custo de servir.
- **Aumento sem grandfathering nem aviso:** economiza semanas de planejamento e paga em churn e reputação.

## Entregáveis

1. `.agents/estrategia-preco.md` — valor, métrica, modelo e justificativas
2. `.agents/pesquisa-preco.md` — Van Westendorp, entrevistas e benchmark competitivo com fontes
3. Matriz de pacotes preenchida (no documento de estratégia)
4. Rascunho da página de preços, enviado ao usuário como arquivo
5. `.agents/plano-mudanca-preco.md` — quando houver reajuste: cronograma, comunicação e grandfathering

## Perguntas específicas da tarefa

Se faltar contexto, pergunte:

1. É preço novo, revisão de pacotes ou aumento para a base?
2. Qual valor o produto gera, em números (tempo, receita, risco)?
3. Qual é o motion de venda e o ticket médio atual?
4. O que os concorrentes diretos cobram, e a informação é pública?
5. Há acesso a clientes/prospects para pesquisa de disposição a pagar?
6. Qual é o objetivo do negócio agora: crescimento, margem ou reposicionamento?

## Skills relacionadas

- **contexto-produto** — ICP, proposta de valor e modelo de negócio que ancoram o preço
- **inteligencia-competitiva** — benchmark de preço e pacotes dos concorrentes
- **pesquisa-clientes** — entrevistas que revelam valor percebido e disposição a pagar
- **posicionamento-mensagem** — o preço precisa contar a mesma história que a mensagem
- **ganho-perda** — sinais reais de quando o preço ganha ou perde deals
- **metricas-pmm** — acompanhamento de conversão, ticket e churn pós-mudança

## Critérios de sucesso

- ✓ A métrica de valor passa nos três testes (escala com valor, previsível, difícil de burlar)
- ✓ Os números têm lastro em pesquisa e benchmark citado, não em chute — e hipóteses estão marcadas "A validar"
- ✓ Cada fence de tier tem lógica explícita de por que provoca upgrade sem ressentimento
- ✓ Vendas consegue explicar e defender o preço sem descontar por insegurança
- ✗ Falha se: o preço foi copiado do concorrente ou derivado só de custo, o cliente não consegue prever a própria fatura, ou um reajuste foi comunicado sem justificativa, aviso e grandfathering
