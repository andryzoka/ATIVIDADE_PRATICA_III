CENÁRIO 02 - Plataforma de Cursos

Neste cenário, o sistema deve controlar alunos, cursos, aulas e matrículas. Um aluno pode se matricular em vários cursos, cada curso possui várias aulas, e o progresso do aluno precisa ser registrado. Alguns cursos são gratuitos e outros pagos, podendo ter pagamento por cartão ou Pix.

1. Quais são as entidades/classes que devem ser criadas?

As principais classes que podem ser criadas são:
Aluno
Curso
CursoGratuito
CursoPago
Aula
Matricula
Progresso
Pagamento
PagamentoCartao
PagamentoPix
A classe Curso pode ser uma classe base, enquanto CursoGratuito e CursoPago podem herdar dela.

2. Quais dessas entidades possuem ações/métodos e quais são eles?

A classe Aluno pode possuir:
matricularEmCurso()
acessarAula()
A classe Curso pode possuir:
adicionarAula()
listarAulas()
verificarDisponibilidade()
As classes CursoGratuito e CursoPago podem controlar:
liberarAcesso()
A classe CursoPago também pode possuir:
solicitarPagamento()
A classe Aula pode possuir:
iniciarAula()
concluirAula()
A classe Matricula pode possuir:
registrarMatricula()
cancelarMatricula()
atualizarProgresso()
A classe Progresso pode possuir:
calcularPercentual()
marcarAulaConcluida()
A classe Pagamento pode possuir:
validarPagamento()
processarPagamento()
As classes PagamentoCartao e PagamentoPix podem implementar:
processarPagamento()

3. Há necessidade de criação de interface? Se sim, descreva os comportamentos.

Sim. É recomendado criar uma interface chamada IPagamento, pois cursos pagos podem aceitar diferentes formas de pagamento.
A interface IPagamento pode conter:
validarPagamento()
processarPagamento()
confirmarPagamento()
Também pode ser criada uma interface chamada ICursoAcessivel, caso o sistema queira padronizar o comportamento de liberação de acesso para cursos gratuitos e pagos.
Ela poderia conter:
liberarAcesso()
verificarPermissaoDeAcesso()

4. Quais são os relacionamentos entre as classes e entidades criadas?

Um Aluno pode ter várias Matrículas.
Uma Matrícula pertence a um Aluno e a um Curso.
Um Curso possui várias Aulas.
CursoGratuito e CursoPago herdam de Curso.
Uma Matrícula possui um Progresso.
Um CursoPago pode estar associado a um Pagamento.
PagamentoCartao e PagamentoPix implementam a interface IPagamento.

5. Onde o desenvolvedor deve tratar exceções em caso de críticas no processo?

As exceções devem ser tratadas no momento da matrícula, do pagamento e do registro de progresso.
Na matrícula, deve ser tratado o caso de aluno já matriculado no curso ou curso inexistente.
No pagamento, deve ser tratado o caso de pagamento recusado, Pix não confirmado ou dados de cartão inválidos.
No acesso ao curso, deve ser tratado o caso de aluno tentando acessar curso pago sem pagamento aprovado.
No progresso, deve ser tratado o caso de aula inexistente, aula já concluída ou aluno sem matrícula ativa.