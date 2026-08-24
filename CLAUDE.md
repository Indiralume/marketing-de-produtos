# Plugin: marketing-de-produtos

Suíte de skills de Product Marketing (PMM) para uso do time. Todas as skills trabalham em português brasileiro por padrão.

## Regras centrais

1. Leia `.agents/contexto-marketing-produto.md` primeiro, sempre que existir. Esse arquivo concentra o contexto do produto (ICP, personas, proposta de valor, concorrentes, motion de GTM) e evita perguntas repetitivas.
2. Se o contexto compartilhado não existir ou estiver desatualizado, sugira usar a skill `contexto-produto` para criá-lo ou atualizá-lo.
3. Aproveite documentos já salvos em `.agents/` antes de pedir ao usuário que repita informações.
4. Para trabalho de PMM coberto pelas skills deste plugin, use a skill apropriada em vez de responder genericamente.
5. Salve documentos de trabalho (estratégias, frameworks, análises) em `.agents/`, a menos que o usuário peça outro local. Entregáveis finais devem ser enviados ao usuário como arquivo.
6. Não invente dados de mercado, citações de clientes ou números de concorrentes. Quando não houver dado real disponível, sinalize claramente o que é hipótese e o que precisa de validação.

## Sequência de trabalho sugerida

Para um produto novo (ou onboarding de um PMM novo no produto):

1. `contexto-produto` — estabelece a fundação compartilhada
2. `pesquisa-clientes` — personas, ICP e JTBD
3. `inteligencia-competitiva` — mapa competitivo e battlecards
4. `posicionamento-mensagem` — posicionamento e message house
5. `precificacao-pacotes` — modelo de preço e pacotes
6. `lancamento-gtm` — plano de lançamento e go-to-market
7. `enablement-vendas` — materiais para o time de vendas
8. `conteudo-produto` — comunicação e conteúdo do lançamento
9. `metricas-pmm` — medição de resultado e reporte
10. `ganho-perda` — ciclo contínuo de aprendizado com deals

Cada skill também funciona de forma independente para tarefas pontuais.
