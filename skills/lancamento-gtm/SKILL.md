---
name: lancamento-gtm
description: "Planeja lançamentos de produto e go-to-market de ponta a ponta: classifica o lançamento em tiers, define meta e métrica antes da data, monta o plano cross-funcional, constrói o cronograma reverso e conduz a decisão de go/no-go. Use ao lançar um produto ou feature, entrar em um novo mercado ou coordenar times em torno de uma data. Gatilhos: 'plano de lançamento,' 'GTM,' 'go-to-market,' 'lançar produto,' 'lançamento de feature,' 'cronograma de lançamento,' 'checklist de lançamento,' 'tier de lançamento,' 'go/no-go,' 'como lançamos isso.'"
metadata:
  version: 0.1.0
---

# Lançamento e Go-to-Market

Lançamento é o momento em que meses de trabalho de produto viram (ou não) resultado de negócio. Esta skill existe para transformar "vamos anunciar dia 15" em um plano com meta clara, times alinhados e investimento proporcional ao tamanho da aposta — porque a maioria dos lançamentos fracassa por excesso de improviso, não por falta de esforço.

## Antes de começar

**Verifique o contexto de marketing de produto:**
- Procure `.agents/contexto-marketing-produto.md`
- Se existir, leia por completo
- Só pergunte o que não estiver coberto lá ou for específico desta tarefa
- Se não existir, sugira: "Quer que eu crie o contexto de marketing de produto primeiro? Isso economiza perguntas daqui em diante."

## Princípios centrais

**1. O tier define o investimento.** A pergunta mais cara de um lançamento não é "o que vamos fazer?", e sim "quanto isso merece?". Sem uma classificação explícita, todo time trata seu release como o maior do ano, e o resultado é fadiga: a base ignora anúncios, vendas ignora treinamentos, e quando chega o lançamento que realmente importa, ninguém presta atenção. Classifique primeiro; planeje depois.

**2. Meta e métrica vêm antes da data.** Um lançamento sem meta declarada será julgado por sensações ("parece que foi bem"). Defina o que é sucesso — em número, com prazo — antes de qualquer peça ser produzida, porque a meta muda o plano: buscar pipeline pede um plano diferente de buscar adoção na base.

**3. Lançamento é campanha, não evento.** O dia do anúncio é o meio da história, não o fim. O valor real vem das semanas de preparação (enablement, provas, canais prontos) e das semanas seguintes (sustentação, follow-up, medição). Planeje de T-6 semanas a D+30, não apenas o dia D.

**4. Adoção vale mais que barulho.** Cobertura de imprensa e likes são indicadores antecedentes, não o objetivo. Se o lançamento não gerar trials, pipeline ou uso da feature, o barulho foi vaidade. Escolha métricas que o negócio reconhece como resultado.

**5. Quem precisa executar precisa saber antes.** Vendas, CS e suporte descobrirem o lançamento pelo post do LinkedIn é o modo mais comum de queimar um bom release. O plano cross-funcional existe para que cada time saiba o que muda, o que fazer e quando — com antecedência suficiente para se preparar.

## Framework: Tiers de Lançamento

Todo lançamento entra em um de três tiers. O tier determina orçamento, canais, prazo de preparação e quem precisa estar envolvido.

| | Tier 1 — Aposta da empresa | Tier 2 — Release relevante | Tier 3 — Melhoria |
|---|---|---|---|
| **O que é** | Produto novo, reposicionamento ou capacidade que muda a conversa de mercado | Feature significativa que move adoção, expansão ou taxa de vitória | Melhoria incremental, correção, qualidade de vida |
| **Frequência típica** | 1-2 por ano | A cada mês ou trimestre | Contínua |
| **Canais** | Todos: imprensa/analistas, evento, paid, blog, e-mail, social, vendas, parceiros, in-app | Canais owned: blog, e-mail à base, social, webinar, in-app + enablement de vendas | Changelog + mensagem in-app; opcionalmente roundup mensal |
| **Preparação** | T-6 semanas ou mais | T-3 a T-4 semanas | T-1 semana |
| **Envolvidos** | Todos os times, com patrocínio executivo | PMM, produto, vendas, CS | PMM e produto |
| **Meta típica** | Pipeline novo, awareness de categoria, entrada em segmento | Adoção da feature, expansão, resposta competitiva | Percepção de ritmo, satisfação da base |

**A regra que mais protege o plano:** a maioria dos lançamentos NÃO é Tier 1. Se mais de dois lançamentos por ano estão sendo tratados como Tier 1, a classificação está inflada — e o custo aparece em times exaustos e audiência anestesiada. Na dúvida entre dois tiers, escolha o menor: é mais barato promover um Tier 3 que superou expectativas do que sustentar um Tier 1 que não se pagou.

## Processo passo a passo

### Etapa 1 — Classifique o lançamento

**Pergunte:**
- O que exatamente está sendo lançado, e o que muda para o cliente?
- Isso abre mercado/segmento novo, ou melhora a vida de quem já usa?
- Um concorrente anunciaria isso com estardalhaço? Um cliente pagaria mais por isso?
- Qual o apetite real de tempo e orçamento dos times envolvidos?

**Produza:** classificação de tier com justificativa de uma frase, registrada no brief. Se o solicitante discordar do tier, discuta com critérios (impacto no cliente, novidade de mercado, capacidade dos times) — não por senioridade de quem pediu.

### Etapa 2 — Defina meta e métrica antes de qualquer peça

**Pergunte:**
- Qual resultado de negócio justifica este lançamento? (pipeline, adoção, expansão, retenção, awareness)
- Qual número, em qual prazo, diria "funcionou"? E qual diria "falhou"?
- Como esse número será medido, e por quem? O tracking existe hoje?

**Produza:** uma métrica primária com alvo e prazo (ex.: "20% da base ativa usando a feature em D+30" para Tier 2), mais 2-3 métricas de suporte. Alvos sem histórico de referência devem ser marcados como "A validar" — um chute honesto é melhor que um número inventado com cara de certeza.

### Etapa 3 — Monte o plano cross-funcional

**Pergunte:**
- **Produto:** a data é firme? O que pode atrasar? Haverá beta ou early access?
- **Vendas:** o que os vendedores precisam saber e ter em mãos? Quando será o treinamento?
- **CS:** quais clientes são impactados? Alguém perde algo (mudança de fluxo, deprecação)?
- **Suporte:** quais dúvidas vão chegar? A documentação e as macros estarão prontas?
- **Jurídico/compliance:** há claims que precisam de revisão, termos a atualizar, marcas a verificar?

**Produza:** tabela de responsabilidades com um dono nomeado por entrega e data. Times sem entrega neste tier são explicitamente marcados como "apenas informados" — isso evita tanto a lacuna quanto a reunião desnecessária.

### Etapa 4 — Construa o cronograma reverso

Parta da data de lançamento e ande para trás. O horizonte depende do tier: Tier 1 começa em T-6 semanas (ou antes), Tier 2 em T-3/T-4, Tier 3 em T-1.

**Pergunte:**
- A data é escolhida por nós ou imposta (evento, cliente, concorrente)? Há folga?
- Quais dependências têm prazo externo (imprensa exige embargo com semanas de antecedência; tradução, revisão jurídica e agência têm lead time próprio)?
- O que acontece em D+7 e D+30 — quem sustenta a campanha depois do dia D?

**Produza:** cronograma de T-6 a D+30 com marcos, donos e datas. Use o checklist completo por tier e por semana em [references/checklist-lancamento.md](references/checklist-lancamento.md) como base, cortando o que não se aplica — checklist é ferramenta de memória, não burocracia.

### Etapa 5 — Escreva o brief de 1 página

O brief é o contrato do lançamento: uma página que qualquer envolvido lê em três minutos e entende o quê, por quê, para quem, quando e como saberemos se deu certo. Se não cabe em uma página, o lançamento ainda não está pensado.

**Pergunte:**
- Qual é a mensagem central em uma frase, na linguagem do cliente?
- Quem é o público primário deste lançamento (não do produto em geral)?
- Quais provas existem — beta users, números, depoimentos? O que ainda é hipótese?

**Produza:** brief preenchido no template abaixo, salvo em `.agents/` e circulado para os donos listados antes da execução começar.

### Etapa 6 — Conduza o go/no-go

Entre T-1 semana e a data, reúna os donos e decida formalmente. Adiar um lançamento é barato; lançar quebrado é caro — a decisão precisa de um fórum onde dizer "não estamos prontos" seja seguro.

**Pergunte:**
- O produto está estável no cenário que vamos demonstrar e anunciar?
- Vendas e suporte foram treinados? Documentação publicada (ou agendada)?
- Tracking da métrica primária testado de ponta a ponta?
- Alguma revisão pendente (jurídico, segurança, marca)?
- Existe plano de contingência se algo falhar no dia D (rollback, comunicado)?

**Produza:** decisão registrada (go / go com ressalvas / no-go com nova data) e, em caso de ressalvas, a lista do que será aceito como pendência consciente e quem a resolve.

## Template: brief de lançamento de 1 página

```markdown
# Brief de lançamento — [Nome do lançamento]

> Tier: [1/2/3] — [justificativa em uma frase]
> Data-alvo: [data] · Dono do lançamento: [nome]
> Status: [rascunho / aprovado / em execução]

## O quê e por quê
- **O que estamos lançando:** [uma frase, linguagem de cliente]
- **Problema que resolve:** [dor + para quem]
- **Por que agora:** [contexto de mercado, roadmap ou competição]

## Público e mensagem
- **Público primário:** [segmento/persona deste lançamento]
- **Mensagem central:** [uma frase]
- **Provas disponíveis:** [métricas, clientes beta, depoimentos — marcar "A validar" onde faltar]

## Meta
- **Métrica primária:** [número + prazo]
- **Métricas de suporte:** [2-3]
- **O que seria fracasso:** [limite explícito]

## Plano por time
| Time | Entrega principal | Dono | Data |
|---|---|---|---|
| Produto | | | |
| Marketing | | | |
| Vendas | | | |
| CS / Suporte | | | |
| Jurídico | [ou "apenas informado"] | | |

## Canais (conforme o tier)
- [canal → peça → dono → data]

## Riscos e pendências
- [risco → mitigação → dono]

## Go/no-go
- **Data da decisão:** [T-1 semana] · **Participantes:** [donos]
```

## Erros comuns

- **Inflar o tier.** Tratar toda feature como Tier 1 esgota os times e anestesia a audiência. O antídoto é decidir o tier em grupo, com critérios, no início — não na semana do anúncio.
- **Definir a meta depois do lançamento.** Sem alvo prévio, qualquer resultado vira "sucesso" e nada se aprende. A meta precisa existir antes da primeira peça.
- **Confundir lançamento com anúncio.** Publicar o post e sumir. O plano precisa de dono e atividades para D+7 e D+30 — é aí que adoção e pipeline realmente se constroem.
- **Vendas descobrir junto com o mercado.** Enablement em cima da hora gera vendedores que evitam o assunto. Treinamento acontece em T-2 no mínimo, com material testado antes.
- **Data imposta sem go/no-go.** Quando a data vem "de cima" e ninguém pode questionar prontidão, lança-se quebrado. O go/no-go formal cria o espaço para adiar com dados, não com drama.
- **Prova inventada.** Anunciar "clientes economizam 40%" sem fonte destrói credibilidade interna e externa. Sem dado real, ou consegue-se a prova antes, ou muda-se o claim — hipóteses ficam marcadas como "A validar" e fora do material público.

## Entregáveis

1. `.agents/brief-lancamento-[nome].md` — brief de 1 página aprovado
2. `.agents/cronograma-lancamento-[nome].md` — cronograma reverso T-6 → D+30 com donos e datas
3. Checklist do tier aplicável (derivado de `references/checklist-lancamento.md`), pronto para acompanhamento
4. Registro da decisão de go/no-go com pendências e responsáveis
5. Relatório pós-lançamento em D+30 comparando resultado vs. meta, com aprendizados — enviado ao usuário como arquivo

## Perguntas específicas da tarefa

Se o contexto compartilhado não cobrir, pergunte:

1. O que está sendo lançado, e o que muda para o cliente?
2. Existe data definida? Ela é firme ou negociável?
3. Qual resultado de negócio justificaria o esforço? Há alvo numérico?
4. Quem é o público primário deste lançamento?
5. Quais provas já existem (beta, números, depoimentos)?
6. Quais times precisam se preparar, e quem é o ponto de contato em cada um?
7. Qual foi o último lançamento parecido, e o que funcionou ou falhou nele?

## Skills relacionadas

- **contexto-produto** — fundação de produto, ICP e motion que este plano assume
- **posicionamento-mensagem** — a mensagem central que o lançamento carrega
- **conteudo-produto** — produção das peças de anúncio (blog, e-mail, social, release)
- **enablement-vendas** — preparação do time de vendas para o dia D
- **inteligencia-competitiva** — ângulo competitivo e resposta esperada dos concorrentes
- **metricas-pmm** — medição do resultado e reporte pós-lançamento
- **pesquisa-clientes** — validação do público e da linguagem antes do anúncio

## Critérios de sucesso

- ✓ O tier foi decidido com justificativa antes do plano, e o investimento é proporcional a ele
- ✓ Meta e métrica primária existiam antes da primeira peça ser produzida
- ✓ Cada time envolvido soube o que fazer, com dono e data, antes de T-2
- ✓ O brief cabe em uma página e foi aprovado pelos donos
- ✓ Houve go/no-go formal, e o plano cobre até D+30
- ✗ Falha se: todo lançamento vira Tier 1, a meta foi definida depois do anúncio, vendas soube pelo LinkedIn, ou o resultado nunca foi comparado com o alvo
