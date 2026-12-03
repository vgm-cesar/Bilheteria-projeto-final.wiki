# Dados de teste

O ambiente de teste da Bilheteria já vem com os dados abaixo. **Use estes dados nos casos de teste**: não invente eventos, preços ou datas.

## A data de "hoje"

A aplicação usa uma data fixa como "hoje": **10/12/2026**.

Para testar outra data, suba a aplicação com a variável `HOJE` (formato AAAA-MM-DD):

- Mac e Linux: `HOJE=2026-12-21 npm run dev`
- Windows (PowerShell): `$env:HOJE="2026-12-21"; npm run dev`

**Atenção:** reiniciar a aplicação volta todos os dados ao estado inicial. Um caso que precisa de outra data deve criar os próprios pedidos **depois** de subir a aplicação com essa data.

## Voltar ao estado inicial

O botão **Resetar dados**, no topo das telas, ou `POST /api/reset`. Recomendado antes de cada caso.

## Eventos

| Evento | id | Data | Preço | Ingressos disponíveis | Situação em 10/12 |
| --- | --- | --- | --- | --- | --- |
| Festival de Frevo | `festival-de-frevo` | 28/12/2026 | R$ 80,00 | 150 | Vendas abertas, 18 dias para o evento |
| Stand-up: QA de Plantão | `stand-up-qa-de-plantao` | 14/12/2026 | R$ 50,00 | 30 | Vendas abertas, 4 dias para o evento |
| Feira de Tecnologia | `feira-de-tecnologia` | 17/12/2026 | R$ 40,00 | 100 | Vendas abertas, exatamente 7 dias para o evento |
| Peça: O Bug do Milênio | `o-bug-do-milenio` | 20/12/2026 | R$ 60,00 | 0 | Esgotado |
| Concerto de Fim de Ano | `concerto-de-fim-de-ano` | 31/12/2026 | R$ 150,00 | 3 | Poucos ingressos |
| Workshop de Testes Automatizados | `workshop-de-testes` | 05/12/2026 | R$ 120,00 | 20 | Vendas encerradas |

## Cupons

| Cupom | Desconto | Válido até | Situação em 10/12 |
| --- | --- | --- | --- |
| FREVO10 | 10% | 31/12/2026 | Válido |
| NATAL15 | 15% | 10/12/2026 | Válido (último dia) |
| QA20 | 20% | 01/12/2026 | Vencido |

## Pedidos iniciais da cliente (Ana Souza)

| Pedido | Evento | Ingressos | Cupom | Valor pago | Status |
| --- | --- | --- | --- | --- | --- |
| #1 | Festival de Frevo | 2 | — | R$ 160,00 | Pago |
| #2 | Stand-up: QA de Plantão | 1 | — | R$ 50,00 | Pago |
| #3 | Festival de Frevo | 1 | — | R$ 80,00 | Cancelado |

Novos pedidos recebem os números seguintes (#4, #5…).

## API

| Rota | O que faz |
| --- | --- |
| `GET /api/eventos` e `GET /api/eventos/:id` | Eventos |
| `GET /api/pedidos` | Pedidos da cliente |
| `POST /api/pedidos` com `{ "eventoId", "quantidade", "cupom"? }` | Compra |
| `POST /api/pedidos/:id/cancelar` | Cancelamento; responde com `reembolsoCentavos` |
| `POST /api/reset` | Volta ao estado inicial |

A API devolve valores em centavos e, nos erros de regra, status 422 com `{ "erro": "mensagem" }`. As mensagens de sucesso ("Compra realizada!…", "Pedido cancelado…") aparecem só nas telas.
