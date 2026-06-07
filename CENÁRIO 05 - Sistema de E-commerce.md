CENÁRIO 05 - Sistema de E-commerce

Neste cenário, o sistema deve permitir que um cliente adicione produtos ao carrinho, converta o carrinho em pedido, realize o pagamento e escolha o tipo de entrega. O pedido pode ter vários itens, cada item contendo produto e quantidade. O pagamento pode ser por cartão, Pix ou boleto, e a entrega pode ser normal ou expressa.

1. Quais são as entidades/classes que devem ser criadas?

As principais classes que podem ser criadas são:
Cliente
Produto
Carrinho
ItemCarrinho
Pedido
ItemPedido
Pagamento
PagamentoCartao
PagamentoPix
PagamentoBoleto
Entrega
EntregaNormal
EntregaExpressa
A classe Pagamento pode ser uma classe base ou interface.
A classe Entrega também pode ser uma classe base, pois os tipos de entrega calculam frete e prazo de formas diferentes.

2. Quais dessas entidades possuem ações/métodos e quais são eles?

A classe Cliente pode possuir:
adicionarProdutoAoCarrinho()
removerProdutoDoCarrinho()
finalizarCompra()
A classe Produto pode possuir:
verificarDisponibilidade()
atualizarEstoque()
A classe Carrinho pode possuir:
adicionarItem()
removerItem()
calcularTotal()
converterEmPedido()
A classe Pedido pode possuir:
calcularTotal()
definirPagamento()
definirEntrega()
finalizarPedido()
alterarStatus()
As classes ItemCarrinho e ItemPedido podem possuir:
calcularSubtotal()
A classe Pagamento pode possuir:
validarPagamento()
processarPagamento()
confirmarPagamento()
As classes PagamentoCartao, PagamentoPix e PagamentoBoleto podem implementar:
processarPagamento()
A classe PagamentoBoleto também pode possuir:
gerarBoleto()
A classe Entrega pode possuir:
calcularFrete()
calcularPrazo()
As classes EntregaNormal e EntregaExpressa podem implementar:
calcularFrete()
calcularPrazo()

3. Há necessidade de criação de interface? Se sim, descreva os comportamentos.

Sim. É recomendado criar uma interface chamada IPagamento, pois existem diferentes formas de pagamento.
A interface IPagamento pode conter:
validarPagamento()
processarPagamento()
confirmarPagamento()
Também é recomendado criar uma interface chamada IEntrega, pois cada tipo de entrega calcula o frete e o prazo de maneira diferente.
A interface IEntrega pode conter:
calcularFrete()
calcularPrazo()

4. Quais são os relacionamentos entre as classes e entidades criadas?

Um Cliente possui um Carrinho.
Um Carrinho possui vários ItensCarrinho.
Cada ItemCarrinho está relacionado a um Produto.
Um Carrinho pode ser convertido em um Pedido.
Um Pedido possui vários ItensPedido.
Cada ItemPedido está relacionado a um Produto e a uma quantidade.
Um Pedido possui um Pagamento.
PagamentoCartao, PagamentoPix e PagamentoBoleto implementam a interface IPagamento.
Um Pedido possui uma Entrega.
EntregaNormal e EntregaExpressa implementam a interface IEntrega.

5. Onde o desenvolvedor deve tratar exceções em caso de críticas no processo?

As exceções devem ser tratadas principalmente no carrinho, no pedido, no pagamento e na entrega.
No carrinho, deve ser tratado o caso de produto inexistente, quantidade inválida ou estoque insuficiente.
Na conversão do carrinho em pedido, deve ser tratado o caso de carrinho vazio.
No pedido, deve ser tratado o caso de pedido sem itens, sem pagamento ou sem tipo de entrega.
No pagamento, deve ser tratado o caso de cartão recusado, Pix não confirmado ou boleto vencido.