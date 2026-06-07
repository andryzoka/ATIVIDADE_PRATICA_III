CENÁRIO 03 - Empresa de Serviços Técnicos

Neste cenário, o sistema deve controlar clientes, técnicos e ordens de serviço. O cliente abre uma ordem, o técnico executa o serviço e, ao final, a ordem é finalizada com o valor a ser pago. Existem diferentes tipos de serviço, como manutenção, instalação e suporte, cada um com preço e forma de execução diferentes.

1. Quais são as entidades/classes que devem ser criadas?

As principais classes que podem ser criadas são:

Cliente
Tecnico
OrdemServico
Servico
Manutencao
Instalacao
Suporte
EmpresaServico
A classe Servico pode ser uma classe base ou abstrata, enquanto Manutencao, Instalacao e Suporte podem herdar dela.

2. Quais dessas entidades possuem ações/métodos e quais são eles?

A classe Cliente pode possuir:
abrirOrdemServico()
visualizarOrdens()
A classe Tecnico pode possuir:
aceitarOrdem()
executarServico()
finalizarAtendimento()
A classe OrdemServico pode possuir:
abrirOrdem()
atribuirTecnico()
finalizarOrdem()
calcularValorFinal()
alterarStatus()
A classe Servico pode possuir:
calcularPreco()
executar()
As classes Manutencao, Instalacao e Suporte podem sobrescrever:
calcularPreco()
executar()
A classe EmpresaServico pode possuir:
cadastrarCliente()
cadastrarTecnico()
registrarOrdem()
buscarOrdem()

3. Há necessidade de criação de interface? Se sim, descreva os comportamentos.

Sim. Pode ser criada uma interface chamada IServicoTecnico, pois cada tipo de serviço possui uma forma diferente de execução e cálculo de preço.
A interface IServicoTecnico pode conter:

calcularPreco()
executarServico()
obterTipoServico()
Isso ajuda a padronizar os serviços, mesmo que Manutencao, Instalacao e Suporte tenham comportamentos diferentes.

4. Quais são os relacionamentos entre as classes e entidades criadas?

Um Cliente pode abrir várias Ordens de Serviço.
Uma OrdemServico pertence a um Cliente.
Uma OrdemServico pode ser atribuída a um Tecnico.
Um Tecnico pode executar várias Ordens de Serviço.
Uma OrdemServico possui um Servico.
Manutencao, Instalacao e Suporte herdam de Servico ou implementam a interface IServicoTecnico.
A EmpresaServico gerencia clientes, técnicos e ordens.

5. Onde o desenvolvedor deve tratar exceções em caso de críticas no processo?

As exceções devem ser tratadas nas etapas de abertura, execução e finalização da ordem.
Na abertura da ordem, deve ser tratado o caso de cliente inexistente ou dados incompletos.
Na atribuição do técnico, deve ser tratado o caso de técnico indisponível ou inexistente.
Na execução do serviço, deve ser tratado o caso de serviço inválido ou ordem já finalizada.
Na finalização, deve ser tratado o caso de ordem sem técnico, sem serviço executado ou com valor inválido.
Essas exceções devem ser tratadas principalmente nas classes OrdemServico, Tecnico e EmpresaServico.