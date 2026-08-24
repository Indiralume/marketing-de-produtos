---
name: contexto-produto
description: "Estabelece o contexto fundamental de product marketing que as demais skills do plugin consultam. Use ao iniciar trabalho em um produto novo, planejar um lançamento, fazer onboarding em um novo papel de PMM, ou quando outra skill de PMM precisar de contexto. Gatilhos: 'configurar contexto do produto,' 'produto novo,' 'criar contexto de PMM,' 'sou novo nesse produto,' 'me ajude a entender nosso posicionamento,' 'iniciar marketing de produto.' Esta skill cria `.agents/contexto-marketing-produto.md`, que as outras skills leem para evitar perguntas repetitivas."
metadata:
  version: 0.1.0
  skill_type: meta
---

# Contexto de Marketing de Produto

Esta é a skill de fundação do plugin. Ela cria e mantém um único arquivo de contexto compartilhado — `.agents/contexto-marketing-produto.md` — que todas as outras skills consultam antes de fazer perguntas. O objetivo é simples: o usuário responde às perguntas fundamentais **uma vez**, e todo o trabalho de PMM subsequente parte desse alicerce.

## Por que isso importa

Trabalho de product marketing de qualidade depende de contexto consistente: quem é o cliente ideal, contra quem competimos, qual promessa fazemos. Sem um repositório central, cada tarefa recomeça do zero, as respostas divergem entre sessões, e o material produzido fica incoerente entre si. Um contexto central bem mantido é o que faz dez skills se comportarem como um único time.

## Antes de começar

1. Verifique se `.agents/contexto-marketing-produto.md` já existe.
2. **Se existir:** leia por completo e pergunte ao usuário o que ele quer atualizar ou complementar. Nunca sobrescreva o arquivo inteiro sem confirmar — atualize seções específicas.
3. **Se não existir:** antes de perguntar qualquer coisa, procure fontes que permitam rascunhar um V1 automaticamente: README do projeto, site/landing page do produto, decks e documentos que o usuário tenha compartilhado. Apresente o rascunho e peça correções — revisar é muito mais rápido do que responder um questionário.

## Processo de entrevista

Conduza como uma conversa, seção por seção. Não despeje todas as perguntas de uma vez. Para cada seção, faça as perguntas, registre as respostas no arquivo e siga adiante. Se o usuário não souber responder algo, registre como "A validar" — uma lacuna visível vale mais que uma invenção plausível.

### Seção 1 — Fundamentos do produto

- O que é o produto, em uma frase?
- Que problema ele resolve, e para quem?
- Qual é a categoria de mercado (como o cliente descreveria o que vocês vendem)?
- Qual é o modelo de negócio (B2B, B2C, PLG, vendas assistidas, marketplace)?
- Em que estágio está (pré-lançamento, crescimento, maturidade)?

### Seção 2 — Perfil de cliente ideal (ICP)

- Que tipo de empresa ou pessoa extrai mais valor do produto?
- Tamanho, segmento, geografia, maturidade?
- Quais sinais indicam que um prospect tem "fit" alto? E quais indicam fit baixo (anti-ICP)?

### Seção 3 — Personas de compra

Para cada persona relevante (comprador econômico, usuário final, influenciador técnico):

- Cargo e responsabilidades
- Dores principais no dia a dia
- O que essa pessoa ganha se o produto der certo?
- Que objeções ela costuma levantar?

### Seção 4 — Proposta de valor e provas

- Qual é a promessa central do produto?
- Quais são os 2-3 diferenciais que só vocês entregam (únicos, prováveis, sustentáveis)?
- Quais provas existem: métricas de resultado, casos de clientes, depoimentos, certificações?

### Seção 5 — Cenário competitivo

- Contra quem vocês perdem deals? (concorrentes diretos)
- Quais alternativas o cliente usa hoje, incluindo planilha e "não fazer nada"?
- Em uma frase por concorrente: quando eles ganham, quando vocês ganham?

### Seção 6 — Motion de go-to-market

- Como o produto é vendido hoje (self-service, inside sales, field sales, parceiros)?
- Quais canais trazem pipeline (inbound, outbound, comunidade, paid, eventos)?
- Qual é o ciclo médio de venda e o ticket médio?

### Seção 7 — Mensagem atual

- Existe tagline, posicionamento ou message house em uso? Cole aqui.
- Que linguagem os clientes usam para descrever o produto (citações reais, se houver)?
- Que palavras a marca evita?

## Estrutura do arquivo de contexto

Crie `.agents/contexto-marketing-produto.md` exatamente com esta estrutura:

```markdown
# Contexto de Marketing de Produto — [Nome do Produto]

> Última atualização: [data] · Mantido por: [nome]
> Itens marcados como **A validar** são hipóteses, não fatos confirmados.

## Fundamentos do produto
- **Produto:** ...
- **Problema que resolve:** ...
- **Categoria:** ...
- **Modelo de negócio:** ...
- **Estágio:** ...

## Perfil de cliente ideal (ICP)
- **Descrição:** ...
- **Sinais de fit alto:** ...
- **Anti-ICP:** ...

## Personas de compra
### [Persona 1 — cargo]
- **Dores:** ...
- **Ganhos:** ...
- **Objeções típicas:** ...

## Proposta de valor
- **Promessa central:** ...
- **Diferenciais:** ...
- **Provas:** ...

## Cenário competitivo
| Concorrente/Alternativa | Quando eles ganham | Quando nós ganhamos |
|---|---|---|
| ... | ... | ... |

## Motion de go-to-market
- **Modelo de venda:** ...
- **Canais principais:** ...
- **Ciclo e ticket médio:** ...

## Mensagem atual
- **Tagline/posicionamento em uso:** ...
- **Linguagem do cliente (citações):** ...
- **Palavras a evitar:** ...

## Notas e pendências
- ...
```

## Perguntas a NÃO aprofundar aqui

Esta skill estabelece a fundação; profundidade é papel das skills especialistas. Não conduza aqui:

- Desenvolvimento completo de posicionamento e message house → `posicionamento-mensagem`
- Battlecards e análise competitiva detalhada → `inteligencia-competitiva`
- Pesquisa de personas com dados primários e JTBD → `pesquisa-clientes`
- Estratégia de preço → `precificacao-pacotes`
- Plano de lançamento → `lancamento-gtm`

Se o usuário quiser aprofundar um desses temas durante a entrevista, registre o essencial no contexto e sugira a skill correspondente.

## Como as outras skills usam este arquivo

1. **Verificam** se `.agents/contexto-marketing-produto.md` existe.
2. **Leem o arquivo inteiro** antes de fazer qualquer pergunta.
3. **Só perguntam o que falta** ou o que é específico da tarefa em questão.
4. **Sugerem rodar esta skill** quando o contexto não existir.

## Entregáveis

1. `.agents/contexto-marketing-produto.md` criado ou atualizado
2. Resumo em conversa do que foi registrado e das lacunas marcadas como "A validar"
3. Sugestão da próxima skill mais útil, conforme o objetivo do usuário

## Skills relacionadas

Todas as skills do plugin dependem desta: `posicionamento-mensagem`, `pesquisa-clientes`, `ganho-perda`, `inteligencia-competitiva`, `precificacao-pacotes`, `lancamento-gtm`, `enablement-vendas`, `conteudo-produto`, `metricas-pmm`.

## Critérios de sucesso

- ✓ O arquivo existe, segue a estrutura padrão e cabe em uma leitura de 5 minutos
- ✓ Hipóteses estão claramente separadas de fatos confirmados ("A validar")
- ✓ O usuário confirmou o conteúdo — nada foi inventado sem sinalização
- ✗ Falha se: o arquivo repete jargão interno sem tradução para linguagem de cliente, mistura desejo com realidade, ou foi sobrescrito sem confirmação
