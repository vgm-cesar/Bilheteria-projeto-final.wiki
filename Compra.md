# Compra

Na tela do evento, a pessoa informa a quantidade de ingressos e, se tiver, um cupom (veja [Cupons](Cupons)). O botão que conclui a compra se chama "Comprar".

1. A quantidade de um pedido precisa ser um número inteiro de 1 a 4.
2. Cada pessoa pode ter **no máximo 4 ingressos por evento**, somando todos os pedidos que estão valendo. Pedidos cancelados não contam nesse limite.
3. Se a pessoa pedir mais ingressos do que os que restam, a compra é recusada e a mensagem informa quantos restam.
4. A compra é paga na hora: todo pedido nasce com o status "pago". Depois de uma compra bem-sucedida, a pessoa vai para "Meus pedidos" e vê a confirmação com o número do pedido.

## Ordem das verificações

Quantidade, vendas encerradas, disponibilidade, limite por pessoa e cupom.

## Mensagens

| Situação | Mensagem |
| --- | --- |
| Compra concluída | Compra realizada! Pedido #N. |
| Quantidade fora de 1 a 4 | Quantidade inválida. |
| Evento no dia ou depois da data | Vendas encerradas para este evento. |
| Nenhum ingresso disponível | Ingressos esgotados. |
| Menos ingressos do que o pedido | Ingressos insuficientes. Restam N. |
| Passaria do limite por pessoa | Limite de 4 ingressos por pessoa neste evento. Você já tem N. |
