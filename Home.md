# Manual do software - Educação Permanente

***

Funções disponíveis no software: Cadastro, atualização de dados pessoais,
atualização de dados complementares, login, criação de turma, cadastrar alunos na turma,
listagem de turmas, página da turma, criar uma aula, dar presença para o aluno, cadastrar
aluno apoiador na turma e criação de QR Code.

***

### 1 - Cadastro
Para cadastrar um usuário é necessário acessar a página ‘localhost:5000/cadastro’,
preencher os campos de nome do usuário, email e senha, caso todos dados sejam válidos
o cadastro é concluído e o usuário é redirecionado para página inicial.
### 2 - Login
Para logar-se o usuário deve acessar a página ‘localhost:5000/logar’, preencher os
campos usuário e senha, caso haja um usuário com os respectivos dados cadastrais o
usuário será logado e redirecionado para página inicial.
### 3 - Atualização dos dados pessoais
Para atualizar os dados pessoais o usuário deve estar logado no site e acessar a
página ‘localhost:5000/cadastrodadospessoais’, preencher os campos de nome, cpf e
telefone, caso os dados estejam corretos os dados serão atualizados.
### 4 - Atualização dos dados complementares
Para atualizar os dados complementares o usuário deve estar logado e acessar a
página ‘localhost:5000/cadastrodadoscomplementares’, preencher os campos tag,
profissão, função, Superintendência da SUBPAV, CAP e unidade básica de saúde, caso os
dados estejam corretos os dados serão atualizados.
### 5 - Criação de turma
Para cadastrar uma turma o usuário deve estar logado e ser um coordenador ou
gestor, acessar a página ‘localhost:5000/cadastroturma’, preencher os campos responsável,
nome, dia, hora, carga horária, tolerância, modalidade e tag. O campo responsável deve ser
preenchido com o nome de usuário do responsável da turma, caso não esteja cadastrado
não será possível concluir o cadastro da turma, preenchendo todos os campos, caso todos
dados sejam válidos a turma será cadastrada.
### 6 - Listagem de turmas
Para ter acesso às turmas cadastradas no sistema o usuário precisa estar logado e
deve acessar a página ‘localhost:5000/listaturma’, cada página turma listada possui um link
para sua própria página.
### 7 - Página da turma
Para ter acesso a página da turma o usuário deve estar logado e acessar a página
‘localhost:5000/listaturma/(nome da turma)’, exemplificando, caso o usuário queira acessar
a página da turma “programação” deverá acessar a página
‘localhost:5000/listaturma/programação’, ou poderá acessar a partir do link direto da turma
listada na página ‘localhost:5000/listaturma’
### 8 - Cadastro aluno da turma
Existem duas formas de se cadastrar um aluno em uma turma, o aluno pode se
cadastrar acessando a página da turma ou um coordenador ou gestor pode cadastrá-lo
preenchendo um formulário.
No primeiro caso, o aluno deve acessar a página da turma pelo endereço,
‘localhost:5000/listaturma/(nome da turma), acessando a página, caso não esteja inscrito
haverá um botão escrito inscreva-se, clicando nele o aluno será cadastrado na turma.
No segundo caso, um gestor ou coordenador deverá acessar a página
‘localhost:5000/cadastroalunonaturma’ e preencher os campos de aluno e turma, o campo
aluno se refere ao nome de usuário do aluno, caso os dados sejam válidos o aluno será
cadastrado na turma.
### 9 - Criar aula
Para que um aluno possa adquirir a presença de uma aula, uma aula deverá ser
cadastrada no sistema, para cadastrá-la o usuário deverá estar logado acessar a página
‘localhost:5000/cadastroaula’, ele também deverá ter a permissão de cadastrar uma aula,
ao acessar a página ele deverá preencher um formulário com os dados, nome da turma,
nome da aula, horário de início e término da aula, o nome da aula é importante para poder
diferenciar as aulas na hora de atribuir a presença e o horário é importante para atribuir
corretamente a presença do aluno, preenchendo corretamente os dados a aula será
cadastrada.
### 10 - Cadastrando um apoiador
Para cadastrar um aluno apoiador em uma turma o usuário deve estar logado e ser
um coordenador ou gestor e acessar a página ‘localhost:5000/cadastroapoiador’, o usuário
deverá preencher um formulário com os dados nome do aluno e nome da turma, o nome do
aluno é o usuário do apoiador, caso os dados estejam válidos o apoiador será cadastrado.
### 11 - Dando presença ao aluno
Para dar presença em uma aula o usuário deve estar logado, ser apoiador da turma
e acessar a página ‘localhost:5000/chamada’ e preencher o formulário com os dados comnome da turma e nome da aula, assim, caso os dados sejam válidos, o usuário será
redirecionado a uma página, na qual, deverá atribuir a presença aos alunos,
individualmente, atualmente escrevendo o nome do usuário, mas futuramente lendo o QR
Code. A presença é baseada no horário em que o aluno recebe a presença, caso o aluno
receba a presença antes da aula começar o aluno receberá a presença inteira, caso receba
no meio da aula ele receberá a partir do momento que fizer a presença, e caso receba após
o término da aula ele não receberá nenhuma presença.
### 12 - Gerando o QR Code
O QR Code é gerado automaticamente ao se cadastrar.
