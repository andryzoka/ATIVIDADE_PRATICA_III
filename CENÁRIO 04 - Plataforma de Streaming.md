CENÁRIO 04 - Plataforma de Streaming

Neste cenário, o sistema deve controlar usuários, planos de assinatura e conteúdos como filmes e séries. Existem planos Básico e Premium, e cada plano define quantidade de telas, qualidade de vídeo e acesso aos conteúdos. O pagamento é recorrente e mensal, podendo ser feito por cartão ou Pix.

1. Quais são as entidades/classes que devem ser criadas?

As principais classes que podem ser criadas são:
Usuario
PlanoAssinatura
PlanoBasico
PlanoPremium
Conteudo
Filme
Serie
Assinatura
Pagamento
PagamentoCartao
PagamentoPix
A classe PlanoAssinatura pode ser uma classe base, enquanto PlanoBasico e PlanoPremium podem herdar dela.
A classe Conteudo também pode ser uma classe base, enquanto Filme e Serie podem herdar dela.

2. Quais dessas entidades possuem ações/métodos e quais são eles?

A classe Usuario pode possuir:
contratarPlano()
cancelarAssinatura()
assistirConteudo()
alterarPlano()
A classe PlanoAssinatura pode possuir:
obterQuantidadeTelas()
obterQualidadeVideo()
verificarAcessoConteudo()
As classes PlanoBasico e PlanoPremium podem sobrescrever:
obterQuantidadeTelas()
obterQualidadeVideo()
verificarAcessoConteudo()
A classe Conteudo pode possuir:
exibirDetalhes()
reproduzir()
A classe Serie também pode possuir:
listarEpisodios()
A classe Assinatura pode possuir:
ativarAssinatura()
cancelarAssinatura()
renovarAssinatura()
verificarStatus()
A classe Pagamento pode possuir:
validarPagamento()
processarPagamento()
As classes PagamentoCartao e PagamentoPix podem implementar:
processarPagamento()

3. Há necessidade de criação de interface? Se sim, descreva os comportamentos.

Sim. Pode ser criada uma interface chamada IPagamentoRecorrente, pois o sistema possui pagamento mensal.
Essa interface pode conter:
validarPagamento()
processarPagamento()
renovarPagamento()
cancelarRecorrencia()
Também pode ser criada uma interface chamada IPlano, para padronizar os comportamentos dos planos.
Ela poderia conter:
obterQuantidadeTelas()
obterQualidadeVideo()
verificarAcessoConteudo()

4. Quais são os relacionamentos entre as classes e entidades criadas?

Um Usuario possui uma Assinatura.
Uma Assinatura está ligada a um PlanoAssinatura.
PlanoBasico e PlanoPremium herdam de PlanoAssinatura.
Um Usuario pode assistir vários Conteudos.
Filme e Serie herdam de Conteudo.
Uma Assinatura possui um Pagamento recorrente.
PagamentoCartao e PagamentoPix implementam a interface IPagamentoRecorrente.

5. Onde o desenvolvedor deve tratar exceções em caso de críticas no processo?

As exceções devem ser tratadas no momento da contratação, renovação, pagamento e acesso ao conteúdo.
Na contratação, deve ser tratado o caso de plano inexistente ou usuário sem dados válidos.
No pagamento, deve ser tratado o caso de cartão recusado, Pix não confirmado ou falha na cobrança mensal.
Na renovação, deve ser tratado o caso de pagamento atrasado ou assinatura cancelada.
No acesso ao conteúdo, deve ser tratado o caso de usuário tentando acessar conteúdo fora do plano contratado.
Essas exceções devem ser tratadas principalmente nas classes Usuario, Assinatura, PlanoAssinatura e Pagamento.