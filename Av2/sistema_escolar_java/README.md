ERRO 1
Na classe "AlunoController" o método atualizar busca uma String, entretanto o argumento passado é uma Integer.

ERRO 2
O método atualizar informações retornava indefinido para o tipo de objeto, consequência do erro anterior.


ERRO 3
Troca da anotação @PostMapping para @PutMapping na classe "AlunoController", pois o método que realiza o update de informações já existentesno banco de dados é Put, com Post servindo para inserção de novas informações no banco.

ERRO 4
Na classe "Aluno" a anotação "@Table" nomeia a tabela errado, "como professores", quando deveria ser "alunos".

ERRO 5
O parâmetro está como String, mas deve ser Integer, gerando, inclusive, erro no método atualizar no "Aluno Controller".

ERRO 6
No método excluir da classe "AlunoController" na anotação @PathVariable o id está como String, mas deveria ser Integer.

ERRO 7
Na instanciação da variável aluno em "Aluno aluno = alunoRepository.getReferenceById(dados.alunoId().toString())", a inserção do método "toString()
gera erro, pois o método recebe um Integer, o id.

ERRO 8
Falta da anotação @Transactional no método cadastrar na classe "ProfessorController"

