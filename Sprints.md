[[Home](https://github.com/manoelnetom/CES-web/wiki)]
* Líder: Helis Freitas

ES00 : **Sistema de Controle de Movimentação de Recursos**

O Sistema será desenvolvido para o uso de técnicos administrativos, professores e alunos especiais que poderão 
registrar a retirada e devolução de recursos. O sistema deve oferecer funções de gerenciamento de usuários e recursos e controle de acesso de forma a permitir que os usuários retirem apenas recursos pelos quais foram-lhe previamente concedidos autorização.


realizar 
## Sprint 1:
* Deadline: 26/09/2017
* Historias:

    ES01.**Cadastrar Tipo de Objeto**

     Envolvidos: Alonso, Victor e Emanuel

     - Descrição da tela de cadastro:
       - SENDO um administrador EU QUERO cadastrar um tipo de objeto PARA depois associá-lo a um objeto. De       forma que eu possa identificar a categoria a qual o objeto pertence.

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

    * Descrição da tela de cadastro:
       - SENDO um administrador EU QUERO cadastrar um objeto de um determinado tipo PARA posteriormente estar disponível para reservado por um usuário ou grupo de usuários.
   
    ```  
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

    ```      
   ES03.Layout Admin:

      Envolvidos: Helislana, Flávio e JRM

     - SENDO um administrador EU QUERO acesso fácil as funcionalidades do Sistema.

     * Critérios de aceitação:
     

## Sprint 2:

* Deadline: 02/10/2017

* Tarefas:

     ES01.**Cadastrar Usuário**
     
     Envolvidos:  Alex e Jonathan e Emanuel

     SENDO um administrador EU QUERO cadastrar um usuário 
     E definir o perfil deste usuário (aluno, professor, funcionário) 
     PARA que eu possa associá-lo a grupo que definirá suas permissões iniciais de acesso ao Sistema

     ```  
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
    ```
    ES02 - **Cadastrar grupo de usuário**

     Envolvidos: Alonso, Victor

    SENDO um administrador EU QUERO cadastrar um grupo de usuário 
     PARA que eu possa em momento posterior adicionar participantes e definir as permissões de acesso ao sistema.
     ```  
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
     ```
     ES03.**Editar Usuário** 

     Envolvidos : Andreus e Helislana
     SENDO um usuário EU QUERO editar os dados de usuário
     PARA que eu possa manter as informações atualizadas
     ```
    Critério 1: Edição de usuário por um administrador - dados válidos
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

    ```
    ES04 **Desativar um grupo de usuário**

    Envolvidos: Alonso, Victor

    SENDO um administrador EU QUERO inativar um grupo de usuário 
    PARA que os participantes não consigam mais ter acesso a determinadas permissões

    ```
    Critério 1: Desativar um grupo - Dados Validos
    DADO QUE é exibida a tela de pesquisa de grupos de usuários
    E informo a matricula ou o nome do usuário ou o nome do grupo
    E acesso os detalhes de um grupo
    ENTÃO O sistema deve exibir a mensagem informando "O grupo <Nome do grupo> foi desativado com sucesso"
    
     ```

## Sprint 3

* Deadline: 08/10/2017

  1. Adicionar permissão Objeto x grupo de usuário

ES01.Cadastro de Permissões
SENDO um administrador EU QUERO criar permissões E associar objetos PARA que eu possa definir quais grupos de usuários terão permissão de acesso estes objetos.

Critério 1: Cadastro de Permissão associando a grupos E objetos existentes - Dados Válidos 
DADO QUE é exibida a tela de cadastro de permissão 
E informo a descrição
E informo o grupo
E informo o objeto
QUANDO apertar no botão “Salvar”
ENTÃO O sistema deve exibir a mensagem informando “A permissão <nome do permissão> foi adicionado com sucesso.
E o cadastro da Permissão deve ser realizado.

Critério 2: Descrição já existente 
DADO QUE é exibida a tela de permissão
E informa o campo descrição cujo valor já existe no sistema
QUANDO apertar no botão “Salvar”
ENTÃO O sistema deve exibir a mensagem informando “A descrição informada já existe no sistema"

Critério 3: Descrição não informada
DADO QUE é exibida a tela de permissão
E não informo o campo Descrição
QUANDO apertar no botão “Salvar”
ENTÃO O sistema deve exibir a mensagem informando “A descrição deve ser informada"

Critério 4 – Permissão sem objeto associado 
DADO QUE é exibida a tela de permissão
E não informo o campo Objeto
QUANDO aperto em “Salvar” 
ENTÃO O sistema deve exibir a mensagem informando “O Objeto da permissão é obrigatório.” 
E o cadastro da permissão não deve ser realizado.

ES02.Associar Permissão a Grupo
SENDO um administrador EU QUERO associar permissões a grupos PARA que eu possa definir quais grupos de usuários terão permissão de acesso estes objetos.

Critério 1: Cadastro de Associação de Grupos e permissões  associando a grupos E permissões existentes - Dados Válidos 
DADO QUE é exibida a tela de cadastro de permissão 
E informo a descrição
E informo o grupo
E informo a permissão
QUANDO apertar no botão “Salvar”
ENTÃO O sistema deve exibir a mensagem informando “A associação de Grupos e permissões <nome da associação> foi adicionado com sucesso.
E o cadastro da Associação deve ser realizado.


Critério 2: Associação já existente 
DADO QUE é exibida a tela de associação
E informa o grupo
E informo a permissão ja associada ao grupo
QUANDO apertar no botão “Salvar”
ENTÃO O sistema deve exibir a mensagem informando “A permissão informada já está associada ao grupo"

Critério 3: Grupo não informado
DADO QUE é exibida a tela de associação
E não informo o campo Grupo
QUANDO apertar no botão “Salvar”
ENTÃO O sistema deve exibir a mensagem informando “O Grupo deve ser informada"

Critério 4: Descrição não informada
DADO QUE é exibida a tela de permissão
E não informo o campo Permissão
QUANDO apertar no botão “Salvar”
ENTÃO O sistema deve exibir a mensagem informando “A Permissão deve ser informada"



## Sprint 4

Período: 14/10/2017

1.Layout Público

2.Reservar objeto

## Sprint 5

* Deadline: 20/10/2017

1.Confirmar Retirada

2.Confirmar Devolução

## Sprint 6

* Deadline: 26/10/207

1.Relatórios diversos