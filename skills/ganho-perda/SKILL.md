---
name: ganho-perda
description: "Desenha e opera um programa contínuo de análise ganho-perda (win/loss): amostragem de deals, entrevistas neutras com compradores, análise individual de deals, agregação trimestral por taxonomia de motivos e relatório para liderança com recomendações acionáveis. Use quando precisar: entender por que deals são ganhos ou perdidos, montar um programa de win/loss, entrevistar um comprador após a decisão, agregar motivos de perda do trimestre ou reportar tendências competitivas. Gatilhos: 'win/loss,' 'ganho-perda,' 'por que perdemos,' 'por que ganhamos,' 'análise de deals perdidos,' 'entrevista pós-decisão,' 'relatório de perdas,' 'taxa de vitória.'"
metadata:
  version: 0.1.0
---

# Análise Ganho-Perda

O comprador que acabou de decidir é a fonte mais honesta de verdade competitiva que existe — e a maioria das empresas nunca fala com ele. Em vez disso, confia no campo "motivo da perda" do CRM, preenchido às pressas pelo vendedor que perdeu o deal, com todos os vieses que isso implica. Um programa de ganho-perda bem desenhado substitui essa ficção por evidência: entrevistas neutras, análise deal a deal e agregação trimestral que diz à liderança onde o produto, o preço, a mensagem ou o processo de vendas estão custando receita.

## Antes de começar

**Verifique o contexto de marketing de produto:**
- Procure `.agents/contexto-marketing-produto.md`
- Se existir, leia por completo
- Só pergunte o que não estiver coberto lá ou for específico desta tarefa
- Se não existir, sugira: "Quer que eu crie o contexto de marketing de produto primeiro? Isso economiza perguntas daqui em diante."

## Princípios centrais

1. **A gravação vale mais que o campo do CRM.** O motivo registrado pelo vendedor mistura autodefesa, pressa e a versão educada que o comprador contou para encerrar a conversa. "Perdemos por preço" frequentemente esconde "não vimos valor suficiente para esse preço" — diagnósticos opostos com tratamentos opostos. Ouça a transcrição ou o comprador; use o CRM apenas como ponto de partida.
2. **Neutralidade é pré-requisito, não detalhe.** O comprador não diz a verdade completa para quem tentou lhe vender. Quem entrevista deve ser alguém sem pele no deal — PMM, pesquisa, ou terceiro contratado — e nunca o AE da conta. É isso que transforma cortesia em franqueza.
3. **Ganhos ensinam tanto quanto perdas.** Programas que só olham perdas descobrem o que consertar, mas não o que amplificar. Saber por que vocês ganham de verdade (que raramente é o motivo que o pitch enfatiza) alimenta posicionamento e enablement diretamente.
4. **Deal isolado é anedota; agregado é padrão.** Uma entrevista dramática não deve redirecionar o roadmap. As decisões saem da agregação trimestral, quando os motivos são contados sobre uma amostra razoável — e mesmo aí, amostras pequenas pedem o rótulo "A validar".
5. **Programa sem recomendação acionável morre.** Se o relatório trimestral não muda nada — um ajuste de mensagem, uma prioridade de roadmap, um treino de vendas —, o programa perde patrocínio. Cada relatório termina com recomendações com dono e prazo sugeridos.

## Framework: o ciclo ganho-perda

O programa opera em ciclo contínuo de quatro estágios:

1. **Amostragem** — selecionar deals fechados (ganhos E perdidos) de forma representativa
2. **Entrevista** — conversa neutra de 30 minutos com o decisor, 1-2 semanas após a decisão
3. **Análise do deal** — resumo individual com motivos classificados na taxonomia
4. **Agregação trimestral** — padrões, tendências e relatório para liderança

A **taxonomia de motivos** que atravessa o ciclo (classifique cada deal em 1-3 motivos, com um primário):

| Motivo | O que captura |
|---|---|
| Produto | funcionalidade ausente ou inferior, usabilidade, integrações |
| Preço | valor percebido versus custo, estrutura de pacote, orçamento |
| Concorrência | força do concorrente: marca, prova, incumbência, ecossistema |
| Timing | prioridade adiada, "não agora", mudança interna no comprador |
| Processo de venda | demo fraca, lentidão, desalinhamento de discurso, follow-up |
| Champion | patrocinador interno fraco, ausente ou que trocou de empresa |

Mantenha a taxonomia estável entre trimestres — é a consistência que permite ler tendência.

## Processo passo a passo

### Etapa 1 — Desenhar o programa

**Pergunte:** Quantos deals fecham por trimestre? Quem tem neutralidade e tempo para entrevistar (PMM? terceiro?)? Que incentivo podemos oferecer ao entrevistado (vale-presente, doação, resumo do estudo)? Quem patrocina o programa na liderança?

**Produza:** Documento de desenho em `.agents/ganho-perda-programa.md` cobrindo: meta de entrevistas por trimestre (referência: 8-15, metade ganhos e metade perdas — a proporção importa mais que o volume), critérios de amostragem (variar segmento, concorrente e tamanho; não entrevistar só as perdas doloridas), responsável pelas entrevistas, incentivo, e fluxo de agendamento. O convite funciona melhor vindo de alguém neutro, posicionado como pesquisa ("queremos aprender, não reabrir a venda") — deixe explícito que não haverá tentativa de reversão.

### Etapa 2 — Preparar cada entrevista

**Pergunte:** O que o CRM e as notas do AE dizem sobre o deal? Que concorrente estava na disputa? Onde o processo travou?

**Produza:** Ficha de preparação de uma página por deal. Trate o motivo do CRM como hipótese a testar, nunca como fato. Se houver gravações de calls do ciclo de venda, ouça antes — a discrepância entre o que o comprador disse durante a venda e o que dirá agora já é dado.

### Etapa 3 — Conduzir a entrevista

**Pergunte:** (ao comprador, seguindo o roteiro abaixo) — sempre pedindo história e comportamento, nunca validação das suas hipóteses.

**Produza:** Gravação com permissão + transcrição. Regras de condução: abra deixando claro que a decisão não será contestada; ouça 80% do tempo; aprofunde com "o que exatamente pesou nisso?"; quando o comprador citar preço, sempre pergunte "caro em relação a quê?" antes de aceitar a resposta.

### Etapa 4 — Analisar o deal individual

**Pergunte:** O que o comprador disse de fato (citações), o que isso implica, e em que motivos da taxonomia o deal se classifica? O motivo real bate com o campo do CRM?

**Produza:** Resumo de 1 página por deal: contexto, narrativa da decisão em 5 linhas, motivo primário e secundários classificados, 2-3 citações verbatim, discrepância CRM × entrevista, e um aprendizado acionável. Distribua o resumo para vendas e produto no mesmo ciclo — o valor do dado fresco decai rápido.

### Etapa 5 — Agregar e reportar por trimestre

**Pergunte:** Quais motivos cresceram ou caíram versus o trimestre anterior? Contra qual concorrente a taxa de vitória mudou? Que hipótese os dados refutam? O que recomendamos, com que dono?

**Produza:** Relatório trimestral para liderança usando o template completo em [references/relatorio-trimestral.md](references/relatorio-trimestral.md): amostra e método, motivos de ganho e de perda quantificados, recorte por concorrente, discrepâncias CRM × entrevistas, citações-destaque e 3-5 recomendações acionáveis com dono sugerido. Apresente ao vivo para o grupo de liderança — relatório enviado por e-mail sem discussão não gera decisão.

### Etapa 6 — Fechar o ciclo

**Pergunte:** Que recomendações do trimestre passado foram implementadas? O efeito aparece nos números deste trimestre?

**Produza:** Seção de acompanhamento no relatório seguinte, ligando recomendações passadas a resultados. É esse encadeamento que justifica o programa perante a liderança.

## Template: roteiro de entrevista win/loss

Adapte os colchetes; para perdas e ganhos o roteiro é o mesmo, com ênfases diferentes.

```markdown
# Entrevista ganho-perda — [empresa] · [ganho/perda] · [data da decisão]

## Abertura (3 min)
- Agradecer; reforçar: "a decisão está tomada e não vou tentar mudá-la —
  quero só entender como ela aconteceu." Pedir permissão para gravar.

## O contexto (5 min)
- "O que estava acontecendo na empresa quando vocês decidiram buscar uma solução?"
- "O que vocês usavam antes, e por que deixou de servir?"

## O processo de decisão (10 min)
- "Me conte a história da avaliação, do início ao fim."
- "Quais opções entraram na disputa? Como cada uma chegou até vocês?"
- "Quais eram os 3 critérios que mais pesavam? Quem definiu esses critérios?"
- "Quem participou da decisão, e o que importava para cada pessoa?"

## A decisão (10 min)
- [Perda] "O que a opção escolhida ofereceu que nós não oferecemos?"
- [Perda] "Houve um momento em que saímos da disputa? O que aconteceu ali?"
- [Ganho] "O que quase fez vocês escolherem outra opção?"
- [Ganho] "Qual foi o fator decisivo de verdade — não o oficial, o real?"
- "Como o preço entrou na conversa? Caro/justo em relação a quê?"
- "O que o nosso time de vendas fez de melhor? E de pior?"

## Percepção e fechamento (5 min)
- "Como você nos descreveria hoje para um colega de outra empresa?"
- "O que poderíamos ter feito diferente para mudar o resultado?"
- [Perda] "O que precisaria mudar para nos reconsiderarem no futuro?"
- "Que pergunta importante eu não fiz?"
```

## Erros comuns

- **Confiar no motivo do CRM.** É a versão do vendedor sobre a versão educada do comprador. Sirva-se dele como hipótese; a verdade está na entrevista e na gravação.
- **Deixar o AE entrevistar o próprio deal.** O comprador vai repetir a versão educada, e o programa produzirá confirmação, não aprendizado.
- **Entrevistar só perdas.** Metade do valor está em descobrir por que vocês ganham — quase nunca é o motivo que o pitch destaca.
- **Amostra enviesada.** Analisar apenas os deals que o time quer discutir (as perdas revoltantes, os ganhos heroicos) distorce o agregado. Amostre com critério definido antes.
- **Reagir a cada entrevista.** Uma história forte não é tendência. Registre, distribua, mas mude estratégia apenas no agregado.
- **Relatório sem dono nem prazo.** Achados sem recomendação atribuída viram leitura interessante e nada mais.
- **Aceitar "preço" como resposta final.** Sem o follow-up "em relação a quê?", preço absorve todos os outros motivos e o diagnóstico sai errado.

## Entregáveis

1. `.agents/ganho-perda-programa.md` — desenho do programa (amostragem, entrevistador, incentivo, metas)
2. Roteiro de entrevista adaptado ao produto (a partir do template acima)
3. `.agents/ganho-perda-deals/` — um resumo de 1 página por deal analisado
4. `.agents/ganho-perda-relatorio-[trimestre].md` — relatório trimestral agregado ([template](references/relatorio-trimestral.md))
5. Relatório trimestral enviado ao usuário como arquivo, pronto para apresentação à liderança
6. Atualização do cenário competitivo em `.agents/contexto-marketing-produto.md` com os padrões confirmados

## Perguntas específicas da tarefa

Se o contexto compartilhado não cobrir, pergunte:

1. Isto é para desenhar o programa do zero, rodar entrevistas ou agregar o trimestre?
2. Quantos deals fecham por trimestre, e qual é a taxa de vitória atual (se conhecida)?
3. Existem gravações/transcrições de calls de venda disponíveis (plataforma de conversation intelligence)?
4. Quem pode entrevistar com neutralidade? Há orçamento para incentivo ou fornecedor externo?
5. Que decisão a liderança espera que este ciclo informe (roadmap, preço, mensagem, treino de vendas)?

## Skills relacionadas

- `contexto-produto` — recebe os padrões competitivos confirmados pelo programa
- `pesquisa-clientes` — método-irmão: JTBD e entrevistas com foco mais amplo que a decisão de compra
- `inteligencia-competitiva` — consome os recortes por concorrente para battlecards
- `posicionamento-mensagem` — usa os motivos reais de ganho como matéria-prima de diferenciação
- `enablement-vendas` — transforma achados de processo de venda em treino e material
- `precificacao-pacotes` — recebe os achados de preço já destrinchados ("caro em relação a quê")
- `metricas-pmm` — acompanha taxa de vitória e cobertura do programa ao longo do tempo

## Critérios de sucesso

- ✓ A amostra do trimestre inclui ganhos e perdas, com critério de seleção definido antes das entrevistas
- ✓ Nenhuma entrevista foi conduzida por alguém com interesse no deal
- ✓ Cada deal analisado tem citações verbatim e classificação na taxonomia, e as discrepâncias com o CRM estão documentadas
- ✓ O relatório trimestral quantifica motivos, compara com o trimestre anterior e termina em recomendações com dono
- ✓ Pelo menos uma crença interna foi confirmada ou refutada com evidência — e conclusões de amostra pequena estão marcadas "A validar"
- ✗ Falha se: o programa só entrevista perdas, o AE entrevista os próprios deals, os motivos vêm do CRM sem verificação, ou dois relatórios seguidos não geraram nenhuma mudança
