# marketing-de-produtos

Plugin completo de Product Marketing (PMM) em português brasileiro. Dez skills divididas por especialidade, cobrindo o ciclo inteiro do trabalho de um PMM — da fundação de contexto ao aprendizado pós-venda.

## Como funciona

O plugin gira em torno de um arquivo de contexto compartilhado: `.agents/contexto-marketing-produto.md`. A skill `contexto-produto` cria esse arquivo uma única vez; todas as outras skills o leem antes de fazer perguntas. Resultado: você responde às perguntas fundamentais uma vez, e todo o material produzido (posicionamento, battlecards, planos de lançamento, conteúdo) sai coerente entre si.

## Skills por especialidade

| Especialidade | Skill | O que faz |
|---|---|---|
| Fundação | `contexto-produto` | Cria e mantém o contexto compartilhado do produto (ICP, personas, proposta de valor, concorrentes, motion) |
| Posicionamento & Mensagem | `posicionamento-mensagem` | Posicionamento (April Dunford), declaração de posicionamento, message house, matriz de diferenciação |
| Pesquisa & Insight | `pesquisa-clientes` | ICP, personas baseadas em evidência, JTBD, voz do cliente, roteiros de entrevista |
| Pesquisa & Insight | `ganho-perda` | Programa de win/loss: entrevistas, análise agregada e relatório trimestral |
| Inteligência Competitiva | `inteligencia-competitiva` | Mapa competitivo, pesquisa de concorrentes, battlecards, páginas comparativas, monitoramento |
| Precificação | `precificacao-pacotes` | Métrica de valor, modelos de preço, tiers, disposição a pagar, mudanças de preço |
| Go-to-Market | `lancamento-gtm` | Tiers de lançamento, plano cross-funcional, cronograma reverso, brief de 1 página, checklist |
| Sales Enablement | `enablement-vendas` | Pitch deck, one-pager, biblioteca de objeções, roteiro de demo, adoção do material |
| Conteúdo & Comunicação | `conteudo-produto` | Anúncio de lançamento, e-mail, release notes, social, in-app, press release |
| Métricas & Reporte | `metricas-pmm` | Árvore de métricas de PMM, metas por tier, leitura pós-lançamento, relatório executivo |

## Sequência sugerida para um produto novo

`contexto-produto` → `pesquisa-clientes` → `inteligencia-competitiva` → `posicionamento-mensagem` → `precificacao-pacotes` → `lancamento-gtm` → `enablement-vendas` → `conteudo-produto` → `metricas-pmm` → `ganho-perda` (ciclo contínuo)

## Instalação

Abra o arquivo `marketing-de-produtos.plugin` no app desktop do Claude (Cowork) e clique para instalar. Compartilhe o mesmo arquivo com o time para que todos usem as mesmas skills.
