# Visão geral

A Bilheteria vende ingressos para eventos culturais. A pessoa vê a lista de eventos, compra ingressos (com ou sem cupom de desconto) e acompanha os pedidos em "Meus pedidos", de onde também pode cancelar.

Nesta versão não há login: a aplicação usa sempre a mesma cliente, Ana Souza.

## Eventos

Cada evento tem nome, local, data, preço do ingresso e quantidade de ingressos disponíveis. Na lista, cada evento mostra a sua situação: quantos ingressos estão disponíveis, "Esgotado" ou "Vendas encerradas".

As vendas acontecem até a véspera do evento. No dia do evento, as vendas fecham. Quando um evento está esgotado ou com as vendas encerradas, a tela não oferece o formulário de compra.

## A data de "hoje"

Para que as regras de data não dependam do dia em que a aplicação roda, ela usa uma data fixa como "hoje": 10/12/2026. Essa data pode ser trocada pela variável de ambiente `HOJE` (formato AAAA-MM-DD).

Veja também: [Compra](Compra), [Cupons](Cupons) e [Cancelamento e reembolso](Cancelamento-e-reembolso).
