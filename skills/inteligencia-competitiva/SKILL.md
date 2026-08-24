---
name: inteligencia-competitiva
description: "Mapeia o cenário competitivo, conduz pesquisa estruturada de concorrentes com fontes reais, produz battlecards prontos para vendas, páginas comparativas e rotina de monitoramento contínuo. Use ao preparar o time para deals competitivos, analisar um concorrente novo, responder 'como ganhamos de X', criar página 'nós vs. X' ou montar acompanhamento do mercado. Gatilhos: 'battlecard,' 'análise de concorrente,' 'pesquisa competitiva,' 'compare a gente com X,' 'alternativa a X,' 'como ganhamos de X,' 'monitorar concorrentes,' 'cenário competitivo.'"
metadata:
  version: 0.1.0
---

# Inteligência Competitiva

Inteligência competitiva existe para uma coisa: ajudar o time a ganhar deals e defender posicionamento com fatos, não com achismo. Um dossiê de 40 páginas que ninguém abre vale menos que um battlecard de uma página que o vendedor consulta no meio da call. Esta skill transforma pesquisa dispersa em três artefatos acionáveis — mapa do cenário, battlecard e página comparativa — e instala a rotina que os mantém vivos.

## Antes de começar

**Verifique o contexto de marketing de produto:**
- Procure `.agents/contexto-marketing-produto.md`
- Se existir, leia por completo
- Só pergunte o que não estiver coberto lá ou for específico desta tarefa
- Se não existir, sugira: "Quer que eu crie o contexto de marketing de produto primeiro? Isso economiza perguntas daqui em diante."

## Princípios centrais

1. **Fatos verificáveis, nunca inventados.** Cada afirmação sobre um concorrente precisa de fonte: página do site, pricing page, release notes, review público. Quando disponível, use busca na web para checar as fontes reais e cite-as com data. O que não puder ser verificado entra como "A validar" — um battlecard com dado inventado destrói a confiança de vendas na primeira call em que o prospect corrige o vendedor.

2. **O status quo é concorrente.** Em muitos mercados, a maioria dos deals não é perdida para outro fornecedor — é perdida para "não decidir nada" ou para a planilha que já funciona. Se o mapa competitivo só lista empresas, ele está incompleto.

3. **Posicionamento vence corrida de features.** Perseguir paridade de funcionalidades é uma corrida sem chegada. É mais eficaz mudar o critério de decisão: reposicionar a conversa para a dimensão em que você é genuinamente melhor, e reconhecer abertamente onde o concorrente é forte — reconhecer força alheia gera credibilidade para tudo o mais que você disser.

4. **Feito para ser usado em 30 segundos.** Vendas consulta material competitivo sob pressão, minutos antes (ou durante) uma call. Se o artefato não responde "o que eu falo agora?" em meia página, ele falhou, por mais completo que seja.

5. **Inteligência é rotina, não projeto.** Concorrente muda preço, lança feature, troca mensagem. Material competitivo com mais de um trimestre sem revisão é passivo, não ativo: induz o time ao erro com confiança.

## O ciclo MAPA

O trabalho segue quatro movimentos: **M**apear o cenário, **A**purar cada concorrente prioritário, **P**roduzir os artefatos de combate, **A**companhar continuamente. As etapas abaixo percorrem o ciclo.

### Etapa 1 — Mapear o cenário competitivo

Classifique as alternativas do cliente em três grupos:

- **Diretos:** mesma categoria, mesmo comprador, solução semelhante.
- **Indiretos:** resolvem o mesmo problema por outro caminho (agência, ferramenta genérica, processo manual estruturado).
- **Status quo:** planilha, e-mail, "do jeito que sempre foi" ou simplesmente não decidir.

Priorize 3 a 5 nomes para análise profunda usando quatro critérios: frequência com que aparecem em deals, sobreposição de ICP, momentum de mercado e ameaça estratégica (estão entrando no seu espaço?). Dados de ganho/perda, quando existirem, são a melhor base para essa priorização.

**Pergunte:** Para quem vocês mais perdem deals hoje? Que percentual se perde para "nenhuma decisão"? Algum entrante recente preocupa?

**Produza:** mapa do cenário em `.agents/mapa-competitivo.md` — tabela com concorrente, tipo (direto/indireto/status quo), frequência em deals e prioridade de análise.

### Etapa 2 — Apurar cada concorrente prioritário

Pesquise apenas fontes públicas e legítimas, e registre a fonte + data de cada achado:

- **Site e pricing page:** posicionamento declarado, categoria reivindicada, público-alvo, modelo e faixas de preço.
- **Release notes / changelog / blog:** direção do produto e velocidade de entrega.
- **Reviews (G2, Capterra, app stores, Reclame AQUI, Google):** o que clientes reais elogiam e do que reclamam — as reclamações recorrentes são matéria-prima das suas armadilhas de discovery.
- **Vagas abertas:** revelam prioridades estratégicas (contratando para IA? expansão internacional? enterprise?).
- **LinkedIn e imprensa:** crescimento de headcount, rodadas, parcerias, movimentos de liderança.

Complemente com fontes internas: entrevistas de ganho/perda, feedback do time de vendas e relatos de clientes que migraram do concorrente. Não se passe por prospect com identidade falsa nem use material confidencial — além de antiético, um vazamento custa mais do que qualquer insight vale.

Para cada concorrente, sintetize com honestidade: onde eles são genuinamente melhores, onde vocês vencem de forma consistente, e o que ainda é hipótese.

**Pergunte:** O que vendas ouve dos prospects sobre esse concorrente? Já perdemos ou ganhamos deals recentes contra ele — e por quê?

**Produza:** brief de 2-3 páginas por concorrente em `.agents/concorrente-[nome].md`, com seção de fontes ao final e hipóteses marcadas como "A validar".

### Etapa 3 — Produzir o battlecard

O battlecard é o destilado da pesquisa para uso em campo. Versão resumida:

```markdown
# Battlecard — [Concorrente]

**Quem são:** [uma frase] · **Preço típico:** [faixa + fonte]
**Como se posicionam:** [tagline/categoria deles]

## Quando ganhamos / quando perdemos
- Ganhamos quando: [cenário 1], [cenário 2]
- Perdemos quando: [cenário 1], [cenário 2]

## Mensagem-chave
"Diferente de [concorrente], que [abordagem deles], nós [nossa
abordagem] — o que significa [resultado para o cliente]."

## Eles dizem que... → responda assim
- "[alegação 1]" → [reconheça + redirecione]
- "[alegação 2]" → [reconheça + redirecione]

## Armadilhas (perguntas de discovery)
1. [pergunta que expõe limitação documentada deles]
2. [pergunta que valoriza seu diferencial]

## Não fale
- ✗ [alegação que não temos como sustentar]

Atualizado em: [data] · Fontes: [links]
```

A versão completa — com comparação por capacidade, prova social e regras de engajamento — está em [references/template-battlecard.md](references/template-battlecard.md). Use-a como base do entregável final.

**Pergunte:** Em que estágio do funil o concorrente costuma aparecer? Há citações ou casos reais de clientes que migraram dele?

**Produza:** battlecard preenchido a partir do template completo, salvo em `.agents/battlecard-[nome].md` e enviado ao usuário como arquivo.

### Etapa 4 — Produzir a página comparativa (opcional, pública)

Páginas "Nós vs. X" e "Alternativas a X" capturam busca de fundo de funil. A regra de ouro: reconhecer o ponto forte do concorrente logo no resumo. Isso soa contraintuitivo, mas é o que faz o leitor confiar no resto da página.

```markdown
# [Seu produto] vs. [Concorrente]

## Resumo
[Concorrente] é uma boa opção para [ponto forte real deles].
[Seu produto] foi feito para [seu ponto ideal]. Se [prioridade
do comprador], somos a escolha melhor porque [diferencial].

## Comparação
| Capacidade | [Seu produto] | [Concorrente] |
|---|---|---|
| [seu diferencial] | ✓ [detalhe] | Limitado |
| [ponto forte deles] | Parcial | ✓ [reconheça] |

## Por que clientes migram de [Concorrente]
1. [motivo com citação real ou marcado "A validar"]

## Como migrar
[2-3 passos + prazo realista]

## [CTA: teste grátis / fale com vendas]
```

Cada linha da tabela precisa de lastro em fonte verificada — página comparativa com dado errado é munição jurídica e reputacional para o concorrente.

**Pergunte:** Existe volume de busca por "[concorrente] alternativa" no seu mercado? Quem aprova conteúdo público comparativo (jurídico envolvido?)?

**Produza:** rascunho da página em `.agents/pagina-comparativa-[nome].md`.

### Etapa 5 — Instalar a rotina de monitoramento

- **Semanal (15 min):** blog, release notes e vagas dos concorrentes prioritários; alertas de nome da marca.
- **Mensal:** revisão da pricing page (screenshots com data — pricing pages mudam sem aviso), novos reviews e tendência de ganho/perda do mês.
- **Trimestral:** atualização dos battlecards, revisão do mapa (entrantes e saídas) e briefing para vendas e liderança.

O objetivo da cadência é que nenhum artefato passe de um trimestre sem revisão, porque material desatualizado gera erro com confiança — o pior tipo de erro.

**Pergunte:** Quem será dono dessa rotina? Existe canal (Slack/Teams) para publicar achados semanais?

**Produza:** rotina documentada em `.agents/rotina-monitoramento-competitivo.md` com responsável, cadência e fontes por concorrente.

## Erros comuns

- **Dossiê enciclopédico:** 40 páginas que ninguém lê. Profundidade fica no brief; campo recebe uma página.
- **FUD e ataque público:** falar mal de concorrente soa desespero e convida retaliação. Compare em cima de fatos e casos de uso.
- **Só features, nada de estratégia:** tabela de checkmarks sem narrativa não muda critério de decisão de ninguém.
- **Fingir que o concorrente não tem pontos fortes:** o prospect já fez a demo deles; negar o óbvio queima sua credibilidade.
- **Dado sem fonte nem data:** "eles cobram caro" não é inteligência. "Plano Pro a R$ X/usuário/mês (pricing page, jul/2026)" é.
- **Material órfão:** battlecard sem dono e sem cadência de revisão apodrece em um trimestre.

## Entregáveis

1. `.agents/mapa-competitivo.md` — cenário classificado e priorizado
2. `.agents/concorrente-[nome].md` — brief de pesquisa por concorrente prioritário, com fontes
3. `.agents/battlecard-[nome].md` — battlecard completo (base: [references/template-battlecard.md](references/template-battlecard.md)), também enviado ao usuário como arquivo
4. `.agents/pagina-comparativa-[nome].md` — rascunho da página pública, quando aplicável
5. `.agents/rotina-monitoramento-competitivo.md` — cadência, fontes e responsável

## Perguntas específicas da tarefa

Se faltar contexto, pergunte:

1. Qual concorrente é o foco agora, e com que frequência ele aparece em deals?
2. Que percentual de deals se perde para status quo / "nenhuma decisão"?
3. O que as entrevistas de ganho/perda já revelaram sobre ele?
4. Existe battlecard ou página comparativa em uso hoje? Onde vendas guarda esse material?
5. Qual é o maior obstáculo ao competir com ele: preço, marca, feature, relacionamento?
6. Posso usar busca na web para verificar site, preços e reviews do concorrente?

## Skills relacionadas

- **contexto-produto** — fundação de ICP, proposta de valor e cenário competitivo inicial
- **ganho-perda** — a melhor fonte primária de inteligência competitiva
- **posicionamento-mensagem** — transforma os achados em narrativa de diferenciação
- **enablement-vendas** — distribui e treina o time nos battlecards
- **precificacao-pacotes** — usa a análise competitiva de preço produzida aqui

## Critérios de sucesso

- ✓ Vendas consulta o battlecard de verdade e a taxa de vitória contra o concorrente é acompanhada
- ✓ Toda afirmação sobre concorrente tem fonte e data; hipóteses estão marcadas como "A validar"
- ✓ Pontos fortes do concorrente estão reconhecidos com honestidade
- ✓ Existe rotina de monitoramento com dono e cadência definidos
- ✗ Falha se: o material tem dado inventado ou sem fonte, passa de um trimestre sem revisão, depende de FUD, ou é longo demais para uso em call
