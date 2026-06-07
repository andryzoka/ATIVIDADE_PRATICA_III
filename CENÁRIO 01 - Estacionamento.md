CENÁRIO 01 - Estacionamento

Neste cenário, o sistema deve controlar a entrada e saída de veículos em um estacionamento. Cada veículo recebe um ticket ao entrar, e o valor final depende do tipo do veículo, do tempo de permanência e da forma de pagamento escolhida.

1. Quais são as entidades/classes que devem ser criadas?

Classes que podem ser criadas:
Veiculo, Carro, Moto, Caminhao, Ticket, Estacionamento, Pagamento, PagamentoDinheiro, PagamentoCartao
A classe Veiculo pode ser uma classe base, e Carro, Moto e Caminhao podem herdar dela, pois todos são veículos, mas possuem valores diferentes de cobrança.

2. Quais dessas entidades possuem ações/métodos e quais são eles?

A classe Veiculo pode possuir:
exibirDados()
obterTipoVeiculo()
calcularValorPorHora()
As classes Carro, Moto e Caminhao podem sobrescrever:
calcularValorPorHora()
A classe Ticket pode possuir:
registrarEntrada()
registrarSaida()
calcularTempoPermanencia()
calcularValorTotal()
A classe Estacionamento pode possuir:
registrarEntrada()
registrarSaida()
buscarTicketAtivo()
finalizarTicket()
A classe Pagamento pode possuir:
validarPagamento()
processarPagamento()
As classes PagamentoDinheiro e PagamentoCartao podem implementar:
processarPagamento()

3. Há necessidade de criação de interface? Se sim, descreva os comportamentos.

Sim. Pode ser criada uma interface chamada IPagamento, pois existem formas diferentes de pagamento, como dinheiro e cartão, e a interface IPagamento pode ter os seguintes comportamentos:
validarPagamento()
processarPagamento()
Também poderia ser usada uma interface ou classe abstrata para definir a cobrança dos veículos, mas nesse caso a herança usando Veiculo como classe base já resolve bem.

4. Quais são os relacionamentos entre as classes e entidades criadas?

Um Estacionamento possui vários Tickets.
Cada Ticket está relacionado a um Veiculo.
Carro, Moto e Caminhao herdam de Veiculo.
Um Ticket pode estar associado a um Pagamento.
PagamentoDinheiro e PagamentoCartao implementam a interface IPagamento.
O Estacionamento controla a entrada, saída e finalização dos tickets.

5. Onde o desenvolvedor deve tratar exceções em caso de críticas no processo?

As exceções devem ser tratadas principalmente nos pontos mais importantes do fluxo.
No registro de entrada, deve ser tratado o caso de veículo sem dados obrigatórios.
Na saída, deve ser tratado o caso de ticket inexistente, ticket já finalizado ou veículo que não possui entrada registrada.
No cálculo do valor, deve ser tratado o caso de tempo inválido ou tipo de veículo não reconhecido.
No pagamento, deve ser tratado o caso de pagamento recusado, valor inválido ou falha no cartão.