---
name: enablement-vendas
description: "Cria materiais de vendas que o time realmente usa: diagnostica onde os deals travam, escolhe o ativo certo (pitch deck, one-pager, FAQ interno, roteiro de demo, calculadora de ROI, e-mails prontos), estrutura a narrativa do pitch, prepara tratamento de objeções e planeja a adoção do material. Use ao equipar vendas para um lançamento, produto ou segmento. Gatilhos: 'sales enablement,' 'pitch deck,' 'deck de vendas,' 'one-pager,' 'material de vendas,' 'tratamento de objeções,' 'roteiro de demo,' 'treinar o time de vendas,' 'o que dar para os vendedores.'"
metadata:
  version: 0.1.0
---

# Enablement de Vendas

Material de vendas só gera receita quando um vendedor o usa em um deal real — e vendedores só usam o que confiam, encontram em segundos e sentem que foi feito para as conversas que têm de verdade. Esta skill existe para produzir menos material e mais uso: diagnóstico antes de criação, criação com a linguagem do campo, e adoção medida depois.

## Antes de começar

**Verifique o contexto de marketing de produto:**
- Procure `.agents/contexto-marketing-produto.md`
- Se existir, leia por completo
- Só pergunte o que não estiver coberto lá ou for específico desta tarefa
- Se não existir, sugira: "Quer que eu crie o contexto de marketing de produto primeiro? Isso economiza perguntas daqui em diante."

## Princípios centrais

**1. Diagnóstico antes de produção.** O instinto é começar pelo deck; o certo é começar pela pergunta "onde os deals travam?". Material que resolve um problema real do funil é adotado sozinho; material feito por suposição vira PDF esquecido. Fale com vendedores e ouça calls antes de escrever a primeira linha.

**2. Vendas usa o que vendas confia.** Se os melhores vendedores não reconhecem a própria linguagem no material, eles o reescrevem — ou o ignoram. Envolva 2-3 representantes de referência na revisão de cada peça: a validação deles vale mais que dez rodadas de polimento interno.

**3. Escaneável vence completo.** Em uma call, o vendedor tem três segundos para achar a resposta. Títulos fortes, bullets curtos, uma ideia por bloco. O documento exaustivo tem lugar (preparação e treinamento), mas a peça de uso ao vivo precisa caber em uma tela.

**4. Todo claim amarra em resultado de negócio.** Feature sem "e daí?" não move deal. Troque "temos IA embarcada" por "corta o tempo de fechamento de relatório pela metade". E nunca invente o número: prova sem fonte real destrói a confiança do vendedor no material inteiro — sem dado confirmado, marque "A validar" e mantenha fora do que vai para o cliente.

**5. Material sem adoção é desperdício.** Publicar não é entregar. Enablement termina quando o time foi treinado, o material está onde vendas procura, e o uso está sendo medido. Se ninguém abre, o problema é seu — de formato, de canal ou de relevância — e o próximo passo é perguntar por quê, não produzir mais.

## Framework: o ciclo Diagnóstico → Criação → Adoção

Enablement eficaz roda em três fases encadeadas — pular a primeira ou a última é o que produz bibliotecas mortas:

1. **Diagnóstico** — descubra o que o funil realmente pede: onde os deals travam, quais perguntas se repetem, o que os vendedores improvisam hoje.
2. **Criação** — produza o menor conjunto de ativos que destrava o gargalo identificado, na linguagem do campo, com provas reais.
3. **Adoção** — lance internamente, treine, meça uso e resultado, e refine. O ciclo recomeça a cada lançamento ou mudança de mercado.

## Processo passo a passo

### Etapa 1 — Diagnostique o que vendas realmente precisa

Três fontes, em ordem de valor: conversas com vendedores, gravações de calls, e dados do funil.

**Pergunte:**
- Em qual etapa os deals mais travam ou morrem? (descoberta, demo, proposta, decisão)
- Quais perguntas de prospects os vendedores mais temem ou pior respondem?
- O que os melhores vendedores fazem de diferente — e dá para embalar isso?
- Que material existe hoje? O que é usado, o que é ignorado, e por quê?
- Há gravações de calls disponíveis para ouvir a linguagem real de prospect e vendedor?

**Produza:** diagnóstico curto em `.agents/`: os 2-3 gargalos do funil, as objeções mais frequentes ouvidas no campo, e a lista priorizada de ativos que atacam esses gargalos — com o porquê de cada um.

### Etapa 2 — Escolha os ativos certos

Cada ativo serve a um momento; produzir tudo de uma vez dilui qualidade e adoção.

| Ativo | Quando usar | Quem usa |
|---|---|---|
| **Pitch deck** | Primeira reunião e apresentações executivas | AE apresentando ao vivo |
| **One-pager** | Follow-up pós-reunião; munição para o champion vender internamente | AE envia; champion circula |
| **FAQ interno** | Consulta rápida durante calls; perguntas difíceis e respostas aprovadas | Todo o time, ao vivo |
| **Roteiro de demo** | Padronizar a demo em torno de dores, não de features | AE/SE em demos |
| **Calculadora de ROI** | Justificar investimento para o comprador econômico | AE em negociação |
| **E-mails prontos** | Follow-up, reengajamento, envio de proposta, breakup | AE/SDR no dia a dia |

**Pergunte:**
- Qual etapa do funil este ativo destrava, e como saberemos que destravou?
- Quem usa: vendedor ao vivo, vendedor por escrito, ou o champion sem você na sala?
- Para qual persona: comprador técnico, econômico, usuário final?

**Produza:** lista final de ativos com propósito, usuário, persona e prioridade — acordada com a liderança de vendas antes da produção.

### Etapa 3 — Estruture o pitch deck como narrativa

Deck bom conta uma história com tensão e resolução; deck ruim é um tour de features. Use este arco de sete atos, um bloco de 1-2 slides por ato:

```
Estrutura do pitch deck (10-12 slides)

1. PROBLEMA          — a dor que o comprador vive hoje, nas palavras dele
2. MUDANÇA NO MUNDO  — o que mudou no mercado/tecnologia que torna o velho jeito insustentável
3. CUSTO DE NÃO AGIR — o que a inação custa em dinheiro, tempo ou risco (a urgência)
4. VISÃO             — como fica o mundo do comprador quando o problema some
5. COMO FUNCIONA     — 3-4 fluxos-chave mapeados às dores (não a lista de features)
6. PROVA             — métricas, logos, caso de cliente contado bem (só dados reais)
7. PRÓXIMO PASSO     — pedido claro, com prazo (piloto, proposta, reunião técnica)
```

**Pergunte:**
- Qual é a mudança no mundo que torna este problema urgente agora — e ela é crível para esse comprador?
- Quais provas reais existem para o slide 6? O que precisa ser conseguido antes do deck ir a campo?
- O deck será apresentado ao vivo ou enviado? (ao vivo pede menos texto; enviado pede autossuficiência)

**Produza:** roteiro slide a slide com título-frase (o título de cada slide deve contar a história sozinho), conteúdo e nota do apresentador.

### Etapa 4 — Prepare o tratamento de objeções

Objeção não se rebate; se conduz. O padrão de quatro passos:

1. **Reconhecer** — valide a preocupação sem concordar com a conclusão. Vendedor que atropela a objeção perde a confiança do prospect.
2. **Reenquadrar** — mude o ângulo: da comparação de preço para o custo do problema, do risco de trocar para o risco de ficar.
3. **Provar** — um dado, caso ou demonstração específica que sustenta o reenquadre. Sem prova, o reenquadre é retórica.
4. **Avançar** — feche com uma pergunta ou próximo passo que mantém o deal em movimento.

**Pergunte:**
- Quais são as 5-8 objeções mais ouvidas neste produto/segmento, nas palavras do prospect?
- Qual é a preocupação real por trás de cada uma? ("está caro" raramente é sobre o preço)
- Que provas específicas existem para cada resposta?

**Produza:** documento de objeções em dois formatos — tabela de consulta rápida (objeção → resposta em uma linha → prova) e versão completa para treino. Use [references/biblioteca-objecoes.md](references/biblioteca-objecoes.md) como ponto de partida das 12 objeções mais comuns em B2B, adaptando as respostas ao produto real.

### Etapa 5 — Lance internamente e meça a adoção

Trate o material como um produto cujo cliente é o vendedor: lançamento, onboarding e métricas.

**Pergunte:**
- Onde vendas já procura material hoje? (o repositório certo é o que eles já abrem, não o que você prefere)
- Quando cabe um treinamento ao vivo de 30-45 min na agenda do time, com espaço para role-play?
- Como mediremos uso (aberturas, downloads, menções em calls) e resultado (conversão da etapa-alvo)?

**Produza:** plano de adoção com: sessão de treinamento (ao vivo + gravação), TL;DR no canal do time (3 bullets + 1 link), material publicado no repositório oficial, e revisão de uso em 30 dias — com decisão explícita de ajustar ou aposentar o que não foi usado.

## Template: one-pager

```markdown
# [Produto] para [persona/segmento]
*[Subtítulo: a promessa central em uma linha]*

## O problema
[2-3 frases sobre a dor, na linguagem do comprador. Sem jargão interno.]

## Como resolvemos
[2-3 frases: o que o produto faz e o mecanismo essencial.]

## Por que [Produto]
- **[Diferencial 1]** — [resultado que ele gera]
- **[Diferencial 2]** — [resultado que ele gera]
- **[Diferencial 3]** — [resultado que ele gera]

## Prova
> "[Citação real de cliente, com nome e empresa autorizados]"
[1 métrica de resultado com fonte — se não houver, corte a seção; não invente]

## Próximo passo
[CTA específico: "Agende uma demo de 30 min" + contato nomeado, não info@]
```

Regras do one-pager: uma página literal, escaneável em 30 segundos, versão própria por persona quando as dores divergirem — o mesmo papel para CTO e CFO não convence nenhum dos dois.

## Erros comuns

- **Começar pelo deck sem diagnóstico.** Produz-se o ativo mais visível, não o mais necessário. Primeiro os gargalos do funil, depois a lista de ativos.
- **Escrever em "marketês".** Se o vendedor não falaria aquilo em uma call, ele não vai usar. Roube a linguagem das gravações de calls e valide com o time.
- **Prova frágil ou inventada.** Um número sem fonte descoberto pelo prospect queima o vendedor e o material inteiro. Claims sem dado real ficam como "A validar" e fora do campo.
- **Volume no lugar de foco.** Vinte ativos medianos perdem para três excelentes. Cada peça nova compete pela atenção do vendedor com todas as anteriores.
- **Publicar e considerar entregue.** Sem treinamento, anúncio interno e medição de uso, o material morre no repositório. Adoção é parte do escopo, não etapa opcional.
- **Material genérico para todas as personas.** O comprador técnico quer arquitetura e integração; o econômico quer ROI e risco. Uma peça só, para todos, não convence ninguém.

## Entregáveis

1. `.agents/diagnostico-enablement.md` — gargalos do funil, objeções de campo e lista priorizada de ativos
2. Roteiro do pitch deck slide a slide (título, conteúdo, nota do apresentador) — enviado ao usuário como arquivo
3. One-pager(s) por persona no template acima — enviados ao usuário como arquivo
4. `.agents/objecoes-[produto].md` — tratamento de objeções em formato rápido e completo, adaptado da biblioteca de referência
5. Plano de adoção com data de treinamento, canal de lançamento interno e métricas de uso em 30 dias

## Perguntas específicas da tarefa

Se o contexto compartilhado não cobrir, pergunte:

1. Qual ativo é a prioridade agora, e qual gargalo do funil ele deve destravar?
2. Quem vai usar: AE, SDR, sales engineer, ou o champion do lado do cliente?
3. Para qual etapa do funil e qual persona?
4. Quais são as 3 objeções mais ouvidas hoje, nas palavras dos prospects?
5. Que provas reais existem (métricas, casos, citações autorizadas)?
6. Onde o time de vendas guarda e procura material hoje?
7. Há gravações de calls ou vendedores disponíveis para entrevista rápida?

## Skills relacionadas

- **contexto-produto** — fundação de ICP, personas e diferenciais que todo ativo assume
- **posicionamento-mensagem** — a mensagem que o deck e o one-pager traduzem para o campo
- **inteligencia-competitiva** — battlecards e respostas para objeções do tipo "já usamos X"
- **ganho-perda** — evidência real de por que deals são ganhos e perdidos (alimenta o diagnóstico)
- **precificacao-pacotes** — sustentação para objeções de preço e calculadora de ROI
- **lancamento-gtm** — o cronograma que define quando o enablement precisa estar pronto
- **pesquisa-clientes** — a linguagem real de cliente que o material deve falar

## Critérios de sucesso

- ✓ A lista de ativos nasceu de um diagnóstico (calls, vendedores, funil), não de suposição
- ✓ Vendedores de referência revisaram e reconhecem a própria linguagem no material
- ✓ Toda prova tem fonte real; hipóteses estão marcadas como "A validar" e fora do material de campo
- ✓ O material foi lançado internamente com treinamento, e o uso está sendo medido
- ✓ Cada ativo tem persona e etapa do funil definidas
- ✗ Falha se: o material foi publicado sem treinamento, vendedores reescrevem o deck antes de usar, os claims não têm fonte, ou ninguém sabe dizer se algo foi usado 30 dias depois
