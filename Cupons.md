# Cupons

1. Um cupom dá um desconto em porcentagem sobre o total do pedido.
2. O cupom vale até a data de validade, **inclusive**.
3. O código do cupom não diferencia maiúsculas de minúsculas, e espaços antes ou depois do código são ignorados.
4. Cada pedido aceita um cupom.
5. O desconto é arredondado para o centavo mais próximo.
   - Exemplo: 2 ingressos de R$ 80,00 com FREVO10: R$ 160,00 − 10% = **R$ 144,00**.

## Cupons cadastrados

| Cupom | Desconto | Válido até |
| --- | --- | --- |
| FREVO10 | 10% | 31/12/2026 |
| NATAL15 | 15% | 10/12/2026 |
| QA20 | 20% | 01/12/2026 |

## Mensagens

| Situação | Mensagem |
| --- | --- |
| Cupom que não existe | Cupom inválido. |
| Cupom fora da validade | Cupom vencido. |

> **Em aberto:** a mesma pessoa pode usar o mesmo cupom em mais de um pedido? Veja [Decisões em aberto](Decisoes-em-aberto).
