[[Home](https://github.com/manoelnetom/CES-web/wiki)]
* Líder: Helis Freitas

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
       - SENDO um administrador EU QUERO cadastrar um objeto de um determinado tipo PARA posteriormente estar diponível para reservado por um usuário ou grupo de usuários.
   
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
   1. Cadastrar usuário

   2. Cadastrar grupo de usuário

## Sprint 3

* Deadline: 08/10/2017

  1. Adicionar permissão Objeto x grupo de usuário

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