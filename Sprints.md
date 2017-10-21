[[Home](https://github.com/manoelnetom/CES-web/wiki)]
* Líder: Helis Freitas

ES00 : **Sistema de Controle de Entrada e Saída de Objetos**

O Sistema será desenvolvido para o uso de técnicos administrativos, professores e alunos especiais que poderão 
registrar a retirada e devolução de recursos. O sistema deve oferecer funções de gerenciamento de usuários e recursos e controle de acesso de forma a permitir que os usuários retirem apenas recursos pelos quais foram-lhe previamente concedidos autorização.


realizar 
## Sprint 1:
* Deadline: 26/09/2017
* Historias:

    ES01.**Cadastrar Tipo de Objeto**

     Envolvidos: Alonso, Victor e Emanuel

SENDO um usuario EU QUERO cadastrar um tipo de objeto PARA depois associá-lo a um objeto. De forma que eu possa identificar a categoria a qual o objeto pertence.

Pré-condição: O usuário deve estar autenticado e possuir permissão de adicionar novos tipos de objetos
   
      Critério 1: Cadastro de Tipo de Objetos - Dados Válidos
      DADO QUE é exibida a tela de cadastro de tipo de objeto 
      E informo o campo nome
      QUANDO aperto o botão “Salvar”
      ENTÃO O sistema deve exibir a mensagem informando “O Tipo de objeto <nome do objeto> foi adicionado com sucesso".
      E o cadastro do Tipo de Objeto deve ser realizado. 
    
      Critério 2: Nome já existe no sistema.
      DADO QUE é exibida a tela de cadastro de tipo de objeto 
      E informa o campo nome que já está cadastrado como tipo de objeto
      QUANDO aperto no botão “Salvar”
      ENTÃO O sistema deve exibir a mensagem informando “O Tipo de objeto <nome do objeto> já está cadastrado" 
      E o cadastro do do Tipo de Objeto não deve ser realizado. 
      
      Critério 3 – Nome não informado 
      DADO QUE é exibida a tela de cadastro de tipo de objeto 
      E não informo o Nome
      QUANDO aperto em “Salvar” 
      ENTÃO O sistema deve exibir a mensagem informando “O Nome do tipo de objeto é obrigatório.” 
      E o cadastro do Tipo de Objeto não deve ser realizado. 
      
     
 ES02.**Cadastrar Objeto**:

  Envolvidos: Andreus, Alex e JRM

  SENDO um usuario EU QUERO cadastrar um objeto de um determinado tipo PARA posteriormente estar disponível para reservado por um usuário ou grupo de usuários.

  Pré-condição: O usuário deve estar autenticado e possuir permissão de adicionar novos objetos


    Critério 1: Cadastro de Objetos de um tipo já existente no sistema - Dados Válidos 
    DADO QUE é exibida a tela de cadastro de objeto 
    E informo o nome e código do objeto
    E seleciono o tipo de objeto de uma lista
    QUANDO apertar no botão “Salvar”
    ENTÃO O sistema deve exibir a mensagem informando “O objeto <nome do objeto> foi adicionado com sucesso.
    E o cadastro do Tipo de Objeto deve ser realizado.
    
    Critério 2: Tipo de objeto não está disponível
    DADO QUE é exibida a tela de cadastro de objeto
    E verifico que o tipo de objeto do objeto não está na lista para ser selecionado
    QUANDO aperto no botão “+” para adicionar o novo tipo
    ENTÃO O sistema deve exibir a tela de cadastro de tipo de objeto 
    E feito o cadastro do novo tipo deve retornar para a tela de cadastro do objeto sem perder as informações que já poderão estar preenchidas.

    Critério 3: Código informado para o objeto já existe no sistema
    DADO QUE é exibida a tela de cadastro de objeto
    E informa o campo código cujo valor já existe no sistema
    QUANDO apertar no botão “Salvar”
    ENTÃO O sistema deve exibir a mensagem informando “O código informado já existe no sistema"

    Critério 4 – Nome não informado 
    DADO QUE é exibida a tela de cadastro de objeto 
    E não informo o campo Nome
    QUANDO aperto em “Salvar” 
    ENTÃO O sistema deve exibir a mensagem informando “O Nome do objeto é obrigatório.” 
    E o cadastro do Objeto não deve ser realizado. 

    Critério 5 – Código não informado 
    DADO QUE é exibida a tela de cadastro de objeto 
    E não informo o campo Código
    QUANDO aperto em “Salvar” 
    ENTÃO O sistema deve exibir a mensagem informando “O Código do objeto é obrigatório.” 
    E o cadastro do Objeto não deve ser realizado. 

    Critério 6 – Tipo de objeto não informado 
    DADO QUE é exibida a tela de cadastro de objeto 
    E não seleciono o campo Tipo de Objeto
    QUANDO aperto em “Salvar” 
    ENTÃO O sistema deve exibir a mensagem informando “O Tipo do Objeto é obrigatório.” 
    E o cadastro do Objeto não deve ser realizado.

     
ES03.Layout Admin:

  Envolvidos: Helislana, Flávio e JRM

 SENDO um administrador EU QUERO acesso fácil as funcionalidades do Sistema.

 * Critérios de aceitação:
     

## Sprint 2:

* Deadline: 02/10/2017

* Tarefas:

 ES01.**Cadastrar Usuário**
 
 Envolvidos:  Alex e Jonathan e Emanuel
 
 SENDO um usuário EU QUERO cadastrar um usuário 
 de acordo com seu perfil (aluno, professor, funcionário) 
 PARA que o sistema possa  definir posteriormente suas permissões iniciais de acesso ao Sistema
 
 Pré-condição: O usuário deve estar autenticado e possuir permissão de adicionar novos usuários

    Critério 1: Cadastro de usuário - Dados Válidos 
    DADO QUE é exibida a tela de cadastro de usuário 
    E informo o nome E o matricula E o e-mail
    E seleciono o perfil do usuário de uma lista
    Ou informo o tipo de Aluno
    Ou seleciono o departamento do Professor
    Ou seleciono o setor do funcionário
    OU informo se  o Funcionário é administrador
    QUANDO apertar no botão “Salvar”
    ENTÃO O sistema deve exibir a mensagem informando “O usuário <nome do usuário> foi adicionado com sucesso
    E deve gerar uma senha padrão (Usuario@ifba)
    E o cadastro do usuário deve ser realizado
    E deve associar ao grupo inicial referente ao seu perfil
   
    Critério 2: Matricula já existe no sistema
    DADO QUE é exibida a tela de cadastro de usuário
    E informa o campo matricula cujo valor já existe no sistema
    QUANDO apertar no botão “Salvar”
    ENTÃO O sistema deve exibir a mensagem informando “A matricula informada já existe no sistema"

    Critério 3 – Nome não informado 
    DADO QUE é exibida a tela de cadastro de usuário 
    E não informo o campo Nome
    QUANDO aperto em “Salvar” 
    ENTÃO O sistema deve exibir a mensagem informando “O Nome do usuário é obrigatório.” 
    E o cadastro do usuário não deve ser realizado. 

    Critério 4 – Matricula não informada
    DADO QUE é exibida a tela de cadastro de usuário 
    E não informo o campo Matricula
    QUANDO aperto em “Salvar” 
    ENTÃO O sistema deve exibir a mensagem informando “A matricula do usuário é obrigatório.” 
    E o cadastro do usuário não deve ser realizado. 

    Critério 5 – O perfil não informado
    DADO QUE é exibida a tela de cadastro de usuário 
    E não seleciono o perfil
    QUANDO aperto em “Salvar” 
    ENTÃO O sistema deve exibir a mensagem informando “O perfil do usuário é obrigatório.” 
    E o cadastro do usuário não deve ser realizado. 

    Critério 6 – Email não informado
    DADO QUE é exibida a tela de cadastro de usuário 
    E não informo o campo Email
    QUANDO aperto em “Salvar” 
    ENTÃO O sistema deve exibir a mensagem informando “A e-mail do usuário é obrigatório.” 
    E o cadastro do usuário não deve ser realizado. 

    Critério 7 – Email inválido
    DADO QUE é exibida a tela de cadastro de usuário 
    E informo o campo Email em formato inválido
    QUANDO aperto em “Salvar” 
    ENTÃO O sistema deve exibir a mensagem informando “O e-mail é inválido.” 
    E o cadastro do usuário não deve ser realizado. 

    Critério 8 – O tipo de aluno não informado para o Perfil Aluno
    DADO QUE é exibida a tela de cadastro de usuário 
    E seleciono o perfil Aluno
    E não seleciono o tipo de usuário
    QUANDO aperto em “Salvar” 
    ENTÃO O sistema deve exibir a mensagem informando “O tipo de usuário para o perfil aluno é obrigatório.” 
    E o cadastro do usuário não deve ser realizado. 

    Critério 9 – O departamento não informado para o Perfil Professor
    DADO QUE é exibida a tela de cadastro de usuário 
    E seleciono o perfil Professor
    E não seleciono o departamento
    QUANDO aperto em “Salvar” 
    ENTÃO O sistema deve exibir a mensagem informando “O departamento para o perfil professor é obrigatório.” 
    E o cadastro do usuário não deve ser realizado. 

    Critério 10 – O setor não informado para o Perfil Funcionário
    DADO QUE é exibida a tela de cadastro de usuário 
    E seleciono o perfil Funcionário
    E não seleciono o setor
    QUANDO aperto em “Salvar” 
    ENTÃO O sistema deve exibir a mensagem informando “O setor para o perfil Funcionário é obrigatório.” 
    E o cadastro do usuário não deve ser realizado. 

ES02 - **Cadastrar grupo de usuário**

Envolvidos: Alonso, Victor

SENDO um usuario EU QUERO cadastrar um grupo de usuário 
PARA que eu possa em momento posterior adicionar participantes e definir as permissões de acesso ao sistema.

Pré-condição: O usuário deve estar autenticado e possuir permissão de adicionar novos grupos de usuários
  
    Critério 1: Cadastro grupo de usuário - Dados Válidos 
    DADO QUE é exibida a tela de cadastro de grupo de usuário 
    E informo o nome
    QUANDO apertar no botão “Salvar”
    ENTÃO O sistema deve exibir a mensagem informando “O grupo de usuário <nome do grupo do usuário> foi adicionado com sucesso
    E o cadastro do grupo usuário deve ser realizado

    Critério 2 – Nome não informado 
    DADO QUE é exibida a tela de cadastro de grupo de usuário 
    E não informo o campo Nome
    QUANDO aperto em “Salvar” 
    ENTÃO O sistema deve exibir a mensagem informando “O Nome do grupo de usuário é obrigatório.” 
    E o cadastro do grupo de usuário não deve ser realizado.

    Critério 2 – Nome já cadastrado no sistema
    DADO QUE é exibida a tela de cadastro de grupo de usuário 
    E informo o campo Nome que já está cadastrado no sistema
    QUANDO aperto em “Salvar” 
    ENTÃO O sistema deve exibir a mensagem informando “O Nome do grupo de usuário já está cadastrado no 
    sistema” 
    E o cadastro do grupo de usuário não deve ser realizado.
    
    
 ES03.**Editar Usuário** 

 Envolvidos : Andreus e Helislana

 SENDO um usuário EU QUERO editar os dados de usuário
 PARA que eu possa manter as informações atualizadas

 Pré-condição: O usuário deve estar autenticado e possuir permissão de editar os dados de usuário

    Critério 1: Edição de usuário - dados válidos
    DADO QUE é exibida a tela de pesquisa de usuário
    E informo a matricula ou o nome
    E acesso os detalhes do usuário
    Então o nome Ou o e-mail
    OU seleciono o perfil do usuário de uma lista
    Ou informo o tipo de Aluno
    Ou seleciono o departamento do Professor
    Ou seleciono o setor do funcionário
    OU informo se  o Funcionário é administrador
    OU desativo o usuario
    QUANDO apertar no botão “Salvar”
    ENTÃO O sistema deve exibir a mensagem informando “O  usuário <nome do usuário> foi atualizado com sucesso
    E o cadastro do usuário deve ser realizado

    Critério 2: Edição de usuário por um não administrador - dados válidos
    DADO QUE clico no link para visualizar os detalhes dos meus dados
    Então informo o nome Ou o e-mail
    QUANDO apertar no botão “Salvar”
    ENTÃO O sistema deve exibir a mensagem informando “O  usuário <nome do usuário> foi atualizado com sucesso
    E o cadastro do usuário deve ser realizado


ES04 **Desativar um grupo de usuário**

Envolvidos: Alonso, Victor

SENDO um funcionario EU QUERO inativar um grupo de usuário 
PARA que os participantes não consigam mais ter acesso a determinadas permissões

Pré-condição: O usuário deve estar autenticado e possuir permissão de desativar um grupo de usuário

    Critério 1: Desativar um grupo - Dados Validos
    DADO QUE é exibida a tela de pesquisa de grupos de usuários
    E informo a matricula ou o nome do usuário ou o nome do grupo
    E acesso os detalhes de um grupo
    ENTÃO O sistema deve exibir a mensagem informando "O grupo <Nome do grupo> foi desativado com sucesso"

## Sprint 3

* Deadline: 08/10/2017

  1. Adicionar grupo de Objeto x grupo de usuário

ES01 - **Cadastrar grupo de objeto**

Envolvidos: Helislana Freitas,Alonso,Alex,Vitor,Emanuel,Andreus,Jonantan,Flávio 

SENDO um funcionario EU QUERO cadastrar um grupo de objeto 
PARA que eu possa em momento posterior definir que será permitido acesso a todos os objetos que pertencem ao grupo

Campos: nome
Pré-condição: O usuário deve estar autenticado e possuir permissão de adicionar novos grupos de objetos

    Critério 1: Cadastro grupo de usuário - Dados Válidos 
    DADO QUE é exibida a tela de cadastro de grupo de objeto
    E informo o nome
    QUANDO apertar no botão “Salvar”
    ENTÃO O sistema deve exibir a mensagem informando “O grupo de usuário <nome do grupo do objeto> foi adicionado com sucesso
    E o cadastro do grupo objeto deve ser realizado

    Critério 2 – Nome não informado 
    DADO QUE é exibida a tela de cadastro de grupo de objeto 
    E não informo o campo Nome
    QUANDO aperto em “Salvar” 
    ENTÃO O sistema deve exibir a mensagem informando “O Nome do grupo de objeto é obrigatório.” 
    E o cadastro do grupo de objeto não deve ser realizado.

    Critério 3 – Nome já cadastrado no sistema
    DADO QUE é exibida a tela de cadastro de grupo de objeto 
    E informo o campo Nome que já está cadastrado no sistema
    QUANDO aperto em “Salvar” 
    ENTÃO O sistema deve exibir a mensagem informando “O Nome do grupo de objeto já está cadastrado no 
    sistema” 
    E o cadastro do grupo de objeto não deve ser realizado.
     

ES02.Definir acessos de um usuario

Envolvidos: Helislana Freitas,Alonso,Alex,Vitor,Emanuel,Andreus,Jonantan,Flávio 

SENDO um funcionário EU QUERO definir quais os objetos que um usuario pode acessar PARA que, em momento oportuno, um usario veja quais objetos ele pode solicitar.

    Critério 1: Definindo acessos - Dados Válidos 
    DADO QUE é exibida a tela de cadastro de grupo de usario
    E seleciono um grupo de objetos
    QUANDO apertar no botão “Salvar”
    ENTÃO O sistema deve exibir a mensagem informando que o grupo de objeto foi adicionado com sucesso.
    E o cadastro da acesso deve ser realizado.


## Sprint 4

Período: 14/10/2017

  ES01 - **Login publico**

  Envolvidos: Helislana Freitas,Alonso,Alex,Vitor,Emanuel,Andreus,Jonantan,Flávio 

  Como usuário externo, devo conseguir logar no sistema para ter acesso as suas funcionalidades.    


  ES02 - **Associar Permissoes iniciais de usuario**

  Envolvidos: Helislana Freitas,Vitor,Emanuel

  Como programador Eu quero definir as permissoes de acesso de um usuário ao sistema no momento de seu cadastro. 
      
     - Permissões iniciais de acesso
         Aluno - Reservar, Retirar um objeto, Editar suas informações de usuário
         Professor - Reservar, Retirar/Devolver um objeto; Ver detalhes da Movimentação do objeto, Cancelar uma reserva.
         Funcionario - adicionar, remover um usuario;adicionar, remover um grupo de usuario e adicionar um usuario ao grupo; adicionar, editar, remover um objeto; ;adicionar, remover um grupo de objeto e adicionar um objeto ao grupo;Definir acessos aos objetos; reservar , Retirar/Devolver um objeto; Ver detalhes da Movimentação do objeto, Cancelar uma reserva.


 ES03  **Reservar objeto**

 Envolvidos: Helislana Freitas,Alonso,Alex,Vitor,Emanuel,Andreus,Jonantan,Flávio 

 Como um usuario atenticado no sistema Eu quero poder fazer uma reserva de um objeto.

   Regras:

    1. O usuario só pode reservar um objeto que tenha direitos de acesso.

    2. O objeto que já tem uma reserva não pode ser reservado novamente.

    3. O objeto deve está disponível.

    4. O usario deve indicar o objeto que deseja reservar e informar a data e hora da reserva.


## Sprint 5

* Deadline: 20/10/2017

1.Confirmar Retirada

2.Confirmar Devolução

2.Cancelar Reserva

## Sprint 6

* Deadline: 26/10/207

1.Relatórios diversos